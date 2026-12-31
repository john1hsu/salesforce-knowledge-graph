---
id: kt:pub-sub-api-limits
type: Limit
title: Pub/Sub API Limits
aliases: [Pub/Sub API allocations, Pub/Sub API and event allocations, gRPC Pub/Sub limits, num_requested limit]
domain: integration
summary: >-
  The caps that apply to Salesforce's gRPC Pub/Sub API: 1 MB per event and 4 MB per publish request, 1,000
  concurrent streams per gRPC channel, at most 100 events requested per subscription call, 60-second and
  270-second keepalive rules, 200 managed subscriptions per org, and the platform event publishing and
  delivery allocations that Pub/Sub traffic draws down.
release: "Winter '27"
status: current
exam_checked: 2026-12-31
broader: [kt:pub-sub-api, kt:governor-limits]
related: [kt:platform-event-allocations, kt:change-data-capture-allocations, kt:event-retention-and-replay, kt:managed-event-subscriptions]
relations:
  - {predicate: contrastsWith, object: kt:pushtopic-streaming-allocations}
  - {predicate: contrastsWith, object: kt:api-request-limits}
sources:
  - id: s1
    title: "Pub/Sub API and Event Allocations (Pub/Sub API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pub-sub-api/guide/allocations.html
    type: official-docs
    accessed: 2026-12-29
  - id: s2
    title: "Pull Subscription and Flow Control (Pub/Sub API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pub-sub-api/guide/flow-control.html
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "Subscribe RPC Method (Pub/Sub API RPC Method Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pub-sub-api/references/methods/subscribe-rpc.html
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "ManagedSubscribe RPC Method (Beta) (Pub/Sub API RPC Method Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pub-sub-api/references/methods/managedsubscribe-rpc.html
    type: official-docs
    accessed: 2026-12-29
  - id: s5
    title: "Default Platform Event Allocations for Event Publishing and Delivery (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-default.html
    type: official-docs
    accessed: 2026-12-29
created: 2026-12-29
---

# Pub/Sub API Limits

Pub/Sub API is Salesforce's gRPC interface for publishing and subscribing to platform events, change data capture (CDC) events and Real-Time Event Monitoring events. Its limits fall into two layers. The first layer belongs to the API itself: message and request sizes, streams per connection, how many events a client may ask for, and how long a quiet stream stays open.[^s1][^s2] The second layer is the event allocations of the products whose events it carries. Pub/Sub API has no separate delivery pool; it draws on the platform event, CDC and event monitoring allocations.[^s1][^s5] All figures below were verified against Salesforce documentation for Winter '27.

## Publishing limits

- **Event size**: one event message can be at most 1 MB. An oversized event fails in its own `PublishResult`, and the other events in the batch can still publish.[^s1]
- **Request size**: gRPC caps a `PublishRequest` at 4 MB. Above that the call fails with an `UNAVAILABLE` error and the server closes the stream.[^s1]
- **Recommended batch**: keep the total payload of one request at or below 3 MB and send no more than about 200 events per request.[^s1]
- **Hourly publishing allocation**: 250,000 events per hour in Performance, Unlimited, and Enterprise or Professional with the API add-on, and 50,000 in Developer Edition. It is a rolling one-hour window shared by every publishing method.[^s5]

Publishing through Pub/Sub API does not use the org's daily API request allocation, whereas publishing the same events through REST, SOAP or Bulk API does.[^s5] That makes Pub/Sub API the cheaper path for high-volume external publishers. When the hourly allocation is exceeded, the publish fails with `LIMIT_EXCEEDED`, and the events are neither published nor queued, so the client must retry them later.[^s5]

## Subscription and flow-control limits

Subscriptions are pull-based. The client states how many events it wants in `num_requested`, and the maximum is 100 per `Subscribe` or `ManagedSubscribe` call. A larger value is treated as 100.[^s2][^s3] If the client asks for more before the earlier amount is delivered, the new number is added to what is still owed. The documentation gives an example: request 100, receive 60, and the client may then request up to 60 more.[^s2] The server splits responses whose events total more than 3 MB.[^s2]

Idle streams have firm timing rules:

- With nothing pending, the client must send another fetch request within 60 seconds of the last response, or the stream closes and `Subscribe` must be called again.[^s2][^s3]
- With requested events still pending but none on the bus, the server sends an empty keepalive response within 270 seconds. That response carries the latest replay ID, which the client should store.[^s2][^s3]
- Replay options apply only in the first fetch request of a call. To move to a new position, the client must open a new `Subscribe` call.[^s3]

## Connection and managed-subscription limits

One gRPC channel supports up to 1,000 concurrent streams over its HTTP/2 connection, and publish and subscribe streams share that budget. Extra RPCs wait on the client until active ones finish. Salesforce warns that many RPCs on one channel can lower throughput and advises performance testing.[^s1]

Managed subscriptions, which store the replay position on the server, are in beta. An org can have at most 200 unique managed subscriptions.[^s1][^s4] A `ManagedSubscribe` client must commit a replay ID within 30 minutes of the last response that carried a commit result, whether or not events are pending. A managed subscription can't be shared between clients.[^s4]

## Delivery allocation and what happens when it runs out

Events delivered to Pub/Sub API subscribers count against the 24-hour event delivery allocation. CometD clients, `empApi` components and event relays share this allocation, and so do high-volume platform events and CDC. The defaults are 50,000 in Performance and Unlimited, 25,000 in Enterprise and in Professional with the API add-on, and 10,000 in Developer Edition.[^s5] Usage is counted per subscribed client, so two clients receiving the same 10,000 events use 20,000.[^s5]

When the delivery allocation is used up, Pub/Sub API returns the error code `sfdc.platform.eventbus.grpc.subscription.limit.exceeded` and disconnects the subscription.[^s5] Events stay on the bus for the 72-hour retention period, so a client that kept its last replay ID can resume once usage drops.[^s3][^s5] A platform events add-on moves delivery to a monthly entitlement and raises publishing capacity.[^s5]

## Design guidance

Size publish batches by bytes as well as by count, staying under 3 MB.[^s1] Use a moderate `num_requested` per topic, and keep a timer that sends the next fetch well inside the 60-second window.[^s2] Persist the replay ID from every response, including keepalives, so a disconnect from a timeout or an exhausted allocation costs no data.[^s3] Count every subscriber against delivery, and consolidate consumers behind middleware or event relays when many systems need the same stream.[^s5]

## Connections

These limits belong to **Pub/Sub API** and form one family of the platform's **governor limits** (both broader).[^s1] Delivery and publishing come from **platform event allocations** and **CDC allocations**, which Pub/Sub API shares with other clients.[^s5] The 72-hour window that makes resuming possible is covered under **event retention and replay**, and the 200-subscription cap applies to **managed event subscriptions**.[^s3][^s4] They **contrast with PushTopic streaming allocations**, which govern the legacy CometD Streaming API, and with **API request limits**, which Pub/Sub publishing does not consume.[^s5]

## Sources

[^s1]: Salesforce Developers, "Pub/Sub API and Event Allocations". https://developer.salesforce.com/docs/platform/pub-sub-api/guide/allocations.html (accessed 2026-12-29)
[^s2]: Salesforce Developers, "Pull Subscription and Flow Control". https://developer.salesforce.com/docs/platform/pub-sub-api/guide/flow-control.html (accessed 2026-12-29)
[^s3]: Salesforce Developers, "Subscribe RPC Method". https://developer.salesforce.com/docs/platform/pub-sub-api/references/methods/subscribe-rpc.html (accessed 2026-12-29)
[^s4]: Salesforce Developers, "ManagedSubscribe RPC Method (Beta)". https://developer.salesforce.com/docs/platform/pub-sub-api/references/methods/managedsubscribe-rpc.html (accessed 2026-12-29)
[^s5]: Salesforce Developers, "Default Platform Event Allocations for Event Publishing and Delivery". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-default.html (accessed 2026-12-29)
