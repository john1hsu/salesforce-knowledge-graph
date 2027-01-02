---
id: kt:claim-check-pattern
type: Pattern
title: Claim Check Pattern
aliases: [claim check, claim-check, reference-based messaging, store in library pattern]
domain: integration
summary: >-
  A messaging pattern that stores a large message body in an external data store and sends only a small
  reference (the claim check) through the event bus or queue; subscribers use the reference to fetch the body when
  they are ready. Salesforce Architects publish it as a design pattern and reference diagram.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:event-driven-architecture]
related: [kt:integration-payload-size-limits, kt:event-payload-design, kt:large-file-transfer-integration, kt:reference-architectures, kt:idempotent-integration-design]
relations:
  - {predicate: governedBy, object: kt:platform-event-allocations}
  - {predicate: integratesWith, object: kt:platform-events}
  - {predicate: integratesWith, object: kt:anypoint-mq}
  - {predicate: integratesWith, object: kt:heroku-postgres}
  - {predicate: integratesWith, object: kt:amazon-s3}
sources:
  - id: s1
    title: "Claim Check (Design Patterns)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/design/design-patterns/claim-check-pattern/
    type: official-docs
    accessed: 2027-01-02
  - id: s2
    title: "Claim Check (Reference Diagrams: Interaction Process Flow)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/reference-diagrams/guide/claim-check
    type: official-docs
    accessed: 2027-01-02
  - id: s3
    title: "Common Platform Event Allocations (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_limits_common.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s4
    title: "FAQ: Anypoint MQ"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/mq/mq-faq
    type: official-docs
    accessed: 2027-01-02
  - id: s5
    title: "Claim Check pattern (Azure Architecture Center)"
    publisher: Microsoft
    url: https://learn.microsoft.com/azure/architecture/patterns/claim-check
    type: partner
    accessed: 2027-01-02
  - id: s6
    title: "Claim Check (Enterprise Integration Patterns)"
    publisher: Enterprise Integration Patterns (Gregor Hohpe, Bobby Woolf)
    url: https://enterpriseintegrationpatterns.com/StoreInLibrary.html
    type: textbook
    accessed: 2027-01-02
created: 2027-01-02
---

# Claim Check Pattern

The **Claim Check** pattern keeps messages small by taking the bulky data out of them. The sender stores the data in a persistent store, puts a unique key (the claim check) in the message instead, and a later component uses that key to retrieve the data.[^s6] The name comes from an airport luggage check: you hand over the bag and keep a ticket to collect it at the destination.[^s6] Salesforce Architects publish Claim Check both as a design pattern and as an interaction-flow reference diagram.[^s1][^s2]

## How it works

The Salesforce reference diagram shows the flow in four steps. A record change publishes an event to an event bus; the event's body is saved in a separate data store; the header, carrying the claim check, goes to the subscriber; and the subscriber uses the claim check to fetch the body when it is ready to process it.[^s2] In the original Enterprise Integration Patterns description, a "check luggage" step generates the key, stores the data under it, and strips the data from the message, and a Content Enricher later restores it.[^s6]

Microsoft's guidance adds an ordering rule: publish the claim check only after the payload has been saved, so the messaging system never holds the payload at all.[^s5] The store then applies its own access controls and lifecycle policies.[^s5]

The Salesforce design-pattern page describes a Heroku pipeline. Only a header travels through Kafka, while each transformation step writes a new representation of the data to the message store and the final version lands in Postgres.[^s1] It names an S3 bucket or a secondary Postgres database as typical message stores.[^s1]

## Why use it on Salesforce

Salesforce and MuleSoft messaging channels have hard size ceilings:

- Platform events: the maximum event message size you can publish is 1 MB in every edition, and event objects with hundreds of custom fields or many long text areas can hit it.[^s3]
- Kafka on Heroku: the design-pattern page gives a 1 MB default message limit and says Kafka performs best with messages of about 1 KB.[^s1]
- Anypoint MQ: payloads can be up to 10 MB, and non-text payloads converted to strings can grow past that and fail.[^s4]

For larger data, the Anypoint MQ FAQ suggests either splitting the message or storing the payload in a file system or blob storage and sending a pointer to it, which is a claim check.[^s4] Beyond size, the Salesforce page lists two benefits: smaller messages use less Kafka storage and allow longer retention, and if a transformation step fails, the in-transit data is not lost and can be inspected to find where it was corrupted.[^s1]

## Limits and gotchas

- The message store holds complete copies of the data, so it must meet your security policies, including encryption and access control.[^s1]
- The store needs enough throughput and capacity to handle many large messages at once.[^s1]
- With Anypoint MQ, sender and receiver must both manage access to the external storage, and messages may arrive out of order unless a FIFO queue is used.[^s4]
- Saving the payload and publishing the token are not atomic, so a failure can leave an orphaned payload or a token that points to nothing.[^s5]
- Decide who deletes stored payloads, and keep their retention at least as long as the message's; don't put security tokens inside the claim check itself.[^s5]
- Consumers should be idempotent, since the same claim check can be delivered more than once.[^s5]

## When to use it (and when not)

Use it when payloads regularly exceed the channel's maximum size, when large messages slow the broker, or when sensitive data should not pass through the messaging layer or its monitoring tools.[^s5] Avoid it when the lowest possible latency matters more than payload size, when the transport can already carry the payload, or when the two systems can't share a store.[^s5] Alternatives include compressing the payload or splitting it into parts and reassembling them later.[^s5]

## Connections

Claim Check is one of the `kt:integration-patterns` and a building block of `kt:event-driven-architecture`; Salesforce lists its interaction flow in the `kt:reference-architectures` gallery.[^s2] It exists to work around `kt:integration-payload-size-limits`, such as the 1 MB publish size in `kt:platform-event-allocations` that governs `kt:platform-events`, and it informs `kt:event-payload-design`.[^s3] With `kt:anypoint-mq` it is MuleSoft's suggested route past the 10 MB cap, and it overlaps with `kt:large-file-transfer-integration`.[^s4] Salesforce's Heroku version uses `kt:heroku-postgres` or `kt:amazon-s3` as the message store.[^s1] Because claim checks can be redelivered, consumers should follow `kt:idempotent-integration-design`.[^s5]

## Sources

[^s1]: Salesforce Architects, "Claim Check (Design Patterns)". https://architect.salesforce.com/design/design-patterns/claim-check-pattern/ (accessed 2027-01-02)
[^s2]: Salesforce Architects, "Claim Check (Reference Diagrams: Interaction Process Flow)". https://architect.salesforce.com/docs/architect/reference-diagrams/guide/claim-check (accessed 2027-01-02)
[^s3]: Salesforce Developers, "Common Platform Event Allocations". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_limits_common.htm (accessed 2027-01-02)
[^s4]: MuleSoft, "FAQ: Anypoint MQ". https://docs.mulesoft.com/mq/mq-faq (accessed 2027-01-02)
[^s5]: Microsoft, "Claim Check pattern (Azure Architecture Center)". https://learn.microsoft.com/azure/architecture/patterns/claim-check (accessed 2027-01-02)
[^s6]: Enterprise Integration Patterns, "Claim Check". https://enterpriseintegrationpatterns.com/StoreInLibrary.html (accessed 2027-01-02)
