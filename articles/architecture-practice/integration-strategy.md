---
id: kt:integration-strategy
type: Concept
title: Integration Strategy
aliases: [Salesforce integration strategy, enterprise integration strategy, integration catalog, integration roadmap]
domain: architecture-practice
summary: >-
  The landscape-level plan an architect sets for how Salesforce connects to other systems: an inventory (catalog) of
  every data flow with its system of record, a review that removes redundant, insecure or outdated interfaces, default
  tool choices made with the Salesforce integration decision guides (virtualize before replicating, reuse existing
  middleware, API-led layering), shared security standards, and a governance process that keeps new integrations
  compliant.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs, kt:salesforce-governance]
related: [kt:integration-patterns, kt:api-led-connectivity, kt:point-to-point-integration, kt:system-landscape-diagrams, kt:interface-specification-document]
relations:
  - {predicate: dependsOn, object: kt:architect-decision-guides}
  - {predicate: dependsOn, object: kt:integration-security}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Get Started with Integration Decision Guides"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/decision-guides/guide/get-started-integration-decision-guides.html
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Data Integration with Salesforce (Integration Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/data-integration
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Four Steps to Build an Integration Strategy"
    publisher: Salesforce Architects
    url: https://medium.com/salesforce-architects/four-steps-to-build-an-integration-strategy-b5c21791807d
    type: official-blog
    accessed: 2026-12-31
  - id: s4
    title: "Integrate Your Systems (MuleSoft Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/mulesoft-basics/integrate-systems
    type: official-learning
    accessed: 2026-12-31
  - id: s5
    title: "Introduction to Integration"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2021/introduction-to-integration
    type: official-blog
    accessed: 2026-12-31
created: 2026-12-31
---

# Integration Strategy

An integration strategy is the set of landscape-wide decisions that governs how Salesforce exchanges data and processes with every other system: which system owns each piece of data, which tools and patterns are the defaults, which security standards every interface must meet, and how new integrations are reviewed before they reach production. Where an individual interface design picks one pattern for one flow, the strategy sets the rules that all flows follow, so the landscape doesn't decay into one-off, tightly coupled connections.[^s3][^s4] Salesforce's architect guidance frames the core choices around performance, maintainability and cost across outbound, inbound and cross-org scenarios.[^s1]

## Start with an integration catalog

A Salesforce Architects article lays out a four-step method, drawn from a city government that was connecting more than 150 departments to Salesforce while replacing a 20-year-old call-center system.[^s3]

1. **Build a catalog.** A spreadsheet is enough. Record each data element, its source and target systems and their owners, monthly volume of new and changed records, update frequency, full-copy or delta sync, trigger, integration method, security concerns and notes.[^s3]
2. **Review it.** Look for unencrypted regulated data, redundant integrations, flows that treat the wrong system as the system of record, outdated methods such as file transfer where an API would fit, and systems with no owner.[^s3]
3. **Prioritize a roadmap.** Fix security gaps first, then rank the rest by effort against records affected and update frequency.[^s3]
4. **Make it repeatable.** Keep the catalog current, update design standards, and review each new integration for compliance before it goes live.[^s3]

The article ties the payoff to less duplicate data entry and better data quality, which it also links to readiness for AI.[^s3]

## Default tool choices

The Salesforce integration decision guides cover the tool landscape (low-code, hybrid and pro-code) plus separate guides for outbound, inbound and cross-org integration, and a decision framework.[^s1] The framework weighs existing tools, data flow (timing, direction and user experience), implementation complexity, maintainability, data volume and platform limits.[^s1] The data integration guide turns these into strategy-level defaults:[^s2]

- **Avoid needless replication.** Prefer Salesforce Connect to virtualize data unless it must live in Salesforce, and let external systems call Salesforce APIs rather than receive copies.[^s2]
- **Reuse existing middleware.** Where MuleSoft or another ESB or ETL tool is already in the landscape, use it for reuse and governance.[^s2]
- **Harmonize in Data 360.** Use Data 360 (formerly Data Cloud) to harmonize data across sources.[^s2]
- **Retire aging options.** Use Outbound Messaging with caution: Salesforce still supports it but is not investing in it further.[^s2]
- **Don't build on data-load tools.** Flow alone, Data Import Wizard, Data Loader and Salesforce CLI data commands are not a primary integration approach.[^s2]

Its checklist asks about compliance and cloud or on-premises hosting, sync versus async versus batch, the source of truth, exception handling and coupling, team skills, total cost of ownership, large data volumes, and the initial bulk load.[^s2] A tool comparison table rates options such as Change Data Capture, Platform Events, External Services, Heroku Connect, MuleSoft Anypoint and native APIs on licensing, bulk support, built-in retry and debugging.[^s2]

## Layering and coupling

Trailhead contrasts tightly coupled point-to-point code, where each change can take days or weeks, with an application network of reusable APIs in three tiers: system APIs wrap back-end systems such as Salesforce and SAP, process APIs implement business processes such as orders and fulfillment, and experience APIs serve web, mobile and service channels.[^s4] A strategy that adopts this API-led model gives teams reuse and lets one system change without breaking the others.[^s4]

## Security and skills standards

The data integration guide recommends an API Only integration user license for every integration, and External Client Applications rather than connected apps or SOAP login for authentication and authorization.[^s2] A strategy should also match tools to who maintains them. Salesforce Admins groups the options as admin-friendly (MuleSoft Composer, External Objects, Flow with External Services), mixed (Platform Events, Change Data Capture, Salesforce Connect) and developer-built (Apex callouts, Pub/Sub API, MuleSoft Anypoint Platform, Heroku Connect).[^s5]

## Connections

Integration strategy is a case of `kt:solution-design-tradeoffs` and part of `kt:salesforce-governance`, used by the `kt:salesforce-architect`.[^s1][^s3] It **depends on** the `kt:architect-decision-guides` for its default tool choices and on `kt:integration-security` for its authentication and data-protection standards.[^s1][^s2] It sits above `kt:integration-patterns`, which supply the designs for individual flows, and it favors `kt:api-led-connectivity` over `kt:point-to-point-integration`.[^s4] Its catalog feeds the `kt:system-landscape-diagrams`, and each cataloged interface is detailed in an `kt:interface-specification-document`.[^s3]

## Sources

[^s1]: Salesforce Architects, "Get Started with Integration Decision Guides". https://architect.salesforce.com/docs/architect/decision-guides/guide/get-started-integration-decision-guides.html (accessed 2026-12-31)
[^s2]: Salesforce Architects, "Data Integration with Salesforce" (Integration Decision Guides). https://architect.salesforce.com/decision-guides/data-integration (accessed 2026-12-31)
[^s3]: Salesforce Architects, "Four Steps to Build an Integration Strategy" (Tom Leddy, 2023-12-15). https://medium.com/salesforce-architects/four-steps-to-build-an-integration-strategy-b5c21791807d (accessed 2026-12-31)
[^s4]: Trailhead, "Integrate Your Systems" (MuleSoft Basics). https://trailhead.salesforce.com/content/learn/modules/mulesoft-basics/integrate-systems (accessed 2026-12-31)
[^s5]: Salesforce Admins, "Introduction to Integration" (LeeAnne Rimel). https://admin.salesforce.com/blog/2021/introduction-to-integration (accessed 2026-12-31)
