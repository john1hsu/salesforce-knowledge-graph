---
id: kt:proactive-monitoring
type: Feature
title: Proactive Monitoring
aliases: [Salesforce Proactive Monitoring, 24x7 Proactive Monitoring, Proactive Alert Monitoring, Smart Alerts, Smart Alert Catalog, ProM]
domain: devops-and-alm
summary: >-
  The Signature Success service in which Salesforce engineers watch a customer's implementation around the clock
  against a published catalog of Smart Alerts (limit consumption, error spikes and performance degradation) and
  send diagnostics, root-cause analysis and remediation guidance before users feel the impact.
release: "Winter '27"
status: current
broader: [kt:observability, kt:signature-success-plan]
related: [kt:event-monitoring, kt:scale-center, kt:daily-asynchronous-apex-execution-limit]
relations:
  - {predicate: requiresLicense, object: kt:signature-success-plan}
  - {predicate: contrastsWith, object: kt:trust-and-status-site}
  - {predicate: mitigates, object: kt:concurrent-long-running-apex-limit}
sources:
  - id: s1
    title: "Smart Alert Catalog: Proactive Services for Sales, Service, Agentforce, Data 360, Experience Cloud and Platform"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000382058&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "Proactive Alert Monitoring: Concurrent API Errors"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000389067&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Proactive Alert Monitoring: Apex CPU Timeout Exceptions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000389177&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "Salesforce Proactive Alert Monitoring: Async Apex Execution Limit Exceeded"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000382490&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-24
  - id: s5
    title: "Engagement - Smart Alert Catalog: Proactive Services for Marketing Cloud Engagement"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000382045&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "Signature Success Plan"
    publisher: Salesforce
    url: https://salesforce.com/services/success-plans/overview/signature-success-plans
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Proactive Monitoring

Proactive Monitoring is Salesforce's around-the-clock watch over a single customer's implementation. It ships with
the Signature Success Plan, whose page says it tracks more than 50 key implementation health metrics and raises
Smart Alerts for inefficiencies, performance problems and errors.[^s6] When an alert fires, Proactive Monitoring
Engineers investigate the root cause and respond with tailored diagnostics, prescriptive recommendations and, where
needed, an automatically created support case.[^s6] The point is to catch a limit or error trend while it is still
a warning, rather than after users report an outage.

## What it watches: the Smart Alert catalog

Salesforce publishes the alerts as per-cloud **Smart Alert Catalog** knowledge articles, and notes that the catalog
can change over time.[^s1] For Sales, Service, Agentforce, Data 360, Experience Cloud and the core platform the
alerts fall into three families:[^s1]

- **Limits.** Consumption against org allocations such as the API Request Limit, Asynchronous Apex Executions, the Apex Flex Queue, Bulk API batches and rows, platform event publishing and delivery, daily email limits and Streaming API limits.[^s1]
- **Errors.** Spikes in Apex CPU timeouts, heap limit errors, batch Apex errors, concurrent Apex, UI and API request errors, connection pool errors, row lock timeouts, callout failures, search query errors and login failures.[^s1]
- **Performance.** Dequeue latency and throughput for future, Queueable and Bulk API work, dashboard performance, database CPU time, Experienced Page Time and average page time, and sudden spikes or drops in request rate.[^s1]

Newer sections cover Agentforce (agent escalation rate, rate-limit errors, LLM connection failures and model
latency, RAG search failures), Data 360 (identity resolution, segment publish, activation and data action
failures), Service Cloud channels such as Messaging for In-App and Web, bots, Omni-Channel and telephony, and Order
Management ingestion and latency.[^s1] Other clouds have their own catalogs: the Marketing Cloud Engagement catalog
monitors automations that stop or run long, email and mobile send queues, Journey Builder injections,
deliverability bounces and Marketing Cloud Connect sync stalls, mostly with thresholds the customer chooses and
delivered as outbound cases.[^s5] Salesforce recommends that Marketing Cloud customers give it an impersonation user
license so engineers can investigate.[^s5]

## How an alert works

Each alert has a detection rule and a knowledge article that explains causes and fixes. Three examples:

- **Concurrent API errors.** Fired on sustained `ConcurrentRequests` limit errors; the default rule is typically 25 long-running API calls over 20 seconds. Fixes include lighter trigger and validation logic, smaller payloads per call and selective SOQL checked in the Query Plan Tool.[^s2]
- **Apex CPU timeouts.** Watches high volumes of `Apex CPU time limit exceeded`, roughly 10 seconds synchronous and 60 seconds asynchronous; DML in the failed transaction rolls back. Advice: move non-critical logic to async processing, shrink batch sizes and refactor custom or packaged code.[^s3]
- **Async Apex executions.** Warns on high use of the 24-hour allocation, typically 250,000 or 200 times the user licenses, whichever is greater; hitting it can block async requests for up to 24 hours. The fix is bulkified batch, future and Queueable code.[^s4]

Designated contacts can view their real-time metrics and alerts on the Salesforce Help site, which requires
Signature Success.[^s2][^s4] Customers can also ask the team to turn off notifications for specific components.[^s1]

## Gotchas and when to rely on it

- **It advises; it does not fix.** The knowledge articles hand remediation back to the customer's developers or package vendors, so a team still needs owners for each alert type.[^s3][^s6]
- **Coverage is a catalog, not your business logic.** Alerts watch platform-level signals; failures that never raise a platform error (a wrong field value, a silent integration gap) need the team's own monitoring.[^s1][^s2]
- **Signature-only.** Without Signature Success there are no Smart Alerts or Help-site metrics, so Premier and Standard customers must build equivalent alerting themselves.[^s4][^s6]

An architect should treat Proactive Monitoring as one input to an operations design: map each relevant alert to a
runbook and an owner, and keep in-house alerting for business-specific checks.[^s1][^s6]

## Connections

Proactive Monitoring is a form of `kt:observability` delivered as a service and is part of
`kt:signature-success-plan`, which it **requires** as its license.[^s6] Its limit alerts track allocations such as
`kt:daily-asynchronous-apex-execution-limit`, and its concurrent Apex error alerts **mitigate** the
`kt:concurrent-long-running-apex-limit` by flagging long-running requests early.[^s1][^s4] It is related to
`kt:event-monitoring` and `kt:scale-center`, in-org tools a team can use to dig into the same kinds of performance and
error signals that the catalog alerts on.[^s1] It **contrasts with** `kt:trust-and-status-site`, which reports platform-wide
incidents rather than one customer's implementation health.[^s6]

## Sources

[^s1]: Salesforce Help, "Smart Alert Catalog: Proactive Services for Sales, Service, Agentforce, Data 360, Experience Cloud and Platform". https://help.salesforce.com/s/articleView?id=000382058&language=en_US&type=1 (accessed 2026-12-24)
[^s2]: Salesforce Help, "Proactive Alert Monitoring: Concurrent API Errors". https://help.salesforce.com/s/articleView?id=000389067&language=en_US&type=1 (accessed 2026-12-24)
[^s3]: Salesforce Help, "Proactive Alert Monitoring: Apex CPU Timeout Exceptions". https://help.salesforce.com/s/articleView?id=000389177&language=en_US&type=1 (accessed 2026-12-24)
[^s4]: Salesforce Help, "Salesforce Proactive Alert Monitoring: Async Apex Execution Limit Exceeded". https://help.salesforce.com/s/articleView?id=000382490&language=en_US&type=1 (accessed 2026-12-24)
[^s5]: Salesforce Help, "Engagement - Smart Alert Catalog: Proactive Services for Marketing Cloud Engagement". https://help.salesforce.com/s/articleView?id=000382045&language=en_US&type=1 (accessed 2026-12-24)
[^s6]: Salesforce, "Signature Success Plan". https://salesforce.com/services/success-plans/overview/signature-success-plans (accessed 2026-12-24)
