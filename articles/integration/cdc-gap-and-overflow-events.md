---
id: kt:cdc-gap-and-overflow-events
type: Concept
title: Change Data Capture Gap and Overflow Events
aliases: [CDC gap events, CDC overflow events, gap events, overflow events, GAP_OVERFLOW, GAP_CREATE, GAP_UPDATE, GAP_DELETE, GAP_UNDELETE]
domain: integration
summary: >-
  Header-only Change Data Capture messages that Salesforce sends instead of normal change events when it can't build
  them (gap events) or when one transaction exceeds 100,000 changes (overflow events); subscribers must treat them as
  signals to re-read records or re-sync whole objects from the source.
release: "Winter '27"
status: current
broader: [kt:change-data-capture]
related: [kt:change-data-capture-allocations, kt:event-retention-and-replay, kt:event-ordering-and-duplicate-delivery, kt:batch-data-synchronization, kt:pub-sub-api]
relations:
  - {predicate: partOf, object: kt:change-data-capture}
  - {predicate: causes, object: kt:batch-data-synchronization}
  - {predicate: dependsOn, object: kt:field-type-conversion}
  - {predicate: contrastsWith, object: kt:integration-error-handling-and-retry}
sources:
  - id: s1
    title: "Gap Events (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-other-events-gap.html
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Overflow Events (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_other_events_overflow.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Transaction-Based Replication Steps (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-replication-steps.html
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "General Considerations (Change Data Capture Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-general-considerations.html
    type: official-docs
    accessed: 2026-12-31
created: 2026-12-31
---

# Change Data Capture Gap and Overflow Events

Most Change Data Capture (CDC) messages are change events that carry the changed field values of a record. Two special kinds carry no record data at all. A **gap event** replaces a change event that Salesforce could not generate: its header still says what kind of change happened and to which record IDs, but every record field is null.[^s1] An **overflow event** is sent when a single transaction makes more than 100,000 changes; it names only the object type.[^s2] Both exist so that a subscriber learns that its copy of the data may now be out of date, rather than silently missing a change. Any replication client that consumes CDC must handle them.[^s3]

## Gap events

Salesforce documents four causes of gap events:[^s1]

- The change event would be larger than the 1 MB maximum message size.[^s1]
- Some field type conversions on custom fields produce gap events instead of change events.[^s1]
- An internal Salesforce error stops the change event from being generated.[^s1]
- Data is changed directly in the database outside an application-server transaction, such as activity archiving or a database cleanup job.[^s1]

The general considerations add one more trigger: numeric formula field values are limited to 18 digits in total, and a value that exceeds this (for example after padding to the field's decimal places) is not captured, so a gap event is published instead.[^s4]

A gap event's `changeType` is `GAP_CREATE`, `GAP_UPDATE`, `GAP_DELETE` or `GAP_UNDELETE`, mirroring the normal change types.[^s1] The header keeps `entityName`, `recordIds`, `transactionKey`, `sequenceNumber`, `commitTimestamp`, `commitNumber` and `commitUser`, while `changedFields`, `diffFields` and `nulledFields` are empty.[^s1] For database-level changes the `transactionKey` is the internal database transaction ID; for the size limit and internal errors it is the application-server transaction ID.[^s1] Gap events for the same change type on the same object in one transaction can be merged, with all affected IDs listed in `recordIds`.[^s1]

## Overflow events

When a transaction exceeds 100,000 changes, the first 100,000 produce ordinary change events, and the remainder produce one overflow event per object type involved.[^s2] The overflow event has `changeType` `GAP_OVERFLOW`, the object name in `entityName`, and no record ID (the sample uses the empty ID `000000000000000AAA`).[^s2] Counting matters: a create, delete or undelete is one change, but in an update each modified field counts separately, so wide updates reach the threshold faster than the row count suggests.[^s2] Salesforce's example is a cascade delete of 120,000 accounts, opportunities, contacts and activities: 100,000 delete events, then one overflow event for each object type in the remaining 20,000.[^s2]

## How subscribers should handle them

Salesforce's replication guidance is to buffer change events by `transactionKey` and commit each transaction to the target as a unit, checking `changeType` on every message first.[^s3]

- **Gap event:** mark each listed record dirty as of the event, ignore later change events for it until reconciled (compare `commitTimestamp` with the record's `LastModifiedDate`), then fetch the full record through the API, save it and clear the flag.[^s3]
- **Overflow event:** commit and purge what is buffered, unsubscribe and store the last Replay ID, then re-sync the whole object named in `entityName`, finding deletions by comparison or by querying `isDeleted` records; then resubscribe from the stored Replay ID.[^s3]

Gotchas: the gap fallback is a REST call per record and overflow recovery means retrieving every record of the object, so the recovery path does real API work.[^s3] Gap events aren't the only blind spot either: hard deletes from the Recycle Bin and some Setup picklist operations (for example on state and country/territory picklists) publish no change events at all, and no gap event warns about them.[^s4]

## Connections

These events are **part of** `kt:change-data-capture`, the feature whose normal change events they stand in for.[^s1] The 1 MB message size that triggers some gap events is one of the `kt:change-data-capture-allocations`.[^s1] Overflow recovery **causes** a full re-sync, the same job as `kt:batch-data-synchronization`, and leans on the Replay ID mechanics in `kt:event-retention-and-replay`.[^s2][^s3] Gap events **depend on** `kt:field-type-conversion`, since some custom field conversions emit them.[^s1] Buffering by transaction and sequence number ties into `kt:event-ordering-and-duplicate-delivery`.[^s3] The handling **contrasts with** generic `kt:integration-error-handling-and-retry`: retrying will not recover the data, so the subscriber must re-read from the source.[^s3] Events arrive through `kt:pub-sub-api` or other streaming clients like any CDC message.[^s3]

## Sources

[^s1]: Salesforce Developers, "Gap Events" (Change Data Capture Developer Guide). https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-other-events-gap.html (accessed 2026-12-31)
[^s2]: Salesforce Developers, "Overflow Events" (Change Data Capture Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.change_data_capture.meta/change_data_capture/cdc_other_events_overflow.htm (accessed 2026-12-31)
[^s3]: Salesforce Developers, "Transaction-Based Replication Steps" (Change Data Capture Developer Guide). https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-replication-steps.html (accessed 2026-12-31)
[^s4]: Salesforce Developers, "General Considerations" (Change Data Capture Developer Guide). https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-general-considerations.html (accessed 2026-12-31)
