---
id: kt:integration-monitoring-and-alerting
type: Pattern
title: Integration Monitoring and Alerting
aliases: [integration monitoring, integration alerting, monitoring Salesforce integrations, integration health monitoring]
domain: integration
summary: >-
  The practice of measuring each Salesforce integration's API and event consumption, throughput and failures, and
  raising alerts before limits or errors affect the business, using the limits resource, API usage notifications,
  event usage metrics, Event Monitoring logs and middleware alerts.
release: "Winter '27"
status: concept
broader: [kt:observability, kt:integration-patterns]
related: [kt:integration-error-handling-and-retry, kt:shared-integration-user, kt:change-data-capture, kt:orglimits-class]
relations:
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: governedBy, object: kt:platform-event-allocations}
  - {predicate: dependsOn, object: kt:event-monitoring}
  - {predicate: queriedWith, object: kt:rest-api-limits-resource}
  - {predicate: integratesWith, object: kt:anypoint-monitoring}
  - {predicate: mitigates, object: kt:limit-exception}
sources:
  - id: s1
    title: "API Limits and Monitoring Your API Usage (Salesforce Developers Blog)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage
    type: official-blog
    accessed: 2026-12-22
  - id: s2
    title: "Monitor Platform Event Publishing and Delivery Usage (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-monitor-usage.html
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Monitor Event Usage Against Your Allocations (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-monitor.html
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Configuring Alerts in Anypoint Monitoring (MuleSoft Documentation)"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/monitoring/basic-alerts
    type: official-docs
    accessed: 2026-12-22
created: 2026-12-22
---

# Integration Monitoring and Alerting

Integration monitoring and alerting is the operational half of integration design: deciding, for every interface that touches Salesforce, which signals show it is healthy, where those signals are read, and who is told when they cross a threshold. The signals fall into two groups. Consumption signals (API requests, event publishing and delivery) warn that an integration is about to hit an org-wide limit; failure signals (error counts, slow responses, rejected calls) show it is already misbehaving. Salesforce exposes the consumption side through Setup pages, the REST `limits` resource, response headers and usage objects, while middleware such as MuleSoft adds runtime alerts on errors and latency.[^s1][^s2][^s4]

## How it works

**API consumption.** The Daily API Request Limit is a rolling 24-hour soft limit that starts at 100,000 requests for paid editions such as Enterprise; when a system protection limit is reached, calls fail with HTTP 403 and `REQUEST_LIMIT_EXCEEDED`.[^s1] Usage can be read in several places:[^s1]

- Setup > Company Information shows API requests in the last 24 hours and the monthly entitlement.[^s1]
- Setup > System Overview shows 24-hour usage as a percentage of the daily limit.[^s1]
- Every REST and SOAP response carries current usage in the `Sforce-Limit-Info` header, so a client can throttle itself.[^s1]
- The REST `limits` resource returns `DailyApiRequests` with its maximum and remaining values for scripted checks.[^s1]

API usage notifications send an email when usage passes a set percentage of the daily limit over a chosen window; the blog's examples are 50% over 24 hours, 80% over four hours and 90% over one hour, each re-sent at that interval.[^s1] To find which integration is consuming calls, the daily API Total Usage event log file is viewable in every org through the Event Log Browser, with fields such as connected app ID, client name and user ID; with Event Monitoring licensed, hourly and daily files are kept for up to a year.[^s1]

**Event consumption.** Platform event allocations can be tracked in Setup under Platform Events, through `limits` values such as `DailyDeliveredPlatformEvents` and `HourlyPublishedPlatformEvents`, or in Apex with the `OrgLimit` class.[^s3] For trends, the `PlatformEventUsageMetric` object records `PLATFORM_EVENTS_PUBLISHED`, `PLATFORM_EVENTS_DELIVERED` and the matching change event metrics, is updated hourly, and keeps data for at least 45 days.[^s2] Without Enhanced Usage Metrics it returns only the last 24 hours and daily history; with them (API 58.0 and later) it also gives hourly and 15-minute buckets broken down by event name and client.[^s2] Delivery figures cover CometD, Pub/Sub API, empApi and event relay subscribers, not Apex triggers or flows.[^s2]

**Middleware failures.** Anypoint Monitoring alerts can fire on a Mule app's message count, message error count, average response time and (on CloudHub or Runtime Fabric) CPU, memory and thread count, and on an API's request count, response time, response codes and policy violations.[^s4] A condition is expressed as a metric above a value for a number of consecutive minutes, alerts carry a severity from Low to Critical, and notifications go out by email.[^s4]

## Limits and gotchas

- `PlatformEventUsageMetric` returns no row for a period with zero usage and cannot be read in hourly windows unless Enhanced Usage Metrics are on.[^s2]
- Its `Id` is not a real record ID, so batch Apex must use an iterable rather than a QueryLocator over it.[^s2]
- Usage figures around a major release upgrade can be inaccurate for the day of the upgrade window.[^s2]
- Monthly API entitlement is not enforced, but it is still worth watching alongside the daily limit.[^s1]
- Anypoint alerts require the app on CloudHub 2.0 or Runtime Fabric, or the API on a supported gateway.[^s4]

## Design guidance

Monitoring is only useful when calls can be attributed. Salesforce recommends a connected app or external client app per integration, a client name in the `Sforce-Call-Options` header, and a dedicated integration user, so usage logs show which system is responsible.[^s1] Alert on trends (hourly event publishing, four-hour API usage) rather than only on the daily ceiling, because a breach of the 24-hour limit blocks every integration in the org at once.[^s1][^s3]

## Connections

This pattern is the operational application of **Observability** to **Integration Patterns**. It watches consumption against **API Request Limits** and **Platform Event Allocations**, read through the **REST API Limits resource** and **OrgLimits class**.[^s1][^s3] **Event Monitoring** supplies per-client usage logs, and a **shared integration user** defeats that attribution.[^s1] It pairs with **Integration Error Handling and Retry**: retries recover individual failures, while alerts surface systemic ones and give warning before a **LimitException** stops traffic. **Change Data Capture** usage appears in the same usage metrics, and **Anypoint Monitoring** covers the middleware tier.[^s2][^s4]

## Sources
[^s1]: Salesforce Developers, "API Limits and Monitoring Your API Usage". https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage (accessed 2026-12-22)
[^s2]: Salesforce Developers, "Monitor Platform Event Publishing and Delivery Usage". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-monitor-usage.html (accessed 2026-12-22)
[^s3]: Salesforce Developers, "Monitor Event Usage Against Your Allocations". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-monitor.html (accessed 2026-12-22)
[^s4]: MuleSoft, "Configuring Alerts in Anypoint Monitoring". https://docs.mulesoft.com/monitoring/basic-alerts (accessed 2026-12-22)
