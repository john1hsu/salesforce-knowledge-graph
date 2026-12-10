---
id: kt:pwa-kit
type: Tool
title: PWA Kit
aliases: [Progressive Web App Kit, Salesforce PWA Kit, PWA Kit Retail React App]
domain: development
summary: >-
  Salesforce's open-source React framework and tooling monorepo for building headless B2C Commerce storefronts that
  render on both server and client, call the Commerce API, and deploy to Managed Runtime.
release: "Winter '27"
status: current
broader: [kt:composable-storefront, kt:headless-commerce]
related: [kt:managed-runtime, kt:storefront-next, kt:storefront-reference-architecture, kt:open-commerce-api, kt:b2c-commerce]
relations:
  - {predicate: partOf, object: kt:composable-storefront}
  - {predicate: integratesWith, object: kt:salesforce-commerce-api}
  - {predicate: dependsOn, object: kt:shopper-login-and-api-access-service}
  - {predicate: alternativeTo, object: kt:storefront-reference-architecture}
sources:
  - id: s1
    title: "PWA Kit Overview"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pwa-kit-overview
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "Retail React App in PWA Kit v3.x"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/retail-react-app.html
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "Quick Start"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/quick-start.html
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Headless Commerce with Salesforce Commerce API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pwa-scapi.html
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "pwa-kit-create-app (npm package page)"
    publisher: npm
    url: https://www.npmjs.com/package/pwa-kit-create-app
    type: community
    accessed: 2026-12-10
created: 2026-12-10
---

# PWA Kit

PWA Kit (Progressive Web App Kit) is the storefront-building half of Salesforce's Composable Storefront. Salesforce describes Composable Storefront as an alternative to the Storefront Reference Architecture (SFRA) with two parts: PWA Kit, an open-source framework for React storefronts, and Managed Runtime, serverless hosting for that front end.[^s4] PWA Kit is published as an open-source monorepo on GitHub, and its flagship template, the Retail React App, is a server-side rendered React app tuned for ecommerce, with product listing, product detail, cart and checkout pages out of the box.[^s1]

## How it works

**Isomorphic rendering.** The same source code runs in two contexts: on the server, to make the first page load fast, and in the browser, for responsive interactions and page transitions. Rendering and routing sit on an Express server configuration combined with React components.[^s1] The Retail React App's stack adds Babel, Webpack, React Router, React Helmet and Loadable Components, with Chakra UI supplying a themable component library.[^s2] Projects also get code splitting and bundling, CSS-in-JS styling, a service worker and web app manifest for PWA behaviour, and test suites.[^s1]

**Packages.** The monorepo ships several npm packages, each with a distinct job:[^s1]

- `pwa-kit-create-app` generates a new project from a template; `pwa-kit-dev` holds the CLI tools to develop, build and deploy.[^s1]
- `pwa-kit-react-sdk` supports the rendering pipeline, and `pwa-kit-runtime` lets a Node.js app run on Managed Runtime.[^s1]
- `commerce-sdk-react` exposes React hooks for the B2C Commerce API.[^s1]
- Three templates: the Retail React App (default), a zero-configuration TypeScript minimal app, and an Express minimal app.[^s1]

**Data access.** In v3, `@salesforce/commerce-sdk-react` replaced the earlier CommerceAPI class and is built on TanStack Query; the old `getProps` data-loading method gave way to `withReactQuery`.[^s2] The hooks call the Salesforce Commerce API (SCAPI) for products, promotions, gift certificates and search, use SLAS to authorize guest and registered shoppers, and still use OCAPI for some basket and order calls.[^s2] SCAPI covers catalogs, baskets, inventory, shipping and billing, and Managed Runtime's CDN proxies forward storefront requests to SCAPI, OCAPI and other external APIs.[^s4]

**Template extensibility.** Rather than forking the template, a v3 project keeps its customizations in an `overrides/` directory (application code under `overrides/app`), alongside `config/`, `translations/` and `worker/`. Version 3.x also added shopper-context personalization, an SLAS private client option, a store locator and support for more product types; v2 projects must be upgraded to v3 to use them.[^s2]

## Getting started and deploying

Salesforce's quick start targets experienced Node.js developers and requires Node.js 22+ and npm 10+. Running the scoped generator with the `retail-react-app-demo` preset creates a project wired to a demo back-end sandbox, and `npm start` serves it at localhost port 3000.[^s3] The Retail React App's scripts include `save-credentials` and `push`, which stores Managed Runtime credentials and then uploads a production build to Managed Runtime.[^s2]

## Limits and gotchas

- The unscoped `pwa-kit-create-app` npm package has moved to `@salesforce/pwa-kit-create-app`; old instructions using the unscoped name miss newer features.[^s5]
- Node 22 reaches end of life on June 1, 2027; Salesforce recommends moving production projects to Node 24 via the latest PWA Kit 3.x minor.[^s2]
- Salesforce provides security patches for at least 24 months after each major SDK version's general availability.[^s1]
- Nightly builds publish under the `nightly-next` dist-tag and are untested and unsupported; don't use them in production.[^s1]
- Supported browsers are the last two major versions of Chrome, Safari, Edge, Firefox and Samsung Internet.[^s1]

## When to use it

Choose PWA Kit when a B2C Commerce merchant wants a headless, React-based storefront with modern front-end tooling instead of SFRA's cartridge-based, server-rendered model, and is comfortable owning a JavaScript codebase.[^s4][^s1] Teams that want Salesforce-hosted rendering pair it with Managed Runtime, which comes with up to 100 environments at no additional cost.[^s4]

## Connections

- **partOf / broader → `kt:composable-storefront`**: PWA Kit is one of Composable Storefront's two components; **broader → `kt:headless-commerce`** reflects the decoupled front end it implements.[^s4]
- **integratesWith → `kt:salesforce-commerce-api`** and **related → `kt:open-commerce-api`**: `commerce-sdk-react` calls SCAPI, with OCAPI still used for some basket and order operations.[^s2]
- **dependsOn → `kt:shopper-login-and-api-access-service`**: SLAS authorizes every guest and registered shopper request.[^s2]
- **alternativeTo → `kt:storefront-reference-architecture`**: the headless route instead of SFRA.[^s4]
- **related → `kt:managed-runtime`, `kt:storefront-next`, `kt:b2c-commerce`**: PWA Kit apps deploy to Managed Runtime and run against a B2C Commerce back end; Storefront Next is the other storefront framework in the same Composable Storefront documentation set.[^s1][^s2]

## Sources
[^s1]: Salesforce Developers, "PWA Kit Overview". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pwa-kit-overview (accessed 2026-12-10)
[^s2]: Salesforce Developers, "Retail React App in PWA Kit v3.x". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/retail-react-app.html (accessed 2026-12-10)
[^s3]: Salesforce Developers, "Quick Start". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/quick-start.html (accessed 2026-12-10)
[^s4]: Salesforce Developers, "Headless Commerce with Salesforce Commerce API". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pwa-scapi.html (accessed 2026-12-10)
[^s5]: npm, "pwa-kit-create-app". https://www.npmjs.com/package/pwa-kit-create-app (accessed 2026-12-10)
