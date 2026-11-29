---
id: kt:proof-key-for-code-exchange
type: SecurityControl
title: Proof Key for Code Exchange (PKCE)
aliases: [PKCE, PKCE in Salesforce OAuth, RFC 7636, code_challenge and code_verifier, Require PKCE, isPkceRequired, isPkceEnabled]
domain: identity
summary: >-
  The OAuth 2.0 extension (RFC 7636) that binds an authorization code to the client that requested it: the client sends
  a hashed code_challenge with the authorization request and must present the matching code_verifier to redeem the code.
  In Salesforce it is required by default for external client apps, mandatory for partner apps, and optional for
  authentication providers.
release: "Winter '27"
status: current
broader: [kt:oauth-2-flows-in-salesforce, kt:oauth-2-0]
related: [kt:refresh-token-policies, kt:appexchange-security-review]
relations:
  - {predicate: consumedBy, object: kt:web-server-flow}
  - {predicate: configuredVia, object: kt:external-client-apps}
  - {predicate: configuredVia, object: kt:connected-apps}
  - {predicate: consumedBy, object: kt:openid-connect-authentication-providers}
sources:
  - id: s1
    title: "RFC 7636: Proof Key for Code Exchange by OAuth Public Clients"
    publisher: IETF
    url: https://www.rfc-editor.org/rfc/rfc7636
    type: standards-body
    accessed: 2026-11-29
  - id: s2
    title: "Secure Your Connected Apps and External Client Apps (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packagingGuide/secure_code_ac_eca.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "ExtlClntAppGlobalOauthSettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-extlclntappglobaloauthsettings.html
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "AuthProvider (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-authprovider.html
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "How Are Apps Authenticated with the Web Server OAuth Authentication Flow? (REST API Developer Guide, API 47.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.222.0.api_rest.meta/api/intro_understanding_web_server_oauth_flow.htm
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# Proof Key for Code Exchange (PKCE)

**Proof Key for Code Exchange** (PKCE, pronounced "pixy") is an extension to the OAuth 2.0 authorization code grant, published by the IETF as RFC 7636 in September 2015 on the Standards Track.[^s1] It defends against **authorization code interception**: on a device, a malicious app registered for the same custom URI scheme can receive the redirect carrying the code and redeem it for tokens.[^s1] PKCE makes a stolen code useless. Only the client that started the flow holds the one-time secret needed to exchange it.[^s1] In Salesforce, PKCE applies to the user-facing flows that issue an authorization code. Each registration surface, whether external client app, connected app or authentication provider, controls it separately.[^s3][^s4]

## How it works

The client generates a random **code_verifier** for each authorization request. It uses only unreserved characters (letters, digits, `-`, `.`, `_`, `~`) and is 43 to 128 characters long. The RFC suggests base64url-encoding 32 random octets, which gives 43 characters, and at least 256 bits of entropy.[^s1] From the verifier the client derives a **code_challenge**. With the `S256` method, the challenge is the base64url encoding of the verifier's SHA-256 hash. With `plain`, the challenge is the verifier itself.[^s1]

The challenge and `code_challenge_method` travel on the authorization request. If the method is omitted it defaults to `plain`.[^s1] The authorization server stores the challenge with the code. When the client redeems the code at the token endpoint, it sends the original `code_verifier`. The server recomputes the challenge and must reject a mismatch with `invalid_grant`.[^s1] A server that requires PKCE must reject an authorization request without a challenge as `invalid_request`.[^s1]

`S256` is mandatory to implement on servers. Clients must use it when they can, and may fall back to `plain` only if they cannot support S256 and know the server accepts plain.[^s1] After trying S256, a client must not downgrade to plain.[^s1]

## PKCE in Salesforce

In the web server flow, Salesforce takes `code_challenge` on the `/services/oauth2/authorize` request and `code_verifier` on the POST to `/services/oauth2/token`. The challenge is the SHA-256 hash of the verifier, base64url-encoded only once.[^s5] Mismatched values fail the request. A verifier sent without an earlier challenge fails with `invalid_grant`, as does a challenge with no verifier at the token request.[^s5]

For **external client apps**, the global OAuth settings metadata type `ExtlClntAppGlobalOauthSettings` has an `isPkceRequired` boolean that **defaults to true**. When true, PKCE is required for OAuth. When false, it is optional.[^s3] The same type holds the secret settings it combines with. `isConsumerSecretOptional` defaults to false, so the web server flow still needs the client secret to exchange a code, and `isSecretRequiredForRefreshToken` defaults to true.[^s3]

When Salesforce is the **relying party**, the `AuthProvider` metadata type has an `isPkceEnabled` field, added in API version 59.0.[^s4] It is supported for the Custom, Facebook, Google, Microsoft, OpenIdConnect and Salesforce provider types.[^s4]

## Requirements for partner apps

Salesforce's ISV security guidance requires PKCE for partner-provided connected apps and external client apps used with a partner application in more than two customer production orgs, whether the client is public or confidential.[^s2] Public clients must leave `client_secret` out of the token request, so the verifier alone verifies the client. Confidential clients send both the verifier and the secret.[^s2] The client must use a 43–128 character verifier and an S256 challenge, sending `code_challenge_method=S256`.[^s2]

PKCE is one of four controls, with refresh token rotation, a 30-day idle refresh token TTL and a refresh token IP allowlist. All four were due by May 11, 2026.[^s2] Partners attest with **Review Controls** on the app's setup page. Confirming locks the controls so they can't be turned off, so test the integration first.[^s2] Non-compliance can lead to de-listing from AgentExchange or suspension of interoperation.[^s2]

## Gotchas and when to use it

- **Not just for mobile apps.** Salesforce requires partners to use PKCE for confidential clients too, not only public ones, and an external client app requires it unless you turn it off.[^s2][^s3]
- **Encode once, use S256.** Double base64url encoding is a common cause of mismatches. `plain` gives no protection if the challenge is observed.[^s5][^s1]
- **It is not a replacement for the secret on confidential clients.** Keep sending `client_secret` from servers that can store it. PKCE only lets public clients drop it.[^s2][^s3]
- **One verifier per request.** RFC 7636 has the client create a new verifier for each authorization request, never a reused or static one.[^s1]

## Connections

PKCE is a security control within the **OAuth 2.0 flows in Salesforce**, extending the authorization code grant defined by **OAuth 2.0**.[^s1][^s5] It is **consumed by** the **web server flow**, and by **OpenID Connect authentication providers** when Salesforce signs users in through an external identity provider.[^s5][^s4] It is **configured via** **external client apps**, where it is on by default, and via legacy **connected apps**.[^s3][^s2] For partner apps it is required alongside **refresh token policies**: rotation, idle TTL and IP allowlisting. That puts it within the scope of the **AppExchange security review**.[^s2]

## Sources

[^s1]: IETF, "RFC 7636: Proof Key for Code Exchange by OAuth Public Clients". https://www.rfc-editor.org/rfc/rfc7636 (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Secure Your Connected Apps and External Client Apps (ISVforce Guide)". https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packagingGuide/secure_code_ac_eca.htm (accessed 2026-11-29)
[^s3]: Salesforce Developers, "ExtlClntAppGlobalOauthSettings (Metadata API Developer Guide)". https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-extlclntappglobaloauthsettings.html (accessed 2026-11-29)
[^s4]: Salesforce Developers, "AuthProvider (Metadata API Developer Guide)". https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-authprovider.html (accessed 2026-11-29)
[^s5]: Salesforce Developers, "How Are Apps Authenticated with the Web Server OAuth Authentication Flow? (REST API Developer Guide, API 47.0)". https://developer.salesforce.com/docs/atlas.en-us.222.0.api_rest.meta/api/intro_understanding_web_server_oauth_flow.htm (accessed 2026-11-29)
