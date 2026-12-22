---
id: kt:idempotent-integration-design
type: Pattern
title: Idempotent Integration Design
aliases: [idempotency in Salesforce integrations, idempotent receiver, duplicate-safe integration design]
domain: integration
summary: >-
  The practice of designing every Salesforce integration so that a repeated message, retry or replay produces the same
  result as a single delivery, using unique message identifiers, external ID upserts and event-level deduplication.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns]
related: [kt:integration-error-handling-and-retry, kt:external-id-fields, kt:upsert, kt:platform-events, kt:apex-rest-services, kt:remote-call-in]
relations:
  - {predicate: dependsOn, object: kt:external-id-fields}
  - {predicate: enables, object: kt:integration-error-handling-and-retry}
  - {predicate: mitigates, object: kt:duplicate-records}
  - {predicate: integratesWith, object: kt:platform-events}
sources:
  - id: s1
    title: "Integration Patterns (Salesforce Architects)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/fundamentals/integration-patterns
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "Implementing Idempotent Operations with Salesforce"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2013/01/implementing-idempotent-operations-with-salesforce
    type: official-blog
    accessed: 2026-12-22
  - id: s3
    title: "upsert() (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_upsert.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Considerations for Defining and Publishing Platform Events (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_considerations.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s5
    title: "Identify and Match Event Messages with the EventUuid Field (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_event_uuid.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s6
    title: "Optimize Salesforce Integration Patterns (Trailhead, App Integration Patterns)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-integration-patterns/app-integration-patterns-3
    type: official-learning
    accessed: 2026-12-22
created: 2026-12-22
---

# Idempotent Integration Design

An operation is idempotent when running it once or many times leaves the system in the same state.[^s2] Idempotent integration design applies that property to every message that crosses a Salesforce boundary, so a retry after a timeout, a double click, or a redelivered event cannot create a second order or post a payment twice. Salesforce's architect guidance treats it as a required design consideration in its integration patterns: without it, repeated calls can create duplicate records or repeat business transactions.[^s1]

## Why duplicates happen

Duplicates are normal in distributed systems, not edge cases. A caller that gets no response cannot tell whether the request failed or only the reply was lost, so it retries; Salesforce's guidance on request and reply calls notes that the caller can retry when needed.[^s1] Users cause them too. Trailhead's integration patterns module describes repeated button clicks sending the same request several times, and warns that a non-idempotent receiver then processes the transaction repeatedly, which wastes resources and harms data integrity.[^s6] Asynchronous messaging adds a third source. Platform events use at-least-once delivery rather than exactly-once, so a rare internal retry or a lost publish acknowledgment can deliver the same event twice.[^s4]

## Techniques on the platform

The architect guidance names the most common technique: the receiver tracks duplicates by unique message identifiers that the sender attaches to each request.[^s1] Trailhead gives the same two tips, a unique message ID per request and a duplicate check before insert.[^s6] How that plays out depends on direction.

- **Outbound from Salesforce:** when Salesforce creates records in a remote system, the remote operation should look up the Salesforce record ID first and update instead of insert if it exists.[^s1]
- **Inbound with standard APIs:** use upsert on an external ID instead of create. The SOAP API guide recommends upsert in most cases to avoid duplicates and calls it idempotent.[^s3]
- **Inbound with a business key:** a 2013 engineering post suggests making a key such as an order number a required, unique field, so a repeated create fails with a duplicate-value error the caller can handle.[^s2]
- **Inbound with custom Apex REST services:** the same post logs each caller-supplied message ID in a record with a unique field inside a savepoint, and rolls back when the insert reports a duplicate.[^s2]
- **Event subscribers:** deduplicate on the EventUuid field, which identifies an event message and is set by the system; a duplicate has the same EventUuid and payload but a new ReplayId.[^s4][^s5]

## Limits and gotchas

Upsert only gives idempotency when the match is unambiguous. If the external ID value matches one record, upsert updates it; if it matches several, it returns an error; and if two records in one call share the same value, all of them fail.[^s3] A non-unique external ID also needs the View All Data permission, while a unique one does not.[^s3] Matching is case-sensitive unless the field is unique and set to treat values that differ only by case as duplicates.[^s3] A SOAP upsert call takes up to 200 records of one object type.[^s3]

The message-ID technique only works if the caller sends a stable, unique ID with every retry of the same request; a new ID per attempt defeats it.[^s2] For bulk loads, the engineering post advises against endlessly retrying whole batches and recommends handling the rows that returned errors.[^s2] On the event side, a success result from an asynchronous publish only means the event was queued, so publishers that need certainty compare the EventUuid values they published with those subscribers received.[^s5]

## When to apply it

Apply it to any interface that can be retried, replayed or triggered by a person, which in practice is nearly all of them. It matters most in request and reply calls to remote systems and in remote call-in, where the receiving side must cope with repeated calls, and in fire-and-forget event flows, where at-least-once delivery makes subscriber deduplication the documented recommendation.[^s1][^s4] Interfaces that only read data are naturally idempotent and need no extra keys.

## Connections

This node sits under **Integration Patterns**, because the architect guidance raises idempotency inside each pattern's design considerations.[^s1] It depends on **External ID Fields** and is usually implemented through **Upsert**, whose matching rules decide whether a repeat updates or duplicates.[^s3] It enables **Integration Error Handling and Retry**: a retry is only safe when the operation it repeats is idempotent.[^s1] It integrates with **Platform Events**, whose at-least-once delivery and EventUuid field shape subscriber design.[^s4][^s5] **Apex REST Services** host the custom message-ID logging technique, and **Remote Call-In** is the pattern where Salesforce is the receiver that must absorb repeats.[^s1][^s2] It mitigates **duplicate records** created by integrations rather than by users.[^s6]

## Sources

[^s1]: Salesforce Architects, "Integration Patterns". https://architect.salesforce.com/fundamentals/integration-patterns (accessed 2026-12-22)
[^s2]: Salesforce Developers Blog, "Implementing Idempotent Operations with Salesforce" (2013). https://developer.salesforce.com/blogs/engineering/2013/01/implementing-idempotent-operations-with-salesforce (accessed 2026-12-22)
[^s3]: Salesforce Developers, "upsert()", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_upsert.htm (accessed 2026-12-22)
[^s4]: Salesforce Developers, "Considerations for Defining and Publishing Platform Events". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_considerations.htm (accessed 2026-12-22)
[^s5]: Salesforce Developers, "Identify and Match Event Messages with the EventUuid Field". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_event_uuid.htm (accessed 2026-12-22)
[^s6]: Trailhead, "App Integration Patterns: Optimize Salesforce Integration Patterns". https://trailhead.salesforce.com/content/learn/modules/app-integration-patterns/app-integration-patterns-3 (accessed 2026-12-22)
