---
id: kt:shopper-login-and-api-access-service
type: API
title: Shopper Login and API Access Service (SLAS)
aliases: [SLAS, Shopper Login, SLAS Admin API, Shopper Login API]
domain: identity
summary: >-
  The OAuth 2.1-based authorization service of B2C Commerce that logs in guest and registered shoppers
  (natively, through a third-party identity provider, or on their behalf) and issues the short-lived JWTs
  that Shopper APIs in the Salesforce Commerce API and OCAPI accept.
release: "Winter '27"
status: current
broader: [kt:b2c-commerce, kt:oauth-2-0]
related: [kt:passkeys, kt:headless-identity, kt:composable-storefront, kt:json-web-token, kt:refresh-token-policies]
relations:
  - {predicate: partOf, object: kt:b2c-commerce}
  - {predicate: implements, object: kt:oauth-2-0}
  - {predicate: implements, object: kt:proof-key-for-code-exchange}
  - {predicate: consumedBy, object: kt:salesforce-commerce-api}
  - {predicate: consumedBy, object: kt:open-commerce-api}
  - {predicate: dependsOn, object: kt:account-manager}
sources:
  - id: s1
    title: "Shopper Login and API Access Service (SLAS) Overview"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas.html
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "SLAS Best Practices"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfnext/guide/slas-best-practices.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Private SLAS Client Use Cases"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas-private-client.html
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Public SLAS Client Use Cases"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/slas-public-client.html
    type: official-docs
    accessed: 2026-12-02
  - id: s5
    title: "SLAS Trusted System on Behalf Authorization"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas-trusted-system.html
    type: official-docs
    accessed: 2026-12-02
  - id: s6
    title: "Authorization for Shopper APIs"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization-for-shopper-apis.html
    type: official-docs
    accessed: 2026-12-02
created: 2026-12-02
---

# Shopper Login and API Access Service (SLAS)

The Shopper Login and API Access Service (SLAS) is the B2C Commerce service that authenticates shoppers and authorizes calls to the Shopper APIs of the Salesforce Commerce API (SCAPI) and to the older Open Commerce API (OCAPI).[^s1] Its grant types are based on OAuth 2.1, with PKCE per RFC 7636 and the client credentials grant per RFC 6749.[^s1] SCAPI's Admin APIs do not use SLAS; they are secured by Account Manager instead.[^s6]

## How it works

Administrators register **SLAS clients** in the SLAS Admin UI or through the SLAS Admin API. Both are gated by Account Manager and need the SLAS Organization Administrator role, and a role change can take up to 15 minutes to apply.[^s1][^s6] Each client belongs to one tenant, which maps to one B2C Commerce instance, and carries its channels (sites), redirect URIs and shopper scopes such as `sfcc.shopper-baskets-orders.rw` or `sfcc.shopper-product-search`.[^s1][^s6]

A client is either **private** or **public**:

- **Private clients** hold a secret, so they suit full-stack web apps and any app with a backend-for-frontend (BFF); guests use the client credentials grant.[^s3]
- **Public clients** cannot keep a secret, so single-page apps such as PWA Kit and native iOS or Android apps use authorization code with PKCE.[^s4]
- **Registered shoppers** log in with B2C credentials through `/login`, or through a third-party IdP selected by the `hint` parameter on `/authorize`.[^s3][^s4]

When a shopper first logs in through an external IdP, SLAS fetches the IdP's user info, creates an external B2C customer profile and persists a SLAS user.[^s4] SLAS also supports passwordless login with one-time passwords and passkeys.[^s2]

Special token endpoints cover delegated access. **Trusted System on Behalf** (TSOB) lets a private client with scope `sfcc.ts_ext_on_behalf_of` obtain a shopper token for a back-office system or an external login stack, without the shopper signing in to SLAS.[^s5] **Trusted Agent on Behalf** and **session bridge** tokens serve assisted-selling agents and hybrid storefronts that share a session with server-rendered pages.[^s1]

## Tokens and limits

Access tokens are ES256-signed JWTs that last 30 minutes and work only on the instance and site they were issued for.[^s1] In production, refresh tokens last 90 days for registered shoppers and 30 days for guests; in non-production tenants they last 9 days.[^s1] Public-client refresh tokens are single-use and rotated on each refresh, while private-client refresh tokens can be reused.[^s1] Changing a shopper's password or login ID revokes earlier tokens, a process that can take several minutes.[^s1]

Other verified constraints:

- Guest token requests must include `channel_id`, enforced for all production tenants since March 2025.[^s1]
- A refresh token can be exchanged at most 3 times in 60 seconds; further attempts get HTTP 429 with Retry-After.[^s2]
- A client can hold at most 30 Custom Object scopes, and client IDs must be UUID v4 values.[^s6]
- A repeat TSOB login for the same shopper within 3 seconds returns HTTP 409 CONFLICT.[^s5]
- The SLAS Admin delete-shopper call allows 100 requests per minute per tenant by default.[^s2]

## Gotchas and when to use what

Salesforce recommends private clients in production, especially with PWA Kit or Storefront Next hybrid auth; public clients are for apps with no secure place to store a secret.[^s2] With **Strict Client Auth** enabled, private clients must send an `x-slas-client-auth` header on `/login` and `/authorize`, which PWA Kit and Storefront Next do not yet send, so enabling it for them causes 401 errors.[^s2] After a guest places an order, the app should obtain a fresh guest token rather than reuse the old one.[^s2] Don't add shopper scopes to Account Manager clients or admin scopes to SLAS clients, because that bloats tokens.[^s1]

TSOB is described as not the preferred shopper login method because it sits outside OAuth and OpenID Connect and never verifies the user with the IdP. Use the standard public or private flows where you can.[^s5] Keep `login_id` stable across TSOB calls, because a new value through an IdP creates a new shopper.[^s5]

## Connections

SLAS is **part of** `kt:b2c-commerce` and **implements** `kt:oauth-2-0` and `kt:proof-key-for-code-exchange`, the grant types its public and private clients use.[^s1] Its tokens are **consumed by** the Shopper APIs of `kt:salesforce-commerce-api` and by `kt:open-commerce-api`.[^s1] Its admin side **depends on** `kt:account-manager` for roles and access control.[^s6] Its access tokens are `kt:json-web-token` values validated against a JWKS endpoint, and its rotation rules echo `kt:refresh-token-policies` on the core platform.[^s1][^s4] Headless storefronts built with `kt:composable-storefront` (PWA Kit) are its main public-client consumers.[^s4] It supports `kt:passkeys` for passwordless shopper login.[^s2] It is the commerce counterpart of `kt:headless-identity`, which provides API-driven login for Experience Cloud sites rather than B2C storefronts.

## Sources

[^s1]: Salesforce Developers, "Shopper Login and API Access Service (SLAS) Overview". https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas.html (accessed 2026-12-02)
[^s2]: Salesforce Developers, "SLAS Best Practices". https://developer.salesforce.com/docs/commerce/sfnext/guide/slas-best-practices.html (accessed 2026-12-02)
[^s3]: Salesforce Developers, "Private SLAS Client Use Cases". https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas-private-client.html (accessed 2026-12-02)
[^s4]: Salesforce Developers, "Public SLAS Client Use Cases". https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/slas-public-client.html (accessed 2026-12-02)
[^s5]: Salesforce Developers, "SLAS Trusted System on Behalf Authorization". https://developer.salesforce.com/docs/commerce/commerce-api/guide/slas-trusted-system.html (accessed 2026-12-02)
[^s6]: Salesforce Developers, "Authorization for Shopper APIs". https://developer.salesforce.com/docs/commerce/commerce-api/guide/authorization-for-shopper-apis.html (accessed 2026-12-02)
