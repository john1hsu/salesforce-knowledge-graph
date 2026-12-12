---
id: kt:link-cartridges
type: Feature
title: LINK Cartridges
aliases: [B2C Commerce LINK cartridges, LINK integration cartridges, LINK partner cartridges, LINK marketplace]
domain: integration
summary: >-
  Partner-built integration cartridges for B2C Commerce (now Agentforce Commerce for B2C) that plug third-party
  services such as payments, tax, ratings and reviews, and address verification into a storefront by uploading the
  cartridge and adding it to a site's cartridge path; once listed on the LINK marketplace, they are now found on
  AppExchange.
release: "Winter '27"
status: current
broader: [kt:b2c-commerce]
related: [kt:storefront-reference-architecture, kt:composable-storefront, kt:storefront-next, kt:appexchange-security-review, kt:appexchange]
relations:
  - {predicate: integratesWith, object: kt:storefront-reference-architecture}
  - {predicate: configuredVia, object: kt:business-manager}
sources:
  - id: s1
    title: "B2C Commerce Cartridges: Build and Configure Storefront Code"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-cartridges/b2c-cartridges-explore
    type: official-learning
    accessed: 2026-12-12
  - id: s2
    title: "Integrate Third-Party Applications"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-implement-functional-solution/b2c-integrate-third-party-apps
    type: official-learning
    accessed: 2026-12-12
  - id: s3
    title: "Third-Party Applications (B2C Commerce)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-third-party.html
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "Third-Party Applications (Storefront Reference Architecture)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfra/guide/b2c-third-party.html
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "Learn more about the Expanded Commerce Ecosystem on AppExchange"
    publisher: Salesforce AppExchange
    url: https://appexchange.salesforce.com/learn/learn-more-about-the-expanded-commerce-ecosystem-on-appexchange
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# LINK Cartridges

LINK cartridges are prepackaged integrations, built by technology partners, that connect a B2C Commerce storefront (Salesforce now brands the product Agentforce Commerce for B2C) to an outside service. Trailhead describes the LINK program as the set of most-used technology partners for the product, naming PayPal, Adyen and CyberSource for payments, Bazaarvoice and PowerReviews for ratings and reviews, Avalara for tax, Experian for address verification and Tealium for tag management.[^s2] Payment processors, ratings and reviews, tax processing and email services are listed as the most common categories.[^s2]

## How they work

B2C Commerce code is packaged in cartridges, and each site runs a **cartridge path**: an ordered, colon-separated list that Business Manager configures per site, where the left-most cartridge wins when two define the same file.[^s1] A typical stack puts the Salesforce-maintained base cartridge on the right, plug-in cartridges next, and the merchant's custom cartridges on the left; a LINK cartridge slots into that stack like any other. Trailhead's example is regional payment methods, which a LINK cartridge can handle per site without touching the other sites that share the code.[^s1] Each cartridge is built independently, uploaded to the instance, and then registered on the path in Business Manager.[^s1]

Not every LINK integration is equal effort. Trailhead notes that tax and payment-processor integrations are usually direct (load the cartridge), whereas others need controller work, a separate UI or content management, and it advises checking whether an integration depends on a particular release or feature.[^s2]

## Where they show up in the docs

The developer guides point merchants to LINK partners for prebuilt capabilities such as geotracking rather than custom builds.[^s4] For Apple Pay on the Web, one supported path is that the payment service provider ships support in its LINK cartridge, and the merchant then installs and configures the updated cartridge.[^s3][^s4] When a cartridge supplies hooks, it must sit on the site cartridge path, not the Business Manager cartridge path.[^s4]

## From the LINK marketplace to AppExchange

Partner cartridges used to be listed on a separate LINK marketplace. Salesforce moved all LINK apps, both cartridges and headless integrations, to AppExchange, and the old marketplace URL has redirected to the Commerce Cloud collection there since 31 March 2023.[^s5] The B2C Commerce certification program for partner integrations stopped being required in early December 2022; partners now follow AppExchange security requirements, and Salesforce keeps the right to security-review any solution.[^s5] ISV partners host their own cartridge source code, while Salesforce-owned and community cartridges stay in Salesforce's managed GitHub repository.[^s5] Installation is not a one-click package install: AppExchange sends the merchant to the partner's contact details to complete it, and partners set their own pricing model (free, paid, paid with add-on, or freemium).[^s5]

## Gotchas and when to use one

- **Extend, don't edit.** Trailhead recommends overriding base cartridges instead of changing them, so platform fixes and features keep flowing in; the same applies to partner code you customize.[^s1]
- **Path order matters.** A LINK cartridge placed in the wrong position may be shadowed by, or shadow, your custom code.[^s1]
- **Upgrades are partner-driven.** New capabilities, such as Apple Pay support, arrive as an updated cartridge that the merchant must reinstall and reconfigure.[^s3]
- **No Salesforce certification.** Since late 2022 there is no B2C-specific certification gate, so vet the partner, its version support and its security posture yourself.[^s5]

Choose a LINK cartridge when a mainstream provider already offers one for your storefront architecture; build a custom integration cartridge or call the service headlessly when the provider has none or your requirements diverge.[^s2][^s5]

## Connections

- **broader → `kt:b2c-commerce`**: LINK cartridges are an extension mechanism of B2C Commerce.[^s1]
- **integratesWith → `kt:storefront-reference-architecture`**: LINK cartridges are layered on an SFRA site's cartridge path alongside custom and plug-in cartridges.[^s1][^s4]
- **configuredVia → `kt:business-manager`**: the cartridge path that activates a LINK cartridge is set per site in Business Manager.[^s1]
- **related → `kt:composable-storefront`, `kt:storefront-next`**: headless storefronts still use cartridges for API hooks and custom APIs, and the Composable Storefront docs also point to LINK partners.[^s1]
- **related → `kt:appexchange`, `kt:appexchange-security-review`**: LINK listings moved to AppExchange, whose security requirements replaced the old B2C certification.[^s5]

## Sources

[^s1]: [B2C Commerce Cartridges: Build and Configure Storefront Code](https://trailhead.salesforce.com/content/learn/modules/b2c-cartridges/b2c-cartridges-explore) — Trailhead.
[^s2]: [Integrate Third-Party Applications](https://trailhead.salesforce.com/content/learn/modules/b2c-implement-functional-solution/b2c-integrate-third-party-apps) — Trailhead.
[^s3]: [Third-Party Applications (B2C Commerce)](https://developer.salesforce.com/docs/commerce/b2c-commerce/guide/b2c-third-party.html) — Salesforce Developers.
[^s4]: [Third-Party Applications (SFRA)](https://developer.salesforce.com/docs/commerce/sfra/guide/b2c-third-party.html) — Salesforce Developers.
[^s5]: [Learn more about the Expanded Commerce Ecosystem on AppExchange](https://appexchange.salesforce.com/learn/learn-more-about-the-expanded-commerce-ecosystem-on-appexchange) — Salesforce AppExchange.
