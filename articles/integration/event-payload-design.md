---
id: kt:event-payload-design
type: Concept
title: Event Payload Design
aliases: [platform event payload design, event message design, event schema design, thin vs fat events]
domain: integration
summary: >-
  The design choices behind what a Salesforce event message carries: which fields a custom platform event
  defines, how much record data to include versus a reference for subscribers to fetch, which identifiers
  subscribers use to deduplicate and order, and how to change the schema without breaking consumers. CDC
  payloads are predefined by Salesforce, so for them design means reading the header and body correctly.
release: "Winter '27"
status: concept
broader: [kt:event-driven-architecture, kt:integration-patterns]
related: [kt:platform-events, kt:change-data-capture, kt:pub-sub-api, kt:idempotent-integration-design, kt:event-ordering-and-duplicate-delivery]
relations:
  - {predicate: governedBy, object: kt:integration-payload-size-limits}
  - {predicate: governedBy, object: kt:platform-event-allocations}
  - {predicate: dependsOn, object: kt:event-retention-and-replay}
sources:
  - id: s1
    title: "Platform Event Fields (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-define-ui.html
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "Considerations for Defining and Publishing Platform Events"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-considerations.md
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Common Platform Event Allocations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-common.html
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Event-Driven Architecture (Platform Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/event-driven
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "ChangeEventHeader Fields (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-event-fields-header.html
    type: official-docs
    accessed: 2026-12-30
  - id: s6
    title: "Change Event Body Fields (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-event-fields-body.html
    type: official-docs
    accessed: 2026-12-30
  - id: s7
    title: "Design Considerations for Change Data Capture and Platform Events"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/10/design-considerations-for-change-data-capture-and-platform-events
    type: official-blog
    accessed: 2026-12-30
  - id: s8
    title: "Change Event Message Structure (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-message-structure.html
    type: official-docs
    accessed: 2026-12-30
created: 2026-12-30
---
# Event Payload Design

Event payload design is the work of deciding what a Salesforce event message carries and how that shape will change over time. For a custom platform event the architect defines the payload: the event is a `__e` object whose custom fields become the message body.[^s1] Change Data Capture is different: its payload structure is predefined by Salesforce, while platform event payloads are user defined.[^s4] Either way, once external subscribers depend on a message structure it is hard to change, so the decision guide asks up front how often message structures will need to change.[^s4]

## What a platform event can carry

Custom fields on a platform event can only be Checkbox, Date, Date/Time, Number, Text or Text Area (Long); there are no lookups, picklists or formulas, so references to records travel as text IDs.[^s1] The maximum number of fields matches the custom object limit.[^s1] Required, Default, number precision and text length attributes are enforced when an event is published.[^s2] Every event also gets a system-populated `EventUuid` that can't be overwritten (API 52.0 and later) and a `ReplayId` assigned on delivery.[^s1]

There is no field-level control over who sees what: event fields are read-only, access can't be restricted per field, and the message always contains all fields.[^s2] Anything sensitive placed in the payload goes to every authorised subscriber, which is a design reason to keep payloads lean.

## Thin versus full payloads

The hard ceiling is size. The maximum event message that can be published is 1 MB in every edition, and Salesforce warns that events with hundreds of custom fields or many long text area fields can hit it; the publish call then returns an error.[^s3] The decision guide lists the same 1 MB payload limit for CDC, platform events, Pub/Sub API and Event Relays.[^s4]

Two broad shapes follow from that:

- **Thin (notification) events** carry an ID and a few routing fields; subscribers call back for detail. They stay small and never leak extra data, at the cost of extra API calls.[^s2][^s3]
- **Full (state-carrying) events** include the fields each consumer needs so it can act without a callback. The Salesforce Developers Blog advises defining only the important fields the consumer needs, and warns that flow mappings need upkeep when the source object's data model changes.[^s7]

A middle path is to publish only the fields a known consumer acts on, then add fields deliberately. The decision guide also notes that only the passed-messages pattern lets you reduce message size by transforming data on the way.[^s4]

## Identifiers, duplicates and ordering

Publishing is at-least-once, so the same event can arrive twice: a duplicate keeps the same `EventUuid` and payload but gets a different `ReplayId`, and Salesforce recommends deduplicating on `EventUuid`.[^s2] Replay IDs are opaque, not guaranteed to be contiguous, and may not stay unique across maintenance such as an org migration, so subscribers should never compute them or treat them as business keys.[^s1] A good payload therefore also carries a business key (for example an order number) so consumers can apply changes idempotently. Replay is available for 3 days for CDC, platform events and Pub/Sub API.[^s4]

## Reading CDC payloads

With CDC the design task is consuming the predefined message correctly. The `ChangeEventHeader` holds `entityName`, `recordIds`, `changeType`, `transactionKey` and a `sequenceNumber` that starts at 1 within a transaction, plus `commitTimestamp` and `commitUser`.[^s5] `changedFields` lists the fields changed in an update, and `nulledFields` (Apex and Pub/Sub API only) separates fields set to null from unchanged ones; `changeOrigin` helps an integration ignore changes it made itself.[^s5] Body content differs by channel: in an Apex trigger an update carries values only for changed fields, while a Pub/Sub API update includes every field, with unchanged fields empty.[^s6] Subscribers that skip the header and read the body as a full record will overwrite good data with blanks.

## Changing the schema

Renaming a platform event forces subscribers to resubscribe to the new topic, and deleting an event definition permanently deletes its published events.[^s2] Because external consumers make structures hard to change, the decision guide points to versioned endpoints or a schema registry when change is expected.[^s4] In practice, add optional fields rather than renaming or repurposing existing ones, and publish a new event (for example `Order_Placed_v2__e`) for breaking changes while the old one drains. Org limits on event definitions, 100 in Performance and Unlimited editions and 50 in Enterprise, cap how far versioning by new event can go.[^s3]

## Connections

Event payload design sits under `kt:event-driven-architecture` and `kt:integration-patterns`, and applies directly to `kt:platform-events` and `kt:change-data-capture`.[^s4] It is **governed by** `kt:integration-payload-size-limits` (the 1 MB message cap) and `kt:platform-event-allocations` (event definition counts).[^s3] Deduplicating on `EventUuid` and carrying business keys connect it to `kt:idempotent-integration-design` and `kt:event-ordering-and-duplicate-delivery`.[^s2] It **depends on** `kt:event-retention-and-replay`, because the replay window bounds how long a subscriber can catch up after a bad deployment.[^s4] An object schema change produces a new schema ID in the event, which Pub/Sub API clients resolve with the GetSchema call, tying payload changes to `kt:pub-sub-api`.[^s8]

## Sources

[^s1]: Salesforce Developers, "Platform Event Fields (Platform Events Developer Guide)". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-define-ui.html (accessed 2026-12-30)
[^s2]: Salesforce Developers, "Considerations for Defining and Publishing Platform Events". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-considerations.md (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Common Platform Event Allocations". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-common.html (accessed 2026-12-30)
[^s4]: Salesforce Architects, "Event-Driven Architecture (Platform Decision Guides)". https://architect.salesforce.com/decision-guides/event-driven (accessed 2026-12-30)
[^s5]: Salesforce Developers, "ChangeEventHeader Fields (Change Data Capture Developer Guide)". https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-event-fields-header.html (accessed 2026-12-30)
[^s6]: Salesforce Developers, "Change Event Body Fields (Change Data Capture Developer Guide)". https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-event-fields-body.html (accessed 2026-12-30)
[^s7]: Salesforce Developers Blog, "Design Considerations for Change Data Capture and Platform Events". https://developer.salesforce.com/blogs/2022/10/design-considerations-for-change-data-capture-and-platform-events (accessed 2026-12-30)
[^s8]: Salesforce Developers, "Change Event Message Structure (Change Data Capture Developer Guide)". https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-message-structure.html (accessed 2026-12-30)
