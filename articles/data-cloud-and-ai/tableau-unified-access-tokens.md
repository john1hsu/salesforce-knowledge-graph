---
id: kt:tableau-unified-access-tokens
type: Feature
title: Tableau Unified Access Tokens
aliases: [unified access tokens, Tableau UAT, UAT configuration, Tableau Cloud Manager JWT authentication]
domain: data-cloud-and-ai
summary: >-
  A Tableau Cloud authentication option in which a cloud administrator registers a UAT configuration (issuer, public
  key or JWKS URI, target tenant or sites, allowed scopes) through the Tableau Cloud Manager REST API, so that
  externally signed JWTs can sign in to the Tableau Cloud Manager API, the Tableau REST API and embedded content.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-bridge, kt:multi-factor-authentication, kt:principle-of-least-privilege, kt:oauth-token-revocation-and-introspection]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: alternativeTo, object: kt:tableau-connected-apps}
  - {predicate: consumedBy, object: kt:tableau-rest-api}
  - {predicate: consumedBy, object: kt:tableau-embedding-api}
  - {predicate: dependsOn, object: kt:json-web-token}
  - {predicate: configuredVia, object: kt:tableau-cloud-manager}
sources:
  - id: s1
    title: "Unified Access Tokens (Tableau Cloud Manager REST API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/cloud-manager/en-us/docs/unified_access_tokens.html
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "Authentication and Embedding (Tableau Embedding API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/embedding_api/en-gb/docs/embedding_api_auth.html
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Signing In and Signing Out (Authentication) (Tableau REST API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/rest_api/en-gb/REST/rest_api_concepts_auth.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "Tableau Unified Access Token Playground"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/tools/tableau/unified-access-token-playground
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Tableau Unified Access Tokens

Unified access tokens (UATs) are a JWT-based way to authenticate to Tableau Cloud that is managed centrally, at the
tenant level, rather than site by site. A cloud administrator creates a **UAT configuration** that tells Tableau which
token issuer to trust and which tenant or sites and scopes the tokens may reach. Any JWT signed by that issuer can then
sign in to the Tableau Cloud Manager (TCM) REST API and the Tableau REST API.[^s1] Tableau 2025.3 also made UATs an
option for embedding views, alongside connected apps.[^s2] UATs are Tableau Cloud only; Tableau Server keeps using
connected apps, personal access tokens (PATs) or passwords.[^s3]

The TCM documentation describes UATs as an enterprise token solution, available from December 2025, with unified
authentication, concurrent sessions, least-privilege scopes, central token management by tenant and audit logging.[^s1]
Compared with connected apps, the REST API reference lists single-token revocation, centralized setup, concurrent user
sessions and setup restricted to cloud administrators as UAT traits, whereas connected apps are created by a site
admin.[^s3] Tableau treats the two as distinct capabilities, and connected apps are not supported in TCM at all.[^s1]

## How it works

1. **Prepare a key.** Either generate an RSA key pair or use an identity provider that publishes a JWKS endpoint; Tableau recommends the IdP route.[^s1]
2. **Sign in to TCM with a PAT.** The very first TCM sign-in can't use a UAT, so it uses a personal access token.[^s1][^s4]
3. **Create the configuration.** Post to the TCM `uat-configurations` endpoint with a `name`, an `issuer`, a `jwksUri` or an inline PEM `publicKey`, an optional `usernameClaim` (default `email`), `resourceIds`, optional `scopes` and `enabled`.[^s1]
4. **Mint a JWT.** Your app or IdP signs a token whose `iss` matches the configured issuer and whose claims name the tenant, the user and the scopes.[^s1][^s4]
5. **Exchange it for a session.** For TCM, call the `jwt/login` endpoint and send the returned token in `x-tableau-session-token`; for the Tableau REST API, send the JWT with `isUat` set to true and a site `contentUrl` to `auth/signin`, then use `X-Tableau-Auth`.[^s1][^s3]

The required claims are `alg` in the header, `iss`, `exp`, `iat`, the tenant ID claim `https://tableau.com/tenantId`
(which must match a configured resource ID) and the username claim.[^s1] Optional claims include `kid` (required with a
JWKS URI), `jti` (required if you want to revoke a token), `scp` or `scope` for scopes, and `https://tableau.com/siteId`
to pin the token to one site.[^s1] Scopes follow the form `tableau:<resource>:<action>` with wildcards allowed, and UATs
share their scope names with connected apps; a method with no listed scope can't be called with a JWT.[^s1][^s3] For
embedding, the same `scp` values apply as for connected apps, such as `tableau:views:embed`, and the token goes in the
`token` attribute of the Tableau web components.[^s2]

## Limits and gotchas

- A JWT must be 8,192 bytes or smaller, and long scope lists can push it past that size.[^s1]
- Naming only the tenant ID in `resourceIds` does not turn the UAT on for every site in that tenant; list the sites too.[^s1]
- An inline `publicKey` must be rotated by hand, which is one reason to prefer a `jwksUri`.[^s1]
- TCM session tokens expire after 4 hours or 30 idle minutes; Tableau REST session tokens after 120 minutes or 30 idle minutes.[^s1]
- A Tableau Cloud sign-in must name an existing site's `contentUrl`, and the resulting credentials token only works on that site.[^s3]
- The embedded user's own Tableau permissions still apply on top of the token's scopes.[^s2]
- Audit events such as UAT configuration changes, revocations and JWT validation are logged; logs cover 14 days unless the tenant has Enterprise or Advanced Management.[^s1]

## When to use it (and when not)

Choose UATs for Tableau Cloud estates with many sites, where one team wants to govern machine and embedding access in
one place, revoke single tokens, and run concurrent sessions.[^s1][^s3] They are also an option when Tableau
authentication uses MFA and a password sign-in to the REST API is no longer possible.[^s3] Stay with connected apps for
Tableau Server, or when a site admin, not a cloud administrator, owns the integration.[^s3] UATs can also authenticate
Tableau Bridge on Linux, given the Bridge scopes the documentation lists.[^s1]

## Connections

UATs are **part of** `kt:tableau` and **configured via** `kt:tableau-cloud-manager`, whose REST API holds the UAT
configurations.[^s1] They are an **alternative to** `kt:tableau-connected-apps`, with the same scope names but a
tenant-level setup.[^s2][^s3] They are **consumed by** `kt:tableau-rest-api`, which accepts them at sign-in, and by
`kt:tableau-embedding-api`, whose web components carry the token.[^s2][^s3] They **depend on** `kt:json-web-token`
signing and claims.[^s1] They are **related** to `kt:tableau-bridge` (Linux Bridge sign-in),
`kt:multi-factor-authentication` (an MFA-compatible API sign-in) and `kt:principle-of-least-privilege` (narrow
scopes).[^s1][^s3] Per-token revocation by `jti` echoes `kt:oauth-token-revocation-and-introspection`.[^s1]

## Sources
[^s1]: Tableau, "Unified Access Tokens". https://help.tableau.com/current/api/cloud-manager/en-us/docs/unified_access_tokens.html (accessed 2026-12-24)
[^s2]: Tableau, "Authentication and Embedding". https://help.tableau.com/current/api/embedding_api/en-gb/docs/embedding_api_auth.html (accessed 2026-12-24)
[^s3]: Tableau, "Signing In and Signing Out (Authentication)". https://help.tableau.com/current/api/rest_api/en-gb/REST/rest_api_concepts_auth.htm (accessed 2026-12-24)
[^s4]: Salesforce Developers, "Tableau Unified Access Token Playground". https://developer.salesforce.com/tools/tableau/unified-access-token-playground (accessed 2026-12-24)
