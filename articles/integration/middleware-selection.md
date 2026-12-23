---
id: kt:middleware-selection
type: Concept
title: Integration Middleware Selection
aliases: [middleware selection, choosing integration middleware, integration tool selection, middleware vs point-to-point decision]
domain: integration
summary: >-
  The architect's decision of whether a Salesforce integration needs an external middleware layer (an ESB, ETL tool
  or integration platform such as MuleSoft) or can run on native platform tools, and which kind fits, judged on the
  existing landscape, data flow, volume, platform limits, maintainability and total cost of ownership.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:solution-design-tradeoffs]
related: [kt:enterprise-service-bus, kt:data-integration, kt:batch-data-synchronization, kt:data-virtualization, kt:salesforce-connect, kt:heroku-connect]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: contrastsWith, object: kt:point-to-point-integration}
  - {predicate: dependsOn, object: kt:total-cost-of-ownership}
  - {predicate: integratesWith, object: kt:mulesoft-anypoint-platform}
sources:
  - id: s1
    title: "Middleware Terms and Definitions (Integration Patterns and Practices)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_middleware_definitions.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Get Started with Integration Decision Guides"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/decision-guides/guide/get-started-integration-decision-guides.html
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Data Integration with Salesforce (Decision Guide)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/data-integration
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Pattern Selection Guide (Integration Patterns and Practices)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_selection_guide.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Integration Architecture for the Salesforce Platform"
    publisher: Salesforce Developers Blog (Greg Cook, 2014)
    url: https://developer.salesforce.com/blogs/developer-relations/2014/11/salesforce-integration-architecture
    type: official-blog
    accessed: 2026-12-23
created: 2026-12-23
---

# Integration Middleware Selection

Integration middleware selection is the design decision of whether an integration with Salesforce should pass through an external layer — an enterprise service bus (ESB), an extract-transform-load (ETL) tool, or an integration platform such as MuleSoft Anypoint — or run directly on native platform tools such as the APIs, Platform Events, Change Data Capture, External Services or Salesforce Connect. Salesforce's pattern selection guide notes that whether a pattern needs external middleware depends on which of its aspects apply.[^s4] Salesforce's integration decision guides frame the choice as balancing performance, maintainability and cost.[^s2]

## What middleware does that Salesforce does not

The strongest argument for middleware comes from capabilities the platform lacks. Salesforce's middleware glossary states that the platform does not convert protocols natively, so the middleware or the endpoint must do it.[^s1] Its only built-in queuing is the explicit queue behind outbound messaging, so durable queuing and buffering need middleware.[^s1] Salesforce cannot take part in distributed transactions, so rolling back work across several systems belongs in the middleware layer.[^s1] For orchestration, the guide recommends putting all complex orchestrations in middleware because of Salesforce timeouts and governor limits.[^s1] Transformation and routing can be written in Apex, but Salesforce advises against it for maintenance and performance reasons.[^s1] Event handling is the exception: middleware can own publish/subscribe, but Platform Events can also cover it on the platform.[^s1]

## Decision factors

The Salesforce Architects data integration decision guide lists the factors to weigh:[^s3]

- **Existing landscape** — whether an ESB or ETL tool is already licensed and governed; the guide recommends reusing it.[^s3]
- **Data flow** — synchronous or asynchronous timing, batch or schedule, the source of truth, exception handling and coupling.[^s3]
- **Implementation effort and team skills**, plus maintainability and total cost of ownership over time.[^s3]
- **Data volume and platform limits** — large data volumes, bulk loads and complex transformations push work off the platform.[^s3]

The same guide first asks whether data needs to move at all: it advises avoiding unnecessary replication and preferring virtualization through Salesforce Connect unless the data must live in Salesforce.[^s3] The decision guides also ask architects to weigh the tool landscape and implementation complexity together, rather than choosing a product first.[^s2]

## Choosing between kinds of middleware

The guide positions MuleSoft Anypoint for a single enterprise-grade unified solution, for replacing a legacy point-to-point estate, or when API management is needed; it requires an extra license and is sized in vCores.[^s3] More broadly, Salesforce recommends MuleSoft or another ESB or ETL solution when one is already part of the landscape, for reuse and governance.[^s3] A 2014 Salesforce Developers blog on reference architecture argued that most enterprises need both batch and service-based styles, so several kinds of middleware often coexist: an ESB for real-time mediation and orchestration, and an ETL tool using the Bulk API for batch data movement, which the author called often the cheapest and fastest option.[^s5] The same post cautioned that routing all cloud-to-cloud traffic through an on-premises ESB can be costly, and that highly resilient ESBs carry very high costs.[^s5]

## Gotchas

Some tools are not a base for an integration strategy. The decision guide says Data Loader, Salesforce CLI and Dataloader.io are not recommended for that role, and Flow and Lightning Web Components are not standalone integration tools.[^s3] Outbound messaging is a weak queue substitute: Salesforce plans no further investment in it, and it retries for up to 24 hours before dropping messages.[^s3] The guide also recommends an API-only integration user and External Client Apps for authentication, whatever middleware is chosen.[^s3] Putting retries, error handling and transformation in Apex instead of middleware was discouraged in the 2014 reference design.[^s5]

## Connections

Middleware selection sits beneath **Integration Patterns** (`kt:integration-patterns`), because the pattern chosen — request-reply, fire-and-forget, batch sync, call-in or virtualization — sets what the middleware must do,[^s4] and beneath **Solution Design Trade-offs** (`kt:solution-design-tradeoffs`) as a cost-versus-capability decision.[^s2] It contrasts with **Point-to-Point Integration** (`kt:point-to-point-integration`), the estate MuleSoft is often brought in to replace,[^s3] and depends on **Total Cost of Ownership** (`kt:total-cost-of-ownership`), one of the guide's named factors.[^s3] The **Enterprise Service Bus** (`kt:enterprise-service-bus`) and **MuleSoft Anypoint Platform** (`kt:mulesoft-anypoint-platform`) are the main middleware options, while **Salesforce Connect**, **Data Virtualization**, **Heroku Connect**, **Data Integration** and **Batch Data Synchronization** are the native or pattern-level alternatives weighed against them.[^s3] The decision is made by the **Salesforce Architect** (`kt:salesforce-architect`).[^s2]

## Sources

[^s1]: Salesforce Developers, "Middleware Terms and Definitions". https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_middleware_definitions.htm (accessed 2026-12-23)
[^s2]: Salesforce Architects, "Get Started with Integration Decision Guides". https://architect.salesforce.com/docs/architect/decision-guides/guide/get-started-integration-decision-guides.html (accessed 2026-12-23)
[^s3]: Salesforce Architects, "Data Integration with Salesforce (Decision Guide)". https://architect.salesforce.com/decision-guides/data-integration (accessed 2026-12-23)
[^s4]: Salesforce Developers, "Pattern Selection Guide". https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_selection_guide.htm (accessed 2026-12-23)
[^s5]: Greg Cook, "Integration Architecture for the Salesforce Platform", Salesforce Developers Blog, 2014. https://developer.salesforce.com/blogs/developer-relations/2014/11/salesforce-integration-architecture (accessed 2026-12-23)
