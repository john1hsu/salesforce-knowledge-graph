---
id: kt:anypoint-monitoring
type: Tool
title: Anypoint Monitoring
aliases: [MuleSoft Anypoint Monitoring]
domain: integration
summary: >-
  The observability service of MuleSoft Anypoint Platform that collects metrics, logs, traces and alerts for Mule
  applications, APIs and agentic assets across CloudHub, CloudHub 2.0, Runtime Fabric and hybrid deployments, with
  features gated by subscription tier and control plane.
release: "Winter '27"
exam_checked: 2026-12-28
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:anypoint-runtime-manager, kt:api-visualizer, kt:cloudhub-2, kt:runtime-fabric, kt:api-led-connectivity]
relations:
  - {predicate: partOf, object: kt:mulesoft-anypoint-platform}
  - {predicate: integratesWith, object: kt:anypoint-runtime-manager}
  - {predicate: dependsOn, object: kt:mule-runtime-engine}
sources:
  - id: s1
    title: "Anypoint Monitoring Overview"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/monitoring/
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Getting Started with Anypoint Monitoring"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/monitoring/quick-start
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Monitoring Metrics from Anypoint Insights"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/monitoring/anypoint-insights
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "Configuring Alerts in Anypoint Monitoring"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/monitoring/alerts-us-eu
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "Using Connectors for External Notifications and Custom Metrics"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/monitoring/tools
    type: official-docs
    accessed: 2026-11-29
  - id: s6
    title: "Anypoint Monitoring Release Notes"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/release-notes/monitoring/anypoint-monitoring-release-notes
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# Anypoint Monitoring

Anypoint Monitoring is the observability layer of MuleSoft Anypoint Platform. It gives visibility into the performance, health and behavior of Mule apps, APIs and agentic assets in every Anypoint Platform environment, combining aggregated metrics, visualizations, alerts and log aggregation. MuleSoft frames its goal as cutting the mean time to identify issues (MTTI).[^s1] It works at the application level: VPC-level network traffic and monthly outbound byte totals are outside its scope.[^s1]

## How it works

Monitoring data comes from the Mule runtimes that Anypoint Platform manages, and setup depends on where an app runs:[^s2]

- **CloudHub 2.0 and Runtime Fabric**: key metrics and monitoring are on by default.[^s2]
- **CloudHub (1.0)**: monitoring has to be enabled for each Mule app.[^s2]
- **Hybrid servers**: you install the Anypoint Monitoring agent, plus a proxy setting if monitoring traffic leaves the data center through a proxy.[^s2]
- **Unmanaged standalone on-premises runtimes**: no key metrics, because Anypoint Platform does not manage them.[^s2]

Users need the right permission and open Monitoring from the platform home page or the Runtimes menu. Custom dashboards and alerts must be configured before use.[^s2]

The main capabilities are:

- **Anypoint Insights**: cross-entity views of request volume, p99 response time, error rate and deployment type for apps and API implementations on CloudHub, CloudHub 2.0, hybrid, Runtime Fabric and Omni Gateway (formerly Flex Gateway).[^s3]
- **Log management**: log searches, log points and raw data downloads, with availability set by tier.[^s1]
- **Alerts**: threshold rules on metrics such as message count, error count, average response time, or (on CloudHub and Runtime Fabric) CPU, memory and thread count. API alerts cover request count, response codes and policy violations. Notifications go out by email at four severities from Low to Critical.[^s4]
- **Tools**: links to Exchange connectors for sending alerts to ServiceNow, Salesforce, Jira, Zendesk and Slack, plus a Custom Metrics Connector for pushing your own values into dashboards.[^s5]
- **Traces and telemetry export**, for processor-level latency that Insights' transaction and flow timings don't show.[^s3]

## Limits and gotchas

- **Lookback windows are tier-bound.** Cross-entity Insights shows up to the last 7 days of aggregate metrics (24 hours on Starter). Per-app or per-API views go back up to 90 days on Advanced and Titanium and 30 days on other tiers.[^s3]
- **Packaging matters.** In usage-based packages, Starter includes built-in application dashboards. Alerts, custom dashboards, custom metrics and real-time telemetry export need Advanced, which is offered only in the US and EU regions.[^s1] Log Searches require the usage-based or Titanium tiers, and Log Points, Raw Data Downloads and Tools require Advanced or Titanium.[^s1]
- **Control-plane gaps.** Custom dashboards, custom metrics and traces are listed only for the US and EU control planes. Alerts, Insights, logging, reports and telemetry export are available more widely.[^s1]
- **Downgrades lose logs.** MuleSoft clears the stored log data within an hour of moving from Advanced to Starter.[^s1]
- **Built-in dashboards are gone in US and EU.** On October 1, 2026 they were retired and replaced by Anypoint Insights, and the Classic Monitoring sidebar was retired with them.[^s6]
- **Two alert systems.** Runtime Manager alerts are separate and do not appear on the Monitoring Alerts page. Runtime Manager keeps 30 days of alert history.[^s4]
- An API alert can watch up to ten response codes.[^s4]

## When to use it (and when not)

Use Anypoint Monitoring as the default way to observe a MuleSoft application network: Insights to triage which entity is failing or slow, logs and traces to find the cause, and alerts to page the owning team.[^s1][^s3] Use Telemetry Exporter when an enterprise observability stack has to be the system of record, and plan the subscription tier and control-plane region before you depend on custom dashboards or traces.[^s1] Rollout keeps growing: MuleSoft brought the Insights, Telemetry Exporter, alerts and log management feature set to its UK Cloud in September 2026 and its Brazil Cloud in November 2026.[^s6]

## Connections

Anypoint Monitoring is part of the `kt:mulesoft-anypoint-platform`. It complements `kt:anypoint-runtime-manager`, which deploys and operates apps and has its own basic alerting.[^s4] It depends on instrumentation from the `kt:mule-runtime-engine`, enabled by default on `kt:cloudhub-2` and `kt:runtime-fabric`, and hybrid servers need an agent.[^s2] Its per-entity metrics cover the System, Process and Experience APIs of an `kt:api-led-connectivity` network.[^s3] It sits beside `kt:api-visualizer` among the Anypoint tools teams use to understand a deployed application network.

## Sources
[^s1]: MuleSoft (Salesforce), "Anypoint Monitoring Overview". https://docs.mulesoft.com/monitoring/ (accessed 2026-11-29)
[^s2]: MuleSoft (Salesforce), "Getting Started with Anypoint Monitoring". https://docs.mulesoft.com/monitoring/quick-start (accessed 2026-11-29)
[^s3]: MuleSoft (Salesforce), "Monitoring Metrics from Anypoint Insights". https://docs.mulesoft.com/monitoring/anypoint-insights (accessed 2026-11-29)
[^s4]: MuleSoft (Salesforce), "Configuring Alerts in Anypoint Monitoring". https://docs.mulesoft.com/monitoring/alerts-us-eu (accessed 2026-11-29)
[^s5]: MuleSoft (Salesforce), "Using Connectors for External Notifications and Custom Metrics". https://docs.mulesoft.com/monitoring/tools (accessed 2026-11-29)
[^s6]: MuleSoft (Salesforce), "Anypoint Monitoring Release Notes". https://docs.mulesoft.com/release-notes/monitoring/anypoint-monitoring-release-notes (accessed 2026-11-29)
