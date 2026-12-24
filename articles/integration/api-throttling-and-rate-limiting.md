---
id: kt:api-throttling-and-rate-limiting
type: Pattern
title: API Throttling and Rate Limiting
aliases: [API throttling, integration throttling, client-side throttling, rate limiting for integrations, request throttling]
domain: integration
summary: >-
  The design practice of controlling how fast integrations call into and out of Salesforce, by pacing and batching
  clients, reading usage headers, backing off on rejections and enforcing quotas or spike control at a gateway, so
  that traffic stays inside the org's API allocations and the capacity of the systems on either side.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns]
related: [kt:api-request-limits, kt:integration-error-handling-and-retry, kt:integration-monitoring-and-alerting, kt:composite-api, kt:bulk-api-2, kt:circuit-breaker-pattern]
relations:
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: dependsOn, object: kt:rest-api-limits-resource}
  - {predicate: configuredVia, object: kt:anypoint-api-manager}
  - {predicate: integratesWith, object: kt:integration-error-handling-and-retry}
  - {predicate: dependsOn, object: kt:connected-apps}
sources:
  - id: s1
    title: "API Request Limits and Allocations (Salesforce Developer Limits and Allocations Quick Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "API Limits and Monitoring Your API Usage"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage
    type: official-blog
    accessed: 2026-12-24
  - id: s3
    title: "Learn About Daily Rate Limits (App Development Without Limits)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-rate
    type: official-learning
    accessed: 2026-12-24
  - id: s4
    title: "Rate Limiting Policy"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/mule-gateway/policies-included-rate-limiting
    type: official-docs
    accessed: 2026-12-24
  - id: s5
    title: "Spike Control Policy"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/gateway/latest/policies-included-spike-control
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "RFC 6585: Additional HTTP Status Codes"
    publisher: IETF
    url: https://datatracker.ietf.org/doc/html/rfc6585
    type: standards-body
    accessed: 2026-12-24
created: 2026-12-24
exam_checked: 2026-12-24
---

# API Throttling and Rate Limiting

API throttling and rate limiting is the practice of deciding how fast each integration may call Salesforce, or be called from it, and what happens when it goes too fast. Salesforce does not hand each client a per-second rate; it gives the whole org a rolling 24-hour allocation of API requests plus a cap on concurrent long-running calls.[^s1] Throttling is how an architect makes many clients share that budget safely. Trailhead stresses that daily limits are allocations, so the design job is budgeting, not just error handling.[^s3]

## How Salesforce enforces limits

The 24-hour allocation is org-wide, not per user, and both Bulk API and REST or SOAP calls count toward it.[^s1] It is a soft limit: paid, active orgs can run past it for occasional spikes, until a hard protection cap is reached.[^s1] Past that cap, calls are blocked with HTTP 403 and the error code `REQUEST_LIMIT_EXCEEDED`, and they resume once usage over the preceding 24 hours falls back below the limit.[^s2]

A second limit applies to concurrency. Calls that run 20 seconds or longer are capped at 25 at a time in production orgs and sandboxes, and at 5 in Developer Edition and trial orgs; calls shorter than 20 seconds have no concurrency cap.[^s1] Over the cap, new long-running requests also get `REQUEST_LIMIT_EXCEEDED`.[^s1] REST and SOAP calls time out after 10 minutes, except queries, whose timeout follows SOQL limits.[^s1]

## Throttling techniques

- **Read the meter.** Code can check the REST `limits` resource and the `Sforce-Limit-Info` response header before sending more work.[^s3]
- **Send fewer, larger calls.** Composite resources cut round-trips, and Bulk API suits large volumes.[^s1]
- **Shrink the caller set.** Remove API access from profiles that do not need it, and allow only approved connected apps through permission sets.[^s3]
- **Attribute usage.** Give each integration its own connected app or external client app and its own user, and tag calls with `CLIENT_NAME` in the `Sforce-Call-Options` header.[^s2]
- **Alert early.** API Usage Notifications can warn at thresholds such as 50% over 24 hours or 90% over one hour, and API Total Usage event logs show which clients made the calls.[^s2]

## Rate limiting at a gateway

When Salesforce exposes or consumes APIs through MuleSoft, the gateway can enforce per-client limits that the platform itself does not. The Rate Limiting policy rejects requests once a quota for a time window is used up, can keep a separate quota per identifier such as a client or method, and returns HTTP 429 without passing the request to the backend.[^s4] It can expose `X-Ratelimit-Remaining`, `X-Ratelimit-Limit` and `X-Ratelimit-Reset` headers so clients can pace themselves.[^s4]

The Spike Control policy is the throttling counterpart: it queues excess requests and retries them after a delay, returning 429 only after the configured attempts run out.[^s5] MuleSoft positions it as backend protection rather than quota enforcement, and notes that queued requests hold a thread and a connection, so a queuing limit is advised.[^s5]

## Handling 429 from other systems

Outbound callouts face the same problem in reverse. RFC 6585 defines 429 Too Many Requests for a client that sent too many requests in a time window, and lets the server add a `Retry-After` header saying how long to wait.[^s6] The RFC leaves it to each server to decide how it identifies clients and counts requests, so an integration must read each provider's documented rules.[^s6] When the header is present, a client should wait at least that long before it tries again.[^s6]

## Gotchas

- Because the allocation is shared, one runaway integration can block every other client in the org once the protection cap is hit.[^s1][^s2]
- Running past the soft limit is meant for occasional spikes; it is not a plan for sustained growth, which calls for added capacity.[^s1][^s2]
- Gateway quotas are per node unless the Mule runtime runs as a high-availability cluster with the distributed option on.[^s4]

## Connections

This pattern sits under **Integration Patterns** and is governed by **API Request Limits**, the allocations it budgets.[^s1] It depends on the **REST API Limits Resource** and on **Connected Apps** for metering and attribution.[^s3][^s2] Rejections it cannot avoid feed **Integration Error Handling and Retry**, and the usage it tracks feeds **Integration Monitoring and Alerting**.[^s2] **Composite API** and **Bulk API 2.0** are its main tools for cutting call counts.[^s1] Per-client quotas and spike control are configured in **Anypoint API Manager** policies.[^s4][^s5] The **Circuit Breaker Pattern** complements it: throttling slows traffic, while a breaker stops it when a dependency keeps failing.

## Sources

[^s1]: Salesforce Developers, "API Request Limits and Allocations". https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html (accessed 2026-12-24)
[^s2]: Salesforce Developers Blog, "API Limits and Monitoring Your API Usage". https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage (accessed 2026-12-24)
[^s3]: Trailhead, "Learn About Daily Rate Limits". https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-rate (accessed 2026-12-24)
[^s4]: MuleSoft Documentation, "Rate Limiting Policy". https://docs.mulesoft.com/mule-gateway/policies-included-rate-limiting (accessed 2026-12-24)
[^s5]: MuleSoft Documentation, "Spike Control Policy". https://docs.mulesoft.com/gateway/latest/policies-included-spike-control (accessed 2026-12-24)
[^s6]: IETF, "RFC 6585: Additional HTTP Status Codes". https://datatracker.ietf.org/doc/html/rfc6585 (accessed 2026-12-24)
