---
id: kt:dynamic-revenue-orchestrator
type: Feature
title: Dynamic Revenue Orchestrator
aliases: [DRO, Revenue Cloud order orchestration, order decomposition and orchestration, Agentforce Revenue Management order orchestration]
domain: clouds-and-products
summary: >-
  The order-to-cash fulfillment engine of Agentforce Revenue Management. It decomposes a submitted order into
  technical fulfillment lines and generates an orchestration plan of steps (auto tasks, callouts, manual tasks,
  milestones, pauses) with dependencies, SLA jeopardy tracking and fallout handling.
release: "Winter '27"
status: current
broader: [kt:revenue-cloud]
related: [kt:orders, kt:quotes-and-quote-line-items, kt:queues]
relations:
  - {predicate: dependsOn, object: kt:product-catalog-management}
  - {predicate: configuredVia, object: kt:autolaunched-flow}
  - {predicate: contrastsWith, object: kt:flow-orchestrator}
sources:
  - id: s1
    title: "Explore Order Orchestration (Dynamic Revenue Orchestrator Foundations)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/dynamic-revenue-orchestrator-foundations/explore-order-orchestration
    type: official-learning
    accessed: 2026-12-18
  - id: s2
    title: "Discover Order Decomposition (Dynamic Revenue Orchestrator Foundations)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/dynamic-revenue-orchestrator-foundations/discover-order-decomposition
    type: official-learning
    accessed: 2026-12-18
  - id: s3
    title: "Define an Order Decomposition (Complex Order Decomposition and Orchestration with Revenue Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/complex-order-decomposition-and-orchestration-with-revenue-cloud/define-an-order-decomposition
    type: official-learning
    accessed: 2026-12-18
  - id: s4
    title: "Configure and Execute a Simple Order Orchestration (Simple Order Orchestration with Revenue Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/simple-order-orchestration-with-revenue-cloud/configure-and-execute-a-simple-order-orchestration
    type: official-learning
    accessed: 2026-12-18
  - id: s5
    title: "Define Dependencies and Fulfillment Scenarios (Complex Order Decomposition and Orchestration with Revenue Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/complex-order-decomposition-and-orchestration-with-revenue-cloud/define-dependencies-and-fulfillment-scenarios
    type: official-learning
    accessed: 2026-12-18
  - id: s6
    title: "Dynamic Revenue Orchestrator (DRO): Fulfillment Data Model"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/data-models/guide/dro-fulfillment.html
    type: official-docs
    accessed: 2026-12-18
created: 2026-12-18
---

# Dynamic Revenue Orchestrator

**Dynamic Revenue Orchestrator (DRO)** is the order fulfillment engine in Agentforce Revenue Management (formerly Revenue Cloud). After an order is submitted, DRO automates and sequences every fulfillment step, from inventory checks through shipping and billing, and shows service reps where the order stands.[^s1] It works in two stages: **decomposition**, which turns the commercial order into technical fulfillment requests (often called suborders), and **orchestration**, which builds and runs a plan of steps for those requests.[^s1][^s2] Simple orders can skip decomposition and go straight to orchestration.[^s1]

## Decomposition

Decomposition separates **commercial products**, which customers see in the catalog (a laptop bundle, say), from **technical products**, which they never see (laptop assembly, license activation).[^s2] Technical products are Product records with the Technical record type and a **decomposition scope** of Bundle, Order Line Item or Account. The scope sets how many technical instances the system creates for an order.[^s3]

**Product Fulfillment Decomposition Rules** map a source product or product classification to a destination technical product, including matching fields and attributes.[^s2] A rule can carry **execution rules**, conditions evaluated on order submission; for example, a warranty decomposes into a subscription-management product only when an annual-subscription attribute is true.[^s3] The output is fulfillment orders and fulfillment line items.[^s2] Because many commercial products can decompose to the same technical product, one fulfillment plan can serve a whole family of similar products, which keeps catalog maintenance down and decouples the front office from back-office systems.[^s2]

## Orchestration

Designers build orchestration in the **Fulfillment Workspace**. A workspace holds **step groups**, usually one swimlane per fulfillment system such as inventory, shipping or billing, and each group holds **fulfillment step definitions**.[^s1][^s4] Each step definition has a type, a scope and a run-as user with the permissions the step needs.[^s1] The five step types are:[^s1]

- **Auto Task**: runs a Salesforce flow to process the step.[^s1][^s4]
- **Callout**: calls a third-party system.[^s1]
- **Manual Task**: needs user input or data enrichment; a fulfillment operator marks it complete.[^s1]
- **Milestone**: a marker that tracks dependencies or a group of activities.[^s1]
- **Pause**: holds the plan until an outside task, such as a work order, finishes.[^s1]

Step scope controls how many step instances are created: once per plan (the default), once per bundle, or once per line item.[^s1][^s4] **Fulfillment step dependency definitions** make one step wait for another, within a swimlane or across swimlanes; a cross-lane example makes invoicing and subscription activation wait until warranty activation finishes.[^s5] **Product fulfillment scenarios** tell DRO which step definitions to include when a given product, commercial or technical, appears on an order.[^s5]

At run time, an order must be activated and then submitted to become eligible for orchestration. The order page then links to the generated orchestration plan, and assets for the fulfilled products appear on the account afterward.[^s4] The fulfillment data model covers Fulfillment Order, Fulfillment Order Line Item, Fulfillment Plan, Fulfillment Step, Fulfillment Step Dependency, Fulfillment Asset and related objects, alongside Order, Order Item, Asset and Product2.[^s6]

## SLAs, jeopardy and fallout

Each step can have an **estimated duration**, which serves as its SLA, and a **jeopardy threshold** that warns users before it is missed. With a 24-hour duration and a 1-hour threshold, a step is flagged in jeopardy if it is still open after 23 hours.[^s1] For failures (fallout), a step can retry a set number of times and then move to a queue where an operator fixes and retries it. An operator can also mark a step complete by hand, for example after creating a bill manually while the billing system is down.[^s1] The plan view shows every step's state, its dependencies and its SLA status in real time.[^s1]

## Gotchas

- If creating an execution rule fails, Trailhead advises turning the DRO toggle off and on in Dynamic Revenue Orchestrator Settings to reinitialize its rule library.[^s3]
- An order is not eligible for orchestration until it is activated; activate it before you submit it.[^s4]
- Plan scope creates one step per plan; choose Bundle or Line Item scope only when each bundle or line needs its own step.[^s4]

## Connections

DRO is part of `kt:revenue-cloud` (Agentforce Revenue Management), its **broader** node, where it covers the order-to-cash stage after quoting.[^s1] It **depends on** `kt:product-catalog-management`, because decomposition rules map catalog products and classifications to technical products.[^s2][^s3] Orders reach it from `kt:quotes-and-quote-line-items` and are recorded in `kt:orders`.[^s4][^s6] Auto Task steps are **configured via** flows such as `kt:autolaunched-flow`.[^s1][^s4] Fallout steps land in `kt:queues` for operators to handle.[^s1] It **contrasts with** the general-purpose `kt:flow-orchestrator`: a DRO plan is generated per order from decomposition output and product fulfillment scenarios, not designed as one fixed process.[^s1][^s5]

## Sources
[^s1]: Trailhead, "Explore Order Orchestration". https://trailhead.salesforce.com/content/learn/modules/dynamic-revenue-orchestrator-foundations/explore-order-orchestration (accessed 2026-12-18)
[^s2]: Trailhead, "Discover Order Decomposition". https://trailhead.salesforce.com/content/learn/modules/dynamic-revenue-orchestrator-foundations/discover-order-decomposition (accessed 2026-12-18)
[^s3]: Trailhead, "Define an Order Decomposition". https://trailhead.salesforce.com/content/learn/modules/complex-order-decomposition-and-orchestration-with-revenue-cloud/define-an-order-decomposition (accessed 2026-12-18)
[^s4]: Trailhead, "Configure and Execute a Simple Order Orchestration". https://trailhead.salesforce.com/content/learn/modules/simple-order-orchestration-with-revenue-cloud/configure-and-execute-a-simple-order-orchestration (accessed 2026-12-18)
[^s5]: Trailhead, "Define Dependencies and Fulfillment Scenarios". https://trailhead.salesforce.com/content/learn/modules/complex-order-decomposition-and-orchestration-with-revenue-cloud/define-dependencies-and-fulfillment-scenarios (accessed 2026-12-18)
[^s6]: Salesforce Developers, "Dynamic Revenue Orchestrator (DRO): Fulfillment Data Model". https://developer.salesforce.com/docs/platform/data-models/guide/dro-fulfillment.html (accessed 2026-12-18)
