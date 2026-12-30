---
id: kt:storefront-reference-architecture
type: Feature
title: Storefront Reference Architecture
aliases: [SFRA, Salesforce Storefront Reference Architecture, app_storefront_base, B2C Commerce reference storefront]
domain: clouds-and-products
summary: >-
  The cartridge-based, server-rendered reference storefront for B2C Commerce: an app_storefront_base cartridge and a
  server routing module, built on an MVC variant with JavaScript controllers, JSON ViewModels and ISML views, which
  merchants extend by layering custom, LINK and plug-in cartridges on the cartridge path.
release: "Winter '27"
exam_checked: 2026-12-30
status: current
broader: [kt:b2c-commerce]
related: [kt:composable-storefront, kt:link-cartridges, kt:commerce-cloud]
relations:
  - {predicate: partOf, object: kt:b2c-commerce}
  - {predicate: alternativeTo, object: kt:composable-storefront}
  - {predicate: configuredVia, object: kt:business-manager}
sources:
  - id: s1
    title: "SFRA Features and Components"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfra/guide/b2c-sfra-features-and-comps.html
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Get Started with SFRA"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfra/guide/b2c-build-sfra.html
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Explore Reference Architecture Cartridges and Structure (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-cartridges/b2c-cartridges-ref-architecture
    type: official-learning
    accessed: 2026-11-30
  - id: s4
    title: "Explore the Commerce Cloud Storefront Reference Architecture (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cc-digital-for-developers/digital-ref-architecture
    type: official-learning
    accessed: 2026-11-30
created: 2026-11-30
---

# Storefront Reference Architecture

The Storefront Reference Architecture (SFRA) is Salesforce's reference implementation of a B2C Commerce shopping site, rendered on the server from code that runs inside the B2C Commerce instance. Trailhead describes it as a blueprint for site design rather than only a code base, shipping hundreds of ready-made features such as the home page, product detail page, cart and checkout.[^s4] Its core is two pieces: the `app_storefront_base` cartridge and a `server` module. A real storefront stacks plug-in, LINK and custom cartridges on top of that base, in an order set by the cartridge path in Business Manager.[^s1]

## How it works

SFRA uses a variant of the model-view-controller pattern. Controllers take shopper input, build ViewModels and render pages. ViewModels, kept in the `models` folder, call the B2C Commerce script API and turn the results into plain JSON. Views are ISML templates.[^s1] Controllers are JavaScript files that must follow the CommonJS module standard, and the user interface is built on Bootstrap, with Sass variables and mixins and a responsive grid, using a mobile-first approach.[^s4]

The `server` module sits in a `modules` folder beside `cartridges`. Modules there are global, so code can require them without a path.[^s3] Salesforce likens the module to Express. It supplies request, response and session objects and registers routes named `Controller-RouteName`, such as `Home-Show`. Each controller requires `server`, defines `server.get` or `server.post` routes built from middleware functions, and exports `server.exports()`.[^s1] The old `OnRequest` and `OnSession` entry points are not used. SFRA handles those moments with hooks, which cannot reach the request or response objects.[^s1]

Code is organised in four cartridge layers:[^s1][^s3]

- **Custom**: the merchant's brand and site code, named with an `app_custom_*` prefix by convention.[^s1]
- **LINK**: partner integrations such as payments, tax, and ratings and reviews.[^s1][^s4]
- **Plug-in**: optional Salesforce features such as product compare, gift registry and Apple Pay.[^s1]
- **Base**: `app_storefront_base` and the `server` module, maintained by the B2C Commerce team on GitHub.[^s1][^s3]

The cartridge path is read from left to right, and the first controller with a matching name wins. Placing custom cartridges to the left of the base therefore overrides its behaviour without touching it.[^s1][^s3]

## Building and deploying

Developers need access to Salesforce Commerce Cloud GitHub repositories. The required repos are `storefront-reference-architecture`, `sgmf-scripts` (the command-line tool that compiles and uploads code) and `storefrontdata` (demo data). Clone them side by side, not nested, or the build tools fail.[^s2] The guide lists Node.js 18 as the version tested with SFRA and notes that Node is used only for npm dependency management. Builds run `npm run compile:js`, `compile:scss` and `compile:fonts`. A `dw.json` file holding hostname, credentials and code version drives `npm run uploadCartridge` and `npm run watch`.[^s2]

## Limits and gotchas

- **Never edit the base.** Salesforce strongly advises against changing `app_storefront_base` or `server`. Their models and objects are backward compatible across major point releases only while they stay unmodified.[^s1][^s3]
- **Keep the base current.** Merchants must pull new base and `server` releases regularly to get security and bug fixes, which overlay cartridges make easy to absorb.[^s1][^s3]
- **Payment plug-in conflicts.** The Salesforce Payments and Commerce Payments plug-ins do not support payments together with the Apple Pay or in-store pickup plug-ins, which must be switched off.[^s2]
- **Commerce Payments is being retired.** The build guide recommends `plugin_salesforcepayments` in place of `plugin_commercepayments`.[^s2]

## When to use it (and when not)

SFRA suits merchants who want a proven, server-rendered storefront, many features out of the box, and ready LINK integrations, with Salesforce maintaining the base code.[^s1][^s4] Teams that want a React front end decoupled from the commerce engine and hosted separately should look at Composable Storefront instead.[^s4]

## Connections

- **partOf / broader → `kt:b2c-commerce`**: SFRA is the cartridge-based storefront option of B2C Commerce, running inside its instances.[^s1]
- **alternativeTo → `kt:composable-storefront`**: the headless PWA Kit approach is the main alternative to a cartridge storefront.[^s4]
- **configuredVia → `kt:business-manager`**: the cartridge path that decides override order is set in Business Manager, which is also where uploaded code versions are activated.[^s1][^s2]
- **related → `kt:link-cartridges`**: partner integrations plug into SFRA as LINK cartridges in the path.[^s1][^s4]
- **related → `kt:commerce-cloud`**: Trailhead presents SFRA as the reference storefront of Commerce Cloud's B2C Commerce product.[^s4]

## Sources
[^s1]: Salesforce Developers, "SFRA Features and Components". https://developer.salesforce.com/docs/commerce/sfra/guide/b2c-sfra-features-and-comps.html (accessed 2026-11-30)
[^s2]: Salesforce Developers, "Get Started with SFRA". https://developer.salesforce.com/docs/commerce/sfra/guide/b2c-build-sfra.html (accessed 2026-11-30)
[^s3]: Trailhead, "Explore Reference Architecture Cartridges and Structure". https://trailhead.salesforce.com/content/learn/modules/b2c-cartridges/b2c-cartridges-ref-architecture (accessed 2026-11-30)
[^s4]: Trailhead, "Explore the Commerce Cloud Storefront Reference Architecture". https://trailhead.salesforce.com/content/learn/modules/cc-digital-for-developers/digital-ref-architecture (accessed 2026-11-30)
