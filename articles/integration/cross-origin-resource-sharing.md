---
id: kt:cross-origin-resource-sharing
type: ExternalConcept
title: Cross-Origin Resource Sharing (CORS)
aliases: [CORS, CORS allowlist, CORS whitelist, Allowed Origins List, CorsWhitelistOrigin, Enable CORS for OAuth endpoints]
domain: integration
summary: >-
  The browser protocol, now defined in the WHATWG Fetch standard, that lets JavaScript on one origin read responses
  from another origin only when the server opts in with Access-Control-* headers; Salesforce implements it through an
  admin-managed CORS allowlist of origin URL patterns for its supported APIs, Apex REST and Lightning Out.
release: "Winter '27"
status: current
broader: [kt:integration-security]
related: [kt:rest-api, kt:apex-rest-services, kt:lightning-out, kt:headless-identity]
relations:
  - {predicate: consumedBy, object: kt:embedded-login}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: contrastsWith, object: kt:content-security-policy}
sources:
  - id: s1
    title: "Cross-Origin Resource Sharing (W3C Superseded Recommendation)"
    publisher: W3C
    url: https://www.w3.org/TR/2020/SPSD-cors-20200602/
    type: standards-body
    accessed: 2026-12-25
  - id: s2
    title: "Cross-Origin Resource Sharing (CORS)"
    publisher: MDN Web Docs (Mozilla)
    url: https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS
    type: community
    accessed: 2026-12-25
  - id: s3
    title: "Connect REST API Architecture"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/connect-rest-api/guide/intro_architecture.html
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "CorsWhitelistOrigin (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_corswhitelistorigin.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s5
    title: "Set Up Cross-Origin Resource Sharing (CORS) (Headless Identity Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/headless-identity-impl-guide/guide/headless-identity-cors.html
    type: official-docs
    accessed: 2026-12-25
  - id: s6
    title: "Enable CORS for OAuth Endpoints (Loyalty Management Integrations API)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/industries/loyalty/guide/enable-cors-unlocked-package.html
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Cross-Origin Resource Sharing (CORS)

Browsers apply a same-origin policy to script-initiated requests: code using `fetch()` or `XMLHttpRequest` can read only responses from the origin the page was loaded from, unless the other origin's response carries the right CORS headers.[^s2] CORS is the protocol that defines those headers. It was first a W3C Recommendation (2014), which W3C marked superseded in June 2020; new implementations are told to follow the WHATWG Fetch Living Standard, which now defines CORS.[^s1][^s2]

For a Salesforce architect, CORS matters whenever JavaScript running outside Salesforce — a single-page app, a headless storefront, a point-of-sale device, a browser extension — calls Salesforce APIs directly from the browser instead of through a server-side proxy.[^s3][^s4]

## How the protocol works

The browser sends an `Origin` request header. For "simple" requests (GET, HEAD or POST with only safelisted headers and a form or plain-text content type) it sends the request directly; anything else first triggers a **preflight** `OPTIONS` request carrying `Access-Control-Request-Method` and `Access-Control-Request-Headers`.[^s1][^s2] The server answers with `Access-Control-Allow-Origin` and, for preflights, `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers` and optionally `Access-Control-Max-Age`, which lets the browser cache the preflight result for a number of seconds.[^s1][^s2] For credentialed requests the server must also send `Access-Control-Allow-Credentials: true`, and it may not answer with the `*` wildcard origin — it must echo a specific origin.[^s1][^s2] Because a Salesforce REST call with a bearer token in the `Authorization` header is not a simple request, browsers preflight it.[^s2]

CORS is enforced by the browser, not the server. It controls whether page script may *read* a cross-origin response; it is not an authentication mechanism.[^s2]

## How Salesforce implements it

Salesforce lets JavaScript in a browser reach supported Salesforce APIs, Apex REST resources and Lightning Out once the requesting origin is added to the org's **CORS allowlist**.[^s3] When a CORS-capable browser calls from an allowlisted origin, Salesforce returns that origin in `Access-Control-Allow-Origin`; for an origin not on the list, the current Metadata API guide says Salesforce returns HTTP 404.[^s4]

Admins manage the list in Setup: search Quick Find for "CORS", open CORS, and click New under Allowed Origins List to enter an origin URL pattern such as `https://www.myapp.com`. The Headless Identity guide lists Modify All Data as the required permission and Enterprise, Unlimited and Developer as supported editions.[^s5] On the same CORS page, the **Cross-Origin Resource Sharing (CORS) Policy Settings** section holds the **Enable CORS for OAuth endpoints** checkbox, which Salesforce's Loyalty Management guide turns on so a POS device can request user information through OAuth endpoints.[^s6]

Each allowlist entry is also metadata: the `CorsWhitelistOrigin` type (introduced in API version 32.0) stores one URL pattern per component, in files with the `.corswhitelistorigin` suffix under a `corswhitelistorigins` folder, and supports the `*` wildcard in `package.xml`.[^s4] That makes the allowlist deployable through CI/CD rather than hand-maintained per org.[^s4]

## Origin pattern rules and gotchas

- A pattern must include the HTTPS protocol and a domain name, and can include a port.[^s4]
- The `*` wildcard is allowed only in front of a second-level domain, so `https://*.example.com` covers every subdomain of example.com.[^s4] Salesforce's Loyalty guide uses `https://*.shopify.com` as an example.[^s6]
- An IP address is a valid pattern, but an IP and a domain that resolves to it are different origins and need separate entries.[^s4]
- From API version 53.0, browser extensions can be allowlisted with the `chrome-extension://` or `moz-extension://` prefix.[^s4]
- Allowlisting an origin grants no data access: the caller still needs a valid OAuth access token, which is why CORS setup normally comes with a connected or external client app.[^s3][^s5]

## When to use it (and when not)

Use the allowlist for browser-side clients that must call Salesforce directly, such as a headless login page built on Headless Identity or an external page hosting Lightning Out.[^s5][^s3] Keep the list tight: every allowed origin can run script that reads API responses for users who hold tokens, so a broad wildcard over a domain whose subdomains you don't fully control widens exposure.[^s2][^s4] Where possible, a server-side integration (an API gateway or middleware) avoids CORS entirely, since the same-origin policy applies only to browsers.[^s2]

Don't confuse CORS with **Content Security Policy**: the CORS allowlist decides which outside origins may call *into* Salesforce APIs from a browser,[^s3] whereas CSP Trusted URLs are a separate setting that governs what Salesforce-hosted pages may load or connect out to.

## Connections

CORS sits under **integration security** as one control on browser-originated API traffic.[^s3] It applies to the **REST API**, **Apex REST services** and **Lightning Out**, each of which needs the calling origin allowlisted.[^s3] It **depends on OAuth 2.0**, because allowlisting doesn't replace the access token.[^s5] **Embedded Login** and **Headless Identity** consume it for login flows hosted on external sites.[^s5] The allowlist is **configured via the Metadata API** through `CorsWhitelistOrigin`.[^s4] It **contrasts with Content Security Policy**, its outbound counterpart on Salesforce-hosted pages.[^s3]

## Sources

[^s1]: W3C, "Cross-Origin Resource Sharing" (Superseded Recommendation, 2 June 2020). https://www.w3.org/TR/2020/SPSD-cors-20200602/ (accessed 2026-12-25)
[^s2]: MDN Web Docs, "Cross-Origin Resource Sharing (CORS)". https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS (accessed 2026-12-25)
[^s3]: Salesforce Developers, "Connect REST API Architecture". https://developer.salesforce.com/docs/platform/connect-rest-api/guide/intro_architecture.html (accessed 2026-12-25)
[^s4]: Salesforce Developers, "CorsWhitelistOrigin" (Metadata API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_corswhitelistorigin.htm (accessed 2026-12-25)
[^s5]: Salesforce Developers, "Set Up Cross-Origin Resource Sharing (CORS)" (Headless Identity Implementation Guide). https://developer.salesforce.com/docs/platform/headless-identity-impl-guide/guide/headless-identity-cors.html (accessed 2026-12-25)
[^s6]: Salesforce Developers, "Enable CORS for OAuth Endpoints" (Loyalty Management Integrations API). https://developer.salesforce.com/docs/industries/loyalty/guide/enable-cors-unlocked-package.html (accessed 2026-12-25)
