---
id: kt:login-scope-header
type: Feature
title: LoginScopeHeader
aliases: [LoginScopeHeader SOAP header, Login Scope Header, loginScopeHeader, LoginScopeHeaderValue]
domain: integration
summary: >-
  The SOAP header, used only with the login() call, that names the organization ID (and, for Customer Portal
  users, the portal ID) so that Self-Service, portal and Experience Cloud site users can authenticate through
  SOAP API. It shares login()'s fate: login() retires in Summer '27 and is already gated and off by default in
  new orgs.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:session-header, kt:sforce-call-options-header, kt:experience-cloud, kt:api-enabled-permission, kt:customer-portal]
relations:
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: consumedBy, object: kt:ajax-toolkit}
  - {predicate: alternativeTo, object: kt:oauth-2-0}
sources:
  - id: s1
    title: "LoginScopeHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_loginscopeheader.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s2
    title: "login() (Core Calls, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login.html
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "LoginResult (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login-loginresult.html
    type: official-docs
    accessed: 2026-12-27
  - id: s4
    title: "SOAP Header Options with the AJAX Toolkit (AJAX Toolkit Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-headers.html
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "SOAP Headers (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/soap-headers.html
    type: official-docs
    accessed: 2026-12-27
created: 2026-12-27
---

# LoginScopeHeader

LoginScopeHeader is one of the 19 SOAP headers the SOAP API guide lists, and the only one whose job is to scope a login rather than shape a data call.[^s5] It applies to a single call, `login()`, and tells the login server which org to authenticate the user against, so that Self-Service users can sign in through the standard `login()` call.[^s1] Ordinary internal users don't need it; it exists for external users whose usernames are resolved within one org.[^s1][^s2]

## Fields

The header has two ID fields:[^s1]

- **`organizationId`** — the ID of the org against which the Self-Service user is authenticated.[^s1]
- **`portalId`** — the ID of a portal in that org, set only when the user is a Customer Portal user.[^s1]

To find a portal ID, search Setup for Customer Portal Settings and open a portal by name; the ID appears in the page URL.[^s1] The guide's C# sample sets a client ID in `CallOptions`, fills both fields of `LoginScopeHeaderValue`, then calls `login(username, password)`.[^s1]

## Which users need it

- **Self-Service users.** The login() reference says to authenticate active Self-Service users by setting the org ID in LoginScopeHeader, and the user must already exist and be active.[^s2]
- **Customer Portal users.** These also need `portalId` alongside the org ID.[^s1]
- **Experience Cloud site users.** An active site user with the API Enabled permission authenticates by putting the org ID of the org that hosts the sites in LoginScopeHeader; the user must belong to the site, and calls go to the site's `my.site.com` domain.[^s2]

The legacy portals behind the header are fading. The header page notes that the Self-Service portal hasn't been offered to new orgs since Spring '12, although existing orgs keep it.[^s1] In practice the Experience Cloud case is the one architects still meet.[^s2]

## How it fits the login() flow

A successful `login()` returns a LoginResult carrying the `sessionId`, `userId`, `serverUrl` for later API calls, `metadataServerUrl`, and a `passwordExpired` flag; when that flag is true the only allowed operation is `setPassword()`.[^s3] The client then puts the session ID in SessionHeader for every later call, so LoginScopeHeader is used once per session while SessionHeader is used on every request.[^s2][^s5] Login limits apply to scoped logins too: 3,600 `login()` calls per user per hour, a 10 KB cap on the login request, and Salesforce recommends calling `logout()` when a session is done.[^s2]

The AJAX Toolkit supports the same header as `sforce.connection.loginScopeHeader`, with the same `organizationId` and `portalId` options; the toolkit accepts every SOAP API header but sets them through its own syntax.[^s4]

## Gotchas and the retirement of login()

- **Retirement.** Salesforce is retiring SOAP API `login()` in Summer '27, and it stays available only in API version 64.0 and earlier; LoginScopeHeader has no use without it.[^s2]
- **Off by default.** `login()` is disabled by default in orgs created in Winter '26 or later and must be turned on in Setup (User Interface, Enable SOAP API login()).[^s2]
- **Permission gate.** Use of `login()` can be restricted to users with the Use Any API Auth permission, and callers without it get `INSUFFICIENT_ACCESS`.[^s2]
- **Active users only.** Scoped logins fail for users who don't yet exist or are inactive, and site users must be members of the site.[^s2]

For new external-user integrations, plan on an OAuth flow and an access token in SessionHeader instead of a scoped `login()`, and inventory any code that still sets this header before the Summer '27 retirement.[^s2]

## Connections

LoginScopeHeader sits under `kt:salesforce-apis` among the SOAP request headers.[^s5] It is **consumed by** `kt:soap-api`, where it modifies only `login()`, and by `kt:ajax-toolkit`, which exposes it as `loginScopeHeader`.[^s1][^s4] It is an **alternative to** `kt:oauth-2-0` for authenticating external users, a path that closes when `login()` retires.[^s2] It is **related** to `kt:session-header`, which carries the session ID that a scoped login returns; `kt:sforce-call-options-header`, whose CallOptions client ID appears in the guide's sample; `kt:experience-cloud` and `kt:api-enabled-permission`, which govern which site users may log in through the API; and `kt:customer-portal`, the legacy portal whose ID fills `portalId`.[^s1][^s2][^s3]

## Sources

[^s1]: Salesforce Developers, "LoginScopeHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_loginscopeheader.htm (accessed 2026-12-27)
[^s2]: Salesforce Developers, "login()", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login.html (accessed 2026-12-27)
[^s3]: Salesforce Developers, "LoginResult", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login-loginresult.html (accessed 2026-12-27)
[^s4]: Salesforce Developers, "SOAP Header Options with the AJAX Toolkit", AJAX Toolkit Developer Guide. https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-headers.html (accessed 2026-12-27)
[^s5]: Salesforce Developers, "SOAP Headers", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/soap-headers.html (accessed 2026-12-27)
