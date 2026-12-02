---
id: kt:daily-asynchronous-apex-execution-limit
type: Limit
title: Daily Asynchronous Apex Execution Limit
aliases: [DailyAsyncApexExecutions, AsyncApexExecutions Limit exceeded, 24-hour asynchronous Apex limit, async Apex daily limit, asynchronous Apex method executions per 24 hours]
domain: platform-architecture
summary: >-
  The org-wide allocation of asynchronous Apex method executions (batch, Queueable, scheduled and future) per rolling
  24-hour period: 250,000 or 200 times the applicable user licenses, whichever is greater.
release: "Winter '27"
status: current
broader: [kt:governor-limits, kt:asynchronous-apex]
related: [kt:batch-apex, kt:queueable-apex, kt:future-methods, kt:scheduled-apex, kt:apex-flex-queue, kt:concurrent-long-running-apex-limit]
relations:
  - {predicate: queriedWith, object: kt:orglimits-class}
  - {predicate: queriedWith, object: kt:rest-api}
  - {predicate: contrastsWith, object: kt:api-request-limits}
  - {predicate: configuredVia, object: kt:elastic-limits-for-asynchronous-apex}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Future Methods (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-invoking-future-methods.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Elastic Limits for Asynchronous Apex Jobs (Beta) (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_limits_elastic_limits.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Limits (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-limits.html
    type: official-docs
    accessed: 2026-12-02
  - id: s5
    title: "Design a Resilient Async Architecture That Scales With Demand"
    publisher: Salesforce Architects Blog
    url: https://www.salesforce.com/blog/resilient-async-architecture/
    type: official-blog
    accessed: 2026-12-02
  - id: s6
    title: "Learn About Daily Rate Limits (Trailhead module: App Development Without Limits)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-rate
    type: official-learning
    accessed: 2026-12-02
created: 2026-12-02
---

# Daily Asynchronous Apex Execution Limit

The daily asynchronous Apex execution limit is an org-wide allocation, not a per-transaction governor. It caps how many asynchronous Apex method executions the whole org may run in a 24-hour period, and Salesforce sets it at 250,000 or the number of applicable user licenses multiplied by 200, whichever is greater.[^s1] Batch Apex, Queueable Apex, scheduled Apex and future methods all draw on this one shared pool, so a noisy integration or managed package can starve unrelated jobs.[^s1][^s2] In the org limits APIs it appears under the key `DailyAsyncApexExecutions`.[^s4]

## How it is counted

The window is rolling rather than reset at midnight: available capacity is whatever remains when you subtract the executions of the previous 24 hours from the allocation.[^s2] For batch Apex, the `start`, `execute` and `finish` invocations each count, so a batch with 1,000 chunks costs roughly 1,002 executions, not one.[^s1] The licenses that feed the 200-per-license formula are full Salesforce and Salesforce Platform licenses, App Subscription licenses, Chatter Only users, Identity users and Company Communities users.[^s1][^s2] So an org with 2,000 such licenses gets 400,000 executions, while any org with 1,250 or fewer stays at the 250,000 floor.[^s1]

When a job needs more executions than remain, the platform throws an `AsyncApexExecutions Limit exceeded` exception. Batch Apex checks capacity when `Database.executeBatch` is called and will not start without enough room; the Future Methods guide gives the example of a job needing 10,000 executions with only 9,500 available.[^s1][^s2]

## Monitoring

The REST API `limits` resource reports `Max` and `Remaining` values for `DailyAsyncApexExecutions`; it is available from API version 29.0 to users with the View Setup and Configuration permission.[^s4] In Apex, `OrgLimits.getAll()` and `OrgLimits.getMap()` return the same figure.[^s1][^s3] Trailhead's daily rate limits unit shows the key in a sample limits response with a maximum of 250,000, and recommends polling the limits resource before consuming capacity.[^s6] Salesforce's architects suggest a centralized monitoring job that stores capacity readings periodically and raises alerts at configurable thresholds, instead of every transaction querying `OrgLimits` itself.[^s5]

## Elastic limits (beta)

Elastic Limits for Asynchronous Apex Jobs is a beta Apex setting that lets production orgs keep enqueueing batch, Queueable and future work past the standard allocation, at a throttled rate; scheduled Apex stays capped at the standard limit.[^s3] The elastic ceiling is the standard limit plus the smaller of the licensed limit and 2,000,000, so a 250,000-execution org can reach 500,000.[^s3] Above the standard limit, batch processing drops to one active job at a time, and full speed resumes once the trailing 24-hour count falls back under the standard limit.[^s3] Sandboxes, scratch orgs and Developer Edition orgs get no extra capacity, and the elastic figure is reported as `DailyAsyncApexElasticExecutions`.[^s3][^s4]

## Design guidance

Salesforce's resilient-async guidance treats the limit as an architectural constraint rather than a tuning knob. Its recommendations:[^s5]

- Validate entry criteria before enqueuing, so only records that need processing generate async work.[^s5]
- Avoid enqueuing Queueables from inside batch `execute`; start the next batch from `finish` instead.[^s5]
- Check remaining capacity before invoking async work and route to a fallback (platform event, synchronous path, or log-and-recover) when it is low.[^s5]
- Remember that buying licenses raises the allocation but may be wasteful if the shortage only happens at peak.[^s5]

The Future Methods guide adds that fanning out many future calls from Queueables can grow consumption quickly toward the daily maximum.[^s2]

## Connections

This node is a member of `kt:governor-limits` and the shared budget behind `kt:asynchronous-apex`, so every job type in that family (`kt:batch-apex`, `kt:queueable-apex`, `kt:scheduled-apex`, `kt:future-methods`) spends from it.[^s1] `kt:apex-flex-queue` and the five-concurrent-batch cap govern how many jobs wait or run at once, a different dimension from this daily total.[^s1] It contrasts with `kt:concurrent-long-running-apex-limit`, which caps simultaneous synchronous work, and with `kt:api-request-limits`, the separate daily allocation for API calls.[^s1][^s6] Remaining capacity is queried with `kt:orglimits-class` and the `kt:rest-api` limits resource.[^s1][^s4] Headroom above the standard allocation is configured through `kt:elastic-limits-for-asynchronous-apex` in Apex Settings.[^s3]

## Sources
[^s1]: Salesforce Developers, "Execution Governors and Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm (accessed 2026-12-02)
[^s2]: Salesforce Developers, "Future Methods (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-invoking-future-methods.html (accessed 2026-12-02)
[^s3]: Salesforce Developers, "Elastic Limits for Asynchronous Apex Jobs (Beta)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_limits_elastic_limits.htm (accessed 2026-12-02)
[^s4]: Salesforce Developers, "Limits (REST API Developer Guide)". https://developer.salesforce.com/docs/platform/api-rest/guide/resources-limits.html (accessed 2026-12-02)
[^s5]: Salesforce Architects Blog, "Design a Resilient Async Architecture That Scales With Demand" (2026). https://www.salesforce.com/blog/resilient-async-architecture/ (accessed 2026-12-02)
[^s6]: Trailhead, "Learn About Daily Rate Limits". https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-rate (accessed 2026-12-02)
