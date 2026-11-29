---
id: kt:batch-apex-error-event
type: StandardObject
title: BatchApexErrorEvent
aliases: [Database.RaisesPlatformEvents, batch Apex error event, /event/BatchApexErrorEvent]
domain: development
summary: >-
  A standard platform event that the Salesforce Platform publishes when a Batch Apex job implementing
  Database.RaisesPlatformEvents hits an unhandled exception, carrying the job ID, phase, failed record scope and
  exception details so subscribers can log, flag or retry the failure.
release: "Winter '27"
status: current
broader: [kt:platform-events, kt:batch-apex]
related: [kt:apex-triggers, kt:platform-event-triggered-flow, kt:apex-testing, kt:limit-exception, kt:event-monitoring]
relations:
  - {predicate: partOf, object: kt:batch-apex}
  - {predicate: alternativeTo, object: kt:transaction-finalizers}
  - {predicate: governedBy, object: kt:platform-event-allocations}
  - {predicate: queriedWith, object: kt:pub-sub-api}
  - {predicate: consumedBy, object: kt:platform-event-triggered-flow}
sources:
  - id: s1
    title: "Apex Developer Guide: Firing Platform Events from Batch Apex"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_batch_platformevents.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Platform Events Developer Guide: BatchApexErrorEvent"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_batchapexerrorevent.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Platform Events Developer Guide: Deliver Test Event Messages"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_test_deliver.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "Building a Batch Retry Framework With BatchApexErrorEvent"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2019/01/building-a-batch-retry-framework-with-batchapexerrorevent
    type: official-blog
    accessed: 2026-11-29
  - id: s5
    title: "The Salesforce Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-11-29
created: 2026-11-29
---

# BatchApexErrorEvent

`BatchApexErrorEvent` is a standard platform event, available from API version 44.0, that reports errors raised while a Batch Apex class runs.[^s2] A batch class opts in by adding the marker interface `Database.RaisesPlatformEvents` to its declaration alongside `Database.Batchable`. From then on, an unhandled exception in `start`, `execute` or `finish` causes the platform to publish an event describing the failure.[^s1] It gives batch jobs a durable, subscribable failure signal instead of relying on someone reading the Apex Jobs page or a failure email.

## How it works

The event fires for ordinary unhandled exceptions and, importantly, for failures that Apex code cannot catch. The Apex Developer Guide states that internal platform errors and uncatchable exceptions such as `LimitException` from exceeded governor limits also produce the event.[^s1] That is the main reason to use it: a `try/catch` inside `execute` cannot record a limit breach, but a subscriber to this event can.[^s1]

Only the platform publishes the event; neither Apex nor the API can fire one. It is delivered on the channel `/event/BatchApexErrorEvent`, and users with the Customize Application permission can read it.[^s2] Its fields describe the failure:[^s2]

- `AsyncApexJobId` points to the `AsyncApexJob` record, and `RequestId` identifies the job for correlation with event-monitoring logs.[^s2]
- `Phase` is `START`, `EXECUTE` or `FINISH`, telling the handler which method failed.[^s2]
- `JobScope` holds the record IDs of the failed chunk when raised from `execute`, up to 40,000 characters; `DoesExceedJobScopeMaxLength` flags truncation.[^s2]
- `ExceptionType`, `Message` and `StackTrace` describe the error; message and stack trace are capped at 5,000 characters, and internal errors appear as `System.UnexpectedException`.[^s2]
- `ReplayId` and `EventUuid` (API 52.0 and later) support replay and de-duplication like other platform events.[^s2]

Subscribers can be Apex triggers, flows, processes, Pub/Sub API clients and Streaming API (CometD) clients.[^s2] The guide's sample is an `after insert` trigger on the event that looks up the job's Apex class through `AsyncApexJob`, splits `JobScope` on commas into IDs, and marks those records as failed for later reprocessing.[^s1]

## Retry patterns

Salesforce's guide leaves retry logic to the subscriber.[^s1] Andrew Fawcett's retry-framework post on the Salesforce Developers Blog shows one design. A trigger stores each event as a failure log record and links it to the affected records. A "Retry" action then runs a generic batch job that calls the original class's `execute` method again over the logged scopes, so retries keep batch-sized limits and the same error handling.[^s4] The post was written while the event was in beta, so treat its code as a design reference rather than current sample code.[^s4]

## Testing

In a test, run `Database.executeBatch` between `Test.startTest()` and `Test.stopTest()`. `stopTest()` runs the job, and a following `Test.getEventBus().deliver()` delivers the resulting error event to its subscribers.[^s1][^s3] Unlike events published from Queueable or future methods, which `stopTest()` delivers on its own, the batch case calls `deliver()` explicitly.[^s3] If the trigger itself publishes more events, each extra step needs another `deliver()` call.[^s3]

## Limits and gotchas

- The event is subject to platform event delivery allocations, like other high-volume events.[^s2]
- `JobScope` is only a list of IDs, and for a custom iterator it is the `toString()` of the scope objects, so handlers should requery records rather than trust stale data.[^s2][^s4]
- Fawcett notes that handlers run as the Automated Process user, not the user who started the job, which affects audit fields and sharing.[^s4]
- Retrying a `Database.Stateful` job is hard because the state from earlier chunks is not in the event.[^s4]
- Winter '27 adds `Database.RaisesPlatformEvents` to the `sf template generate apex class --template Batchable` output, making the opt-in the default for new batch classes.[^s5]

## When to use it (and when not)

Use it for any production batch job where silent chunk failures matter, especially jobs that can breach governor limits, since those failures escape in-code exception handling.[^s1] It suits asynchronous follow-up such as logging, flagging records or queuing a retry, because subscribers run separately from the failed transaction.[^s1][^s4] For Queueable jobs, the graph's Transaction Finalizers node covers the equivalent failure hook. A plain `try/catch` remains the better tool for expected, recoverable errors inside a chunk.[^s1]

## Connections

BatchApexErrorEvent is **part of** **Batch Apex** and an instance of the **platform events** model, its two broader nodes.[^s1][^s2] It is consumed by **Apex triggers** and **platform event-triggered flows**, and external clients can read it with the **Pub/Sub API**.[^s2] Delivery is **governed by** **platform event allocations**.[^s2] It is an **alternative to** **Transaction Finalizers**: it is the failure hook for Batch Apex, while finalizers serve Queueable Apex.[^s1] It relates to **LimitException**, because it reports limit breaches that code cannot catch, to **Apex testing** through `Test.getEventBus().deliver()`, and to **event monitoring** through `RequestId`.[^s1][^s2][^s3]

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide: Firing Platform Events from Batch Apex". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_batch_platformevents.htm (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Platform Events Developer Guide: BatchApexErrorEvent". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_batchapexerrorevent.htm (accessed 2026-11-29)
[^s3]: Salesforce Developers, "Platform Events Developer Guide: Deliver Test Event Messages". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_test_deliver.htm (accessed 2026-11-29)
[^s4]: Andrew Fawcett, Salesforce Developers Blog, "Building a Batch Retry Framework With BatchApexErrorEvent" (2019-01-08). https://developer.salesforce.com/blogs/2019/01/building-a-batch-retry-framework-with-batchapexerrorevent (accessed 2026-11-29)
[^s5]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Winter '27 Release" (2026-10-05). https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-11-29)
