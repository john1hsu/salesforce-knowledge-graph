---
id: kt:omnistudio-integration-procedures
type: Feature
title: Omnistudio Integration Procedures
aliases: [Integration Procedure, Integration Procedures, OmniStudio Integration Procedure, IP (Omnistudio)]
domain: automation
summary: >-
  Declarative, server-side Omnistudio processes that run a sequence of data actions (Data Mapper reads and
  writes, HTTP callouts, Apex Remote Actions, calculations) in one server call, returning trimmed JSON to
  Omniscripts, FlexCards, Apex, REST callers or Flow.
release: "Winter '27"
status: current
broader: [kt:omnistudio]
related: [kt:flow-builder, kt:integration-patterns, kt:platform-cache, kt:business-rules-engine]
relations:
  - {predicate: dependsOn, object: kt:omnistudio-data-mappers}
  - {predicate: dependsOn, object: kt:apex-callouts}
  - {predicate: dependsOn, object: kt:queueable-apex}
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: consumedBy, object: kt:omniscripts}
  - {predicate: consumedBy, object: kt:flexcards}
sources:
  - id: s1
    title: "Get to Know Omnistudio Integration Procedures (Omnistudio Integration Procedure Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-integration-procedure-fundamentals/get-to-know-omnistudio-integration-procedures
    type: official-learning
    accessed: 2026-12-13
  - id: s2
    title: "Configure Your Integration Procedure (Omnistudio Integration Procedure Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/es/content/learn/modules/omnistudio-integration-procedure-fundamentals/configure-your-integration-procedure
    type: official-learning
    accessed: 2026-12-13
  - id: s3
    title: "Manage Long-Running Integration Procedures (Advanced Features of Omnistudio Integration Procedures)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/advanced-features-of-omnistudio-integration-procedures/manage-long-running-integration-procedures
    type: official-learning
    accessed: 2026-12-13
  - id: s4
    title: "Get Started with OmniStudio Integration Procedures (OmniStudio Integration Procedures)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-integration-procedures/get-started-omnistudio-integration-procedures
    type: official-learning
    accessed: 2026-12-13
created: 2026-12-13
---

# Omnistudio Integration Procedures

An Integration Procedure (IP) is the server-side workhorse of Omnistudio. It is a declarative process that runs several actions in a single server call, reading, saving and reshaping data without user interaction, and it is most often used to combine Salesforce data with third-party systems.[^s1] Because the work happens on the server rather than in the browser, an IP avoids the repeated round trips that slow down a client that calls several services one by one.[^s1][^s4]

## How it works

An IP is an ordered list of elements, each of which reads or writes a shared JSON data structure. The core actions are Data Mapper Extract (read Salesforce records), Data Mapper Load (write them), HTTP Action (call a REST endpoint), Remote Action (run an Apex class method) and Response Action (decide what JSON goes back to the caller).[^s1] Other elements cover calculations and Data Mapper transforms.[^s3][^s4] Steps run one after another by default, and some can run in the background.[^s1]

The same IP can be called from Omniscripts, FlexCards, Apex classes, batch jobs, REST APIs and Salesforce Flow, so one backend definition can serve a guided form and a card at once.[^s1] Developers can build the user interface against sample data before the real backend exists, and the designer's Preview runs the procedure step by step with test input for debugging.[^s1]

Each IP is identified by its Type and Sub Type, and only one version with a given Type and Sub Type can be active at a time. Creating a new version does not affect the components that call it.[^s2] The properties panel also holds chaining settings, queueable limits, cache configuration for data that is read often but changes rarely, and test configuration; marking an IP as a test procedure lets it act as a unit test for a Data Mapper, Decision Matrix, Apex class or another IP.[^s2] Send and response JSON path and node settings trim the payload going in and out.[^s2]

## Limits and gotchas

By default every action in an IP runs inside one Apex transaction, so the normal synchronous governor limits apply to the whole procedure.[^s3] Three settings change that:[^s3]

- **Chainable**: when a step would exceed a configured limit, interim results are saved and the work continues in a new transaction.[^s3]
- **Queueable Chainable**: starts a queueable Apex job with higher limits, and overrides Chainable when both are set.[^s3]
- **Chain On Step**: always runs the next step in its own transaction, for example to avoid an uncommitted-work error when DML precedes a callout.[^s3]

The documented Chainable defaults include a 6 MB heap, 100 SOQL queries, 150 DML statements, 50,000 query rows, 10,000 DML rows and 10,000 ms of CPU; the Queueable Chainable defaults are a 12 MB heap, 200 SOQL queries and 60,000 ms of CPU.[^s3] If these limit fields are left blank, a step that breaks a governor limit simply fails the IP, and chaining itself costs time because interim results must be stored.[^s3]

Salesforce's best-practice guidance adds several naming and design rules:[^s2]

- Start the Type with a lowercase letter for Lightning Web Component compatibility, and avoid spaces and special characters in names.[^s2]
- Always end with a Response Action; a mid-procedure Response Action stops execution when its condition is true, so keep conditions mutually exclusive.[^s2]
- Use Set Values for static or calculated values, not for building objects or transforming data, and remove debug settings before production.[^s2]

## When to use it (and when not)

Choose an IP when an Omnistudio front end needs data from several sources or must write to Salesforce and an external system in one interaction; Salesforce positions IPs as faster to build and easier to maintain than equivalent Apex services.[^s4] For long-running work, the options are chaining, splitting the work into several IPs, or a queueable job, though queueing can lower overall performance.[^s2] Outside Omnistudio, record-driven automation usually belongs in Flow, which can itself call an IP when needed.[^s1]

## Connections

Integration Procedures are part of Omnistudio, alongside the Omniscripts and FlexCards that consume them.[^s1] They depend on Omnistudio Data Mappers for Salesforce reads and writes and on Apex callouts and Remote Actions for external and custom logic.[^s1] Their execution is governed by Apex governor limits, with queueable Apex as the escape hatch for heavier work.[^s3] Cache configuration relates them to platform caching, and test procedures can exercise Decision Matrices from the business rules engine.[^s2] Flow Builder is both a caller and the main alternative for automation outside Omnistudio.[^s1]

## Sources

[^s1]: Trailhead, "Get to Know Omnistudio Integration Procedures". https://trailhead.salesforce.com/content/learn/modules/omnistudio-integration-procedure-fundamentals/get-to-know-omnistudio-integration-procedures (accessed 2026-12-13)
[^s2]: Trailhead, "Configure Your Integration Procedure". https://trailhead.salesforce.com/es/content/learn/modules/omnistudio-integration-procedure-fundamentals/configure-your-integration-procedure (accessed 2026-12-13)
[^s3]: Trailhead, "Manage Long-Running Integration Procedures". https://trailhead.salesforce.com/content/learn/modules/advanced-features-of-omnistudio-integration-procedures/manage-long-running-integration-procedures (accessed 2026-12-13)
[^s4]: Trailhead, "Get Started with OmniStudio Integration Procedures". https://trailhead.salesforce.com/content/learn/modules/omnistudio-integration-procedures/get-started-omnistudio-integration-procedures (accessed 2026-12-13)
