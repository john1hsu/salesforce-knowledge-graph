---
id: kt:open-commerce-api
type: API
title: Open Commerce API
aliases: [OCAPI, Open Commerce API (OCAPI), OCAPI Shop API, OCAPI Data API]
domain: clouds-and-products
summary: >-
  The original REST API of B2C Commerce (OCAPI), made up of the Shop, Data and Meta APIs and authorized
  per client ID through JSON settings in Business Manager; now deprecated in favour of the Salesforce
  Commerce API (SCAPI).
release: "Winter '27"
status: deprecated
broader: [kt:b2c-commerce, kt:salesforce-apis]
related: [kt:business-manager, kt:shopper-login-and-api-access-service, kt:storefront-reference-architecture, kt:json-web-token]
relations:
  - {predicate: partOf, object: kt:b2c-commerce}
  - {predicate: replacedBy, object: kt:salesforce-commerce-api}
  - {predicate: configuredVia, object: kt:business-manager}
  - {predicate: dependsOn, object: kt:account-manager}
  - {predicate: implements, object: kt:oauth-2-0}
sources:
  - id: s1
    title: "Get Started with OCAPI"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/get-started-with-ocapi.html
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "OCAPI Settings"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/ocapisettings.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "OAuth 2.0 (Open Commerce API)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/oauth.html
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Client Application Identification (Open Commerce API)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/clientapplicationidentification.html
    type: official-docs
    accessed: 2026-12-02
  - id: s5
    title: "Explore Open Commerce API (OCAPI)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-integration-approaches/b2c-explore-ocapi
    type: official-learning
    accessed: 2026-12-02
  - id: s6
    title: "Usage (Open Commerce API)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/apiusage.html
    type: official-docs
    accessed: 2026-12-02
created: 2026-12-02
---

# Open Commerce API

The Open Commerce API (OCAPI) is the RESTful interface that exposes B2C Commerce resources such as baskets, customers and products over HTTP, with each resource reachable at a unique URL that embeds the API version.[^s1][^s5] Every OCAPI documentation page now carries a banner stating that the API is deprecated, and Salesforce directs teams to use the B2C Commerce API (SCAPI) as the default REST API for all new projects and major refactoring work.[^s1] Existing integrations remain covered by Salesforce's versioning and deprecation policy, which the same pages link to.[^s1]

## How it works

OCAPI is split into three API types. The **Shop API** serves a shopper, an agent acting on a customer's behalf, or a mobile app; the **Data API** performs create, read, update and delete operations on merchant-side resources such as coupons, customer lists, slot configurations and content, typically for ERP systems or middleware; and the **Meta API** returns a formal description of the API, including the custom attributes defined on an instance.[^s1][^s5]

Every request must identify a client application. A client ID is registered in Account Manager and can be supplied as a bearer token, a `client_id` query parameter or an `x-dw-client-id` header; when several are present, the token wins, then the parameter, then the header, and a request with none is rejected with HTTP 400.[^s4] Account Manager also records whether the client is enabled, and because client IDs are cached, enabling or disabling one takes effect only after a delay.[^s4] An OCAPI client ID cannot be shared with SCAPI or granted the Salesforce Commerce API role.[^s5]

Authentication depends on the caller. Anonymous Shop API browsing needs no token, registered and guest customers use a JWT for the stateless Shop API, and agents use an OAuth token for a Business Manager user, whose Business Manager permissions are checked as well.[^s1][^s6] Data API calls always require OAuth 2.0, either as the client itself or as a Business Manager user.[^s1][^s6] Server-to-server integrations use the client credentials grant against the Account Manager token endpoint, optionally authenticating the client with a signed JWT (`private_key_jwt`); the Business Manager user grant is sent to the instance's own token endpoint instead.[^s3]

Access is denied by default. Administrators grant it in Business Manager under **Administration > Site Development > Open Commerce API Settings**, choosing the API type and a context of Global or a single site, then editing a JSON document.[^s2] That document lists clients, each with a `client_id`, optional CORS `allowed_origins`, and `resources` entries naming a `resource_id` (Ant-style wildcards such as `/products/**` are allowed), the permitted `methods`, `read_attributes` and `write_attributes` selectors, and an optional `cache_time`.[^s2] A site-level entry can override a global one, but most Data API resources are organization-wide and accept only global permissions.[^s2]

## Limits and gotchas

Limits stated in the OCAPI documentation, checked for Winter '27:

- Saved OCAPI settings are cached for up to three minutes, so a permission change does not take effect immediately; unauthorized calls return HTTP 401.[^s2][^s5]
- A resource's `cache_time` defaults to 60 seconds and accepts values from 0 to 86,400 seconds.[^s2]
- Expansions need permission on both the base resource and the expanded sub-resource.[^s2]
- Client credentials tokens expire after 30 minutes, Business Manager user grant tokens after 15 minutes, and a client JWT's expiry may be at most 30 minutes ahead.[^s3]
- A batch request bundles up to 50 sub-requests in one multipart call.[^s6]
- PUT is allowed only on development and sandbox instances, and since August 2022 hostnames of the `production-xxx.demandware.net` form are rejected in favour of a vanity hostname.[^s5]
- Empty-body PATCH, POST and PUT calls should send `Content-Length: 0`, or they can fail with HTTP 500.[^s5]
- If an IP range allowlist is set on the client, a Business Manager user grant from another origin fails with `unauthorized_client`.[^s3]

## When to use it (and when not)

Treat OCAPI as a maintenance target. Salesforce's guidance is that new projects and major refactoring work use SCAPI as the default REST API, and the documentation links its deprecation notice to a page explaining why SCAPI should be used instead.[^s1][^s4] Because OCAPI client IDs cannot be reused for SCAPI, a migration registers new clients in Account Manager rather than repurposing old ones.[^s5] Until then, the existing client IDs and their Business Manager settings are the inventory that defines what each integration can read and write.[^s2]

## Connections

- **partOf / broader → `kt:b2c-commerce`, broader → `kt:salesforce-apis`**: OCAPI is the original HTTP interface of the B2C Commerce platform.[^s1]
- **replacedBy → `kt:salesforce-commerce-api`**: the deprecation banner names SCAPI as the default REST API for new work.[^s1]
- **configuredVia → `kt:business-manager`**: resource permissions live in Business Manager's Open Commerce API Settings.[^s2]
- **dependsOn → `kt:account-manager`, implements → `kt:oauth-2-0`**: clients are registered and tokens issued through Account Manager's OAuth 2.0 service.[^s3][^s4]
- **related → `kt:json-web-token`, `kt:shopper-login-and-api-access-service`**: Shop API customers authenticate with JWTs; SLAS is the shopper-auth service of the separate SCAPI, whose client IDs cannot be shared with OCAPI.[^s1][^s5]
- **related → `kt:storefront-reference-architecture`**: OCAPI is one of the B2C Commerce integration approaches Trailhead teaches alongside storefront-side options.[^s5]

## Sources
[^s1]: Salesforce Developers, "Get Started with OCAPI". https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/get-started-with-ocapi.html (accessed 2026-12-02)
[^s2]: Salesforce Developers, "OCAPI Settings". https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/ocapisettings.html (accessed 2026-12-02)
[^s3]: Salesforce Developers, "OAuth 2.0 (Open Commerce API)". https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/oauth.html (accessed 2026-12-02)
[^s4]: Salesforce Developers, "Client Application Identification (Open Commerce API)". https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/clientapplicationidentification.html (accessed 2026-12-02)
[^s5]: Trailhead, "Explore Open Commerce API (OCAPI)". https://trailhead.salesforce.com/content/learn/modules/b2c-integration-approaches/b2c-explore-ocapi (accessed 2026-12-02)
[^s6]: Salesforce Developers, "Usage (Open Commerce API)". https://developer.salesforce.com/docs/commerce/b2c-commerce/references/b2c-commerce-ocapi/apiusage.html (accessed 2026-12-02)
