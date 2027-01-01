---
id: kt:salesforce-commerce-api
type: API
title: Salesforce Commerce API
aliases: [SCAPI, B2C Commerce API, Commerce API, B2C Commerce API (SCAPI)]
domain: clouds-and-products
summary: >-
  The stateless REST API layer of B2C Commerce (SCAPI), split into SLAS-authenticated Shopper APIs for
  storefronts and Account Manager-authenticated Admin APIs for merchant data, and the successor to the
  older session-based OCAPI.
release: "Winter '27"
status: current
exam_checked: 2027-01-01
broader: [kt:b2c-commerce, kt:salesforce-apis]
related: [kt:composable-storefront, kt:storefront-reference-architecture, kt:oauth-2-0, kt:omnichannel-inventory]
relations:
  - {predicate: partOf, object: kt:b2c-commerce}
  - {predicate: consumedBy, object: kt:composable-storefront}
  - {predicate: dependsOn, object: kt:shopper-login-and-api-access-service}
  - {predicate: replaces, object: kt:open-commerce-api}
  - {predicate: implements, object: kt:oauth-2-0}
sources:
  - id: s1
    title: "Get Started with the B2C Commerce API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/scapi-get-started.html
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "The Advantages of SCAPI"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/why-use-scapi.html
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Use the SCAPI Admin APIs"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-solutions/guide/use-admin-api.html
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Load Shedding and Rate Limiting"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/throttle-rates.html
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "Timeouts and Limits (SCAPI)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-solutions/guide/timeouts-limits.html
    type: official-docs
    accessed: 2026-12-01
created: 2026-12-01
---

# Salesforce Commerce API

The Salesforce Commerce API, which current documentation titles the **B2C Commerce API** and abbreviates **SCAPI**, is the set of RESTful APIs for reading and changing B2C Commerce data. Salesforce notes it also goes by Salesforce Commerce API or simply Commerce API, and that B2C Commerce customers get it at no extra cost.[^s1] Introduced in 2020, it sits beside the Open Commerce API (OCAPI), which has been on the platform since 2014. Salesforce describes SCAPI as having a stateless foundation, in contrast to OCAPI's session-based state.[^s2]

## How it works

SCAPI has two API types. **Shopper APIs** serve customer-facing flows such as browsing, cart and checkout; their names start with "Shopper", they are read-only except for Baskets and Orders, and they authenticate through the Shopper Login and API Access Service (SLAS), an OAuth 2.1 service that supports anonymous shoppers at high scale. **Admin APIs** serve merchant tasks such as product, order and inventory management; they are read-write and authenticate through Account Manager.[^s1] Shopper families include Baskets, Products, Search, Customers, Orders, Promotions, Context and SEO; Admin families include Catalogs, Products, Price Books, Orders, Sites, CDN Zones and the Omnichannel Inventory (OCI) availability, impex and reservation APIs.[^s2] Salesforce's Admin API guidance applies them to integration patterns such as syncing a warehouse system's stock into OCI, pushing product data from a PIM, and configuring CDN zones.[^s3]

Requests go to an instance-specific host under `api.commercecloud.salesforce.com`, with paths shaped as family, API name, version and organization ID, for example a SLAS token call followed by a Shopper Products call carrying the bearer token.[^s1] Salesforce supplies the `commerce-sdk`, `commerce-sdk-isomorphic` and `@salesforce/commerce-sdk-react` libraries, recommends sending a `correlation-id` header for tracing, and requires CORS configuration for browser access.[^s1] Teams can add **Custom APIs**, defined with OpenAPI 3 specs and served behind the same SCAPI gateway.[^s2]

## Limits and gotchas

Timeout and size limits as documented for Winter '27:[^s5]

- Shopper API reads and writes time out after 10 seconds and Admin API calls after 60 seconds, returning HTTP 504.[^s5]
- Custom APIs default to a 60-second timeout, but Salesforce recommends 10 seconds for shopper-facing ones.[^s5]
- Request payloads are capped at 5 MB (HTTP 413), the request line plus headers at 24 kB (HTTP 400), and responses at 10 MB (HTTP 500).[^s5]
- A hook circuit breaker returns HTTP 503 when 50 of the last 100 requests had hook errors, and that threshold cannot be changed.[^s5]

Traffic protection differs by API. Most commerce endpoints use **load shedding**: once the service has scaled to maximum capacity it returns HTTP 503, and response headers report load, with a WARN status at 80% and THROTTLE at 90%. Checkout families (Shopper Baskets and Shopper Orders) are exempt from shedding.[^s4] SLAS and OCI use **rate limiting** with HTTP 429 instead. SLAS allows 24,000 requests per minute per production tenant and 500 per non-production tenant, and a 429 carries a `Retry-After` value that clients must honour in full.[^s4] Shopper requests are routed by the USID, so a single USID should not be shared across many guest shoppers.[^s1]

## When to use it (and when not)

Salesforce steers new builds to SCAPI. Its comparison lists standard OAuth2 with JWT and refresh tokens instead of OCAPI's proprietary shopper authentication, object-level caching with 40–50% of requests served from the web-tier cache, native personalization via Shopper Context, OpenAPI specs, Custom APIs and forward-compatible versioning.[^s2] It states that OCAPI was marked deprecated in April 2026 and will receive security fixes but no new features for two more years, while a few areas such as system information and some complex Data API tasks were still best handled through OCAPI as of May 2026.[^s2] SLAS tokens and Hybrid Auth let a site run SFRA or SiteGenesis pages and a headless storefront side by side during migration.[^s2]

## Connections

- **partOf / broader → `kt:b2c-commerce`, broader → `kt:salesforce-apis`**: SCAPI is B2C Commerce's API layer and one of the product-specific APIs in Salesforce's wider API family.[^s1]
- **consumedBy → `kt:composable-storefront`**: the PWA Kit storefront's `commerce-sdk-react` package wraps SCAPI calls.[^s1]
- **dependsOn → `kt:shopper-login-and-api-access-service`, implements → `kt:oauth-2-0`**: every Shopper API call needs a SLAS-issued OAuth token.[^s1][^s2]
- **replaces → `kt:open-commerce-api`**: OCAPI is the deprecated predecessor, with a resource-by-resource mapping published by Salesforce.[^s2]
- **related → `kt:omnichannel-inventory`, `kt:storefront-reference-architecture`**: OCI is exposed through Admin inventory APIs with its own rate limits, and SFRA sites can share SLAS sessions with SCAPI-based storefronts.[^s2][^s4]

## Sources
[^s1]: Salesforce Developers, "Get Started with the B2C Commerce API". https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/scapi-get-started.html (accessed 2026-12-01)
[^s2]: Salesforce Developers, "The Advantages of SCAPI". https://developer.salesforce.com/docs/commerce/commerce-api/guide/why-use-scapi.html (accessed 2026-12-01)
[^s3]: Salesforce Developers, "Use the SCAPI Admin APIs". https://developer.salesforce.com/docs/commerce/commerce-solutions/guide/use-admin-api.html (accessed 2026-12-01)
[^s4]: Salesforce Developers, "Load Shedding and Rate Limiting". https://developer.salesforce.com/docs/commerce/commerce-api/guide/throttle-rates.html (accessed 2026-12-01)
[^s5]: Salesforce Developers, "Timeouts and Limits (SCAPI)". https://developer.salesforce.com/docs/commerce/commerce-solutions/guide/timeouts-limits.html (accessed 2026-12-01)
