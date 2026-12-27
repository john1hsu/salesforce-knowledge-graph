---
id: kt:session-header
type: Feature
title: SessionHeader
aliases: [SessionHeader SOAP header, Session Header, sessionId header, X-SFDC-Session, setSessionHeader]
domain: integration
summary: >-
  The SOAP header that carries the session ID (or an OAuth access token) authenticating every SOAP API and
  Metadata API call after login, and whose value Bulk API 1.0 sends as the X-SFDC-Session HTTP header. Its usual
  source, SOAP API login(), retires for API versions 31.0–64.0 in Summer '27, so integrations are moving to OAuth.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:session-settings, kt:security-token, kt:login-history, kt:debugging-header, kt:mru-header]
relations:
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: consumedBy, object: kt:metadata-api}
  - {predicate: consumedBy, object: kt:bulk-api-1}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: dependsOn, object: kt:demonstrating-proof-of-possession}
sources:
  - id: s1
    title: "SessionHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_sessionheader.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s2
    title: "SessionHeader (SOAP Headers, Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_sessionheader.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "login() (Core Calls, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login.html
    type: official-docs
    accessed: 2026-12-27
  - id: s4
    title: "Set a Session Header (Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-basics-session-header.html
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "DpopProofHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-header-dpopproofheader.html
    type: official-docs
    accessed: 2026-12-27
  - id: s6
    title: "SOAP API login() retirement in versions 31.0–64.0 (Summer '27) — how to inventory and migrate integrations to OAuth"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005387171&amp=&type=1
    type: official-docs
    accessed: 2026-12-27
  - id: s7
    title: "The Salesforce Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-12-27
created: 2026-12-27
---

# SessionHeader

SessionHeader is the SOAP header that authenticates SOAP API traffic. It holds one string field, `sessionId`, the session ID that the login server returned, and the SOAP API guide says it applies to every call, utility calls included.[^s1] Since API version 12.0 the header must carry the API namespace from the enterprise or partner WSDL.[^s1] The Metadata API defines its own SessionHeader with the same single `sessionId` field; it exists in all API versions and authenticates every Metadata API call, set in Java with `metadataConnection.setSessionHeader(...)`.[^s2]

## How the session ID gets into the header

The classic path is SOAP API `login()`. It returns a LoginResult holding the session ID, the user ID and a server URL; the client puts the session ID in SessionHeader and sends later calls to that server URL, because the login server accepts only login calls.[^s3] The password sent to `login()` has the user's security token appended, and the token stays valid until the user resets it or the password changes.[^s3]

The header doesn't have to hold a `login()` session. Salesforce's migration guidance for the `login()` retirement says an OAuth access token from the Client Credentials or JWT Bearer flow replaces the SOAP session ID in later calls, and the SOAP calls themselves don't change, only the authentication step.[^s6] When an external client app or connected app requires DPoP, the DPoP-bound access token goes in SessionHeader without a `DPoP` prefix, and a fresh signed proof goes in the companion `DpopProofHeader` on each request.[^s5] A missing or mismatched proof returns `INVALID_AUTH_HEADER`, whether SessionHeader holds a JWT-based access token or a session ID.[^s5]

Bulk API 1.0 reuses the same value outside SOAP: every HTTP request must carry a valid session ID in an `X-SFDC-Session` header, and the guide describes getting it from SOAP `login()`.[^s4]

## Session lifetime and limits

- **Inactivity timeout.** Sessions expire after a set period of inactivity, two hours by default; each API call resets the timer, and admins change it in Session Settings.[^s3]
- **Ending sessions.** Clients don't have to log out, but Salesforce recommends calling `logout()` when a session is no longer needed.[^s3]
- **Login rate.** `login()` is limited to 3,600 calls per user per hour; going over returns a Login Rate Exceeded error and blocks the user until an hour after the block began.[^s3]
- **Permission gate.** Beginning December 1, 2026, every user who authenticates with SOAP `login()` needs the Use Any API Auth permission, in all orgs; users without it get an error.[^s7] The login() reference adds that the call is disabled by default for orgs created in Winter '26 and later, and can be turned on in Setup.[^s3]

## Retirement of login() and what it means for the header

SOAP `login()` in API versions 31.0 through 64.0 retires in Summer '27, and Salesforce recommends moving those integrations to OAuth with external client apps.[^s7] The help article names the Client Credentials flow for most custom code and ETL jobs and the JWT Bearer flow for certificate-based auth with no secret to rotate.[^s6] To find affected integrations, filter Login History by Login Type API and API versions 31.0–64.0, then review the username, application and source IP columns.[^s6]

SessionHeader itself is not going away: it keeps carrying the credential, which simply becomes an access token instead of a `login()` session ID.[^s6] The practical work is in the token step. Authenticating once and reusing the credential across calls matters, since each API call already resets the session timer and the per-user login cap penalises clients that log in for every request.[^s3]

## Connections

SessionHeader sits under `kt:salesforce-apis` beside the other request headers such as `kt:debugging-header` and `kt:mru-header`.[^s1] It is **consumed by** `kt:soap-api` and `kt:metadata-api`, each defining it with a single `sessionId` field, and by `kt:bulk-api-1`, which sends the same value as `X-SFDC-Session`.[^s1][^s2][^s4] It **depends on** `kt:oauth-2-0` for the access tokens that replace `login()` sessions, and on `kt:demonstrating-proof-of-possession` when a token is DPoP-bound.[^s5][^s6] It is **related** to `kt:session-settings`, which sets the inactivity timeout; `kt:security-token`, appended to the password in `login()`; and `kt:login-history`, used to inventory integrations still on `login()`.[^s3][^s6]

## Sources

[^s1]: Salesforce Developers, "SessionHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_sessionheader.htm (accessed 2026-12-27)
[^s2]: Salesforce Developers, "SessionHeader", Metadata API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_sessionheader.htm (accessed 2026-12-27)
[^s3]: Salesforce Developers, "login()", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login.html (accessed 2026-12-27)
[^s4]: Salesforce Developers, "Set a Session Header", Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-basics-session-header.html (accessed 2026-12-27)
[^s5]: Salesforce Developers, "DpopProofHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/sforce-api-header-dpopproofheader.html (accessed 2026-12-27)
[^s6]: Salesforce Help, "SOAP API login() retirement in versions 31.0–64.0 (Summer '27)". https://help.salesforce.com/s/articleView?id=005387171&amp=&type=1 (accessed 2026-12-27)
[^s7]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Winter '27 Release". https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-12-27)
