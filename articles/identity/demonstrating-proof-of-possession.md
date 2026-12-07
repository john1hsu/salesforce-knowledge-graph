---
id: kt:demonstrating-proof-of-possession
type: SecurityControl
title: Demonstrating Proof of Possession (DPoP)
aliases: [DPoP, OAuth 2.0 DPoP, RFC 9449, DPoP-bound access tokens, Require DPoP]
domain: identity
summary: >-
  An OAuth 2.0 extension (RFC 9449) that binds access and refresh tokens to a key pair held by the client, so every
  token and API request must carry a fresh signed proof JWT and a stolen token is useless on its own. Salesforce
  supports it on external client apps and connected apps, and Mobile SDK 14.0 turns it on by default.
release: "Winter '27"
status: current
broader: [kt:oauth-2-0, kt:api-access-control]
related: [kt:bearer-token-security, kt:proof-key-for-code-exchange, kt:refresh-token-policies, kt:json-web-token, kt:certificate-and-key-management]
relations:
  - {predicate: alternativeTo, object: kt:mutual-tls-authentication}
  - {predicate: dependsOn, object: kt:json-web-signature}
  - {predicate: configuredVia, object: kt:external-client-apps}
  - {predicate: configuredVia, object: kt:connected-apps}
  - {predicate: consumedBy, object: kt:mobile-sdk}
sources:
  - id: s1
    title: "RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc9449.html
    type: standards-body
    accessed: 2026-12-07
  - id: s2
    title: "RFC 9700: Best Current Practice for OAuth 2.0 Security"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc9700.html
    type: standards-body
    accessed: 2026-12-07
  - id: s3
    title: "OAuth 2.0 DPoP Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.remoteaccess_dpop_guide.htm&type=5
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "OAuth 2.0 Demonstrating Proof of Possession (DPoP) (Mobile SDK Development Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/oauth-dpop.html
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Migrate Existing Sessions to DPoP (Mobile SDK Development Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/oauth-dpop-migrate.html
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# Demonstrating Proof of Possession (DPoP)

**DPoP** is an application-layer OAuth 2.0 mechanism, published by the IETF as RFC 9449 in September 2023 on the Standards Track, that sender-constrains tokens. Ordinary bearer tokens work for whoever holds them; DPoP binds access and refresh tokens to a public/private key pair owned by the client, so the client must prove possession of the private key each time it uses a token.[^s1] It is defense in depth that still requires HTTPS, and it is not a client authentication method: it works alongside methods such as private_key_jwt.[^s1] The OAuth security best current practice (RFC 9700) recommends that authorization and resource servers sender-constrain access tokens with either DPoP or mutual TLS, and requires public clients' refresh tokens to be sender-constrained or rotated.[^s2]

## How it works

The client signs a short JWT, the **DPoP proof**, and sends it in a `DPoP` HTTP header. The proof header has `typ` set to `dpop+jwt`, an asymmetric signing algorithm and the public key as a `jwk`; its claims are a unique `jti`, the HTTP method (`htm`), the target URI (`htu`) and the issue time (`iat`). When a token is presented to a resource, the proof also carries `ath`, a SHA-256 hash of the access token.[^s1] Each request needs its own proof.[^s1]

At the token endpoint the client sends a proof with any grant type; a bound response has `token_type` set to `DPoP`, and the access token records the key's RFC 7638 thumbprint in a `cnf`/`jkt` confirmation claim.[^s1] The server can demand a nonce: it rejects the first request with the `use_dpop_nonce` error and a `DPoP-Nonce` header, and the client re-signs a proof that includes that nonce.[^s1] Resource calls then use `Authorization: DPoP <token>` instead of `Bearer`, plus a fresh proof.[^s1] A `dpop_jkt` parameter on the authorization request binds the authorization code to the same key.[^s1]

## DPoP in Salesforce

Salesforce supports DPoP for both external client apps and connected apps through an OAuth setting called **Require DPoP (Demonstrating Proof-of-Possession)**. The client needs a key pair and certificate, which can be a self-signed certificate generated in Salesforce or one the client generates itself.[^s3] To bind an authorization code, the client adds `dpop_jkt` to `/services/oauth2/authorize`, using the base64url SHA-256 thumbprint of its public JWK with members in alphabetical order (`e`, `kty`, `n` for RSA).[^s3] Requests to `/services/oauth2/token` follow the RFC's nonce handshake, and API calls then present `Authorization: DPoP` with a proof containing `ath`.[^s3]

The Mobile SDK describes two server postures. With DPoP *allowed*, Salesforce validates proofs and issues bound tokens but still accepts Bearer tokens. With DPoP *required*, only bound tokens work.[^s4] From Mobile SDK 14.0, DPoP is on by default (`useDPoP` on Android, `usesDPoP` on iOS). The SDK's REST clients add both headers automatically, and `DPoPRequestDecorator` covers custom HTTP stacks. Keys live in the Android Keystore or iOS Keychain, one non-exportable pair per user account, deleted at logout.[^s4] Hybrid apps' WebViews can't send proofs, so DPoP sessions get an unbound UI session ID for cookie injection.[^s4]

## Limits and gotchas

- Switching an app to *required* logs out every user still on a Bearer session, and clients that can't produce proofs (for example, apps below Mobile SDK 14.0) can't log back in.[^s4]
- Existing sessions aren't upgraded automatically: the app must call `upgradeToDPoP()`, which reuses the refresh token without a new login. It needs exclusive use of that token, and a failed upgrade leaves the session on Bearer.[^s5]
- Salesforce's recommended rollout: get every build onto Mobile SDK 14.0+, ship with the flag on, migrate older sessions, and only then require DPoP on the app.[^s5]
- DPoP can't stop an attacker who can run code inside the client (for example, through XSS), because that code can use the key to sign proofs. Without server nonces, an attacker may also pre-generate proofs for later use.[^s1]
- Per the RFC, a confidential client's refresh tokens aren't key-bound because client authentication already constrains them, whereas a public client's are.[^s1]

## When to use it (and when not)

DPoP is meant for cases where transport-layer binding (mutual TLS, RFC 8705) is unavailable or impractical, such as browser single-page apps and native mobile apps with protected key storage.[^s1] Server-to-server integrations that already manage client certificates may prefer mutual TLS; both satisfy RFC 9700's sender-constraining guidance.[^s2] Flows that return tokens in the front channel, such as the implicit grant, can't be sender-constrained and should be avoided.[^s2]

## Connections

DPoP extends `kt:oauth-2-0` and is a control within `kt:api-access-control`. It answers the risks described in `kt:bearer-token-security` and is the application-layer alternative to `kt:mutual-tls-authentication`.[^s2] Its proofs are signed JWTs, so it depends on `kt:json-web-signature` and `kt:json-web-token`.[^s1] In Salesforce it is configured on `kt:external-client-apps` and `kt:connected-apps`, certificates can come from `kt:certificate-and-key-management`, and the `kt:mobile-sdk` consumes it by default.[^s3][^s4] It complements `kt:proof-key-for-code-exchange` (which protects the code exchange, not token use) and `kt:refresh-token-policies`.[^s2]

## Sources
[^s1]: IETF / RFC Editor, "RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)". https://rfc-editor.org/rfc/rfc9449.html (accessed 2026-12-07)
[^s2]: IETF / RFC Editor, "RFC 9700: Best Current Practice for OAuth 2.0 Security". https://rfc-editor.org/rfc/rfc9700.html (accessed 2026-12-07)
[^s3]: Salesforce Help, "OAuth 2.0 DPoP Guide". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.remoteaccess_dpop_guide.htm&type=5 (accessed 2026-12-07)
[^s4]: Salesforce Developers, "OAuth 2.0 Demonstrating Proof of Possession (DPoP)". https://developer.salesforce.com/docs/platform/mobile-sdk/guide/oauth-dpop.html (accessed 2026-12-07)
[^s5]: Salesforce Developers, "Migrate Existing Sessions to DPoP". https://developer.salesforce.com/docs/platform/mobile-sdk/guide/oauth-dpop-migrate.html (accessed 2026-12-07)
