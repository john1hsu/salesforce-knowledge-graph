---
id: kt:logging-strategy
type: Concept
title: Logging Strategy
aliases: [Salesforce logging strategy, application logging strategy, logging and error-capture strategy, logging framework design]
domain: architecture-practice
summary: >-
  The architect's plan for what a Salesforce solution records about its own behaviour, how log entries survive a
  failed transaction, where they are stored and for how long, and how they are read; it combines platform telemetry
  such as Event Monitoring and debug logs with a custom application log built on platform events and custom or big objects.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs, kt:non-functional-requirements]
related: [kt:observability, kt:apex-logging-and-debug-logs, kt:event-monitoring, kt:flow-logging, kt:integration-error-handling-and-retry, kt:nebula-logger]
relations:
  - {predicate: dependsOn, object: kt:platform-events}
  - {predicate: dependsOn, object: kt:big-objects}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Decoupled Publishing and Subscription (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-considerations-decoupled-processes.html
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "CodeLive: Log You Some Events for Great Good"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/12/codelive-log-you-some-events-for-great-good
    type: official-blog
    accessed: 2027-01-01
  - id: s3
    title: "An Architect's Guide to Event Monitoring"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/architect-guide-event-monitoring/
    type: official-blog
    accessed: 2027-01-01
  - id: s4
    title: "The Big Objects Playbook: Payload Capture and Replay"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/06/big-objects-playbook-payload-capture-and-replay
    type: official-blog
    accessed: 2027-01-01
  - id: s5
    title: "NebulaLogger (jongpie/NebulaLogger)"
    publisher: GitHub
    url: https://www.Github.com/jongpie/NebulaLogger
    type: community
    accessed: 2027-01-01
created: 2027-01-01
---

# Logging Strategy

A **logging strategy** is the part of a Salesforce solution design that decides what the system records about its own behaviour, how those records survive failures, where they live, how long they are kept and who reads them. The platform already produces a lot of telemetry: Event Monitoring copies dozens of event types into log files and queryable objects, and debug logs trace single transactions.[^s3] Neither is a durable application log. Event Log Files are not a permanent system of record because of their retention limits and gaps, and debug logs are kept for only a day.[^s3] So the strategy usually pairs platform telemetry with a custom application log that the team designs and owns.

## Core decisions

- **What to log and at which level.** Decide which events matter (unexpected exceptions, integration calls, key business steps) and use levels such as ERROR, WARN, INFO and DEBUG so that production can run lean and be made verbose on demand.[^s5]
- **How a log survives a rollback.** A log record written with ordinary DML is rolled back with the transaction when an uncaught exception fires, which deletes the evidence of the failure.[^s2] Publishing the log as a platform event avoids this, because an immediately published event is not rolled back.[^s2]
- **Where entries are stored.** A platform event trigger can write entries to a custom object for easy reporting, though the CodeLive authors suggest a big object or similar store for production volumes.[^s2] Big objects suit append-heavy, write-once data and do not count against standard data storage.[^s4]
- **How long entries are kept.** Set a retention period per log type and purge on a schedule; Nebula Logger, for example, defaults to 14 days and runs a batch purger.[^s5] Regulatory logs may need years, which points to a big object or an external archive.[^s4]
- **Which platform telemetry to add.** Event Monitoring covers user and system activity, with Event Log Files kept up to a year under a paid license and only one day on the free tier.[^s3] Plan to export what must be kept longer to a SIEM or Data Cloud.[^s3]

## The publish-immediately pattern

The common Salesforce pattern buffers log messages in a singleton Apex class during the transaction and publishes them as a platform event at the end or in a catch block.[^s2] A trigger on that event then saves the entries, in a separate transaction, to whatever store the strategy chose.[^s2] This depends on the event's publish behaviour. With **Publish Immediately**, the event goes out outside the database transaction, so a subscriber cannot assume that the publisher's changes were committed.[^s1] With **Publish After Commit**, the event is sent only after the transaction commits.[^s1] Logging wants the first behaviour, since the point is to keep entries from failed transactions; business events that depend on committed records usually want the second.[^s1][^s2]

For integrations, the same idea extends to payload capture: a platform event trigger writes every inbound payload to a big object with `Database.insertImmediate` before business logic runs, and failures go to a custom error object for retry.[^s4] This matters because high-volume platform events stay on the event bus for at most 72 hours.[^s4]

## Build or adopt a framework

Teams rarely need to build a logger from scratch. Nebula Logger is an open-source, MIT-licensed framework that logs from Apex, Lightning components, Flow, OmniStudio and integrations.[^s5] By default it publishes `LogEntryEvent__e` platform events and then saves `Log__c` and `LogEntry__c` records, with settings in a hierarchy custom setting and custom metadata, plus rules for masking sensitive data.[^s5] Whatever the choice, the strategy should also cover who is alerted on errors and how logs are kept free of personal data.

## Gotchas

- A logger that uses synchronous DML loses its entries when the transaction fails; Nebula Logger warns that its synchronous save method rolls back with an exception.[^s5]
- Big objects do not fire triggers or flows, cannot be updated in place, and have a composite index that cannot change after deployment, so design the log schema up front.[^s4]
- Event Log Objects data arrives 25 to 45 minutes after the event, so they are not a real-time alerting source; use real-time events or Transaction Security for that.[^s3]

## Connections

Logging strategy sits under `kt:solution-design-tradeoffs` and `kt:non-functional-requirements`, since supportability and auditability are quality attributes the architect must design for, and it is a task of the `kt:salesforce-architect`.[^s3] It is the application-log slice of `kt:observability`, and it draws on platform sources: `kt:apex-logging-and-debug-logs` for developer tracing, `kt:event-monitoring` for user and system activity, and `kt:flow-logging` for flow runs.[^s3] Its usual mechanism depends on `kt:platform-events` for rollback-safe publishing and on `kt:big-objects` for high-volume retention.[^s2][^s4] `kt:integration-error-handling-and-retry` relies on the same captured payloads, and `kt:nebula-logger` is a widely used ready-made framework.[^s5]

## Sources

[^s1]: Salesforce Developers, "Decoupled Publishing and Subscription (Platform Events Developer Guide)". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-considerations-decoupled-processes.html (accessed 2027-01-01)
[^s2]: Kevin Poorman, "CodeLive: Log You Some Events for Great Good", Salesforce Developers Blog, 2020. https://developer.salesforce.com/blogs/2020/12/codelive-log-you-some-events-for-great-good (accessed 2027-01-01)
[^s3]: Dave Norris, "An Architect's Guide to Event Monitoring", Salesforce, 2025. https://www.salesforce.com/blog/architect-guide-event-monitoring/ (accessed 2027-01-01)
[^s4]: Laxman Vattam, "The Big Objects Playbook: Payload Capture and Replay", Salesforce Developers Blog, 2026. https://developer.salesforce.com/blogs/2026/06/big-objects-playbook-payload-capture-and-replay (accessed 2027-01-01)
[^s5]: jongpie, "NebulaLogger", GitHub. https://www.Github.com/jongpie/NebulaLogger (accessed 2027-01-01)
