# Conga → DocuSign: LWC Migration
## Low-Level Design

**Tickets:** this ticket (generation + preview), BK-46232 (envelope creation)
**Replaces:** `Cls_quoteLineAttachmentsConga`, `Manually_Upload_Salesforce_Contract`

---

## 1. Why the architecture changes

The legacy design is a **browser redirect**: a URL button hands `$Api.Session_ID`
to a Visualforce page, which validates, builds a Composer URL, and navigates the
user's browser to `composer.congamerge.com`.

Three of this ticket's requirements are each individually incompatible with that:

| Requirement | Why the redirect blocks it |
|---|---|
| Trigger from an LWC | `$Api.Session_ID` is a Visualforce global. `UserInfo.getSessionId()` from an `@AuraEnabled` method returns a Lightning session that is **not API-enabled**, so Conga's SOAP callback fails with `INVALID_SESSION_ID`. |
| Work on iPad / mobile | The Salesforce mobile app cannot follow the outbound redirect ([Salesforce Help 000383497](https://help.salesforce.com/s/articleView?id=000383497&type=1)). |
| Show the document in-app, then hand it to DocuSign | A redirect returns the user to a Conga-hosted page. We never hold the bytes, so we cannot render them or attach them deterministically. |

The fix is to move the merge **server-side**: Apex calls Composer as a callout,
receives the document, and files it itself. The browser never leaves Salesforce.

```
LEGACY                                    NEW
------                                    ---
Quote record                              Quote record
  └ URL button                              └ congaDocumentLauncher (LWC)
      └ VF page (validate + build URL)          └ CongaDocumentController
          └ browser redirect ──> Conga              └ CongaDocumentHelper  (rules)
              └ ReturnPath ──> CongaPreviewPage     └ CongaComposerService (callout)
                                                        └ ContentVersion on Quote
                                                            └ preview + Send with DocuSign
```

---

## 2. Component inventory

### Layer 1 — Data access
| Class | Responsibility |
|---|---|
| `CongaQuoteSelector` | Every SOQL query, once. Fixed query budget of 7. |
| `CongaDocumentContext` | In-memory bag of everything the rules need. |

### Layer 2 — Business rules (the consolidated helper)
| Class | Responsibility |
|---|---|
| `CongaValidationService` | Every pre-flight rule from **both** legacy controllers. |
| `CongaTemplateResolver` | Template + T&C selection, including the special-contract decision table. |
| **`CongaDocumentHelper`** | **Facade. The one class every consumer calls.** |

### Layer 3 — Contracts (DTOs)
`CongaDocumentRequest` · `CongaValidationError` · `CongaTemplateBundle` · `CongaDocumentPlan`

### Layer 4 — Transport
| Class | Responsibility |
|---|---|
| `CongaComposerService` | Submit / poll / download / store. |
| `CongaSessionProvider` | Supplies an API-enabled session. Three strategies. |

### Layer 5 — Presentation
| Component | Responsibility |
|---|---|
| `CongaDocumentController` | Thin `@AuraEnabled` surface. No rules. |
| `congaDocumentLauncher` | Choose → validate → generate → preview → send. |

---

## 3. The consolidated helper

The ticket asks for two things in one helper. Both are answered by one call:

```apex
CongaDocumentPlan plan = CongaDocumentHelper.buildPlan(
    new CongaDocumentRequest(
        quoteId,
        CongaDocumentRequest.DocType.CONTRACT,
        CongaDocumentRequest.DeliveryMode.DOCUSIGN_EMAIL
    )
);

plan.errors      // "Validate fields for Conga document generation"
plan.templates   // "Fetch Conga template along with T&C template"
```

`DeliveryMode` is what lets the same helper serve all three flows. It is the
only input that differs between Send DocuSign, in-person sign, and Manual
Contract — everything else is shared.

### 3.1 Validation

`CongaValidationService.validate(ctx)` returns `List<CongaValidationError>`.

Four deliberate behaviour changes:

1. **Every failure is returned.** The legacy classes wrote into a single
   `sMessage` String. `Cls_quoteLineAttachmentsConga` used unchained `if`s, so
   the **last** rule to fire overwrote every earlier message.
   `Manually_Upload_Salesforce_Contract` used `else if`, so only the **first**
   survived. Either way users fixed one field, re-ran, and hit the next.

2. **Brazil / Mexico mandatory fields now block.** In the DocuSign controller
   they set `nullQuoteLines = false` — red message, then let the user through
   anyway. In the manual controller the same rule blocked. One rule, two
   outcomes, depending on which button you pressed. Now it blocks in both.

3. **Every offending double quote is listed.** `quoteLineValidation()` had a
   `break` on the first bad product.

4. **Messages are written to the user.** Active voice, name the field, say what
   to do. `"Add the RFC on the account before generating a Mexican document."`
   rather than `"RFC field on Account cannot be empty"`.

Rules carried across, with codes:

| Code | Source |
|---|---|
| `NO_QUOTE_LINES` | both |
| `ACCOUNT_CREDIT_HOLD` | both |
| `APPROVAL_IN_PROGRESS`, `APPROVAL_REQUIRED_FOR_DISCOUNT` | BK-40786, BK-27184 |
| `OPPORTUNITY_CLOSED` | both (unified to the stricter three-stage set) |
| `BILLING_CONTACT_MISSING`, `BILLING_ADDRESS_UNVERIFIED`, `BILLING_ADDRESS_INCOMPLETE` | both |
| `QUOTE_TEMPLATE_ID_MISSING`, `CONTRACT_TEMPLATE_ID_MISSING` | BK-22140 |
| `NATIONAL_TEMPLATE_MISSING` | both |
| `EVENT_SERIES_COUNTRY_BLANK`, `LOCALE_UNRESOLVED` | both |
| `MEXICO_RFC_MISSING` | LSH-2 |
| `UAE_SUPPLIER_LICENCE_MISSING` | BK-20651 |
| `DOUBLE_QUOTES_PRESENT` | both |
| `MANUAL_CONTRACT_EXISTS`, `DOCUSIGN_ENVELOPE_EXISTS`, `QUOTE_NOT_PRIMARY` | mutual exclusion |
| `LEGAL_REP_MISSING`, `WITNESS_MISSING` | counter-sign |
| `BRAZIL_*`, `MEXICO_OPP_FIELDS_MISSING` | BK-33016, BK-36531 |

### 3.2 Template resolution

The legacy code ran **one SOQL per candidate template inside an if/else chain**,
several without `LIMIT 1` — a missing or duplicated template threw
`QueryException` at the moment of generation. All candidates are now loaded in
one bulk query in `CongaQuoteSelector.KNOWN_TEMPLATE_NAMES`.

T&C precedence, resolved once (legacy resolved it, then immediately overwrote it
— the first block was effectively dead code):

```
1. mixed delegate + non-delegate  → Mix_Supply_Terms_and_Condition__c
2. delegate only                  → DS_Terms_Condition_Template__c
3. online opportunity quote       → Alternative_Terms_Condition_Template__c
4. default                        → Terms_Condition_Template__c
   ↓
   UAE VAT declaration PREPENDED when the tax rule qualifies
```

Special-contract decision table, now a readable ordered chain:

```
Contract_Type__c == 'Digital'                → BRAZIL {National|International} Digital Only
Contract_Type__c == 'Concierge Supplemental' → Brazil {National PT|International EN}
Contract_Type__c == 'Non-Endemic'            → BRAZIL National Non Endemic Only T&C
barter + Mexico pricebook + Mexico user      → Mexico {National|International} Barter
barter + local                               → Brazil National Barter
barter + house profile                       → Non_Brazil_international_Barter_Contract
barter                                       → Brazil International Barter
FOC products                                 → Brazil {National|International} FOC
otherwise                                    → national template, or standard
```

`CongaTemplateBundle.toOrderedList()` de-duplicates and drops nulls, which
removes the `,,` artefacts the legacy `.removeEnd(',')` calls were patching.

---

## 4. Transport

### 4.1 Parameters: what changed and why

| Parameter | Legacy | New | Reason |
|---|---|---|---|
| `DS7=1` | sent | **removed** | Background *window* mode. Conflicts with `APIMode`. |
| `DV0=Preview Only` | sent | **removed** | **This was the watermark.** |
| `APIMode=1` | — | added | Headless. Returns a result instead of rendering UI. |
| `SC0=1&SC1=SalesforceFile` | sent | **removed** | We insert the `ContentVersion` ourselves, so there is exactly one copy and we control sharing and timing. |
| `MFTS0..n` | sent | **replaced** | Writebacks now run in Apex, **after** the file is stored, so a failed merge cannot leave the quote claiming a document exists. |
| `TemplateId` | CSV | CSV | Unchanged. **See open question 1.** |
| `QueryId` | `label?pv0=<AccountId>` | same | Built fresh each call; legacy mutated the field in place and could produce `?pv0=...?pv0=...`. |
| `Culture` / `CurrencyCulture` | sent | sent | Brazil/Mexico formatting depends on it. |

### 4.2 Session strategy

`CongaSessionProvider` has three strategies in preference order:

1. **Integration user behind a Named Credential** (production). No session
   travels with the request; merges keep working when the running user is
   deactivated. Requires a Connected App.
2. **`Page.CongaSessionProvider` rendered from Apex.** The long-established
   workaround. `getContent()` must run **before** any callout in the
   transaction, which is why `submit()` fetches it first.
3. **`UserInfo.getSessionId()`.** Works from VF, fails from LWC. Dev only.

### 4.3 Polling

Apex cannot sleep. The proposed inline `while` loop burns all ten attempts in
milliseconds and always throws. **Polling is client-driven instead:**

```
LWC                             Apex                        Conga
 │  generate() ───────────────>  submit()  ──────────────>  POST /merge
 │  <── correlationId                                        ← correlationId
 │
 │  setInterval 2s
 │  pollStatus() ─────────────>  checkStatus() ──────────>  GET /status/{id}
 │  <── Pending | Completed                                  ← status
 │
 │  collect() ────────────────>  finalise() ────────────>   GET /download/{id}
 │                               insert ContentVersion
 │                               applyWritebacks()
 │  <── contentDocumentId
```

No Queueable, no Platform Events, no chained jobs. Timeout is 120 s client-side.
For headless callers (Flow, trigger) the same three methods can be driven from a
self-chaining Queueable.

> **Rate limit:** Conga's MSA prohibits calling Composer in a programmatic loop.
> Every entry point here is single-record. Bulk generation must use Conga
> Trigger or Conga Batch.

---

## 5. LWC

State machine: `CHOOSING → GENERATING → PREVIEWING`, plus `FAILED`.

Pre-flight runs **on document-type change**, not on click, so the user sees
problems before committing. `preflight` is deliberately **not** `cacheable=true`
— a stale "you're good to go" is worse than a second round trip.

### Mobile

`canEmbedPreview` sniffs for the Salesforce mobile app and touch devices and
falls back to `NavigationMixin` → `filePreview` instead of rendering an empty
iframe. Same limitation family as the redirect issue, different mitigation.

### Copy

One action name is carried through the whole flow. The button says
**Generate document**; the progress text says *Generating*; the success banner
says *Saved to Files on this quote*. Errors state what to fix, never apologise,
and are never vague.

---

## 6. Phased rollout

Build order is chosen so the highest-value work is not blocked by the Conga
entitlement conversation.

| Phase | Work | Blocked by Conga AE? |
|---|---|---|
| **1** | Helper: selector, validation, resolver, DTOs, tests | **No** |
| **2** | Refactor both legacy controllers into thin wrappers over the helper. VF pages unchanged, behaviour verified against production quotes. | **No** |
| **3** | LWC + controller, running against the **legacy redirect** transport (`CongaDocumentPlan.toLegacyRedirectUrl`) on desktop | **No** |
| **4** | Swap in `CongaComposerService` | **Yes** |
| **5** | BK-46232 envelope creation | separate ticket |

Phase 2 is the de-risking step: it proves the consolidated rules produce
byte-identical template lists against real data before any UI changes.
`CongaComposerSetting__mdt.Transport_Mode__c` flips between `API` and `REDIRECT`
so phases 3 and 4 can ship independently.

---

## 7. Open questions — must be answered before phase 4

These are **blocking** and none can be resolved from the codebase.

1. **Does the merge API accept a comma-separated `templateId`?**
   Every path produces a list. If the JSON API takes a single value, the entire
   template-resolution deliverable has nowhere to land. *This is a go/no-go.*

2. **Does it support `QueryId` with `pv` bindings?**
   Conga Queries supply datasets the templates depend on. No first-class field
   appears in the documented payload.

3. **Is the watermark driven by `DV0`, or by a merge field inside the template?**
   If it is inside the template, removing the parameter is not enough — the
   templates themselves need editing, which is a separate work item with a
   different owner.

4. **Is Composer API Integration already enabled on the org?**
   Requires the Conga Account Executive plus an 18-digit Org Id white-glove.
   **Unknown lead time and possible licence cost.** Raise now, not at the end
   of the sprint.

5. **Which Composer package version / is the org on Composer for Lightning?**
   The endpoint paths in `CongaComposerService` follow the documented pattern
   but should be confirmed against the org's own API reference.

6. **Conga Trigger as an alternative?**
   Purpose-built for headless generation, may already be licensed, sidesteps
   both the session problem and the API entitlement. Trade-off is less
   parameter control and a fire-and-forget model. Worth a spike before
   committing to phase 4.

---

## 8. Known issues fixed in passing

| Issue | Legacy | Now |
|---|---|---|
| `LIMIT 1` on the `ContentVersion` query meant only one supporting document ever displayed | bug | all returned |
| `setPrdIds.add(qline.Id)` added QuoteLine ids to a set named for products | confusing | named `lineIds` |
| SOQL in conditional branches without `LIMIT 1` | `QueryException` risk | one bulk query |
| `'...check box.369'` — a debug line number in a user-facing message | shipped to prod | gone |
| `assignTo="{!ids}"` bound to a property that does not exist on the manual controller | dead binding | gone |
| Seven overlapping booleans driving one UI | unmaintainable | one state enum |
| jQuery 1.12.4 from an external CDN | CSP risk | gone |
| `redirectToDS()` returning a permanently null field; `getURParameter()` never called | dead code | gone |
| Session ID in browser history and referrer headers | exposure | never in a URL |
