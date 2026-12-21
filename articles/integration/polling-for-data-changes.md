---
id: kt:polling-for-data-changes
type: AntiPattern
title: Polling for Data Changes
aliases: [API polling, polling Salesforce for changes, periodic polling integration, polling anti-pattern]
domain: integration
summary: >-
  The anti-pattern of having an external system query Salesforce over and over, on a timer, to find records that
  changed. It spends the org's shared daily API allocation, leaves data only as fresh as the poll interval, and needs
  careful handling of deletes and time windows; Change Data Capture and other event-driven designs usually replace it.
release: "Winter '27"
status: current
broader: [kt:integration-patterns, kt:batch-data-synchronization]
related: [kt:change-data-capture, kt:pub-sub-api, kt:rest-api, kt:soap-api, kt:outbound-messaging, kt:event-driven-architecture]
relations:
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: contrastsWith, object: kt:change-data-capture}
sources:
  - id: s1
    title: "Understand Change Data Capture (Change Data Capture Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/change-data-capture/understand-change-data-capture
    type: official-learning
    accessed: 2026-12-21
  - id: s2
    title: "Change Data Capture Developer Guide: When Do You Use Change Data Capture?"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-when-to-use.html
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "SOAP API Developer Guide: Polling for Changes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/polling_for_changes.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "SOAP API Developer Guide: Data Replication Steps"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/object_ref/data_replication_steps.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "REST API Developer Guide: sObject Get Updated"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-getupdated.html
    type: official-docs
    accessed: 2026-12-21
  - id: s6
    title: "Salesforce Developer Limits and Allocations Quick Reference: API Request Limits and Allocations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html
    type: official-docs
    accessed: 2026-12-21
created: 2026-12-21
---

# Polling for Data Changes

Polling for data changes is the habit of having an external system ask Salesforce, on a fixed schedule, "what changed since last time?" by running queries or replication calls. It looks simple, but Trailhead names it as the thing Change Data Capture (CDC) exists to replace: CDC keeps an external system current instead of periodic exports or API polling.[^s1] With polling, data is only as fresh as the interval, and clients that poll hard can make excessive calls and slow the server.[^s1] Polling is not banned, and Salesforce documents a supported way to do it; it becomes an anti-pattern when it is used for near-real-time sync, run too often, or built without handling deletes and gaps.[^s3]

## Why it hurts

- **It spends a shared allocation.** REST, SOAP and Bulk calls count toward a daily API allocation that is enforced per org, not per user, so one chatty poller competes with every other integration.[^s6]
- **Overage is not a plan.** Salesforce lets an org go over the allocation by some amount if possible, then applies a hard cap, and says not to rely on that overage on an ongoing basis.[^s6]
- **Freshness is capped by the interval.** Salesforce suggests polling no more often than every five minutes and says the API has built-in controls against calls that come too often.[^s3]
- **Most polls find nothing.** A query that returns no new rows still counts as a call; CDC instead sends only the deltas for created, updated, deleted and undeleted records.[^s1][^s2]

The quick reference advises making client apps use fewer API calls before buying more, and lists ways to watch usage, such as the `Sforce-Limit-Info` header, the `/limits` resource and API usage notifications.[^s6]

## Doing it right when you must poll

Some systems cannot hold a streaming connection, or only need a nightly copy. For those, Salesforce documents a replication sequence. The client calls `getUpdated()` for an object and time span, retrieves the returned IDs in batches, calls `getDeleted()`, removes or flags the deleted rows locally, and saves the time span it covered, using the `latestDateCovered` value the calls return.[^s4] Both calls return only records the integration user can see, so sharing settings shape the result.[^s4][^s5]

The REST equivalent, `sObject Get Updated`, takes UTC start and end times, ignores seconds, and detects changes with `SystemModstamp`, falling back to `LastModifiedDate`.[^s5] It looks back no more than 30 days and returns at most 600,000 IDs; past that it fails with `EXCEEDED_ID_LIMIT`, so narrow the window.[^s5] The SOAP calls also truncate seconds, so a 12:30:15 start is treated as 12:30:00.[^s3]

Gotchas that make naive pollers lose data:

- **Deletes expire.** A background job runs every two hours and can purge delete-log entries older than two hours once the log passes 15,000 times the number of licenses.[^s3]
- **Missed windows.** If purging ran first, `getDeleted()` returns `INVALID_REPLICATION_DATE`, and the guidance is to pull the whole table again.[^s3]
- **Gaps after failures.** Record each successful time span, poll the next consecutive span after an outage, and accept some redundant processing rather than skip changes.[^s3]
- **Hand-rolled timestamp queries.** A `LastModifiedDate > :lastRun` query alone sees no deleted rows; the documented sequence adds `getDeleted()` for them.[^s4]

## The better alternatives

CDC is the continuous-sync step of replication, after an initial full copy and before reconciliation.[^s2] Subscribers receive events through the Pub/Sub API or CometD, and can replay missed events because events are kept for three days.[^s2] The event header records where a change came from, so a client can skip changes it made itself, which avoids sync loops.[^s2] CDC still has limits: Salesforce does not recommend it as an audit trail, and in rare cases some events are not stored and cannot be recovered, so a periodic reconciliation pass is still wise.[^s2] For one-way notices with no code, the polling guide points to outbound messaging as a way to act on changes without polling.[^s3]

## Connections

- **Broader:** a misuse of `kt:batch-data-synchronization`, one of the `kt:integration-patterns`, when that pattern is pushed toward real time.[^s2][^s4]
- **Limit:** governed by `kt:api-request-limits`, the per-org daily allocation every poll draws on.[^s6]
- **Replacement:** `kt:change-data-capture`, delivered over `kt:pub-sub-api`, is the event-driven alternative and part of an `kt:event-driven-architecture`.[^s1][^s2]
- **Mechanism:** polling runs through `kt:rest-api` (Get Updated) or `kt:soap-api` (`getUpdated()` and `getDeleted()`).[^s4][^s5]
- **Declarative option:** `kt:outbound-messaging` pushes changes instead of waiting to be asked.[^s3]

## Sources
[^s1]: Trailhead, "Understand Change Data Capture (Change Data Capture Basics)". https://trailhead.salesforce.com/content/learn/modules/change-data-capture/understand-change-data-capture (accessed 2026-12-21)
[^s2]: Salesforce Developers, "Change Data Capture Developer Guide: When Do You Use Change Data Capture?". https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-when-to-use.html (accessed 2026-12-21)
[^s3]: Salesforce Developers, "SOAP API Developer Guide: Polling for Changes". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/polling_for_changes.htm (accessed 2026-12-21)
[^s4]: Salesforce Developers, "SOAP API Developer Guide: Data Replication Steps". https://developer.salesforce.com/docs/atlas.en-us.api.meta/object_ref/data_replication_steps.htm (accessed 2026-12-21)
[^s5]: Salesforce Developers, "REST API Developer Guide: sObject Get Updated". https://developer.salesforce.com/docs/platform/api-rest/guide/resources-getupdated.html (accessed 2026-12-21)
[^s6]: Salesforce Developers, "Salesforce Developer Limits and Allocations Quick Reference: API Request Limits and Allocations". https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html (accessed 2026-12-21)
