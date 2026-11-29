---
id: kt:user-agent-flow
type: Feature
title: OAuth 2.0 User-Agent Flow
aliases: [user-agent flow, user-agent OAuth flow, user-agent OAuth authentication flow, implicit grant, OAuth implicit flow, response_type=token]
domain: identity
summary: >-
  Salesforce's implementation of the OAuth 2.0 implicit grant: a browser, desktop or mobile client sends the user to
  the authorize endpoint with response_type=token and receives the access token directly in the redirect URL's
  fragment, with no client secret and no token-endpoint call; it is a legacy flow that the OAuth security BCP and
  Mobile SDK have moved away from in favour of the web server flow with PKCE.
release: "Winter '27"
status: current
broader: [kt:oauth-2-flows-in-salesforce]
related: [kt:proof-key-for-code-exchange, kt:refresh-token-policies, kt:oauth-scopes]
relations:
  - {predicate: implements, object: kt:oauth-2-0}
  - {predicate: configuredVia, object: kt:connected-apps}
  - {predicate: configuredVia, object: kt:external-client-apps}
  - {predicate: alternativeTo, object: kt:web-server-flow}
  - {predicate: consumedBy, object: kt:mobile-sdk}
sources:
  - id: s1
    title: "OAuth 2.0 User-Agent Flow (Mobile SDK Development Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/oauth-useragent-flow.html
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Understanding the User-Agent OAuth Authentication Flow (REST API Developer Guide, API 47.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.222.0.api_rest.meta/api/intro_understanding_user_agent_oauth_flow.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "OauthOidcSettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_oauthoidcsettings.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "RFC 9700: Best Current Practice for OAuth 2.0 Security"
    publisher: RFC Editor (IETF)
    url: https://rfc-editor.org/rfc/rfc9700.html
    type: standards-body
    accessed: 2026-11-29
  - id: s5
    title: "Secure Your Connected Apps and External Client Apps (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/secure-code-ac-eca.html
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# OAuth 2.0 User-Agent Flow

The **user-agent flow** is Salesforce's name for the OAuth 2.0 **implicit grant** defined in RFC 6749 section 4.2.[^s1] It was built for clients that run on the user's device, such as JavaScript in a browser, desktop apps and mobile apps, which can't keep a client secret.[^s1][^s2] The user logs in and approves access in a browser or web view, and Salesforce hands the access token straight back in the redirect URL instead of issuing an authorization code to exchange.[^s2] That shortcut is also its weakness, so the flow is now a legacy option: the IETF security best current practice discourages it, Salesforce Mobile SDK no longer uses it by default, and orgs can block it outright.[^s1][^s3][^s4] The umbrella article on OAuth flows compares all of Salesforce's flows; this node covers the request, the response and the reasons to migrate.

## How it works

The app opens the authorize endpoint (for example `https://login.salesforce.com/services/oauth2/authorize`) with three required parameters: `response_type=token`, `client_id` set to the app's consumer key, and `redirect_uri` set to its registered callback URL.[^s2] Optional parameters are `display` (`page`, `popup`, `touch` or `mobile`), `scope`, and `state`, which is returned unchanged on the callback.[^s2] After the user authenticates and approves the app, Salesforce redirects to the callback and appends the result as a URL **fragment** after `#`.[^s2] The fragment carries `access_token`, `token_type` (always `Bearer`), `scope`, `state`, `instance_url`, the identity URL `id`, `issued_at`, and a `signature` that is an HMAC-SHA256 over the ID and issue time keyed with the client secret.[^s2] Because the token is in the fragment, browsers don't send it to servers in referrer headers, and no client secret is involved anywhere in the exchange.[^s1] The flow has no out-of-band POST to the token endpoint.[^s1]

## Limits and gotchas

- **Token exposure.** The access token sits in the redirect URL, so it can be seen by the end user and by other apps on the device; JavaScript clients should call `window.location.replace()` to drop the callback from history.[^s1][^s2]
- **Refresh tokens only on special callbacks.** A `refresh_token` comes back only when the redirect URI is the `/services/oauth2/success` page or a custom non-HTTPS protocol, and it must be guarded like a password.[^s2]
- **No sender-constraining.** RFC 9700 notes there is no standard way to bind a token issued in the authorization response to the client, so a leaked token can be replayed at an API.[^s4]
- **Org-level block.** The `OauthOidcSettings` metadata type (API 56.0+) exposes the boolean `blockOAuthUsrAgtFlow`, default `false`, next to `blockOAuthUnPwFlow` for the username-password flow.[^s3]
- **PKCE enforcement targets code flows.** The `isPkceRequired` setting (API 59.0+) requires PKCE for the supported authorization code flow variants, such as the web server flow; blocking the user-agent flow is a separate setting.[^s3]

## When to use it (and when not)

For new work, don't. RFC 9700 section 2.1.2 says clients should not use `response_type=token` unless token injection is prevented and the leakage vectors are mitigated, and recommends the authorization code grant instead.[^s4] It also requires public clients, the very clients the implicit grant was meant for, to use **PKCE** with the code grant.[^s4] Salesforce followed the same path: Mobile SDK used the user-agent flow for web view login up to version 10.2, and from 11.0 it defaults to the web server flow with PKCE on both iOS and Android.[^s1] Apps can still opt back in by setting `useWebServerAuthentication` to false (iOS) or calling `setUseWebServerAuthentication(false)` (Android) before login, which is mainly useful for compatibility.[^s1] Partner apps used by more than two customer production orgs must now enable PKCE and refresh token rotation on their connected app or external client app, with a compliance date of May 11, 2026.[^s5] Before setting `blockOAuthUsrAgtFlow` to true, find the integrations that still request `response_type=token` and move them to the web server flow.[^s3][^s4]

## Connections

It is one of the **OAuth 2.0 flows in Salesforce** and **implements** the implicit grant of **OAuth 2.0**.[^s1] It is **configured via** a **connected app** or an **external client app**, whose consumer key and callback URL appear in the request; since Spring '26 new apps are created as external client apps.[^s2][^s5] The **web server flow** with **PKCE** is its recommended **alternative** and its replacement as the **Mobile SDK** default.[^s1][^s4] Its narrow refresh-token behaviour ties it to **refresh token policies**, and the `scope` parameter takes the same **OAuth scopes** as other flows.[^s2]

## Sources

[^s1]: Salesforce Developers, "OAuth 2.0 User-Agent Flow (Mobile SDK Development Guide)". https://developer.salesforce.com/docs/platform/mobile-sdk/guide/oauth-useragent-flow.html (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Understanding the User-Agent OAuth Authentication Flow". https://developer.salesforce.com/docs/atlas.en-us.222.0.api_rest.meta/api/intro_understanding_user_agent_oauth_flow.htm (accessed 2026-11-29)
[^s3]: Salesforce Developers, "OauthOidcSettings". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_oauthoidcsettings.htm (accessed 2026-11-29)
[^s4]: RFC Editor, "RFC 9700: Best Current Practice for OAuth 2.0 Security". https://rfc-editor.org/rfc/rfc9700.html (accessed 2026-11-29)
[^s5]: Salesforce Developers, "Secure Your Connected Apps and External Client Apps". https://developer.salesforce.com/docs/platform/isvforce/guide/secure-code-ac-eca.html (accessed 2026-11-29)
