---
id: kt:asynchronous-processing-architecture
type: Concept
title: Asynchronous Processing Architecture
aliases: [Asynchronous Processing on the Lightning Platform, async processing decision guide, async architecture on Salesforce, Salesforce message queue framework]
domain: platform-architecture
summary: >-
  How the Salesforce platform queues and runs background work (async Apex, flow paths, platform events, Bulk API)
  through a shared, fairly allocated message queue with no start-time SLA, and how architects choose and combine
  async mechanisms within its limits.
release: "Winter '27"
status: concept
broader: [kt:multitenancy, kt:architect-decision-guides]
related: [kt:asynchronous-apex, kt:queueable-apex, kt:batch-apex, kt:scheduled-paths]
relations:
  - {predicate: governedBy, object: kt:daily-asynchronous-apex-execution-limit}
  - {predicate: queriedWith, object: kt:orglimits-class}
sources:
  - id: s1
    title: "Asynchronous Processing on the Lightning Platform"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/fundamentals/guide/async-fundamentals
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Asynchronous Processing on the Lightning Platform Decision Guide"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/async-processing
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "Asynchronous Apex (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_async_overview.htm
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "Design a Resilient Async Architecture That Scales With Demand"
    publisher: Salesforce Architecture Blog
    url: https://www.salesforce.com/blog/resilient-async-architecture/
    type: official-blog
    accessed: 2026-12-14
  - id: s5
    title: "Step-Based Async Framework"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/fundamentals/guide/step-based-async-framework
    type: official-docs
    accessed: 2026-12-14
created: 2026-12-14
---

# Asynchronous Processing Architecture

Asynchronous processing architecture is the set of platform mechanics and design choices behind work that Salesforce runs in the background rather than inside the user's request. Moving work out of the synchronous transaction lets it run under higher per-context limits and in its own threads, which is how the platform scales long-running or high-volume jobs.[^s1] The trade-off is timing: Salesforce's architects state plainly that "asynchronous patterns have no SLA", so start and finish times can vary.[^s1][^s2]

## How the platform runs async work

Future, Queueable, Batch and Scheduled Apex all run on shared infrastructure built around a message queuing framework, which protects tenants with two mechanisms.[^s1] **Flow control** inspects the head of the queue before adding entries; if most entries already belong to one org whose work is occupying worker threads, new entries go to the back of the queue. This mostly affects Batch Apex and the Bulk API.[^s1] **Fair usage** gives each org a tiered share of threads per message type and trims an org's threads when it dominates a type while others wait.[^s1] The Apex guide describes the same behaviour from the developer's side: queued work runs when system resources become available.[^s3]

Not every async mechanism uses that queue. Scheduled Apex is scheduled asynchronously but runs with synchronous limits; platform event triggers run in a synchronous context, one thread per trigger, dispatched with no SLA; and legacy outbound messages are sent by a separate scheduled process.[^s1] "Async" on the client also does not guarantee server-side parallelism, so architects should confirm a design is asynchronous end to end.[^s1]

## Choosing a mechanism

The Salesforce decision guide weighs three factors: the skills available to build and maintain the solution, the type of platform limit each option draws on, and the latency the use case can tolerate.[^s2] Its first-choice mappings include:[^s2]

- Batch Apex for high-volume batch work such as data cleansing and nightly roll-ups.[^s2]
- Queueable Apex chaining for cascading updates through an object graph.[^s2]
- A flow scheduled path for record-specific timing, such as an action three days before a close date.[^s2]
- Apex continuations to call several slow external services in parallel from a synchronous page.[^s2]
- The Bulk API for data migration, and platform events or Change Data Capture for fire-and-forget notifications.[^s2]

Salesforce recommends Queueable Apex over future methods, since it covers the same use cases and adds job IDs, complex types and chaining.[^s3] The Step-Based Async Framework from Salesforce's architects goes further, treating chained Queueable jobs with finalizers and Apex cursors as the default and discouraging `@future`.[^s5]

## Limits and gotchas

As documented for Winter '27, only five Batch Apex jobs can be active at once, and the flex queue holds up to 100 more.[^s3] The org-wide daily allowance of async Apex executions is 250,000 or 200 times the applicable user licenses, whichever is greater; outbound callouts count toward it, and exceeding it makes async jobs and their callouts fail.[^s1] Scheduled Apex allows 100 scheduled jobs at one time, and a delayed Queueable can wait at most 10 minutes without consuming one of those slots.[^s1]

Common anti-patterns include enqueuing several async jobs per synchronous action, which causes row-lock contention, and enqueuing jobs from every high-volume user or API action.[^s1] Scheduling jobs or starting batches from triggers without guarding the limits fails on bulk loads and mass edits.[^s1] Batch jobs with very small scopes trip flow control, and a batch running during downtime is rolled back and restarted, so its callouts must be idempotent.[^s1] Async work is also the wrong tool when a user or dependent process needs a timely answer.[^s1]

## Designing for resilience

A 2026 Salesforce architecture post describes an async framework with three parts: a decision guide, a centralized limits monitor and per-process routing rules.[^s4] A periodic batch job records remaining capacity, so individual transactions need not query `OrgLimits`. Each high-volume process then has a primary path, an alternate path such as falling back from platform events to Queueable, and a log-and-recover path for when neither is available.[^s4] The step-based framework adds independent, restartable steps whose finalizers log every failure.[^s5]

## Connections

This topic is a consequence of **multitenancy**: flow control and fair usage exist so one org cannot starve others on shared threads.[^s1] It belongs with the **Architect Decision Guides**, one of which covers async processing directly.[^s2] It is **governed by** the **daily asynchronous Apex execution limit**, whose remaining capacity is **queried with** the **OrgLimits class**.[^s1][^s4] The main building blocks are **asynchronous Apex**, especially **Queueable Apex** and **Batch Apex**, and declarative **scheduled paths** in flows.[^s2][^s3]

## Sources

[^s1]: Salesforce Architects, "Asynchronous Processing on the Lightning Platform". https://architect.salesforce.com/docs/architect/fundamentals/guide/async-fundamentals (accessed 2026-12-14)
[^s2]: Salesforce Architects, "Asynchronous Processing on the Lightning Platform Decision Guide". https://architect.salesforce.com/decision-guides/async-processing (accessed 2026-12-14)
[^s3]: Salesforce Developers, "Asynchronous Apex (Apex Developer Guide)" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_async_overview.htm (accessed 2026-12-14)
[^s4]: Marlene Guerra-Reeve, "Design a Resilient Async Architecture That Scales With Demand", Salesforce Architecture Blog (August 2026). https://www.salesforce.com/blog/resilient-async-architecture/ (accessed 2026-12-14)
[^s5]: James Simone, "Step-Based Async Framework", Salesforce Architects. https://architect.salesforce.com/docs/architect/fundamentals/guide/step-based-async-framework (accessed 2026-12-14)
