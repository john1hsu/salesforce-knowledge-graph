---
id: kt:transactional-outbox-pattern
type: Pattern
title: Transactional Outbox Pattern
aliases: [transactional outbox, outbox pattern, outbox table, application events pattern]
domain: integration
summary: >-
  An integration pattern that avoids the dual-write problem by saving an outgoing message in the same database
  transaction as the business change and letting a separate relay publish it; on Salesforce, Publish After Commit
  platform events give part of this guarantee, and a custom outbox object covers the rest.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:event-driven-architecture]
related: [kt:platform-events, kt:change-data-capture, kt:idempotent-integration-design, kt:event-ordering-and-duplicate-delivery, kt:saga-pattern, kt:integration-error-handling-and-retry]
relations:
  - {predicate: dependsOn, object: kt:idempotent-integration-design}
  - {predicate: integratesWith, object: kt:platform-events}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: integratesWith, object: kt:saga-pattern}
sources:
  - id: s1
    title: "Pattern: Transactional outbox"
    publisher: microservices.io (Chris Richardson)
    url: https://microservices.io/patterns/data/transactional-outbox
    type: community
    accessed: 2027-01-01
  - id: s2
    title: "Transactional outbox pattern (AWS Prescriptive Guidance)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html
    type: partner
    accessed: 2027-01-01
  - id: s3
    title: "Enterprise Messaging Platform Events (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-intro-emp.html
    type: official-docs
    accessed: 2027-01-01
  - id: s4
    title: "Decoupled Publishing and Subscription (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-considerations-decoupled-processes.html
    type: official-docs
    accessed: 2027-01-01
  - id: s5
    title: "Get the Result of Asynchronous Platform Event Publishing with Apex Publish Callbacks"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_publish_callbacks.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s6
    title: "Event-Driven Architecture (Salesforce Architects Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/event-driven
    type: official-docs
    accessed: 2027-01-01
created: 2027-01-01
---

# Transactional Outbox Pattern

The transactional outbox pattern solves the **dual-write problem**: one operation updates a database and also sends a
message, and if either half fails the two systems disagree.[^s2] Instead of calling the broker directly, the service
writes the message to an outbox table inside the same transaction as the business change, and a separate message
relay later reads the committed rows and publishes them.[^s1][^s2] The result is that messages go out if and only if
the transaction commits, without a two-phase commit.[^s1]

## How it works

The relay can be built two ways. A **polling publisher** reads unsent outbox rows on a schedule; **transaction log
tailing** reads the database's change log instead.[^s1] AWS describes the same split: an outbox table read by a
separate process, or a change stream that a processor consumes in place of the table.[^s2] Either way, events should be
sent in the order the data changed, and nothing is sent for a transaction that rolled back.[^s2]

The price is at-least-once delivery. A relay that crashes after publishing but before marking the row sent will publish
it again, so consumers must be idempotent, for example by recording message IDs they have already processed.[^s1][^s2]

## How it maps to Salesforce

A platform event's **publish behavior** is the closest built-in equivalent. Publish After Commit events respect
transaction boundaries, and Apex `Database.setSavepoint()` and `rollback()` can roll them back; Publish Immediately
events ignore transaction boundaries and cannot be rolled back.[^s3] Salesforce warns that with Publish Immediately a
subscriber may receive the event before the publisher's records are committed, and its fix is to switch the event to
Publish After Commit.[^s4] The Salesforce Architects guide likewise cautions that immediately published events sit
outside rollback behavior.[^s6]

Publish After Commit is not a full outbox, though. High-volume events are published asynchronously: a successful
publish call only means the request was queued.[^s3] Once enqueued, `allOrNone` is no longer enforced, so an
asynchronous system error can leave some events published and others not.[^s3] Publish behavior also does not apply to
events published through Pub/Sub API.[^s3] Apex publish callbacks report the final result of an asynchronous publish,
and each event's `EventUuid` lets a callback match results to the events sent, which supports retrying failures.[^s5]

When an external system must never miss a business event, architects build an explicit outbox: a custom object row
inserted in the same transaction as the business change, and a relay (a scheduled or queued Apex job, middleware
polling the API, or a change stream on that object) that publishes and then marks the row sent.[^s1][^s2] This keeps a
queryable, auditable record of what was and was not delivered, at the cost of extra storage and a relay to operate.[^s2]

## Limits and gotchas

- **Duplicates are expected.** Design every subscriber to be idempotent; the outbox guarantees delivery, not exactly-once delivery.[^s1][^s2]
- **Ordering.** Platform events keep order within one publish batch but not across separate publish requests.[^s3]
- **Replay windows are finite.** The Architects guide lists three days of replay for platform events and Change Data Capture, so a long outage still needs the durable outbox record.[^s6]
- **Forgotten publishes.** A developer can update data and forget to write the outbox row, so the write should live in shared service code.[^s1]

## When to use it (and when not)

Use an explicit outbox for high-value messages, such as orders or payments sent to an ERP, where loss is unacceptable
and delivery must be provable.[^s1][^s2] For most in-org, low-risk notifications, Publish After Commit platform events
or Change Data Capture are simpler and are the mechanisms Salesforce prefers for event-driven work.[^s3][^s6]

## Connections

The pattern sits under `kt:integration-patterns` and `kt:event-driven-architecture`.[^s1][^s6] It integrates with
`kt:platform-events`, whose publish behavior gives a partial outbox guarantee, and with `kt:change-data-capture`,
which can serve as the log-tailing relay.[^s2][^s3] It depends on `kt:idempotent-integration-design` and relates to
`kt:event-ordering-and-duplicate-delivery`, because the relay can resend and reorder messages.[^s1][^s2] It commonly
pairs with `kt:saga-pattern`, which coordinates work across services that each publish through their own outbox, and
with `kt:integration-error-handling-and-retry` for the relay's failures.[^s1][^s2]

## Sources
[^s1]: microservices.io, "Pattern: Transactional outbox". https://microservices.io/patterns/data/transactional-outbox (accessed 2027-01-01)
[^s2]: AWS Prescriptive Guidance, "Transactional outbox pattern". https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html (accessed 2027-01-01)
[^s3]: Salesforce Developers, "Enterprise Messaging Platform Events". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-intro-emp.html (accessed 2027-01-01)
[^s4]: Salesforce Developers, "Decoupled Publishing and Subscription". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-considerations-decoupled-processes.html (accessed 2027-01-01)
[^s5]: Salesforce Developers, "Get the Result of Asynchronous Platform Event Publishing with Apex Publish Callbacks". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_publish_callbacks.htm (accessed 2027-01-01)
[^s6]: Salesforce Architects, "Event-Driven Architecture" decision guide. https://architect.salesforce.com/decision-guides/event-driven (accessed 2027-01-01)
