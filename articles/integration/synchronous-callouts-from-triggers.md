---
id: kt:synchronous-callouts-from-triggers
type: AntiPattern
title: Synchronous Callouts from Triggers
aliases: [callout from trigger, callouts from Apex triggers, trigger callout anti-pattern, "Callout from triggers are currently not supported"]
domain: integration
summary: >-
  The anti-pattern of trying to call an external system directly and synchronously from an Apex trigger, which the
  platform does not allow; the callout must be moved to asynchronous Apex (Queueable or future) or replaced by an
  event-driven, fire-and-forget design.
release: "Winter '27"
status: current
broader: [kt:apex-callouts, kt:integration-patterns]
related: [kt:apex-triggers, kt:future-methods, kt:queueable-apex, kt:integration-patterns-request-reply-fire-and-forget, kt:platform-events, kt:transaction-finalizers]
relations:
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: dependsOn, object: kt:order-of-execution}
  - {predicate: contrastsWith, object: kt:outbound-messaging}
sources:
  - id: s1
    title: "Future Methods for Asynchronous Processing (Asynchronous Apex)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/asynchronous_apex/async_apex_future_methods
    type: official-learning
    accessed: 2026-12-21
  - id: s2
    title: "Improve Apex REST Callouts Techniques (Apex Integration Services)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apex_integration_services/apex_integration_rest_callouts
    type: official-learning
    accessed: 2026-12-21
  - id: s3
    title: "Apex Developer Guide: Callout Limits and Limitations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "Apex Developer Guide: Queueable Apex"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_queueing_jobs.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "Apex Reference: Future Annotation"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_future.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s6
    title: "Integration Patterns (Salesforce Architects Fundamentals)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/fundamentals/integration-patterns
    type: official-docs
    accessed: 2026-12-21
created: 2026-12-21
---

# Synchronous Callouts from Triggers

A synchronous callout from a trigger is the attempt to call an external web service directly inside an Apex trigger and wait for the answer before the save completes. Salesforce does not allow it: a callout made from a trigger must not block the trigger while it waits for a response, so the code that calls out has to run in a separate, asynchronous transaction.[^s2] Trailhead states the rule plainly: callouts from a trigger, or after DML, need a future method or the Queueable interface.[^s1] The anti-pattern usually shows up as a "callout from triggers are currently not supported" error, or as a design that assumes the remote system has confirmed a change before the record is committed.

## Why the platform blocks it

A trigger runs inside the record-save transaction, and that transaction already has uncommitted work. The Apex Developer Guide says a callout cannot be made while operations are pending in the same transaction, including DML, queued future or batch jobs, scheduled Apex and email sends; callouts are only allowed before such work.[^s3] Every trigger fires after DML has started, so the rule rules out an inline callout. Blocking would also tie up the save for as long as the remote system takes: a single callout can wait up to 120,000 milliseconds, and all callouts in a transaction together are capped at 120 seconds.[^s3]

The Salesforce Architects integration guidance rates an Apex trigger performing callouts as a suboptimal fit for request-and-reply integration, because every call from the trigger context must run asynchronously from the initiating event.[^s6] It points such work toward the Remote Process Invocation—Fire and Forget pattern instead.[^s6]

## The usual fixes

- **Queueable Apex.** A Queueable class that implements `Database.AllowsCallouts` can make callouts and is the option Salesforce recommends over future methods.[^s4][^s5]
- **Future methods.** A static method annotated `@future(callout=true)` can call out, but it only accepts primitive parameters, so pass record IDs and requery.[^s5][^s1]
- **Platform events.** The trigger, or a flow, publishes an event and a subscriber or middleware makes the call, decoupling the save from the remote system.[^s6]

Queueable jobs have practical advantages for this job. `System.enqueueJob` returns the ID of an `AsyncApexJob` record that can be monitored, the class can hold sObjects or custom types as member variables, and a transaction finalizer can be attached to plan recovery when the job fails.[^s4] If the triggering transaction rolls back, queued Queueable jobs are not processed, so no callout fires for a save that never committed.[^s4] By contrast, future methods are not guaranteed to run in the order they were called, and two may run at once and contend for record locks.[^s1][^s5]

## Limits and gotchas

- **Bulk saves.** Test that a trigger enqueuing async callouts handles a collection of 200 records, rather than one job per record.[^s1]
- **Async volume.** Each future call adds a request to the async queue, and 2,000 or more queued requests can be delayed by flow control.[^s1]
- **Per-invocation caps.** Trailhead limits future calls to 50 per Apex invocation; up to 50 Queueable jobs can be enqueued per transaction, but only one from an asynchronous one.[^s1][^s4]
- **Callout count.** One Apex transaction can make at most 100 callouts, so bundle related calls in one async job.[^s3][^s1]
- **No chaining from future.** A future method cannot call another future method, so guard trigger code with `System.isFuture()`.[^s1]
- **Testing.** Test methods do not support real callouts; use `Test.setMock` with an `HttpCalloutMock` or `StaticResourceCalloutMock`.[^s2]

Moving the callout to async Apex also moves error handling: the save has already committed, so failures must be logged, retried or compensated by the job or by middleware. The Architects guidance recommends keeping complex cross-system orchestration in middleware to stay clear of timeout and governor limits, and making remote calls idempotent with unique message IDs.[^s6]

## Connections

- **Broader:** a special case of `kt:apex-callouts` and of choosing among `kt:integration-patterns`.[^s6]
- **Fixes:** `kt:queueable-apex` (preferred) and `kt:future-methods` run the callout after the save; `kt:transaction-finalizers` add failure recovery; `kt:platform-events` decouple the trigger from the remote call, as in `kt:integration-patterns-request-reply-fire-and-forget`.[^s4][^s6]
- **Context:** the problem arises in `kt:apex-triggers`, whose position in the `kt:order-of-execution` means DML is always pending, and the workarounds are bounded by `kt:governor-limits`.[^s3]
- **Contrast:** `kt:outbound-messaging` is a declarative, no-code route for one-way notifications, which the Architects guide now lists as legacy.[^s6]

## Sources
[^s1]: Trailhead, "Future Methods for Asynchronous Processing (Asynchronous Apex)". https://trailhead.salesforce.com/content/learn/modules/asynchronous_apex/async_apex_future_methods (accessed 2026-12-21)
[^s2]: Trailhead, "Improve Apex REST Callouts Techniques (Apex Integration Services)". https://trailhead.salesforce.com/content/learn/modules/apex_integration_services/apex_integration_rest_callouts (accessed 2026-12-21)
[^s3]: Salesforce Developers, "Apex Developer Guide: Callout Limits and Limitations". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm (accessed 2026-12-21)
[^s4]: Salesforce Developers, "Apex Developer Guide: Queueable Apex". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_queueing_jobs.htm (accessed 2026-12-21)
[^s5]: Salesforce Developers, "Apex Reference: Future Annotation". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_future.htm (accessed 2026-12-21)
[^s6]: Salesforce Architects, "Integration Patterns". https://architect.salesforce.com/fundamentals/integration-patterns (accessed 2026-12-21)
