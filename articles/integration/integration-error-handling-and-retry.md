---
id: kt:integration-error-handling-and-retry
type: Pattern
title: Integration Error Handling and Retry
aliases: [integration retry pattern, integration error recovery, retry and recovery for Salesforce integrations]
domain: integration
summary: >-
  The design practice of deciding, for each Salesforce integration, which side detects a failure, whether and how
  often the operation is retried, and how retries are made safe, using caller-managed retries, idempotent upserts,
  platform event trigger retries and middleware recovery.
release: "Winter '27"
status: concept
exam_checked: 2026-12-31
broader: [kt:integration-patterns]
related: [kt:idempotent-integration-design, kt:event-retention-and-replay, kt:platform-events, kt:mulesoft-anypoint-platform, kt:flow-fault-handling]
relations:
  - {predicate: dependsOn, object: kt:idempotent-integration-design}
  - {predicate: implements, object: kt:event-driven-architecture}
  - {predicate: integratesWith, object: kt:platform-events}
  - {predicate: mitigates, object: kt:limit-exception}
  - {predicate: coveredBy, object: kt:integration-architect-certification}
sources:
  - id: s1
    title: "Retry Event Triggers with EventBus.RetryableException (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_apex_refire.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "Comparing setResumeCheckpoint() and EventBus.RetryableException (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_compare_checkpoint_retryable.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Integration Patterns (Salesforce Architects)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/fundamentals/integration-patterns
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Implementing Idempotent Operations with Salesforce"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2013/01/implementing-idempotent-operations-with-salesforce
    type: official-blog
    accessed: 2026-12-22
  - id: s5
    title: "Best Practices for Writing Platform Event Triggers (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/platform-events-debugging/apply-best-practices-writing-platform-triggers
    type: official-learning
    accessed: 2026-12-22
created: 2026-12-22
---

# Integration Error Handling and Retry

Integration error handling and retry is the part of an integration design that answers three questions: who notices a failure, who tries again, and what stops a second attempt from doing damage. Salesforce's integration patterns treat it as a design consideration for every pattern rather than as a pattern of its own, and the platform supplies different tools depending on the direction and timing of the interaction.[^s3]

## Who owns the retry

In a synchronous call into Salesforce, the calling system owns error handling. Salesforce's architect guidance says changes are not committed until the caller gets a successful response, and that the caller can retry when needed.[^s3] The same guidance points out that Salesforce cannot take part in distributed transactions, so work that spans several systems, together with any compensating steps after a partial failure, belongs in a middleware layer rather than in Apex.[^s3]

For asynchronous, event-driven flows, the subscriber owns the retry. Platform event Apex triggers can ask the event bus to redeliver a batch, and external subscribers can resume from a stored replay position.[^s1][^s5]

## Retrying platform event triggers

A platform event trigger requests a retry by throwing `EventBus.RetryableException`. The event bus resends the events after a short delay that grows with each retry, and any DML the trigger did before the throw is rolled back.[^s1] Every event in the batch comes back, so the redelivered batch can be larger than the original one, and the replay IDs stay the same.[^s1]

The limits are strict. A trigger can run up to 10 times for one batch: the first run plus nine retries. After the ninth retry the trigger moves to an error state and stops processing new events, and events published while it is in that state are not resent; recovery requires fixing the trigger and saving it.[^s1] Salesforce recommends keeping retries below nine, and its sample code reads `EventBus.TriggerContext.currentContext().retries` and gives up after four attempts, for example by notifying a user.[^s1][^s5]

The alternative is `setResumeCheckpoint()`. Unlike a retryable exception, a checkpoint lets execution continue, commits the DML already done, resends only the events after the checkpoint, and has no limit on how many times it is used.[^s2] Trailhead recommends checkpoints for limit exceptions: without one, a limit exception before any checkpoint drops the whole batch.[^s5] Salesforce supports combining the two techniques only through the template in its Trailhead module.[^s2]

## Making retries safe

Any retry can repeat work that already partly happened, so retries depend on idempotent operations. The architect guidance asks receivers to track duplicates by unique message identifiers and to check for an existing record before inserting, which most systems call an upsert.[^s3] A Salesforce engineering post shows the platform version: make a business key such as an order number a unique, required external ID so a repeated create fails with a duplicate-value error the caller can handle, or log a unique message ID in custom Apex REST services.[^s4] The same post warns against blindly retrying whole Bulk API loads and suggests handling the failed rows instead.[^s4]

## Gotchas

- A retried trigger reprocesses every event in the batch, so logic must tolerate seeing the same event twice.[^s1]
- Hitting the retry ceiling suspends the trigger for all new events, not just the failing one, so cap retries in code well below nine.[^s1][^s5]
- Checkpoints and retryable exceptions behave differently for DML and resent events; pick one per failure type.[^s2]

## Connections

This node sits under **Integration Patterns**, since error handling is a consideration within each Salesforce integration pattern.[^s3] It depends on **idempotent integration design**, because safe retries need operations that can run twice without side effects.[^s3][^s4] It works closely with **platform events** and **event retention and replay**, where retries and replay positions decide what a subscriber sees again.[^s1][^s2] It implements part of **event-driven architecture** and mitigates **LimitException** failures through checkpoints.[^s5] For cross-system compensation it relies on middleware such as **MuleSoft Anypoint Platform**.[^s3] Inside Salesforce automation, **flow fault handling** is the declarative counterpart for catching failed actions.

## Sources
[^s1]: Salesforce Developers, "Retry Event Triggers with EventBus.RetryableException". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_apex_refire.htm (accessed 2026-12-22)
[^s2]: Salesforce Developers, "Comparing setResumeCheckpoint() and EventBus.RetryableException". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_compare_checkpoint_retryable.htm (accessed 2026-12-22)
[^s3]: Salesforce Architects, "Integration Patterns". https://architect.salesforce.com/fundamentals/integration-patterns (accessed 2026-12-22)
[^s4]: Salesforce Developers Blog, "Implementing Idempotent Operations with Salesforce" (2013). https://developer.salesforce.com/blogs/engineering/2013/01/implementing-idempotent-operations-with-salesforce (accessed 2026-12-22)
[^s5]: Trailhead, "Best Practices for Writing Platform Event Triggers". https://trailhead.salesforce.com/content/learn/modules/platform-events-debugging/apply-best-practices-writing-platform-triggers (accessed 2026-12-22)
