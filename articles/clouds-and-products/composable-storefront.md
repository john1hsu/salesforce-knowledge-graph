---
id: kt:composable-storefront
type: Feature
title: Composable Storefront
aliases: [Salesforce Composable Storefront, PWA Kit and Managed Runtime, B2C Commerce headless storefront]
domain: clouds-and-products
summary: >-
  The headless storefront option for B2C Commerce, made of the open-source PWA Kit React framework and the serverless
  Managed Runtime hosting service, which talks to the commerce back end through the Salesforce Commerce API instead of
  SFRA cartridges.
release: "Winter '27"
status: current
broader: [kt:b2c-commerce, kt:headless-commerce]
related: [kt:b2c-commerce-architect-certification, kt:storefront-next, kt:content-delivery-network]
relations:
  - {predicate: partOf, object: kt:b2c-commerce}
  - {predicate: alternativeTo, object: kt:storefront-reference-architecture}
  - {predicate: queriedWith, object: kt:salesforce-commerce-api}
  - {predicate: hasPart, object: kt:pwa-kit}
  - {predicate: hasPart, object: kt:managed-runtime}
sources:
  - id: s1
    title: "Headless Commerce with Salesforce Commerce API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pwa-scapi.html
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "PWA Kit Overview"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/pwa-kit-overview.html
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Managed Runtime Overview (Composable Storefront)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/mrt-overview.html
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Managed Runtime Overview (Storefront Next)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/sfnext-mrt-overview.html
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Discover PWA Kit and Managed Runtime (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/commerce-pwa-kit-and-managed-runtime/discover-commerce-pwa-kit-and-commerce-managed-runtime
    type: official-learning
    accessed: 2026-11-30
  - id: s6
    title: "Plan Your Headless Commerce Implementation (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/fr/content/learn/modules/b2c-headless-commerce-basics/b2c-plan-your-headless-implementation
    type: official-learning
    accessed: 2026-11-30
created: 2026-11-30
exam_checked: 2026-12-28
---

# Composable Storefront

Composable Storefront is Salesforce's headless way to build a B2C Commerce shopping site. Salesforce positions it as a modular alternative to the Storefront Reference Architecture (SFRA) and says it has two primary components: **PWA Kit**, an open-source React framework for building the storefront, and **Managed Runtime (MRT)**, a serverless hosting environment for that front end.[^s1] In a headless design the shopper-facing layer is decoupled from the commerce engine, and APIs bridge the two.[^s5] Composable Storefront reaches products, baskets and orders through the Salesforce Commerce API (SCAPI), whose Shopper APIs and Admin APIs replace the direct coupling an SFRA site has with its B2C instance.[^s1]

## How it works

PWA Kit centres on the **Retail React App** template, a server-side-rendered React application tuned for ecommerce. It ships with code splitting, a themable component library, CSS-in-JS styling, a service worker and manifest, and test suites, and uses Express for rendering and routing.[^s2] The SDK is split into npm packages: `pwa-kit-create-app` scaffolds a project, `pwa-kit-dev` and `pwa-kit-runtime` cover the build and server, `pwa-kit-react-sdk` handles rendering, and `commerce-sdk-react` wraps SCAPI calls. Minimal TypeScript and Express templates are also available.[^s2] Trailhead adds that the routing system injects Commerce API data into components and that rendering hydrates on the client after the server pass.[^s5]

Managed Runtime deploys, hosts and monitors the storefront, and it only accepts applications created from a PWA Kit template.[^s3] Its model has four nouns. An **organization** owns **projects**. Each project has **environments**, which the API calls targets, holding the cloud infrastructure and configuration. A **bundle** is an immutable code snapshot, and each environment runs exactly one deployed bundle.[^s3] MRT includes a CDN with a cache, edge functions, storefront assets and proxies, and the embedded CDN (eCDN) can be layered in front of it.[^s1] Trailhead notes that MRT is included in the B2C Commerce licence without separate hosting fees.[^s5]

## Limits and gotchas

Managed Runtime limits as documented for Winter '27:[^s3]

- An organization can have at most 100 environments, and its production-environment allowance is 0 until Support raises it.[^s3]
- Requests and responses are capped at 6 MB, and the request line plus headers at 10,240 bytes; larger requests return HTTP 413.[^s3]
- The app server times out at 20 seconds in production and 16 seconds elsewhere, then returns HTTP 502.[^s3]
- A bundle can be up to 400 MB, with all `ssr_only` and `ssr_shared` files together limited to 249 MB.[^s3]
- An IP allowlist holds up to 250 addresses, and Salesforce says that limit cannot be raised.[^s3]

Cookies are disabled by default and need the `allow_cookies` setting, supported from PWA Kit 3.1.0. Since September 29, 2026, an environment can be flagged as production only if it is tied to a Staging or Production B2C instance.[^s3] Node.js versions also expire. Salesforce lists June 1, 2027 as the end-of-life date for Node 22 and recommends moving to Node 24 via the latest PWA Kit 3.x minor release.[^s1][^s2] Each PWA Kit major version gets security patches for at least 24 months after GA, and nightly builds are unsupported and must not run in production.[^s2]

## When to use it (and when not)

Trailhead frames the choice as one of team maturity rather than company size. With SFRA, Salesforce's cartridges supply both front-end and back-end behaviour, so it is the fastest route to market. With headless, the merchant owns the front end and must staff security, DevOps, hosting and compliance for it.[^s6] Composable Storefront suits merchants with strong in-house or partner engineering who want a React front end, separate creative and development workflows, and the option to serve other channels from the same back end. Teams can also mix SFRA and headless as needs change.[^s6]

## Connections

- **partOf / broader → `kt:b2c-commerce`**: Composable Storefront is one of the two storefront approaches for B2C Commerce, and broader `kt:headless-commerce` names the architectural style it implements.[^s1][^s5]
- **alternativeTo → `kt:storefront-reference-architecture`**: Salesforce documents it as the modular alternative to cartridge-based SFRA.[^s1][^s6]
- **queriedWith → `kt:salesforce-commerce-api`**: all commerce data flows through SCAPI's Shopper and Admin APIs.[^s1]
- **hasPart → `kt:pwa-kit`, `kt:managed-runtime`**: the framework and the hosting service described above.[^s1][^s3]
- **related → `kt:storefront-next`**: Managed Runtime also hosts Storefront Next, a newer React Router 7 storefront template that Salesforce documents alongside a PWA Kit migration path. Storefront Next environments differ in some defaults, such as cookies being on.[^s4]
- **related → `kt:content-delivery-network`, `kt:b2c-commerce-architect-certification`**: MRT's built-in CDN and eCDN layering, and the architect credential whose candidates choose between SFRA and headless.[^s1][^s6]

## Sources
[^s1]: Salesforce Developers, "Headless Commerce with Salesforce Commerce API". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pwa-scapi.html (accessed 2026-11-30)
[^s2]: Salesforce Developers, "PWA Kit Overview". https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/pwa-kit-overview.html (accessed 2026-11-30)
[^s3]: Salesforce Developers, "Managed Runtime Overview (Composable Storefront)". https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/mrt-overview.html (accessed 2026-11-30)
[^s4]: Salesforce Developers, "Managed Runtime Overview (Storefront Next)". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/sfnext-mrt-overview.html (accessed 2026-11-30)
[^s5]: Trailhead, "Discover PWA Kit and Managed Runtime". https://trailhead.salesforce.com/content/learn/modules/commerce-pwa-kit-and-managed-runtime/discover-commerce-pwa-kit-and-commerce-managed-runtime (accessed 2026-11-30)
[^s6]: Trailhead, "Plan Your Headless Commerce Implementation". https://trailhead.salesforce.com/fr/content/learn/modules/b2c-headless-commerce-basics/b2c-plan-your-headless-implementation (accessed 2026-11-30)
