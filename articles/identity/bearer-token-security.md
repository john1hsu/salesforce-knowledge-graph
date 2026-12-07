---
id: kt:bearer-token-security
type: ExternalConcept
title: Bearer Token Security
aliases: [bearer token protection, bearer token threats, OAuth bearer token risks]
domain: identity
summary: >-
  The threats and countermeasures that follow from the bearer property of OAuth access tokens (RFC 6750): any
  party holding the token can use it, so tokens must be kept out of URLs, logs and clear-text cookies, sent only
  over TLS, kept short-lived and audience-restricted, and, where possible, sender-constrained with DPoP or mutual
  TLS (RFC 9449, RFC 9700). It applies directly to the access tokens Salesforce issues for its APIs.
release: "Winter '27"
status: concept
broader: [kt:integration-security, kt:oauth-2-0]
related: [kt:json-web-token, kt:refresh-token-policies, kt:oauth-token-revocation-and-introspection, kt:frontdoor-jsp-session-bridging, kt:account-takeover]
relations:
  - {predicate: dependsOn, object: kt:transport-layer-security}
  - {predicate: contrastsWith, object: kt:demonstrating-proof-of-possession}
  - {predicate: contrastsWith, object: kt:mutual-tls-authentication}
sources:
  - id: s1
    title: "RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc6750.html
    type: standards-body
    accessed: 2026-12-07
  - id: s2
    title: "RFC 9700: Best Current Practice for OAuth 2.0 Security"
    publisher: IETF Datatracker
    url: https://datatracker.ietf.org/doc/rfc9700/
    type: standards-body
    accessed: 2026-12-07
  - id: s3
    title: "RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc9449.html
    type: standards-body
    accessed: 2026-12-07
  - id: s4
    title: "REST Resources and Requests (REST API Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-resources.html
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Step Two: Set Up Authentication (REST API Quick Start)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/quickstart-oauth.html
    type: official-docs
    accessed: 2026-12-07
  - id: s6
    title: "JWT-Based Access Tokens"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.jwt_access_tokens.htm&type=5
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# Bearer Token Security

A **bearer token** is a security token that works for whoever holds it: RFC 6750 defines it as usable by "any party in possession of the token", with no need to prove possession of a cryptographic key.[^s1] That property makes bearer tokens simple to use, and it is also their main weakness. A token copied from a log file, a browser history entry or a compromised server works for the attacker exactly as it did for the legitimate client. Bearer token security is the set of practices that limit how tokens leak and how much damage a leaked token can do.[^s1][^s2]

## Why it matters in Salesforce

Salesforce APIs are protected by OAuth 2.0 bearer tokens. The REST API Developer Guide says the HTTP Authorization header carries the OAuth 2.0 access token and that REST API supports the Bearer authentication type, and it tells clients to use `https://` for every resource.[^s4] The REST API quick start calls the access token obtained through the Salesforce CLI a "bearer token" and has developers paste it into cURL requests, getting a fresh one once it expires.[^s5] Salesforce issues access tokens either as opaque strings, which can only be decoded by calling the User Info endpoint, or as JWT-based tokens, which an off-platform service can parse and validate locally without a callback to Salesforce.[^s6] Both formats are bearer credentials: possession is enough to call the API with the user's or integration's permissions.[^s1][^s6]

## How tokens are presented

RFC 6750 (October 2012) defines three ways to send a bearer token and forbids using more than one in the same request.[^s1]

- **Authorization header** (`Authorization: Bearer <token>`): the method clients should use and the one every resource server must support.[^s1]
- **Form-encoded body parameter** (`access_token`): allowed only under strict conditions, never with `GET`, and meant for browsers that cannot set the header.[^s1]
- **URI query parameter**: documented only because it was already in use; the RFC warns that URLs containing tokens are very likely to be logged.[^s1]

RFC 9700 (BCP 240, January 2025) closes the last loophole: clients must not pass access tokens in a URI query parameter at all.[^s2] When a request fails, a resource server answers with a `WWW-Authenticate: Bearer` challenge and an error code: `invalid_request` (400), `invalid_token` (401) for expired, revoked or malformed tokens, or `insufficient_scope` (403).[^s1]

## Threats and countermeasures

RFC 6750 names four threats: token manufacture or modification, token disclosure, token redirect (using a token meant for one resource server at another), and token replay.[^s1] Its summary recommendations are to safeguard tokens from unintended parties, always use TLS and validate the certificate chain, never store tokens in cookies that can be sent in the clear, issue short-lived tokens (one hour or less), issue audience-restricted tokens, and never put tokens in page URLs, which end up in browser history and server logs.[^s1]

RFC 9700 updates this guidance for current attacks. It says access tokens should be restricted to the minimum privileges needed and to a single resource server (or a small set), and a resource server must refuse a token whose audience does not match.[^s2] It also describes leakage at counterfeit or compromised resource servers, and requires resource servers to treat tokens like other secrets, never storing or transferring them in plaintext.[^s2] Refresh tokens are especially attractive targets because they carry the full scope granted to the client; for public clients they must be sender-constrained or rotated, and they should expire when the client has been inactive.[^s2]

## Sender-constrained tokens

The structural fix is to stop tokens from being pure bearer credentials. RFC 9700 recommends that authorization and resource servers sender-constrain access tokens with mutual TLS (RFC 8705) or DPoP (RFC 9449).[^s2] DPoP (September 2023) is an application-level mechanism: the client signs a short-lived proof JWT for each request with a private key, and the access token is bound to the matching public key through a `jkt` thumbprint in its `cnf` claim. A stolen token is then useless without the key.[^s3] DPoP does not replace HTTPS, and sender-constraining fails if an attacker obtains both the token and the key, for example through cross-site scripting.[^s2][^s3]

## Practical guidance for Salesforce integrations

Treat every Salesforce access token like a password. Send it only in the Authorization header over HTTPS, keep it out of query strings, debug logs and source control, and prefer token formats and flows that limit scope and lifetime.[^s1][^s4] JWT-based access tokens make local validation easy, but because they are self-contained, a validating service has to trust their expiry rather than ask Salesforce on each call.[^s6] Pair short-lived access tokens with a refresh token policy and revocation so that a leaked credential has a bounded useful life.[^s1][^s2]

## Connections

Bearer token security is a sub-discipline of `kt:integration-security` and builds on `kt:oauth-2-0`, whose access tokens are bearer tokens by default.[^s1] It depends on `kt:transport-layer-security`, which RFC 6750 makes mandatory.[^s1] It contrasts with `kt:demonstrating-proof-of-possession` and `kt:mutual-tls-authentication`, the two sender-constraining mechanisms RFC 9700 recommends.[^s2][^s3] Token format choices tie it to `kt:json-web-token`, and token lifetime and revocation link it to `kt:refresh-token-policies` and `kt:oauth-token-revocation-and-introspection`.[^s2][^s6] `kt:frontdoor-jsp-session-bridging` turns a token into a UI session, so its single-use design reflects this guidance, and a leaked token is a direct path to `kt:account-takeover`.[^s1][^s2]

## Sources

[^s1]: IETF / RFC Editor, "RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage" (October 2012). https://rfc-editor.org/rfc/rfc6750.html (accessed 2026-12-07)
[^s2]: IETF Datatracker, "RFC 9700: Best Current Practice for OAuth 2.0 Security" (BCP 240, January 2025). https://datatracker.ietf.org/doc/rfc9700/ (accessed 2026-12-07)
[^s3]: IETF / RFC Editor, "RFC 9449: OAuth 2.0 Demonstrating Proof of Possession (DPoP)" (September 2023). https://rfc-editor.org/rfc/rfc9449.html (accessed 2026-12-07)
[^s4]: Salesforce, "REST Resources and Requests", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-resources.html (accessed 2026-12-07)
[^s5]: Salesforce, "Step Two: Set Up Authentication", REST API Quick Start. https://developer.salesforce.com/docs/platform/api-rest/guide/quickstart-oauth.html (accessed 2026-12-07)
[^s6]: Salesforce Help, "JWT-Based Access Tokens". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.jwt_access_tokens.htm&type=5 (accessed 2026-12-07)
