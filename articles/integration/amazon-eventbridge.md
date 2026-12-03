---
id: kt:amazon-eventbridge
type: Product
title: Amazon EventBridge
aliases: [AWS EventBridge, EventBridge, EventBridge partner event bus]
domain: integration
summary: >-
  Amazon Web Services' serverless event router: event buses receive JSON events from AWS services, custom
  applications and SaaS partners, and rules match them to targets. In the Salesforce ecosystem it is the AWS end of
  Event Relay, receiving platform events and Change Data Capture events as a partner event source and sending events
  back to Salesforce through API destinations.
release: "Winter '27"
status: current
broader: [kt:event-driven-architecture, kt:cloud-computing]
related: [kt:platform-events, kt:change-data-capture, kt:named-credentials, kt:connected-apps, kt:platform-event-allocations, kt:integration-patterns]
relations:
  - {predicate: integratesWith, object: kt:event-relay}
  - {predicate: integratesWith, object: kt:aws-lambda}
  - {predicate: integratesWith, object: kt:amazon-appflow}
sources:
  - id: s1
    title: "Event bus concepts in Amazon EventBridge"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is-how-it-works-concepts.html
    type: partner
    accessed: 2026-12-03
  - id: s2
    title: "Event bus targets in Amazon EventBridge"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-targets.html
    type: partner
    accessed: 2026-12-03
  - id: s3
    title: "Amazon EventBridge quotas"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-quota.html
    type: partner
    accessed: 2026-12-03
  - id: s4
    title: "Receiving events from Salesforce in Amazon EventBridge"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-saas-salesforce.html
    type: partner
    accessed: 2026-12-03
  - id: s5
    title: "Event Relay"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/event-relay/overview
    type: official-docs
    accessed: 2026-12-03
  - id: s6
    title: "Salesforce Event Relay is Generally Available"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/10/salesforce-event-relay-is-generally-available
    type: official-blog
    accessed: 2026-12-03
  - id: s7
    title: "Event Relay's New Declarative Tools & Hyperforce Support"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/11/event-relays-new-declarative-tools-hyperforce-support
    type: official-blog
    accessed: 2026-12-03
created: 2026-12-03
---

# Amazon EventBridge

Amazon EventBridge is the event router of Amazon Web Services. An event bus receives events, which at their simplest are JSON objects, and delivers each one to zero or more targets, optionally reshaping it on the way.[^s1] Events come from three kinds of source: AWS services, your own applications, and SaaS partners.[^s1] For Salesforce teams, EventBridge matters because it is the AWS side of Event Relay. Salesforce streams platform events and Change Data Capture events into it without an integration app, and EventBridge can send events back to Salesforce, closing the loop.[^s5]

## How it works

Every AWS account has a **default event bus** that receives events from AWS services. Teams can add **custom event buses** for their own applications and **partner event buses** that receive events from SaaS partners such as Salesforce.[^s1] A **rule** belongs to one bus and either matches an event pattern against an event's metadata and content or runs on a schedule. Scheduled rules are now treated as legacy, and AWS steers timed work to EventBridge Scheduler.[^s1] A rule that matches sends the event to its **targets**, which include Lambda functions, Step Functions state machines, SQS queues, SNS topics, Kinesis streams, other event buses in the same or another account, and **API destinations**, which are HTTPS endpoints called with credentials held in a connection.[^s2][^s1] EventBridge needs permission to reach each target, usually through an IAM execution role.[^s2] Other features include archive and replay and a schema registry.[^s1]

## EventBridge with Salesforce

There are two documented ways to get Salesforce events onto an EventBridge bus. Event Relay sends events from the Salesforce event bus straight to a partner event bus, while an Amazon AppFlow flow with Salesforce as its source suits AppFlow-based data flows.[^s4] For Event Relay, the Salesforce admin sets up a named credential that holds the AWS account ID and Region, plus a platform event channel naming the events to relay.[^s6] A 2023 update added an Event Relays page in Setup alongside the Tooling API, and from Winter '24 relays also work for Hyperforce orgs.[^s7] Creating the relay makes a matching partner event source appear in EventBridge in a pending state. An AWS user associates that source with an event bus, the relay is started in Salesforce, and rules on the bus then filter and route the events.[^s4][^s7]

Traffic can also flow the other way. An EventBridge rule can target an API destination that calls a Salesforce endpoint to publish platform events, which Flows or Apex triggers then process.[^s4][^s6] Salesforce runs the relay as a managed subscription: it tracks relay state and resumes delivery after temporary AWS connectivity problems without resending events already received.[^s6]

## Limits and gotchas

- On the classic rule-based bus, a rule can have at most five targets, and that limit can't be raised.[^s3][^s2]
- The default is 300 rules per event bus (100 in a couple of Regions) and 100 event buses per account per Region, both adjustable.[^s3]
- PutEvents throughput varies by Region: 10,000 requests per second in us-east-1, us-west-2 and eu-west-1, and 400 in the smallest Regions.[^s3]
- Each API destination is limited to 300 invocations per second. Throttled calls are delayed rather than dropped, which matters when sending bursts back to Salesforce.[^s3]
- Event Relay itself is free, but every event it delivers counts against the org's event delivery entitlement, which can be raised with platform event add-ons.[^s6]
- A new relay starts in a Stopped state. Nothing flows until the partner event source is associated with a bus in AWS and the relay is set to run.[^s7]

## When to use it (and when not)

Choose EventBridge with Event Relay when the consumers of Salesforce events live in AWS. EventBridge rules can fan one event out to many AWS services, so you don't need to write and run your own integration app to subscribe.[^s5][^s2] Use AppFlow into EventBridge instead when the job is a scheduled or bulk data flow rather than a real-time relay of the event bus. AppFlow also offloads payloads over 1 MB to S3 and sends a pointer event.[^s4] Event Relay targets AWS specifically, so consumers on other platforms need a different subscription route into the Salesforce event bus.[^s5]

## Connections

Amazon EventBridge sits under `kt:event-driven-architecture` and `kt:cloud-computing`, because it is a managed publish/subscribe router.[^s1] It **integrates with** `kt:event-relay`, where each relay becomes a partner event source carrying `kt:platform-events` and `kt:change-data-capture` events.[^s5][^s6] Relays authenticate to AWS through `kt:named-credentials`, and delivered events draw on `kt:platform-event-allocations`.[^s6] On the AWS side it **integrates with** `kt:aws-lambda` and other targets, and with `kt:amazon-appflow` as the second way to bring Salesforce data into a bus.[^s2][^s4] The return path through API destinations relies on a Salesforce connected app for OAuth, so it touches `kt:connected-apps`. The overall shape is one of the event-driven `kt:integration-patterns`.[^s4][^s5]

## Sources

[^s1]: Amazon Web Services, "Event bus concepts in Amazon EventBridge". https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-what-is-how-it-works-concepts.html (accessed 2026-12-03)
[^s2]: Amazon Web Services, "Event bus targets in Amazon EventBridge". https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-targets.html (accessed 2026-12-03)
[^s3]: Amazon Web Services, "Amazon EventBridge quotas". https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-quota.html (accessed 2026-12-03)
[^s4]: Amazon Web Services, "Receiving events from Salesforce in Amazon EventBridge". https://docs.aws.amazon.com/eventbridge/latest/userguide/eb-saas-salesforce.html (accessed 2026-12-03)
[^s5]: Salesforce Developers, "Event Relay". https://developer.salesforce.com/docs/platform/event-relay/overview (accessed 2026-12-03)
[^s6]: Salesforce Developers Blog, "Salesforce Event Relay is Generally Available". https://developer.salesforce.com/blogs/2022/10/salesforce-event-relay-is-generally-available (accessed 2026-12-03)
[^s7]: Salesforce Developers Blog, "Event Relay's New Declarative Tools & Hyperforce Support". https://developer.salesforce.com/blogs/2023/11/event-relays-new-declarative-tools-hyperforce-support (accessed 2026-12-03)
