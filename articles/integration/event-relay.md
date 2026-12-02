---
id: kt:event-relay
type: Feature
title: Event Relay
aliases: [Salesforce Event Relay, Event Relay for AWS, Event Bus Relay, Salesforce Event Bus Relay, EventRelayConfig]
domain: integration
summary: >-
  A Salesforce-managed subscription that streams platform events and Change Data Capture events from a channel on the
  Salesforce event bus to Amazon EventBridge as a partner event source, without custom middleware.
release: "Winter '27"
status: current
broader: [kt:event-driven-architecture, kt:platform-events]
related: [kt:change-data-capture, kt:pub-sub-api, kt:platform-event-channel-member, kt:hyperforce]
relations:
  - {predicate: dependsOn, object: kt:named-credentials}
  - {predicate: configuredVia, object: kt:tooling-api}
  - {predicate: integratesWith, object: kt:amazon-eventbridge}
  - {predicate: governedBy, object: kt:platform-event-allocations}
  - {predicate: alternativeTo, object: kt:pub-sub-api}
sources:
  - id: s1
    title: "Event Relay (Salesforce Developers)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/event-relay/overview
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "EventRelayConfig (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-eventrelayconfig.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Salesforce Event Relay is Generally Available"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/10/salesforce-event-relay-is-generally-available
    type: official-blog
    accessed: 2026-12-02
  - id: s4
    title: "Event Relay's New Declarative Tools & Hyperforce Support"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/11/event-relays-new-declarative-tools-hyperforce-support
    type: official-blog
    accessed: 2026-12-02
  - id: s5
    title: "Default Platform Event Allocations for Event Publishing and Delivery (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-default.html
    type: official-docs
    accessed: 2026-12-02
  - id: s6
    title: "Receiving events from Salesforce in Amazon EventBridge"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-saas-salesforce.html
    type: partner
    accessed: 2026-12-02
created: 2026-12-02
---

# Event Relay

Event Relay is Salesforce's native bridge from its event bus to Amazon Web Services. It sends platform events and
Change Data Capture (CDC) events to Amazon EventBridge without an integration app in between, and EventBridge API
destinations can carry events back into Salesforce, which makes the overall integration bidirectional.[^s1]
Salesforce announced it as generally available for AWS on October 31, 2022, describing it as a managed subscription
that listens on the event bus and delivers in real time while Salesforce does basic health monitoring.[^s3]

## How it works

A relay is built from three pieces. A **named credential** holds the target AWS account ID and region, a
**platform event channel** (with one channel member per event) defines which events are relayed, and the relay
configuration ties the two together.[^s3][^s6] The configuration is the `EventRelayConfig` Tooling API object,
available since API version 54.0. Its `DestinationResourceName` points at the named credential with the `callout:`
prefix, and its `EventChannel` names the custom channel, such as `MyRelayChannel__chn`.[^s2]

Creating the configuration makes a matching **partner event source** appear in the EventBridge console in a
pending state. An AWS administrator associates that source with an event bus, then the relay is started on the
Salesforce side, and EventBridge rules filter the events and route them to targets.[^s6] Each relay surfaces as its
own partner event source, and EventBridge rules can fan events out to many AWS services.[^s3]

Since the Winter '24 release, relays can also be created and monitored declaratively. The Setup **Event Relays**
page shows each relay's status, named credential and channel, and the creation wizard asks for the credential,
the channel and an error recovery option.[^s4] A new relay starts in the stopped state, so it does nothing until
the AWS side accepts the event source and an admin sets the relay to run.[^s4]

## States, recovery and replay

`EventRelayConfig.State` takes `RUN`, `STOP` (the default) or `PAUSE`, with `DELETE` reserved. Stopping a relay
discards its position, while pausing keeps it so delivery can resume where it left off.[^s2] The `RelayOption`
field (API 56.0+) sets replay recovery: `LATEST` starts with new events, while `EARLIEST` resends events still held
on the bus, which keeps events for up to three days.[^s2] After a temporary AWS connectivity problem, the relay
resumes from the events it had already delivered and avoids redelivering them.[^s3]

## Limits and gotchas

- **Delivery allocation.** Relays are API subscribers, so every event they deliver counts against the org's 24-hour event delivery allocation.[^s5]
- **Shared pool.** That allocation is shared with Pub/Sub API, CometD and `empApi` clients, and usage from all of them is added together.[^s5]
- **Default delivery numbers.** The defaults are 50,000 (Performance and Unlimited), 25,000 (Enterprise and Professional with API add-on) and 10,000 (Developer Edition) delivered events in 24 hours.[^s5]
- **Raising it.** A platform events add-on raises delivery and moves usage to a monthly entitlement model.[^s5]
- **Price.** The GA announcement says the relay itself is free; the cost is in the delivered events it consumes.[^s3]
- **Mostly immutable config.** Only `state` and `relayOption` are updatable; changing the channel or named credential means a new relay.[^s2]
- **Permissions.** Querying a relay needs View Setup and Configuration, and creating, updating or deleting one needs Customize Application.[^s2]
- **Hosting.** Since Winter '24, relays support orgs on Hyperforce as well as orgs in Salesforce data centers.[^s4]

## When to use it (and when not)

Choose Event Relay when the consumer lives in AWS and EventBridge can route events to Lambda, Step Functions, queues
or other services; it removes the need to build and host a subscriber client.[^s1][^s3] When the subscriber is not
on AWS, or needs fine control over flow and replay per client, a Pub/Sub API client is the usual alternative; both
draw from the same delivery allocation.[^s5] AWS also documents Amazon AppFlow as a second route for Salesforce
events into EventBridge, which suits AppFlow-based data flows rather than real-time relays of the event bus.[^s6]

## Connections

- **Broader:** `kt:event-driven-architecture` is the pattern the relay serves, and `kt:platform-events` is the event product it forwards, alongside CDC events.[^s1][^s3]
- **Related:** `kt:change-data-capture` supplies change events, `kt:platform-event-channel-member` defines what the relay channel carries, and `kt:hyperforce` hosts supported orgs.[^s3][^s4][^s6]
- **Depends on / configured via:** `kt:named-credentials` stores the AWS target, and `kt:tooling-api` exposes `EventRelayConfig`.[^s2][^s3]
- **Integrates with:** `kt:amazon-eventbridge`, where each relay becomes a partner event source.[^s6]
- **Governed by / alternative to:** `kt:platform-event-allocations` caps delivered events, and `kt:pub-sub-api` is the client-built alternative.[^s5]

## Sources

[^s1]: Salesforce Developers, "Event Relay". https://developer.salesforce.com/docs/platform/event-relay/overview (accessed 2026-12-02)
[^s2]: Salesforce Developers, "EventRelayConfig (Tooling API Developer Guide)". https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-eventrelayconfig.html (accessed 2026-12-02)
[^s3]: Salesforce Developers Blog, "Salesforce Event Relay is Generally Available". https://developer.salesforce.com/blogs/2022/10/salesforce-event-relay-is-generally-available (accessed 2026-12-02)
[^s4]: Salesforce Developers Blog, "Event Relay's New Declarative Tools & Hyperforce Support". https://developer.salesforce.com/blogs/2023/11/event-relays-new-declarative-tools-hyperforce-support (accessed 2026-12-02)
[^s5]: Salesforce Developers, "Default Platform Event Allocations for Event Publishing and Delivery". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-default.html (accessed 2026-12-02)
[^s6]: Amazon Web Services, "Receiving events from Salesforce in Amazon EventBridge". https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-saas-salesforce.html (accessed 2026-12-02)
