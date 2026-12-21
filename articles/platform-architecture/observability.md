---
id: kt:observability
type: ExternalConcept
title: Observability
aliases: [system observability, application observability, telemetry-based monitoring]
domain: platform-architecture
summary: >-
  The ability to understand what a running system is doing from the telemetry it emits (logs, metrics and traces);
  on Salesforce it is assembled from Event Monitoring, debug logs, Scale Center and, off-platform, OpenTelemetry-based
  tooling for MuleSoft and Heroku.
release: "Winter '27"
status: concept
broader: [kt:non-functional-requirements]
related: [kt:opentelemetry, kt:event-monitoring, kt:scale-center, kt:apex-logging-and-debug-logs, kt:anypoint-monitoring, kt:agentforce-observability]
relations:
  - {predicate: dependsOn, object: kt:event-monitoring}
  - {predicate: dependsOn, object: kt:opentelemetry}
sources:
  - id: s1
    title: "Observability primer"
    publisher: OpenTelemetry project
    url: https://opentelemetry.io/docs/concepts/observability-primer/
    type: standards-body
    accessed: 2026-12-21
  - id: s2
    title: "An Architect's Guide to Event Monitoring"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/architect-guide-event-monitoring/
    type: official-blog
    accessed: 2026-12-21
  - id: s3
    title: "One Trillion Transactions Monthly: How Salesforce's Observability Platform Scales with Zero-Code Instrumentation and Open Standards"
    publisher: Salesforce Engineering
    url: https://engineering.salesforce.com/one-trillion-transactions-monthly-how-salesforces-observability-platform-scales-with-zero-code-instrumentation-and-open-standards/
    type: official-blog
    accessed: 2026-12-21
  - id: s4
    title: "Improve Org Performance Metrics (Scale Center: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scale-center-quick-look/view-and-compare-org-performance-metrics-with-scale-center
    type: official-learning
    accessed: 2026-12-21
  - id: s5
    title: "The Salesforce Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-12-21
created: 2026-12-21
---

# Observability

Observability is the ability to understand a system from the outside: to ask new questions about its behavior without knowing its internals in advance, which is what lets a team diagnose problems nobody predicted.[^s1] It depends on the system emitting **telemetry**, data about its own behavior, usually grouped into three signals: logs, metrics and traces.[^s1] Monitoring answers known questions with fixed dashboards and alerts; observability is the broader property that makes unknown questions answerable. For a Salesforce architect it is a non-functional concern to design in from the start, because the platform, its integrations and any Heroku or MuleSoft workloads each expose different telemetry.

## The signals

- **Logs** are timestamped messages; they are most useful when they can be tied to the request, trace or span that produced them.[^s1]
- **Metrics** are numeric aggregates over a time window, such as error rate, request rate or CPU use.[^s1]
- **Traces** are sets of spans. Each span is one timed unit of work with attributes; a root span stands for the whole request.[^s1]
- **Distributed tracing** follows one request across several services, typically shown as a waterfall of parent and child spans.[^s1]

Reliability is judged from the user's side: a service can be up and still fail users. Service level indicators (SLIs) measure behavior as users feel it, such as page load time, and service level objectives (SLOs) tie those indicators to business value.[^s1]

## Telemetry on the Salesforce Platform

Inside a Salesforce org, observability is built mainly from the telemetry the platform itself publishes, through Event Monitoring and the standard monitoring tools.[^s2]

- **Event Monitoring** exposes user activity and system performance. Event Log Files cover 74 event types, arrive hourly or daily with up to an hour's delay, and are kept up to a year.[^s2]
- **Event Log Objects** cover 43 events that can be queried with SOQL about 25 to 45 minutes after they happen and are kept 30 days.[^s2] Real-time events add 20 streaming event types for threat detection and transaction security.[^s2]
- The full feature set needs a Shield or Event Monitoring add-on subscription; Enterprise, Unlimited and Performance Edition orgs get seven Event Log Files with one-day retention for free.[^s2]
- Performance-oriented events include Lightning Performance, Lightning Error and the Concurrent Long-Running Apex Limit event.[^s2] Winter '27 adds Composite API and Composite API subrequest event types to EventLogFile.[^s5]
- **Debug logs** hold system logs for 24 hours, and Setup Audit Trail and Login History keep six months of history.[^s2] Winter '27 adds Salesforce CLI flags that set debug and category levels when running anonymous Apex.[^s5]
- **Scale Center** gives an org-level snapshot of request time and volume, app and database CPU, logins, callouts and error counters (row locks, concurrent Apex), and can compare two time windows, for example before and after a release.[^s4]
- Scale Center's performance analyses cover Apex, flows, governor limits, row locks and integrations. It is free in Unlimited Edition production and full-copy sandbox orgs; other editions go through their account team.[^s4]

## How Salesforce does it internally

Salesforce's own engineering team runs an in-house application performance monitoring (APM) agent as the default monitoring solution across its clouds.[^s3] It reports processing about one trillion transactions a month, with agents on some 30,000 applications.[^s3] It standardizes on OpenTelemetry so metrics, traces and events line up across languages, and it uses configuration-only instrumentation to produce request, error and duration (R.E.D.) metrics without code changes.[^s3] The stated aims are shorter time to detect and time to resolve incidents, which are the same goals a customer's observability design should target.[^s3]

## Design guidance and gotchas

- Event Log Files are not a permanent system of record; export them to a log store or SIEM if retention beyond the platform window is needed.[^s2]
- Data arrives with delay (up to an hour for Event Log Files), so use real-time events or alerts in external tools when minutes matter.[^s2]
- Scale Center is not available in Government Cloud Plus or in Developer, Developer Pro and Partial Copy sandboxes, so plan performance baselines in orgs where it runs.[^s4]
- Correlate across tiers: platform events show what happened in the org, while a request that crosses MuleSoft or Heroku needs trace context propagated in OpenTelemetry form to be followed end to end.[^s1][^s3]

## Connections

Observability is a **non-functional requirement** (`kt:non-functional-requirements`) that architects size alongside performance and security.[^s1] On the platform it **depends on** `kt:event-monitoring` for org telemetry and is complemented by `kt:scale-center` and `kt:apex-logging-and-debug-logs`.[^s2][^s4] Across runtimes it **depends on** `kt:opentelemetry`, the open standard Salesforce uses for its own telemetry, which ties it to `kt:anypoint-monitoring` for MuleSoft.[^s3] `kt:agentforce-observability` applies the same idea to AI agents.

## Sources

[^s1]: OpenTelemetry project, "Observability primer". https://opentelemetry.io/docs/concepts/observability-primer/ (accessed 2026-12-21)
[^s2]: Salesforce, "An Architect's Guide to Event Monitoring". https://www.salesforce.com/blog/architect-guide-event-monitoring/ (accessed 2026-12-21)
[^s3]: Salesforce Engineering, "One Trillion Transactions Monthly: How Salesforce's Observability Platform Scales with Zero-Code Instrumentation and Open Standards". https://engineering.salesforce.com/one-trillion-transactions-monthly-how-salesforces-observability-platform-scales-with-zero-code-instrumentation-and-open-standards/ (accessed 2026-12-21)
[^s4]: Trailhead, "Improve Org Performance Metrics (Scale Center: Quick Look)". https://trailhead.salesforce.com/content/learn/modules/scale-center-quick-look/view-and-compare-org-performance-metrics-with-scale-center (accessed 2026-12-21)
[^s5]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Winter '27 Release". https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-12-21)
