# GE Opportunity Integration — Architect Notes (TDA1)

## Background

The existing GE integration used OAuth Authorization Code + Refresh Token flow, with the refresh token stored in a Salesforce Document, to authenticate a Lightning Out embed on the EMEA Account page. GE's migration to an **External Client App (ECA)** broke this approach and required rework:

* OAuth token/authorize requests must target the org's **My Domain URL**, not the generic login domain — the ECA doesn't resolve grant-type policies against `login.salesforce.com`/`test.salesforce.com`.
* **PKCE** is now mandatory for the Authorization Code flow (non-configurable on this app).
* **Refresh Token Rotation** is now mandatory — each use invalidates the previous refresh token and issues a new one. The prior implementation only captured the access token and discarded the rotated refresh token, so every second refresh failed.
* Callback URL validation is **exact-string match**, including path — the ECA only had the bare domain registered.
* Client Credentials Flow requires an explicit **Run As** user, configured separately from just enabling the flow.
* The stored refresh token is plaintext-readable (Document body) — an accepted risk for this one-time, admin-driven flow, but not something to extend to any higher-concurrency use case.

Separately, a second integration need — server-side REST queries against GE (e.g. Opportunity fetch by legacy Account ID) — was implemented independently via a **Named Credential** (OAuth Client Credentials Flow), which is fully Salesforce-managed and carries none of the above risks. This is the preferred pattern going forward; the Document-based flow remains scoped only to the Lightning Out embed, where a Named Credential cannot be used because it never exposes a raw token to Apex (required by `$Lightning.use()`).

## Changes Made

### Salesforce Configuration
* GE org — External Client App: Client Credentials Flow + Authorization Code and Credentials Flow enabled; Run As user assigned under OAuth Policies; exact Callback URL (`.../apex/GEConnectionCallback`) added; Refresh Token Policy set to expire after 30 days idle; IP Relaxation relaxed (browser consent and server callouts don't share an IP range).
* EMEA org — External Credential + Named Credential `GE_Lightning_Out` (Client Credentials Flow) created for REST callouts; Principal Access granted via a Permission Set's External Credential Principal Access section.
* `GE_Lightning_Redirect_URL` custom metadata confirmed set to GE's Lightning Experience domain (`*.lightning.force.com`) — required by `$Lightning.use()`, and kept separate from the OAuth login domain.

### Code Changes — `GE_ConnectionCallbackCtrl.cls`
* `getLoginURL()` — returns GE's actual My Domain URL (was the generic login domain); made `static`.
* `getAuthenticationURL()` — builds the authorize URL from `getLoginURL()` instead of the Lightning Out metadata field; generates a PKCE `code_verifier`/`code_challenge` pair and persists the verifier.
* `getFirstAccesstoken()` — fixed an invalid encoding argument; includes `code_verifier` in the token exchange.
* `getAccessToken()` — now persists the **rotated** refresh token on every refresh call, not just the access token.
* REST-based Opportunity retrieval uses the `GE_Lightning_Out` Named Credential exclusively — no token-handling code on that path.

## Expected Outcome
* Lightning Out embedding authenticates successfully against the new GE ECA, self-renewing its stored refresh token on every use via mandatory rotation, with PKCE satisfied at initial consent.
* REST-based Opportunity retrieval runs entirely through the Named Credential, with no custom secret or token handling.
* No functional regression versus the pre-ECA behavior; the integration is resilient to GE's new ECA policies going forward.

## Validation
* Confirmed via UBM sandbox → GE UAT: successful initial consent (PKCE), successful token refresh, and **successful repeated/sequential page loads** (verifying rotation persistence holds across multiple refreshes rather than only the first).
* Confirmed Opportunity data renders correctly on the Account page after correcting the Lightning Out target domain.
* REST-callout path (Named Credential) validated independently — no regressions from these changes, since it shares no code with the Lightning Out token path.

## Follow-up Candidate (Not in Scope for This Ticket)
Migrating the Lightning Out authentication path from refresh-token/Document storage to **JWT Bearer Flow** (`Auth.JWT` / `Auth.JWS` / `Auth.JWTBearerTokenExchange`, certificate-based, no stored refresh token) would remove the remaining rotation/concurrency and plaintext-storage risk entirely, at the cost of certificate management overhead in GE org. Worth raising as a separate ticket if the Lightning Out embed's usage pattern grows beyond a single admin-driven flow.
