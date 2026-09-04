# GE Opportunity Integration — Architect Notes (TDA1)

## 1. Objective

Surface Opportunities from the **GE org** on the Account Lightning page in the **EMEA org**, filtered by `Account.Legacy_Id__c` (GE) matching the EMEA Account's `Id`. Two distinct integration patterns were required and built:

1. **Server-to-server REST callouts** — for querying/fetching Opportunity data directly from Apex.
2. **Lightning Out embedding** — the existing `GE_ConnectionCallbackCtrl` / `GEConnectionCallback` VF page embeds a live GE Lightning component in-browser, which requires a real OAuth session token in client-side JS.

These two patterns cannot share one authentication mechanism (see §3), so both were built and kept side by side in the same controller class.

## 2. Final Architecture

### 2.1 REST callouts — Named Credential (Client Credentials Flow)
- **EMEA org:** External Credential + Named Credential `GE_Lightning_Out`, OAuth 2.0 **Client Credentials** flow, Client ID/Secret principal.
- **GE org:** External Client App with Client Credentials Flow enabled, a dedicated **Run As** integration user (drives all data visibility for this flow).
- Apex callouts use `callout:GE_Lightning_Out/<path>` as the endpoint prefix — Salesforce attaches/refreshes the OAuth bearer token automatically. No token-handling code needed on this path.
- Principal Access is granted via a Permission Set's **App → External Credential Principal Access** section (not on the External Credential record itself), assigned to whichever users/context trigger the callout.

### 2.2 Lightning Out embedding — direct OAuth in Apex (`GE_ConnectionCallbackCtrl`)
Named Credentials deliberately never expose the raw access token to Apex, but `$Lightning.use()` requires an actual token string to hand to client-side JS. This path therefore keeps a direct OAuth token exchange in Apex:

- **Initial consent (one-time, admin-driven):** `getAuthenticationURL()` → Authorization Code flow with mandatory **PKCE** → `getFirstAccesstoken()` stores the resulting refresh token as a `Document` (`GE_Refresh_Token`, in the `GE Details` folder).
- **Ongoing use (every page load):** `getRefreshTokenfromSystem()` → `getAccessToken()` exchanges the stored refresh token for a fresh access token via `grant_type=refresh_token`. **Refresh Token Rotation is mandatory** on the External Client App, so every exchange also returns a *new* refresh token, which is persisted back to the same Document.
- The resulting access token (`sessionId`) and GE's Lightning Experience URL (`GERedirectURL`) are passed to `$Lightning.use()`/`$Lightning.createComponent()` in the VF page to boot the embedded component.

## 3. Key Design Decisions

| Decision | Rationale |
|---|---|
| Two separate auth mechanisms instead of one | Named Credentials hide the token from Apex by design (security feature) — incompatible with Lightning Out's need for a literal token in browser JS. REST callouts get the simpler, fully-managed Named Credential path; Lightning Out keeps a direct exchange. |
| OAuth endpoints target GE's **My Domain** URL (`*.my.salesforce.com`), not generic `login.salesforce.com`/`test.salesforce.com` | External Client Apps enforce grant-type policies at the org's specific My Domain. The generic login domain doesn't resolve the app's supported flows correctly (manifested as a 302 redirect, then `unsupported_grant_type`). |
| `getLoginURL()` is separate from the `GE_Lightning_Redirect_URL` custom metadata field | That metadata field feeds `$Lightning.use()` and must hold the **Lightning Experience domain** (`*.lightning.force.com`). Early in troubleshooting it was temporarily repointed to the My Domain URL to unblock OAuth, which silently broke Lightning Out embedding. Fixed by giving OAuth endpoints their own resolution (`getLoginURL()`, static, hardcoded per sandbox/prod) and restoring the metadata field to its original purpose. |
| PKCE implemented via a Document-stored `code_verifier` | PKCE is mandatory and non-optional on this External Client App (contact-Support-to-change setting). The verifier must survive the redirect to GE's login screen and back; stored the same way the refresh token already is, for consistency with the existing pattern. |
| Rotated refresh tokens are persisted on every use | Refresh Token Rotation is mandatory on the External Client App. Without persisting the new token each time, every refresh after the first fails with `invalid_grant: expired access/refresh token`. |
| Callback URL registered as an **exact string match** (including path) | Salesforce OAuth redirect validation is exact-match, not domain/origin-match. The App had only the bare domain listed; adding the full `.../apex/GEConnectionCallback` path resolved `redirect_uri_mismatch`. |

## 4. GE Org — External Client App Configuration
- OAuth Scopes: `api`, `full`, `refresh_token`/`offline_access`
- Flow Enablement: Client Credentials Flow ✅, Authorization Code and Credentials Flow ✅
- PKCE required for Authorization Code flow (mandatory, not configurable)
- Refresh Token Rotation: enabled (mandatory, not configurable)
- Refresh Token Policy: **Expire if not used for 30 days**
- IP Relaxation: **Relaxed** (needed since browser-based consent and server-side Apex callouts don't share an IP range)
- Callback URLs include the full EMEA path: `https://ubm1--dev.sandbox.my.salesforce.com/apex/GEConnectionCallback`
- Client Credentials Flow: dedicated **Run As** integration user configured under OAuth Policies (separate step from enabling the flow itself — this was a common gap during setup, surfaced as `invalid_grant: no client credentials user enabled`)

## 5. EMEA Org Configuration
- External Credential + Named Credential `GE_Lightning_Out` (Client Credentials Flow), Principal Access granted via Permission Set
- Custom Metadata (`GE_Global_Configuration_Data__mdt`): `GE_ClientId`, `GE_ClientSecret`, `GE_Lightning_Redirect_URL` (restored to GE's `.lightning.force.com` domain)

## 6. Code Changes — `GE_ConnectionCallbackCtrl.cls`
Original logic (Document-based refresh token storage, JWT bearer variant, authorization-code exchange) was largely retained per a minimal-change approach; the following targeted fixes were applied:

1. `getLoginURL()` — returns GE's actual My Domain URL (sandbox/prod) instead of the generic `test.salesforce.com`/`login.salesforce.com`; converted to `static` so it can be shared by `getAuthenticationURL()`.
2. `getAuthenticationURL()` — builds the authorize URL off `getLoginURL()` instead of the Lightning Out metadata field; now also generates a PKCE `code_verifier`/`code_challenge` pair and persists the verifier to a new `GE_PKCE_Verifier` Document.
3. `getFirstAccesstoken()` — fixed an invalid `'UTF-8.'` encoding argument; now reads the stored PKCE verifier and includes `code_verifier` in the token exchange body.
4. `getAccessToken()` — now persists the **rotated** refresh token returned on every refresh call back to the `GE_Refresh_Token` Document (previously only `access_token`/`instance_url` were captured, silently discarding the rotated token).

No changes were made to the REST-callout side, since that now runs entirely through the `GE_Lightning_Out` Named Credential with no custom token-handling code.

## 7. Issues Encountered & Resolutions

| Symptom | Root Cause | Fix |
|---|---|---|
| `CALLOUT_RESPONSE ... 302` on token request | OAuth token endpoint hit on the Lightning Experience domain instead of My Domain | Point OAuth calls at `*.my.salesforce.com` |
| `unsupported_grant_type` | Generic login domain (`test.salesforce.com`) doesn't resolve this External Client App's grant policies | Same My Domain fix as above |
| `invalid_grant: no client credentials user enabled` | Client Credentials Flow enabled but no Run As user assigned | Assign Run As user under the app's OAuth Policies |
| `redirect_uri_mismatch` | Callback URL list had only the bare domain, not the full path | Add exact `.../apex/GEConnectionCallback` URL |
| `invalid_request: missing required code challenge` | PKCE mandatory on this app, original flow didn't implement it | Added PKCE verifier/challenge generation and exchange |
| `app_not_found: External client app is not installed in this org` | Stored refresh token was minted under the old, pre-migration Connected App | One-time re-consent to mint a token tied to the current External Client App |
| `invalid_grant: expired access/refresh token` (immediately after fresh consent) | Refresh Token Rotation invalidates each token on first use; rotated token was never persisted | Persist the rotated refresh token on every `getAccessToken()` call |
| Opportunities tab blank, no Apex error | `$Lightning.use()` was handed the My Domain URL (repurposed for OAuth) instead of the Lightning Experience domain | Separated OAuth endpoint resolution (`getLoginURL()`) from the Lightning Out metadata field, restored the metadata field's original value |

## 8. Open Items / Follow-ups for Review
- **Secret storage:** Client ID/Secret and the PKCE verifier are stored in Custom Metadata / Document, both plaintext-readable to anyone with metadata/document access in the org. Worth confirming `GE_Global_Configuration_Data__mdt` is marked **Protected**, and considering tighter scoping longer-term.
- **Production My Domain:** `getLoginURL()`'s production branch is currently a best guess (`https://informage.my.salesforce.com`) — needs confirmation before go-live.
- **Single-verifier/single-token storage:** Both the refresh token and PKCE verifier are stored as one Document each, not per-session. Concurrent authentication attempts (e.g., two admins re-consenting at once) will collide; acceptable for the current one-time/admin-driven usage pattern, but worth flagging if usage patterns change.
- **REST callout implementation:** the actual Opportunity-by-legacy-ID query logic (via `GE_Lightning_Out` Named Credential) is a separate, already-working piece from this troubleshooting thread — not detailed here since it required no changes.
