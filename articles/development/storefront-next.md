---
id: kt:storefront-next
type: Tool
title: Storefront Next
aliases: [SFNext, Storefront Next template, storefront-next-template]
domain: development
summary: >-
  Salesforce's server-first React storefront framework for B2C Commerce, built on React 19, React Router 7, Vite,
  TypeScript, Tailwind CSS and shadcn/ui, which calls the B2C Commerce API and runs on Managed Runtime.
release: "Winter '27"
status: current
broader: [kt:headless-commerce, kt:b2c-commerce]
related: [kt:pwa-kit, kt:composable-storefront, kt:business-manager, kt:page-designer, kt:commerce-cloud]
relations:
  - {predicate: dependsOn, object: kt:managed-runtime}
  - {predicate: integratesWith, object: kt:salesforce-commerce-api}
  - {predicate: dependsOn, object: kt:shopper-login-and-api-access-service}
  - {predicate: alternativeTo, object: kt:storefront-reference-architecture}
  - {predicate: alternativeTo, object: kt:pwa-kit}
sources:
  - id: s1
    title: "Build Modern and Scalable Storefronts with Storefront Next"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfnext/guide/sfnext-get-started.html
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "Storefront Next Architecture"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfnext/guide/sfnext-architecture.html
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "Choose Your B2C Commerce Storefront Type"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfnext/guide/which-product.html
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Storefront Next Release Notes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/sfnext-release-notes.html
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "Migrate from PWA Kit to Storefront Next"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfnext/guide/sfnext-pwa-overview.html
    type: official-docs
    accessed: 2026-12-10
  - id: s6
    title: "Use Storefront Next in a Hybrid Implementation"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfnext/guide/sfnext-hybrid.html
    type: official-docs
    accessed: 2026-12-10
created: 2026-12-10
---

# Storefront Next

Storefront Next is a full-stack React framework for building B2C Commerce storefronts, and it runs on Managed Runtime.[^s2] Salesforce markets it around modern web technology such as React 19 and Tailwind CSS, and says the approach produces smaller bundles and better Core Web Vitals.[^s1] In the official guide to choosing a storefront type, it is the recommended option for B2C Commerce sites, listed ahead of SFRA, a hybrid SFRA path and a build-your-own approach.[^s3]

## How it works

The stack combines React Router 7 in framework mode, React 19 components, Tailwind CSS, the shadcn/ui component library and the Vite build system, with TypeScript throughout.[^s3][^s2] The template also ships a Storybook component library with automated testing.[^s1]

Rendering is server-first. Every request is rendered on the server, and after the first load the client handles only page navigation.[^s2] The first response streams HTML, so static content shows at once while dynamic fragments fill in, and React then hydrates the page.[^s2] A request passes through the embedded CDN, then middleware, then the route loader, which fetches data from the B2C Commerce API (SCAPI) through a generated client.[^s2]

Managed Runtime supplies the hosting: static asset storage, a data store holding site preferences synced from Business Manager, and an app server described as a scalable serverless Node.js runtime.[^s2] Server-side customization uses custom APIs packaged in cartridges, or hooks that change how SCAPI endpoints behave.[^s2]

Merchants keep their no-code tools. Page Designer connects to the storefront through component metadata, so business users can design, schedule and publish pages in Business Manager while developers own pro-code routes.[^s2][^s1] Setup can run as an automated workflow in Business Manager that also wires up GitHub Actions.[^s3] The framework supports AI-assisted shopping through Shopper Agent and AI-assisted development through the B2C Developer Toolkit.[^s1]

## Versions and recent changes

Storefront Next ships its own version numbers, separate from the B2C Commerce release train.[^s4] Version 1.1.0 (July 9, 2026) added Salesforce Payments and a shared parent cookie domain, and upgrading to it requires pinning React Router and every `@react-router/*` package to 7.18.0.[^s4] Version 1.2.0 (August 4, 2026) added passkeys, site management in Business Manager, a Data 360 analytics adapter, Salesforce Order Management integration and Load More pagination.[^s4] Version 1.3.0 (September 1, 2026) added guest order lookup, which is off by default.[^s4]

## Differences from PWA Kit

Both frameworks use the same back end of SCAPI, SLAS and Managed Runtime, but Storefront Next moves from PWA Kit's client-heavy, hook-driven design to a server-first one.[^s5] The main changes Salesforce lists:

- Routing moves from React Router 5 to React Router 7 with file-based routes and resource routes built on Web Request/Response APIs.[^s5]
- Data fetching uses route loaders, actions and React Suspense instead of TanStack Query hooks from `commerce-sdk-react`.[^s5]
- Styling uses Tailwind utility classes and Radix/shadcn components instead of Chakra CSS-in-JS.[^s5]
- Tooling uses Vite, Vitest and strict-mode TypeScript instead of Webpack, Babel and Jest.[^s5]
- Shopper tokens live in httpOnly cookies rather than the localStorage tokens PWA Kit often uses.[^s5]

## Limits and gotchas

- **Hybrid with SFRA needs Hybrid Auth.** It keeps the SFRA `dwsid` session and the SLAS JWT in sync, and was supported from B2C Commerce 25.6.[^s6]
- **Routing is split at the eCDN.** Origin rules must always include the auth resource and action paths, and `legacyRoutes` in `config.server.ts` redirects pages such as cart and checkout to SFRA.[^s6]
- **Session bridging needs a scope.** The SLAS client needs the `sfcc.session_bridge` scope, and custom cartridges must not call bridging endpoints themselves.[^s6]
- **Basket merge on login depends on a hook.** The `dw.order.mergeBasket` hook arrived in B2C Commerce 25.10.[^s6]
- **Passkeys are headless-only.** The 1.2.0 passkey support excludes hybrid storefronts.[^s4]

## When to use it

Choose Storefront Next for a new B2C storefront, since it is the recommended option.[^s3] Stay on SFRA to reuse existing SFRA code, skills and its connector ecosystem, or use the hybrid path to move an SFRA site over gradually.[^s3] Teams on PWA Kit can follow the topic-by-topic migration guide.[^s5]

## Connections

- **broader → `kt:headless-commerce`, `kt:b2c-commerce`**: it is a decoupled React front end for the B2C Commerce back end.[^s2]
- **dependsOn → `kt:managed-runtime`** and **integratesWith → `kt:salesforce-commerce-api`**: Managed Runtime hosts and serves it, and route loaders fetch data from SCAPI.[^s2]
- **dependsOn → `kt:shopper-login-and-api-access-service`**: SLAS issues shopper tokens and bridges sessions in hybrid setups.[^s6]
- **alternativeTo → `kt:storefront-reference-architecture`, `kt:pwa-kit`**: SFRA is the server-side template option, and PWA Kit is the earlier React framework teams migrate from.[^s3][^s5]
- **related → `kt:business-manager`, `kt:page-designer`, `kt:composable-storefront`, `kt:commerce-cloud`**: merchants manage sites and Page Designer content in Business Manager for this storefront.[^s2][^s4]

## Sources

[^s1]: Salesforce Developers, "Build Modern and Scalable Storefronts with Storefront Next". https://developer.salesforce.com/docs/commerce/sfnext/guide/sfnext-get-started.html (accessed 2026-12-10)
[^s2]: Salesforce Developers, "Storefront Next Architecture". https://developer.salesforce.com/docs/commerce/sfnext/guide/sfnext-architecture.html (accessed 2026-12-10)
[^s3]: Salesforce Developers, "Choose Your B2C Commerce Storefront Type". https://developer.salesforce.com/docs/commerce/sfnext/guide/which-product.html (accessed 2026-12-10)
[^s4]: Salesforce Developers, "Storefront Next Release Notes". https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/sfnext-release-notes.html (accessed 2026-12-10)
[^s5]: Salesforce Developers, "Migrate from PWA Kit to Storefront Next". https://developer.salesforce.com/docs/commerce/sfnext/guide/sfnext-pwa-overview.html (accessed 2026-12-10)
[^s6]: Salesforce Developers, "Use Storefront Next in a Hybrid Implementation". https://developer.salesforce.com/docs/commerce/sfnext/guide/sfnext-hybrid.html (accessed 2026-12-10)
