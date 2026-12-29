---
id: kt:mobile-strategy
type: Concept
title: Mobile Strategy
aliases: [Salesforce mobile strategy, mobile app strategy, mobile app portfolio, enterprise mobile strategy]
domain: architecture-practice
summary: >-
  The architect's plan for how users will work with Salesforce on mobile devices: which audiences get which app
  (the Salesforce mobile app, extension apps or custom Mobile SDK apps), which development model each custom app
  uses, what must work offline, and the team and release process that delivers and maintains the portfolio.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs]
related: [kt:salesforce-mobile-app, kt:mobile-sdk, kt:briefcase-builder, kt:field-service-mobile-app, kt:smartstore, kt:agile-delivery]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Accelerate Mobile Progress with Salesforce (Mobile Strategy Development)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/mobile_strategy/mobile_strategy_salesforce
    type: official-learning
    accessed: 2026-12-29
  - id: s2
    title: "Establish a Process (Mobile Strategy Development)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/mobile_strategy/mobile_strategy_process
    type: official-learning
    accessed: 2026-12-29
  - id: s3
    title: "Customize the Salesforce Mobile App, or Create a Custom App? (Mobile SDK Development Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/intro-s1-vs-custom-apps.html
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "About Native, HTML, and Hybrid Development (Mobile SDK Development Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/intro-choose-scenario.html
    type: official-docs
    accessed: 2026-12-29
  - id: s5
    title: "Mobile App Development with Lightning Web Components and LWC Offline (Mobile and Offline Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-offline/guide/intro.html
    type: official-docs
    accessed: 2026-12-29
  - id: s6
    title: "LWC Offline Enabled Apps (Mobile and Offline Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-offline/guide/intro-enabled-apps.html
    type: official-docs
    accessed: 2026-12-29
created: 2026-12-29
---

# Mobile Strategy

A mobile strategy is the plan that decides how each group of users (employees, partners, customers) will reach Salesforce data and processes from a phone or tablet, and how the apps that serve them are chosen, built, secured and kept current. Salesforce's own guidance treats the result as a portfolio rather than one app: the Salesforce mobile app sits at its core, extension apps from Salesforce or partners fill specialised roles, and custom apps built with the Mobile SDK cover what neither can.[^s1] The architect's job is to place each requirement in the cheapest tier that meets it and to record why.

## The three tiers of a Salesforce mobile portfolio

Trailhead recommends a staged roll-out: give employees the Salesforce mobile app first, add extension apps next, and only then build custom apps for customers, partners and employees.[^s1] The order follows cost and effort.

- **Salesforce mobile app.** A predefined but customisable interface with access to the org's data, configured with clicks or extended with Lightning web components and Visualforce, included in every edition and supported by Salesforce.[^s3]
- **Extension apps.** Salesforce and partner apps, found on AgentExchange, that supplement and integrate with the Salesforce mobile app for particular jobs such as field work.[^s1]
- **Custom Mobile SDK apps.** Standalone iOS and Android apps, or browser apps, for when you need your own UX, branding for a customer audience, App Store or Google Play distribution, complex offline behaviour, push notifications or your own OAuth security container.[^s3]

The Mobile SDK itself is open source and free, but its apps are built and maintained in Xcode or Android Studio, so their cost depends on the app and the platforms targeted.[^s3] That ongoing ownership cost is why the strategy pushes employee use cases toward the Salesforce mobile app wherever its navigation and UI fit.[^s1][^s3]

## Choosing a development model for custom apps

When a custom app is justified, the next decision is how to build it. Salesforce describes four options with distinct trade-offs:[^s4]

- **Native** (Swift or Objective-C, Java or Kotlin): the best look, feel and performance and full device access, at the price of more specialised skills.[^s4]
- **React Native**: JavaScript or TypeScript with performance close to native, with bridges to SmartStore, Mobile Sync, login and REST.[^s4]
- **Hybrid**: web code in a native container distributed through app stores, with secure offline storage; the only Mobile SDK option that can host Lightning web components or Visualforce.[^s4]
- **HTML5**: one codebase that runs in any mobile browser and updates on the server, but with no secure offline storage and limited native features.[^s4]

## Offline requirements

Offline is often the deciding requirement. For the Salesforce mobile app, LWC Offline is an opt-in runtime that lets Lightning web components work on primed records: Briefcase Builder defines which records to prime, a priming engine downloads them before the user goes offline, and a durable on-device cache holds them and any offline edits.[^s5] It is GA in the Salesforce mobile app only for orgs that license Salesforce Mobile App Plus, and GA in the Field Service mobile app for any Field Service org that opts in.[^s6] Needs beyond that, such as custom sync rules, point toward a Mobile SDK app.[^s3]

## Team and process

Trailhead frames mobile delivery as a cross-functional effort with a product owner, project lead, UX expert, IT lead, developers and QA, and asks IT leaders to settle API infrastructure, in-house versus consultant skills, technology choice, security and compliance standards, and maintenance and release cadence early.[^s2] It recommends research-led design with early usability testing and agile delivery, partly because frequent mobile OS updates force regular releases.[^s2]

## Connections

Mobile strategy is a specific case **under** `kt:solution-design-tradeoffs` and is **used by** the `kt:salesforce-architect`, who weighs fit, cost and ownership for each tier.[^s1][^s3] Its first tier is the `kt:salesforce-mobile-app`, and the `kt:field-service-mobile-app` is the main extension app with offline support.[^s1][^s6] Custom apps are built on the `kt:mobile-sdk`, whose React Native and native options store data offline in `kt:smartstore`.[^s3][^s4] Offline Lightning web components depend on priming rules defined in `kt:briefcase-builder`.[^s5] Delivery follows `kt:agile-delivery`, because the mobile OS release cycle demands frequent updates.[^s2]

## Sources

[^s1]: Trailhead, "Accelerate Mobile Progress with Salesforce", Mobile Strategy Development module. https://trailhead.salesforce.com/content/learn/modules/mobile_strategy/mobile_strategy_salesforce (accessed 2026-12-29)
[^s2]: Trailhead, "Establish a Process", Mobile Strategy Development module. https://trailhead.salesforce.com/content/learn/modules/mobile_strategy/mobile_strategy_process (accessed 2026-12-29)
[^s3]: Salesforce Developers, "Customize the Salesforce Mobile App, or Create a Custom App?", Mobile SDK Development Guide. https://developer.salesforce.com/docs/platform/mobile-sdk/guide/intro-s1-vs-custom-apps.html (accessed 2026-12-29)
[^s4]: Salesforce Developers, "About Native, HTML, and Hybrid Development", Mobile SDK Development Guide. https://developer.salesforce.com/docs/platform/mobile-sdk/guide/intro-choose-scenario.html (accessed 2026-12-29)
[^s5]: Salesforce Developers, "Mobile App Development with Lightning Web Components and LWC Offline", Mobile and Offline Developer Guide. https://developer.salesforce.com/docs/platform/mobile-offline/guide/intro.html (accessed 2026-12-29)
[^s6]: Salesforce Developers, "LWC Offline Enabled Apps", Mobile and Offline Developer Guide. https://developer.salesforce.com/docs/platform/mobile-offline/guide/intro-enabled-apps.html (accessed 2026-12-29)
