---
id: kt:batch-vs-real-time-integration
type: Concept
title: Batch vs Real-Time Integration
aliases: [integration timing, synchronous vs asynchronous integration, real-time vs batch integration, batch versus real-time integration]
domain: integration
summary: >-
  The integration timing decision for Salesforce: whether data or process calls flow synchronously in real time
  (the caller blocks for a response), asynchronously in near real time (one-way, queue or event based), or in
  scheduled batches, a choice that drives which integration pattern and API an architect selects.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:data-integration]
related: [kt:batch-data-synchronization, kt:integration-patterns-request-reply-fire-and-forget, kt:data-virtualization, kt:remote-call-in, kt:event-driven-architecture]
relations:
  - {predicate: dependsOn, object: kt:bulk-api-2}
  - {predicate: dependsOn, object: kt:composite-api}
  - {predicate: dependsOn, object: kt:change-data-capture}
  - {predicate: governedBy, object: kt:api-request-limits}
sources:
  - id: s1
    title: "Pattern Selection Guide (Integration Patterns and Practices)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_selection_guide.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "Improve Application Integration with Layered Approach (App Integration Patterns)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-integration-patterns/app-integration-patterns-2
    type: official-learning
    accessed: 2026-12-30
  - id: s3
    title: "Introduction to Bulk API 2.0 and Bulk API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-intro.html
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Processing Large Amounts of Data with APIs (Part 1 of 2)"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/12/processing-large-amounts-of-data-with-apis-part-1-of-2
    type: official-blog
    accessed: 2026-12-30
  - id: s5
    title: "Integration Patterns and Designs Guide (App Integration Patterns)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-integration-patterns/app-integration-patterns-1
    type: official-learning
    accessed: 2026-12-30
  - id: s6
    title: "Integration Patterns Overview"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/fundamentals/integration-patterns
    type: official-docs
    accessed: 2026-12-30
created: 2026-12-30
---

# Batch vs Real-Time Integration

Timing is one of the dimensions Salesforce uses to classify and choose an integration. The Pattern Selection Guide splits every integration by type (process, data or virtual) and by timing, synchronous or asynchronous, and maps each combination to a named pattern.[^s1] Trailhead adds volume and direction alongside timing as the questions an architect answers before picking a solution. In its framing, data either flows between systems in real time, or as soon as possible, or is batched up for later delivery.[^s2]

## The three timing options

- **Synchronous (real time).** A request/response operation in which the caller blocks and gets the result back at once. Request and Reply and Data Virtualization are the synchronous patterns.[^s1][^s2]
- **Asynchronous (near real time).** A one-way, queue or message-based call: the caller sends the request and carries on without waiting. Fire and Forget, publish/subscribe and UI Update Based on Data Changes fall here.[^s1][^s2] Salesforce's architect guidance calls these one-way requests near real time, and says Change Data Capture gives external systems near-real-time changes to Salesforce records.[^s6]
- **Batch.** Asynchronous movement of large sets of records on a schedule. Batch Data Synchronization applies updates in a batch manner, and Trailhead says batch-style patterns work better for bulk data processing.[^s5][^s2]

Some patterns can be either. Trailhead lists Remote Call-In and High-Frequency Data Replication as synchronous or asynchronous depending on the solution used to build them.[^s2]

## Volume drives the API

Record count is the main reason a design moves from real time to batch. The Bulk API guide calls any data operation over 2,000 records a good candidate for Bulk API 2.0. Below that, it recommends bulkified synchronous REST calls such as Composite, or SOAP.[^s3] The Bulk APIs run in the background: you submit a job and come back later for the results. Because they are asynchronous, Salesforce does not guarantee a service level agreement for them.[^s3] A Salesforce Developers blog post makes the same point from the read side. It says REST returns at most 2,000 records per call and suits retrieving several thousand records, while tens of thousands to millions call for the Bulk APIs.[^s4] The post adds a cost: asynchronous APIs usually need more client code and some form of polling.[^s4] Trailhead likewise calls request/reply ideal for small volumes of data.[^s2]

## Trade-offs and gotchas

Synchronous calls couple the two systems: the caller waits, so a slow or unavailable endpoint slows the user or the transaction. Trailhead notes that messaging used asynchronously is loosely coupled.[^s2] Real-time designs also spend API calls and governor limits per event. Trailhead stresses that hard governor limits cannot be raised, while API call allocations can be raised by buying more licenses.[^s2] Batch designs avoid per-record traffic, but the data is only as fresh as the last run. Virtual integration avoids the timing question for reads, because it reads external data in real time without copying it.[^s1][^s5] For event-based near-real-time integration, the architect guidance recommends Pub/Sub API for new external subscribers.[^s6]

## When to choose which

Choose synchronous when a user or process needs the answer before it can continue, and volumes per call are small.[^s1][^s2] Choose asynchronous events when the sender should not wait but the receiver needs changes promptly.[^s1][^s6] Choose batch when the volume is large and some delay is acceptable, using Bulk API 2.0 once operations go past a couple of thousand records.[^s3][^s5]

## Connections

This concept is a selection dimension within `kt:integration-patterns` and `kt:data-integration`.[^s1] Its synchronous end maps to `kt:integration-patterns-request-reply-fire-and-forget` (Request and Reply) and `kt:data-virtualization`. Its batch end maps to `kt:batch-data-synchronization`, and `kt:remote-call-in` can be either.[^s1][^s2] The asynchronous middle depends on `kt:change-data-capture` and the wider `kt:event-driven-architecture`.[^s6] The volume rule ties it to `kt:bulk-api-2` and `kt:composite-api`, and every real-time call draws on `kt:api-request-limits`.[^s3][^s2]

## Sources
[^s1]: Salesforce Developers, "Pattern Selection Guide (Integration Patterns and Practices)". https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_selection_guide.htm (accessed 2026-12-30)
[^s2]: Trailhead, "Improve Application Integration with Layered Approach". https://trailhead.salesforce.com/content/learn/modules/app-integration-patterns/app-integration-patterns-2 (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Introduction to Bulk API 2.0 and Bulk API". https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-intro.html (accessed 2026-12-30)
[^s4]: Salesforce Developers Blog, "Processing Large Amounts of Data with APIs (Part 1 of 2)". https://developer.salesforce.com/blogs/2022/12/processing-large-amounts-of-data-with-apis-part-1-of-2 (accessed 2026-12-30)
[^s5]: Trailhead, "Integration Patterns and Designs Guide". https://trailhead.salesforce.com/content/learn/modules/app-integration-patterns/app-integration-patterns-1 (accessed 2026-12-30)
[^s6]: Salesforce Architects, "Integration Patterns Overview". https://architect.salesforce.com/fundamentals/integration-patterns (accessed 2026-12-30)
