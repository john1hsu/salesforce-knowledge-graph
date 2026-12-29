---
id: kt:lightning-experience
type: Feature
title: Lightning Experience
aliases: [Salesforce Lightning Experience, LEX, Lightning UI, Salesforce Lightning user interface]
domain: platform-architecture
summary: >-
  Salesforce's current desktop user interface, built from Lightning components that render progressively in the
  browser and organised into Lightning apps with a navigation bar, App Launcher, utility bar and console views; it
  succeeds Salesforce Classic, which remains supported but receives no new innovation.
release: "Winter '27"
exam_checked: 2026-12-29
status: current
broader: [kt:salesforce-platform]
related: [kt:lightning-app-builder, kt:lightning-service-console, kt:lightning-experience-performance]
relations:
  - {predicate: contrastsWith, object: kt:salesforce-classic}
  - {predicate: hasPart, object: kt:app-launcher}
  - {predicate: dependsOn, object: kt:lightning-web-components}
sources:
  - id: s1
    title: "Compare Lightning Experience to Salesforce Classic (Lightning Experience Performance Optimization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-performance-optimization/compare-lightning-experience-to-salesforce-classic
    type: official-learning
    accessed: 2026-11-29
  - id: s2
    title: "How to Transition to Lightning Experience (Spring '24)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/lex.pdf
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Drive Lightning Experience Adoption (Lightning Experience Rollout)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_enabling
    type: official-learning
    accessed: 2026-11-29
  - id: s4
    title: "Navigate Around (Lightning Experience for Salesforce Classic Users)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/navigate-around
    type: official-learning
    accessed: 2026-11-29
  - id: s5
    title: "Enhance Efficiency with Custom Lightning Apps"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_apps
    type: official-learning
    accessed: 2026-11-29
  - id: s6
    title: "Get Your Bearings (Lightning Experience for Salesforce Classic Users)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/get-your-bearings
    type: official-learning
    accessed: 2026-11-29
  - id: s7
    title: "Supported Browsers (Lightning Web Components Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/get-started-supported-browsers.html
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# Lightning Experience

Lightning Experience is the modern desktop interface of Salesforce, the successor to Salesforce Classic. Salesforce's transition guide describes it as the next generation of Salesforce and notes that Classic is still supported but that all new innovation ships in Lightning Experience only.[^s2] Where Classic was tuned for data entry and record keeping, Lightning Experience was designed around action and productivity.[^s1] The transition guide lists it as available in Group, Professional, Enterprise, Performance, Unlimited and Developer Editions.[^s2]

## How it works

The biggest architectural shift is where pages are built. In Classic the server generates each page and the browser simply displays it; in Lightning Experience the page loads progressively on the user's device, component by component.[^s1] Those components follow the Lightning component model, built on HTML5 and CSS3 with client-side JavaScript backed by server-side Apex controllers.[^s1] A consequence is that page speed depends on the user's browser, device and network latency, because each page involves many web exchanges, and pages crowded with fields or components render more slowly.[^s1]

The interface is organised into **Lightning apps**: named collections of items shown in the navigation bar, each with its own colour, logo, optional utility bar and Lightning page tabs.[^s5] Apps can hold standard and custom objects, Visualforce tabs, Lightning component tabs, canvas apps (through Visualforce tabs) and web tabs.[^s5] Admins create them with the Lightning App Wizard in **App Manager**, which also shows which older Classic apps are visible in Lightning Experience; visible Classic apps work but lack Lightning enhancements.[^s5]

## Navigation and productivity features

- **Navigation bar:** objects and features for the current app, with item menus for quick record creation and recent items; users can add up to 50 items per app.[^s4]
- **App Launcher:** lists every app and every item the user may access, with search and an AppExchange link.[^s4]
- **Favorites:** a star icon saves up to 200 records, list views, reports, dashboards and groups for one-click return.[^s4]
- **Console apps:** list view beside records, each record in a workspace tab and related records in subtabs.[^s4]
- **Global actions, notifications and the utility bar** (a persistent footer for notes, recent items or macros) are Lightning-only.[^s6]

Record pages are composed in **Lightning App Builder**, and console apps use a three-column layout that keeps several records open at once.[^s2]

## Limits and gotchas

Lightning Experience supports the same browsers as Lightning Web Components. Internet Explorer 11 support ended on January 1, 2023, and after Winter '24 legacy browsers can no longer reach Lightning Experience; Salesforce recommends the latest version of a supported browser and does not support extensions that manipulate the page's DOM.[^s7] Most existing Visualforce pages run inside Lightning Experience, though they should be tested, and JavaScript-based custom buttons and links are not supported there, while URL and Visualforce buttons are.[^s2] The transition guide (Spring '24 edition) also flags a few areas that still required Classic, such as some Experience Cloud user administration.[^s2] Because rendering happens on the client, measure real performance with Experienced Page Time rather than server timings alone.[^s1]

## Rolling it out

Users with Lightning Experience access get a switcher: from the profile menu they can move to Classic and back, and each switch sets their default interface.[^s2] The **Lightning Experience Transition Assistant** in Setup guides admins through Discover, Roll Out and Optimize phases, and the Readiness Check produces a report on what will change.[^s2] To finish a migration, admins can use the Scheduled Switcher to move users back to Lightning automatically on a daily or weekly schedule, grant the "Hide Option to Switch to Salesforce Classic" permission, or turn on "Make Lightning Experience your org's only experience" in the Optimize phase so nobody can return to Classic.[^s3] The Lightning Usage app tracks active users and how often they switch back to Classic.[^s3]

## Connections

Lightning Experience is the user-facing layer of the `kt:salesforce-platform` and **contrasts with** `kt:salesforce-classic`, its server-rendered predecessor.[^s1][^s2] It **depends on** the Lightning component model, today centred on `kt:lightning-web-components`, which share its browser support matrix.[^s1][^s7] The `kt:app-launcher` is **part of** its header, and record and app pages are configured with `kt:lightning-app-builder`.[^s4][^s2] Its client-side rendering is why `kt:lightning-experience-performance` is a discipline of its own.[^s1] Salesforce ships preconfigured console apps on it, the Sales Console and the Service Console (`kt:lightning-service-console`).[^s4]

## Sources

[^s1]: Trailhead, "Compare Lightning Experience to Salesforce Classic". https://trailhead.salesforce.com/content/learn/modules/lightning-experience-performance-optimization/compare-lightning-experience-to-salesforce-classic (accessed 2026-11-29)
[^s2]: Salesforce, "How to Transition to Lightning Experience" (Spring '24). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/lex.pdf (accessed 2026-11-29)
[^s3]: Trailhead, "Drive Lightning Experience Adoption". https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_enabling (accessed 2026-11-29)
[^s4]: Trailhead, "Navigate Around". https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/navigate-around (accessed 2026-11-29)
[^s5]: Trailhead, "Enhance Efficiency with Custom Lightning Apps". https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_apps (accessed 2026-11-29)
[^s6]: Trailhead, "Get Your Bearings". https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/get-your-bearings (accessed 2026-11-29)
[^s7]: Salesforce Developers, "Supported Browsers" (Lightning Web Components Developer Guide). https://developer.salesforce.com/docs/platform/lwc/guide/get-started-supported-browsers.html (accessed 2026-11-29)
