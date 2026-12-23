---
id: kt:dead-letter-queue-pattern
type: Pattern
title: Dead Letter Queue Pattern
aliases: [dead-letter queue, DLQ, dead letter channel, poison message handling]
domain: integration
summary: >-
  A messaging pattern that moves a message to a separate holding queue after it has failed a set number of
  processing attempts, so one bad message cannot block or silently vanish from an asynchronous integration;
  in Salesforce designs it usually lives in middleware such as Anypoint MQ, because platform event triggers
  stop rather than park failed events.
release: "Winter '27"
status: concept
broader: [kt:integration-error-handling-and-retry, kt:event-driven-architecture]
related: [kt:anypoint-mq, kt:platform-events, kt:circuit-breaker-pattern, kt:idempotent-integration-design, kt:event-retention-and-replay, kt:integration-monitoring-and-alerting]
relations:
  - {predicate: dependsOn, object: kt:idempotent-integration-design}
  - {predicate: integratesWith, object: kt:anypoint-mq}
  - {predicate: integratesWith, object: kt:platform-events}
  - {predicate: integratesWith, object: kt:amazon-eventbridge}
sources:
  - id: s1
    title: "Retry Event Triggers with EventBus.RetryableException (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_apex_refire.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Email Notifications for Triggers in Error State (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/platform_events_subscribe_apex_email_notifications.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Event-Driven Architecture (Salesforce Architects Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/event-driven
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Configuring and Using Queues (Anypoint MQ)"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/mq/mq-queues
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Using dead-letter queues in Amazon SQS"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html
    type: partner
    accessed: 2026-12-23
  - id: s6
    title: "Maximize the Scalability and Performance of Salesforce Pub/Sub API"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/11/maximize-the-scalability-and-performance-of-salesforce-pub-sub-api
    type: official-blog
    accessed: 2026-12-23
created: 2026-12-23
---

# Dead Letter Queue Pattern

A dead letter queue (DLQ) is a separate queue that receives messages a consumer could not process successfully. Instead of retrying a broken message forever, or dropping it, the messaging system moves it aside after a set number of failed attempts so the rest of the stream keeps flowing and someone can inspect it later.[^s5] It is the "last stop" of an asynchronous retry design: retries handle transient faults, and the DLQ catches the messages that retries cannot fix, such as malformed payloads or records that violate a validation rule.

## How it works

The source queue carries a redrive rule that names the DLQ and a threshold. In Amazon SQS that threshold is `maxReceiveCount`, the number of times a consumer may receive a message before SQS moves it to the DLQ; a value of 1 moves a message after a single failed receive.[^s5] The DLQ must exist before it is configured and must sit in the same AWS account and Region as its source.[^s5] Anypoint MQ works the same way: when creating a queue you can assign a dead letter queue, and the DLQ must match the source queue's type, region and environment.[^s4]

Messages in a DLQ still expire. For SQS standard queues the original enqueue time is kept, so AWS advises giving the DLQ a longer retention period than the source queue; FIFO queues reset the timestamp when a message moves.[^s5] Ordering is the other trade-off. Anypoint MQ lets a FIFO queue use a DLQ but warns it then cannot guarantee strict ordering, and AWS similarly advises against a DLQ on a FIFO queue when exact order matters.[^s4][^s5]

## Where the DLQ lives in a Salesforce design

Salesforce's own event bus has no dead letter queue. An Apex platform event trigger can throw `EventBus.RetryableException` to have events resent after a growing delay, but it runs at most 10 times (the first run plus 9 retries); after that the trigger moves to an error state and stops processing new events.[^s1] Events published while it is in that state are not resent, and processing resumes only when the trigger is fixed and saved.[^s1] Salesforce emails the trigger's last modifier (and any Apex exception email recipients) when a trigger reaches the error state.[^s2] So the platform behaviour is closer to "stop the line" than to "park the bad message".

Architects therefore build the DLQ in one of three places:

- **In Apex:** check the retry count and, before the limit, take a fallback action instead of throwing again, such as saving the payload to a custom log object that admins can report on and reprocess.[^s1]
- **In middleware:** let MuleSoft consume Salesforce events or API calls and hand failures to an Anypoint MQ DLQ, where retention and redelivery are set per queue.[^s4][^s3]
- **In the cloud subscriber:** when events flow out through Event Relay to AWS, the AWS-side queue or rule can own the DLQ and its redrive.[^s5][^s3]

Event retention matters when choosing. Salesforce lists retention of 3 days for platform events, Change Data Capture, Pub/Sub API and Event Relay, while MuleSoft retention is as configured, so a subscriber that is down longer than the replay window needs its own durable store.[^s3]

## Gotchas

- **Reprocessing must be idempotent.** A trigger retry rolls back the trigger's DML first, but a replay from your own DLQ gets no such rollback, so make the writes safe to repeat.[^s1]
- **No automatic replay in Anypoint MQ.** Moving messages back out of a DLQ needs a flow or Admin API script of your own, so plan the redrive path up front.[^s4]
- **A full DLQ is an alert, not a log.** Monitor its depth and age; retries should be limited and logged so failures surface quickly instead of looping.[^s6]

## Connections

The DLQ is a specialisation of [[kt:integration-error-handling-and-retry]] and a standard element of [[kt:event-driven-architecture]]. It depends on [[kt:idempotent-integration-design]] so that parked messages can be replayed safely. On the platform it complements [[kt:platform-events]] retries and the limited [[kt:event-retention-and-replay]] window; in middleware it is a feature of [[kt:anypoint-mq]], and on AWS it pairs with [[kt:amazon-eventbridge]] targets. It sits beside [[kt:circuit-breaker-pattern]] as a resilience tool and needs [[kt:integration-monitoring-and-alerting]] to be useful.[^s3][^s4]

## Sources

[^s1]: Salesforce Developers, "Retry Event Triggers with EventBus.RetryableException".
[^s2]: Salesforce Developers, "Email Notifications for Triggers in Error State".
[^s3]: Salesforce Architects, "Event-Driven Architecture" decision guide.
[^s4]: MuleSoft Documentation, "Configuring and Using Queues".
[^s5]: Amazon Web Services, "Using dead-letter queues in Amazon SQS".
[^s6]: Salesforce Developers Blog, "Maximize the Scalability and Performance of Salesforce Pub/Sub API".
