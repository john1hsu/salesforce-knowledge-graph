---
id: kt:event-ordering-and-duplicate-delivery
type: Concept
title: Event Ordering and Duplicate Delivery
aliases: [event delivery order, event ordering guarantees, at-least-once event delivery, duplicate platform events, event bus delivery semantics]
domain: integration
summary: >-
  The delivery guarantees of the Salesforce event bus: events reach a subscriber in replay ID order, change events
  follow commit order, but delivery is at-least-once, so duplicates can occur, and parallel subscriptions or trigger
  retries change what order and how many times a subscriber sees each event.
release: "Winter '27"
status: concept
broader: [kt:event-driven-architecture, kt:platform-events]
related: [kt:change-data-capture, kt:idempotent-integration-design, kt:event-retention-and-replay, kt:apex-triggers, kt:pub-sub-api]
relations:
  - {predicate: dependsOn, object: kt:event-retention-and-replay}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: integratesWith, object: kt:parallel-subscriptions}
  - {predicate: enables, object: kt:idempotent-integration-design}
sources:
  - id: s1
    title: "Considerations for Defining and Publishing Platform Events (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_considerations.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "Order of Events in Parallel Subscriptions (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_order_events.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Change Event Storage and Delivery (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_subscribe_delivery.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "ChangeEventHeader Fields (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_event_fields_header.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s5
    title: "Retry Event Triggers with EventBus.RetryableException (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_apex_refire.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "Comparing setResumeCheckpoint() and EventBus.RetryableException (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_compare_checkpoint_retryable.htm
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Event Ordering and Duplicate Delivery

Event ordering and duplicate delivery are the two delivery guarantees an architect must design around on the Salesforce event bus. The bus keeps events in replay ID order and hands them to a subscriber in that order, and change events follow the order of the transactions that produced them.[^s3] But delivery is at-least-once, not exactly-once, so a subscriber can occasionally receive the same event twice.[^s1] Some subscriber settings also loosen the ordering: parallel subscriptions can process events out of bus order, and trigger retries resend a whole batch.[^s2][^s5] Designs that assume "each event arrives once, in order" break under load.

## Ordering guarantees

For Change Data Capture, delivery order follows the order of the committed transactions, and subscribers receive change events in replay ID order.[^s3] When one transaction changes several records, each change event carries the same `transactionKey` in its `ChangeEventHeader`, and a `sequenceNumber` starting at 1 gives the change's position within that transaction.[^s4] Lead conversion is the documented example: creating the account, contact and opportunity and updating the lead all happen in one transaction, each with its own sequence number.[^s4] The header also has a `commitNumber`, the system change number, which increases in sequence. The docs say it is for diagnostics and isn't guaranteed to be unique, so don't use it as an ordering or dedupe key.[^s4] Change events stay on the bus for three days, so a subscriber that falls behind can replay them in the same order.[^s3]

## Duplicate delivery

Asynchronous platform event publishing uses the at-least-once model, so there's a small chance of duplicates.[^s1] A duplicate has the same `EventUuid` and the same payload as the original, but a different `ReplayId`.[^s1] That is why the replay ID is a position on the bus, not an identity: subscribers that need exactly-once effects should deduplicate on `EventUuid`.[^s1] The same page warns of the opposite failure too. In rare cases a high-volume event is never persisted, and then it isn't delivered and can't be recovered.[^s1] An event publish that returns success therefore doesn't guarantee delivery, and an event that arrives may not be the first copy.

## How subscriber settings change order

**Parallel subscriptions.** An Apex platform event trigger can be split across several partitions. Events are assigned by a hash of the partition key, so the order the partitions process events in doesn't always match the order on the bus.[^s2] A key with unique values, such as an order ID or `EventUuid`, spreads events widely, but related events may then be processed out of order.[^s2] Events with the same key go to the same partition and are processed in order.[^s2] The hash is case-sensitive, so `EMEA` and `emea` can land in different partitions. A null key hashes as the empty string, which sends every event to one partition.[^s2]

**Trigger retries.** Throwing `EventBus.RetryableException` rolls back the trigger's DML and resends every event in the batch, in their original replay ID order.[^s5] A trigger can run up to 10 times in total (the first run plus 9 retries), with a growing delay between attempts. The page recommends using fewer than 9 retries.[^s5] After the ninth retry, the trigger moves to an error state and stops processing new events. Events published while it is in that state aren't resent to it.[^s5] By contrast, `EventBus.TriggerContext.setResumeCheckpoint()` commits the work done so far. When the trigger runs again, only the events after the checkpointed replay ID are resent, and checkpoints have no limit.[^s6] A retried batch is a planned form of redelivery: a trigger that makes callouts or other side effects that DML rollback can't undo must be safe to run more than once.[^s5][^s6]

## Design guidance

- Make every subscriber idempotent: dedupe on `EventUuid` for platform events, because at-least-once delivery means duplicates are always possible.[^s1]
- For replication from change events, apply changes by `transactionKey` and `sequenceNumber` rather than by arrival time or `commitNumber`.[^s4]
- When order matters per entity, use a partition key that keeps related events together, such as a region or account ID, and avoid null keys that collapse to one partition.[^s2]
- Prefer `setResumeCheckpoint()` when committed work must not be repeated, and use retries only for failures that are transient.[^s6]

## Connections

This node sits under **Event-Driven Architecture** and **Platform Events**: it describes the delivery guarantees that every event-driven design on the platform inherits.[^s1] It depends on **Event Retention and Replay**, because both ordering and recovery rely on the replay ID and the bus's retention window.[^s3] It integrates with **Change Data Capture**, whose header fields carry the transaction order, and with **Parallel Subscriptions**, which trade strict order for throughput.[^s2][^s4] **Apex Triggers** that subscribe to events are where retries and checkpoints play out, and the **Pub/Sub API** is how external clients subscribe to the same bus.[^s5][^s3] Because duplicates are expected, it enables and motivates **Idempotent Integration Design**, which covers the deduplication techniques in depth.[^s1]

## Sources

[^s1]: Salesforce Developers, "Considerations for Defining and Publishing Platform Events". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_considerations.htm (accessed 2026-12-24)
[^s2]: Salesforce Developers, "Order of Events in Parallel Subscriptions". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_order_events.htm (accessed 2026-12-24)
[^s3]: Salesforce Developers, "Change Event Storage and Delivery". https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_subscribe_delivery.htm (accessed 2026-12-24)
[^s4]: Salesforce Developers, "ChangeEventHeader Fields". https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_event_fields_header.htm (accessed 2026-12-24)
[^s5]: Salesforce Developers, "Retry Event Triggers with EventBus.RetryableException". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_apex_refire.htm (accessed 2026-12-24)
[^s6]: Salesforce Developers, "Comparing setResumeCheckpoint() and EventBus.RetryableException". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_compare_checkpoint_retryable.htm (accessed 2026-12-24)
