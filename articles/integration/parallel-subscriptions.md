---
id: kt:parallel-subscriptions
type: Feature
title: Parallel Subscriptions for Platform Event Triggers
aliases: [parallel subscriptions, Apex trigger parallel subscriptions, platform event trigger partitions, Apex trigger repartitioning]
domain: integration
summary: >-
  A Platform Events feature that splits one Apex trigger's subscription to a custom high-volume platform event into
  up to 10 partitions that run at the same time, with events assigned to partitions by hashing a partition key;
  it is set up with PlatformEventSubscriberConfig in Tooling or Metadata API.
release: "Winter '27"
status: current
broader: [kt:platform-events]
related: [kt:apex-triggers, kt:event-ordering-and-duplicate-delivery, kt:idempotent-integration-design, kt:event-driven-architecture, kt:change-data-capture]
relations:
  - {predicate: configuredVia, object: kt:tooling-api}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:apex-triggers}
  - {predicate: queriedWith, object: kt:rest-api-limits-resource}
sources:
  - id: s1
    title: "Platform Event Processing at Scale with Parallel Subscriptions for Apex Triggers (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "Configure Parallel Subscriptions for an Apex Trigger (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_task.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Parallel Subscriptions Considerations (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_considerations.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "Parallel Subscription Limits (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_limits.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s5
    title: "Apex Trigger Repartitioning (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_repartition.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "Parallel Subscription Configuration Examples in Tooling API and Metadata API (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_config.htm
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
exam_checked: 2026-12-24
---

# Parallel Subscriptions for Platform Event Triggers

By default, an Apex platform event trigger reads its event channel as one stream, one batch after another. When
publishers push events faster than that single stream can keep up with, the trigger falls behind. **Parallel
subscriptions** fix this. The platform splits the trigger's subscription into internal subscriptions called
**partitions**, hands each event to one partition, and runs the partitions at the same time.[^s1] The feature
works only for Apex triggers on **custom high-volume platform events**. It is not available for standard platform
events or for change events (Change Data Capture).[^s1]

## How it works

You choose a **partition key** and a number of partitions. The key is either a required custom field on the event or
the standard `EventUuid` field. The system hashes the key's value to decide which partition gets each event, so
events with the same key value always go to the same partition.[^s1][^s6] The event also needs a recent event schema;
for an older event, adding or renaming a field regenerates the schema.[^s1]

Configuration lives in a `PlatformEventSubscriberConfig` record, not in Setup. In Tooling API you POST a record whose
`PlatformEventConsumerId` is the trigger's Id, with a `PartitionKey` such as `Order_Event__e.Order_Number__c` (or
`EventUuid`, with no event prefix) and a `NumPartitions` value from 1 to 10.[^s2][^s6] In Metadata API the same
settings deploy as a `PlatformEventSubscriberConfig` component that names the trigger in `platformEventConsumer`
and is listed in `package.xml`.[^s6] The same record can change the trigger's running user, which by default is the
Automated Process user, so debug logs need a trace flag on that user.[^s2] Once configured, the trigger shows in the
**Parallel Subscriptions** related list on the event's detail page, and no longer under Subscriptions. A test
publish with three partitions produces one debug log per partition.[^s1][^s2]

## Limits

- One Apex trigger can have at most 10 parallel subscriptions (partitions).[^s4]
- At most 5 Apex triggers in an org can be configured for parallel subscriptions.[^s4]
- The limits are checked when you save the configuration, and the REST limits resource reports usage under `PlatformEventTriggersWithParallelProcessing`.[^s4]

## Repartitioning

To change the partition count or key, update the existing `PlatformEventSubscriberConfig` (PATCH in Tooling API,
or redeploy the component with the same developer name). The platform creates new partitions while the old ones
finish their remaining events, then deletes the old ones.[^s5] Only one repartitioning can run at a time. The
switch can be slow when the trigger is slow or publish volume is high, and in rare cases old partitions stall when
there is no publish activity on the shared bus.[^s5]

## Gotchas

- You can only configure an active trigger. Deactivating the trigger or deleting its config removes the partitions, and the original subscription resumes from the earliest replay ID any partition last processed, so some events can run twice.[^s3]
- You can't change `platformEventConsumer` on an existing config. To move partitions to another trigger, set `numPartitions` to 1, wait for repartitioning, then update the consumer in a separate change; deleting and recreating the config risks duplicate processing.[^s3]
- The partition key field must stay required and can't be deleted while an active trigger uses it. If the key can't be resolved, the system falls back to `EventUuid`, which can deliver events out of order.[^s3]

## When to use it

Use parallel subscriptions when one trigger can't keep pace with a high-volume custom event and the events can be
handled independently. Pick a key whose values are spread widely, such as an order number, so work spreads evenly
across partitions, and so related events share a partition.[^s2][^s1] Because order is only kept within a
partition and events can repeat after a config change, the trigger logic should be idempotent.[^s3] If strict
global order matters more than throughput, keep the single default subscription instead.

## Connections

This feature is part of **Platform Events** (`kt:platform-events`) and depends on **Apex triggers**, the only
subscriber type it supports.[^s1] It is **configured via** the **Tooling API** and the **Metadata API**, which carry
the `PlatformEventSubscriberConfig` record.[^s6] Its usage is **queried with** the **REST API limits resource**.[^s4]
It changes the delivery guarantees described in **Event Ordering and Duplicate Delivery**, which is why it pairs with
**idempotent integration design**, and it scales one consumer inside an **event-driven architecture**.[^s3] It does
not apply to **Change Data Capture** events.[^s1]

## Sources

[^s1]: Salesforce Developers, "Platform Event Processing at Scale with Parallel Subscriptions for Apex Triggers". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps.htm (accessed 2026-12-24)
[^s2]: Salesforce Developers, "Configure Parallel Subscriptions for an Apex Trigger". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_task.htm (accessed 2026-12-24)
[^s3]: Salesforce Developers, "Parallel Subscriptions Considerations". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_considerations.htm (accessed 2026-12-24)
[^s4]: Salesforce Developers, "Parallel Subscription Limits". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_limits.htm (accessed 2026-12-24)
[^s5]: Salesforce Developers, "Apex Trigger Repartitioning". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_repartition.htm (accessed 2026-12-24)
[^s6]: Salesforce Developers, "Parallel Subscription Configuration Examples in Tooling API and Metadata API". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_ps_config.htm (accessed 2026-12-24)
