---
id: kt:elastic-limits-for-asynchronous-apex
type: Feature
title: Elastic Limits for Asynchronous Apex
aliases: [Elastic Limits for Asynchronous Apex Jobs, elastic async Apex jobs, DailyAsyncApexElasticExecutions, Use elastic limits for asynchronous Apex jobs]
domain: platform-architecture
summary: >-
  A beta Apex setting that lets a production org keep enqueueing batch, Queueable and future jobs after it passes its
  rolling 24-hour asynchronous Apex limit, with the overflow processed at a throttled rate up to a second, higher ceiling.
release: "Winter '27"
status: beta
broader: [kt:asynchronous-apex]
related: [kt:governor-limits, kt:apex-flex-queue, kt:scheduled-apex, kt:sandbox-types]
relations:
  - {predicate: governedBy, object: kt:daily-asynchronous-apex-execution-limit}
  - {predicate: consumedBy, object: kt:batch-apex}
  - {predicate: consumedBy, object: kt:queueable-apex}
  - {predicate: consumedBy, object: kt:future-methods}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: queriedWith, object: kt:orglimits-class}
  - {predicate: queriedWith, object: kt:rest-api}
sources:
  - id: s1
    title: "Elastic Limits for Asynchronous Apex Jobs (Beta) (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/apex_limits_elastic_limits.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Execution Governors and Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "ApexSettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_apexsettings.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Limits (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-limits.html
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "Winter '27 Release Architect Highlights: Security, Agentic Architecture, and Governance"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/winter-27-release-architect-highlights/
    type: official-blog
    accessed: 2026-12-16
  - id: s6
    title: "Design a Resilient Async Architecture That Scales With Demand"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/resilient-async-architecture/
    type: official-blog
    accessed: 2026-12-16
created: 2026-12-16
---

# Elastic Limits for Asynchronous Apex

Elastic limits turn the daily asynchronous Apex limit from a hard stop into a slow lane. Normally, a job that needs more executions than the org has left in its rolling 24-hour allocation fails with an exception.[^s2] With the setting **Use elastic limits for asynchronous Apex jobs (Beta)** switched on, a production org can go on enqueueing work past that point. Salesforce processes the overflow at a throttled rate until a second ceiling, the elastic limit, is reached.[^s1]

The feature is in beta as of Winter '27 and falls under Salesforce's Beta Services Terms.[^s1] It covers Batch Apex, Queueable Apex and future methods. Scheduled Apex is excluded and stays capped at the standard limit.[^s1] Batch support is recent: Salesforce's Winter '27 highlights describe it as an addition to the earlier Queueable and future coverage.[^s5]

## How the ceiling is calculated

The elastic limit is the org's rolling 24-hour limit plus the smaller of two numbers: its *licensed* 24-hour limit, or 2,000,000. The licensed limit is 250,000, or 200 times the number of applicable user licenses, whichever is greater.[^s1]

| Licensed limit | Extra capacity | Elastic limit[^s1] |
|---|---|---|
| 250,000 | 250,000 | 500,000 |
| 400,000 | 400,000 | 800,000 |
| 12,000,000 | 2,000,000 (capped) | 14,000,000 |

These figures follow the worked examples in the Apex Developer Guide.[^s1] Small and mid-sized orgs therefore double their headroom, while very large ones gain proportionally less. Because the ceiling depends on licensing, Salesforce advises checking it again when a contract or standard limit changes.[^s5]

## What happens above the standard limit

- **Throttling.** New batch jobs run one active job at a time and batch jobs already in flight are slowed, compared with the usual five queued or active at once.[^s1][^s2]
- **Recovery.** Normal concurrency returns only when the number of jobs executed in the past 24 hours drops below the standard limit.[^s1]
- **Second wall.** Once the elastic limit is also used up, jobs enqueued beyond it throw exceptions, so the failure mode is postponed rather than removed.[^s1]

## Turning it on and testing it

Admins select the checkbox in Setup under **Apex Settings**.[^s1] It can also be deployed through the `ApexSettings` metadata type, in the `Apex.settings` file. The enabling flag arrived in API version 67.0 and defaults to `false`.[^s3]

Sandboxes, scratch orgs and Developer Edition orgs can enable the setting but get no extra capacity.[^s1][^s3] To rehearse throttling there without generating hundreds of thousands of jobs, use the **Asynchronous Apex job limit override for nonproduction orgs**, which lowers the standard limit artificially.[^s1] In these orgs the elastic limit becomes the smaller of twice the override or the licensed limit, so an override of 250 gives an elastic limit of 500.[^s1] The matching metadata field was introduced in API version 68.0, and leaving it empty or at 0 restores the licensed limit.[^s3]

## Monitoring

The Apex Jobs page in Setup shows a banner with usage over the past 24 hours, both limits, and whether processing is throttled.[^s1] In code, `OrgLimits.getMap()` exposes `DailyAsyncApexElasticExecutions` beside `DailyAsyncApexExecutions`, and the REST API `limits` resource lists the same entry for users with View Setup and Configuration.[^s1][^s4]

## Limits and gotchas

- **Missing key.** When the setting is off, the elastic entry is absent from the `OrgLimits` map, so code must handle a null before reading it.[^s1]
- **Enqueued is not executed.** `getValue()` counts jobs *enqueued* in the past 24 hours. Usage can read above the standard maximum while jobs still run at full speed.[^s1]
- **The override always applies.** A leftover override lowers a nonproduction org's limit even when elastic limits are off.[^s1]
- **Documentation lag.** The REST API page still describes the elastic entry as covering only Queueable and future methods, whereas the Winter '27 Apex guide includes batch.[^s4][^s1]

## When to use it (and when not)

Elastic limits suit production orgs with occasional spikes, such as a data load or a busy period, where late processing is better than failed jobs. Salesforce's architects say the feature fits temporary peaks better than a lasting capacity shortage.[^s6] They recommend cutting waste first: check entry criteria before enqueueing, avoid starting Queueables from batch jobs, and route work to an alternate path when capacity is low.[^s6] It is a poor fit for time-critical jobs, since work in the elastic range may run more slowly.[^s6]

## Connections

Elastic limits are an optional behaviour of `kt:asynchronous-apex`, and they are **governed by** the `kt:daily-asynchronous-apex-execution-limit`, which sets both the point where throttling begins and the size of the extra allowance.[^s1] The capacity is **consumed by** `kt:batch-apex`, `kt:queueable-apex` and `kt:future-methods`, but not by `kt:scheduled-apex`.[^s1] Throttling compounds the normal batch queueing handled by `kt:apex-flex-queue`, which holds up to 100 waiting jobs.[^s2] The setting is **configured via** the `kt:metadata-api` and **queried with** the `kt:orglimits-class` and `kt:rest-api`.[^s3][^s1][^s4] Per-transaction `kt:governor-limits` are a separate control, and `kt:sandbox-types` matter because only production receives real elastic capacity.[^s2][^s1]

## Sources
[^s1]: Salesforce Developers, "Elastic Limits for Asynchronous Apex Jobs (Beta)" (Apex Developer Guide, Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/apex_limits_elastic_limits.htm (accessed 2026-12-16)
[^s2]: Salesforce Developers, "Execution Governors and Limits" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm (accessed 2026-12-16)
[^s3]: Salesforce Developers, "ApexSettings" (Metadata API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_apexsettings.htm (accessed 2026-12-16)
[^s4]: Salesforce Developers, "Limits" (REST API Developer Guide). https://developer.salesforce.com/docs/platform/api-rest/guide/resources-limits.html (accessed 2026-12-16)
[^s5]: Salesforce Blog, "Winter '27 Release Architect Highlights" (October 5, 2026). https://www.salesforce.com/blog/winter-27-release-architect-highlights/ (accessed 2026-12-16)
[^s6]: Salesforce Blog, "Design a Resilient Async Architecture That Scales With Demand" (August 25, 2026). https://www.salesforce.com/blog/resilient-async-architecture/ (accessed 2026-12-16)
