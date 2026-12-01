---
id: kt:oauth-token-revocation-and-introspection
type: API
title: OAuth Token Revocation and Introspection
aliases: [OAuth revoke endpoint, /services/oauth2/revoke, token introspection endpoint, /services/oauth2/introspect, OpenID Connect Token Introspection, Revoke OAuth Tokens Programmatically]
domain: identity
summary: >-
  The two Salesforce OAuth endpoints that manage a token after it is issued: /services/oauth2/revoke invalidates an
  access or refresh token (a refresh token takes its access tokens with it), and /services/oauth2/introspect lets an
  authorized client ask whether a token is still active, following IETF RFC 7009 and RFC 7662.
release: "Winter '27"
status: current
broader: [kt:oauth-2-flows-in-salesforce, kt:integration-security]
related: [kt:refresh-token-policies, kt:connected-apps, kt:external-client-apps, kt:single-logout, kt:token-exchange-flow, kt:mobile-sdk]
relations:
  - {predicate: implements, object: kt:oauth-2-0}
  - {predicate: consumedBy, object: kt:mobile-sdk}
  - {predicate: configuredVia, object: kt:connected-apps}
  - {predicate: mitigates, object: kt:account-takeover}
  - {predicate: contrastsWith, object: kt:json-web-token}
sources:
  - id: s1
    title: "Revoke OAuth Tokens Programmatically"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.remoteaccess_revoke_token.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "OpenID Connect Token Introspection"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.remoteaccess_oidc_token_introspection_endpoint.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Access Tokens"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.remoteaccess_access_tokens.htm&type=5
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Revoking OAuth Tokens (Mobile SDK Development Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/oauth-revoking-tokens.html
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "RFC 7009: OAuth 2.0 Token Revocation"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc7009.html
    type: standards-body
    accessed: 2026-12-01
  - id: s6
    title: "RFC 7662: OAuth 2.0 Token Introspection"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc7662.html
    type: standards-body
    accessed: 2026-12-01
created: 2026-12-01
---

# OAuth Token Revocation and Introspection

Issuing a token is only half of an OAuth deployment; the other half is controlling it afterwards. Salesforce exposes two standard endpoints for that. The **revocation endpoint** at `/services/oauth2/revoke` lets a client (or a user signing out) invalidate an access or refresh token on demand.[^s1] The **introspection endpoint** at `/services/oauth2/introspect` lets an authorized client ask Salesforce whether a token is still active and get its metadata back.[^s2] They implement the IETF's OAuth 2.0 Token Revocation (RFC 7009) and Token Introspection (RFC 7662) specifications respectively.[^s5][^s6]

## How revocation works

A client sends an HTTP POST with a form-encoded `token` parameter to `https://MyDomainName.my.salesforce.com/services/oauth2/revoke`; sandboxes use the `MyDomainName--SandboxName.sandbox.my.salesforce.com` host.[^s1][^s4] Revoking an access token invalidates just that token. Revoking a refresh token invalidates it and every access token associated with it, which is why logout code should revoke the refresh token rather than the short-lived access token.[^s1][^s4] Success returns HTTP 200; failures return HTTP 400 with `unsupported_token_type` or `invalid_token`.[^s1][^s4]

For browser clients Salesforce also accepts a JSONP-style GET with `token` and `callback` parameters, which wraps the result in the named callback function.[^s1] Apex code can revoke tokens through the `revokeToken` method of the `Auth.OauthToken` class.[^s1] Guest users holding JWT-based access tokens must add the `Auth-Request-Type: guest` and `Uvid-Hint` headers to the request.[^s1]

RFC 7009 sets the expectations behind this design. The endpoint must use TLS, `token` is required and `token_type_hint` is an optional optimization, and when a refresh token is revoked the server should also invalidate access tokens from the same grant.[^s5] The RFC also has the server answer 200 when the client submits an invalid token, because the client's goal (the token no longer works) is met either way; once a client gets that 200 it must not use the token again.[^s5]

## How introspection works

Introspection is a POST to `/services/oauth2/introspect` carrying the `token`, an optional `token_type_hint` of `access_token` or `refresh_token`, and client credentials.[^s2] The connected app authenticates with its `client_id` and `client_secret`, either in a Basic Authorization header or in the POST body; if they are in the body, the header is ignored.[^s2] An optional `child_sessions=all` parameter works only for access tokens and reports whether the Content, Lightning and Visualforce child sessions are active, inactive or missing.[^s2]

Who may introspect is restricted. A connected app can introspect the tokens issued to it, a client created by dynamic client registration can introspect tokens for the apps it registered, and an admin can authorize a connected app to introspect all tokens in the org.[^s2] This matches RFC 7662, which requires the endpoint to demand authorization so it cannot be used to probe tokens.[^s6]

The RFC defines the response as JSON with a required boolean `active` and optional members such as `scope`, `client_id`, `username`, `token_type`, `exp`, `iat`, `sub`, `aud`, `iss` and `jti`; an unknown, expired or revoked token returns 200 with `active` set to false rather than an error.[^s6] Salesforce's page points to RFC 7662 for these fields.[^s2]

## Opaque vs. JWT-based tokens

Salesforce issues opaque access tokens by default. They can't be read by the client, so a resource server needs introspection or the UserInfo endpoint to learn anything about them, and they stop working at once when the user is deactivated.[^s3] JWT-based access tokens, which must be enabled on the connected or external client app, can be validated locally; their timeout is fixed, and a deactivated user's token stays valid until it expires.[^s3] Salesforce Help lists an org-wide option to revoke all JWT-based access tokens by invalidating their signing keys, alongside per-client revocation.[^s3]

## Limits and gotchas

- **Revoke the refresh token on logout.** Revoking only the access token leaves the refresh token able to mint new access tokens.[^s1][^s4]
- **Caching introspection results trades freshness for load.** RFC 7662 allows caching but not past `exp`; a revoked token can still pass during the cache window.[^s6]
- **Local JWT validation skips revocation checks.** A JWT-based token validated offline doesn't reflect a later deactivation until it times out.[^s3]
- **Retry on 503.** RFC 7009 says a client that gets HTTP 503 must assume the token still exists and may retry after a delay.[^s5]

## When to use it

Call revoke whenever an app signs a user out, a device is lost, or an integration credential is rotated. The Mobile SDK, for example, revokes the refresh token on the server as part of logout and clears local credentials.[^s4] Use introspection when an external API gateway or resource server receives Salesforce-issued opaque tokens and must check them before serving data. If it validates JWT-based tokens locally instead, keep token lifetimes short.[^s2][^s3]

## Connections

Both endpoints extend the **OAuth 2.0 flows in Salesforce**: the flows issue tokens and these endpoints end or inspect them, implementing the **OAuth 2.0** revocation and introspection extensions.[^s5][^s6] Access to introspection is set by the client's **connected app**, and both endpoints serve tokens minted for **external client apps**.[^s2][^s3] They complement **refresh token policies**, which expire tokens on a schedule, while revocation ends them on demand.[^s1] The **Mobile SDK** consumes the revoke endpoint during logout, and **single logout** designs often pair a logout event with refresh-token revocation.[^s4] Introspection is the server-side alternative to validating a **JSON Web Token** locally, and is how a **token exchange** handler can check an incoming opaque token.[^s3][^s6] Prompt revocation is a key containment step against **account takeover** through stolen tokens, and the whole topic sits under **integration security**.[^s5]

## Sources

[^s1]: Salesforce Help, "Revoke OAuth Tokens Programmatically". https://help.salesforce.com/s/articleView?id=sf.remoteaccess_revoke_token.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-01)
[^s2]: Salesforce Help, "OpenID Connect Token Introspection". https://help.salesforce.com/s/articleView?id=xcloud.remoteaccess_oidc_token_introspection_endpoint.htm&language=en_US&type=5 (accessed 2026-12-01)
[^s3]: Salesforce Help, "Access Tokens". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.remoteaccess_access_tokens.htm&type=5 (accessed 2026-12-01)
[^s4]: Salesforce Developers, "Revoking OAuth Tokens", Mobile SDK Development Guide. https://developer.salesforce.com/docs/platform/mobile-sdk/guide/oauth-revoking-tokens.html (accessed 2026-12-01)
[^s5]: IETF, RFC 7009, "OAuth 2.0 Token Revocation". https://rfc-editor.org/rfc/rfc7009.html (accessed 2026-12-01)
[^s6]: IETF, RFC 7662, "OAuth 2.0 Token Introspection". https://rfc-editor.org/rfc/rfc7662.html (accessed 2026-12-01)
