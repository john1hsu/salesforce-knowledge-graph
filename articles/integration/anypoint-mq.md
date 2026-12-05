---
id: kt:anypoint-mq
type: Product
title: Anypoint MQ
aliases: [MuleSoft Anypoint MQ, Anypoint Message Queue]
domain: integration
summary: >-
  MuleSoft's multi-tenant, cloud-hosted message queuing service on Anypoint Platform, offering managed standard and
  FIFO queues, dead-letter queues and publish/subscribe message exchanges for asynchronous messaging between Mule and
  non-Mule applications.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:cloudhub, kt:cloudhub-2, kt:mule-runtime-engine, kt:event-driven-architecture]
relations:
  - {predicate: partOf, object: kt:mulesoft-anypoint-platform}
  - {predicate: implements, object: kt:event-driven-architecture}
  - {predicate: contrastsWith, object: kt:platform-events}
  - {predicate: integratesWith, object: kt:mulesoft-government-cloud}
sources:
  - id: s1
    title: "Anypoint MQ Overview"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/mq/
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Configuring and Using Queues"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/mq/mq-queues
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Sending Messages to Multiple Queues Using Message Exchanges"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/anypoint-mq/mq-exchanges
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "FAQ: Anypoint MQ"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/mq/mq-faq
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Anypoint MQ Release Notes"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/release-notes/mq/mq-release-notes
    type: official-docs
    accessed: 2026-12-05
  - id: s6
    title: "Anypoint MQ REST APIs"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/mq/mq-apis
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# Anypoint MQ

Anypoint MQ is MuleSoft's multi-tenant, cloud-based message queuing service. A publisher sends a message to a hosted queue or message exchange, and one or more consuming applications retrieve it later, so the two sides never need to be online at the same time.[^s1] It is not part of the Anypoint Platform trial: it requires a paid platform package or subscription that includes the Anypoint MQ add-on.[^s1] Mule applications reach it through the Anypoint MQ Connector, and non-Mule clients such as Node.js services or IoT devices use its REST APIs.[^s1]

## How it works

Consumers retrieve messages by long polling: the broker holds the request open until messages arrive and then returns a batch.[^s1] Retrieving a message locks it, which makes it invisible to other consumers for the acknowledgment timeout. If the consumer acknowledges (ACK), the message is deleted; a negative acknowledgment (NACK), or a timeout that expires, makes it visible again for another attempt. A locked message does not hold up the rest of the queue.[^s1]

There are two queue types:[^s2]

- **Standard queues** give at-least-once delivery with no guaranteed order and occasional duplicates, and allow up to 120,000 in-flight messages per queue.[^s2]
- **FIFO queues** give strict ordering and exactly-once delivery, with up to 10 in-flight messages per message group and no limit on the number of groups.[^s2]

Either kind can be assigned a **dead-letter queue** that collects messages which could not be delivered. The FAQ notes there is no built-in replay, so moving messages back from a DLQ needs a flow of your own.[^s4] **Message exchanges** add publish/subscribe fan-out: by default an exchange copies every message to all queues bound to it, and routing rules can restrict delivery to matching queues. An exchange accepts publishes only; consumers always read from a queue.[^s3] Standard exchanges bind only standard queues, and FIFO exchanges bind only FIFO queues.[^s3]

Three REST APIs sit alongside the connector. The Broker API publishes, consumes and acknowledges messages; the Admin API creates and manages queues, exchanges and client apps; and the Stats API reports queue and exchange metrics.[^s6]

## Limits and gotchas

Figures below were checked against the MuleSoft documentation on 2026-12-05 (Salesforce Winter '27 timeframe).[^s2]

- A message can be at most 10 MB, and non-text payloads converted to strings can grow past that and fail as too large.[^s1] For bigger data, the FAQ suggests splitting the message or a claim-check pattern with blob storage.[^s4]
- The maximum message TTL is two weeks, and the maximum acknowledgment timeout is 12 hours; shorter timeouts are advised on FIFO queues to avoid blocking a message group.[^s2]
- Delivery delay can be set from 0 seconds to 15 minutes. Standard queues allow a per-message override; FIFO queues do not, and changing a FIFO queue's delay applies to messages already queued.[^s2]
- FIFO queues are limited to 300 transactions per second, or up to 3,000 messages per second when reading and writing in batches of 10; standard queues and exchanges have no stated TPS ceiling.[^s4]
- An exchange can bind at most 450 queues, but only 25 when routing rules are used.[^s3] A successful publish means only that the broker accepted the message, not that any queue received it.[^s3]
- Access control works per environment and business group, not per queue, and Anypoint MQ cannot run on-premises.[^s4]
- Queues and exchanges cannot be shared across regions. Within a region the service spans several availability zones; standard queues can also enable cross-region failover to a broker-managed fallback queue.[^s4]
- Messages are encrypted in transit with TLS 1.2 and, for encrypted queues, at rest with AES-256 GCM. Only the message body is encrypted, not headers or properties.[^s4]
- Billing is driven by API requests, and one retrieve call for up to 10 messages counts as a single request even when the queue is empty, so aggressive polling of idle queues adds cost.[^s4]

## Recent changes

Release 2.18.0 (April 2026) added FIFO message exchanges, so several FIFO queues can be bound to one exchange.[^s5] Earlier releases brought Hyperforce availability with the Canada and Japan clouds (2.17.0, December 2024), encryption selected by default for new queues (2.15.0), and cross-region failover for standard queues, which needs connector 4.0.7 (2.14.0, May 2024).[^s5]

## When to use it (and when not)

Use Anypoint MQ when Mule applications need durable, decoupled hand-offs, such as buffering spikes between API layers, fanning one event out to several consumers, or guaranteeing ordered processing with FIFO queues.[^s1] It is a better fit than synchronous request-reply calls when the consumer may be slow or temporarily down. For on-premises messaging, the FAQ points to a self-managed broker such as Apache ActiveMQ instead.[^s4]

## Connections

Anypoint MQ is **part of** the `kt:mulesoft-anypoint-platform` and is typically consumed by Mule apps running on the `kt:mule-runtime-engine`, whether deployed to `kt:cloudhub` or `kt:cloudhub-2`.[^s1] It **implements** the queue and publish/subscribe side of `kt:event-driven-architecture` for MuleSoft integrations.[^s3] It **contrasts with** Salesforce `kt:platform-events`: platform events run on the event bus inside a Salesforce org, while Anypoint MQ is a separately licensed broker in MuleSoft's cloud for app-to-app messaging.[^s1] It also **integrates with** `kt:mulesoft-government-cloud`, where encrypted queues, exchanges and the REST APIs are available but unencrypted queues are not.[^s1]

## Sources

[^s1]: MuleSoft (Salesforce), "Anypoint MQ Overview". https://docs.mulesoft.com/mq/ (accessed 2026-12-05)
[^s2]: MuleSoft (Salesforce), "Configuring and Using Queues". https://docs.mulesoft.com/mq/mq-queues (accessed 2026-12-05)
[^s3]: MuleSoft (Salesforce), "Sending Messages to Multiple Queues Using Message Exchanges". https://docs.mulesoft.com/anypoint-mq/mq-exchanges (accessed 2026-12-05)
[^s4]: MuleSoft (Salesforce), "FAQ: Anypoint MQ". https://docs.mulesoft.com/mq/mq-faq (accessed 2026-12-05)
[^s5]: MuleSoft (Salesforce), "Anypoint MQ Release Notes". https://docs.mulesoft.com/release-notes/mq/mq-release-notes (accessed 2026-12-05)
[^s6]: MuleSoft (Salesforce), "Anypoint MQ REST APIs". https://docs.mulesoft.com/mq/mq-apis (accessed 2026-12-05)
