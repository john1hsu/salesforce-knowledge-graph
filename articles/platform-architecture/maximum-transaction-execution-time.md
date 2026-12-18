---
id: kt:maximum-transaction-execution-time
type: Limit
title: Maximum Transaction Execution Time
aliases: [maximum execution time for each Apex transaction, Apex transaction timeout, 10-minute transaction timeout, long-running transaction timeout]
domain: platform-architecture
summary: >-
  The per-transaction Apex governor that caps the elapsed (wall-clock) run time of any single Apex transaction at
  10 minutes, for both synchronous and asynchronous Apex; unlike the CPU time limit it counts database and callout waits.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:apex-cpu-time-limit, kt:concurrent-long-running-apex-limit, kt:apex-callouts, kt:batch-apex, kt:asynchronous-apex]
relations:
  - {predicate: contrastsWith, object: kt:apex-cpu-time-limit}
  - {predicate: dependsOn, object: kt:multitenancy}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Reference Guide, Winter '27, API 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_gov_limits.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Script Limits, Begone!"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2013/09/script-limits-begone
    type: official-blog
    accessed: 2026-12-18
  - id: s3
    title: "Concurrent Long-Running Apex Limit Event Type (Object Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_eventlogfile_concurrentlongrunningapexlimit.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "Concurrency unit (Trailhead module: App Development Without Limits)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-concurrency
    type: official-learning
    accessed: 2026-12-18
created: 2026-12-18
---

# Maximum Transaction Execution Time

The maximum transaction execution time is the Apex governor listed in the per-transaction limits table as "Maximum execution time for each Apex transaction". In Winter '27 (API version 68.0) it is 10 minutes, and the value is the same for synchronous and asynchronous Apex.[^s1] It is the outer time boundary of a transaction: no matter how little CPU a transaction uses, it cannot keep running past this point.

## Why it exists

The 10-minute timeout is the older of the platform's two time-based guards. When Salesforce removed the Apex script statement limit in Winter '14, its engineers noted that a long-running transaction timeout of 10 minutes was already in place and would, on its own, eventually stop an infinite loop.[^s2] The problem was speed: if several runaway transactions ran at once on a shared server, the post said, that would be a slow 10 minutes for everyone.[^s2] Salesforce therefore added the CPU time governor, which cuts runaway processing off far sooner, while keeping the 10-minute ceiling as a backstop.[^s2]

## What counts

This limit measures elapsed time, not processor time. That is the key difference from the Apex CPU time limit, which counts only work on the application servers and excludes time spent in the database for DML, SOQL and SOSL as well as time spent waiting for callouts to return.[^s1] Those waits still pass on the clock that the 10-minute limit watches. A transaction can therefore stay well under its 10,000 ms synchronous or 60,000 ms asynchronous CPU budget and still run for minutes of real time.[^s1][^s2]

Callouts are the most common source of long elapsed time, and they have their own caps that keep them inside the ceiling: up to 100 callouts per transaction, a default timeout of 10 seconds per callout, and a maximum cumulative timeout of 120 seconds for all callouts in one transaction.[^s1] Slow, non-selective queries are another; Trailhead warns that a query can run for up to 2 minutes before it times out.[^s4]

## Limits and gotchas

- **Same value sync and async.** Moving work to Queueable or future Apex raises the CPU and heap budgets, but not this ceiling, which stays at 10 minutes.[^s1]
- **Resets per batch.** For Batch Apex, the per-transaction limits reset for each execution of the `execute` method, so a large job is bounded per batch, not as a whole.[^s1]
- **Long before 10 minutes, concurrency bites.** A synchronous transaction that runs longer than 5 seconds counts toward the org-wide concurrent long-running Apex limit of 10 to 50 transactions, depending on licenses. Callout time is left out of that count.[^s1]
- **Terminations are logged.** When the concurrency cap is reached, Salesforce ends further long-running requests and records them in the ConcurrentLongRunningApexLimit event type, which captures the request URI, user and allowed maximum.[^s3]

## Designing around it

In practice, a synchronous transaction that approaches this ceiling has already hurt users and other requests. Trailhead's guidance is to trim automation on busy objects, make queries selective, reduce batch sizes for API loads, and move from synchronous to asynchronous processing where possible to gain higher limits.[^s4] For long waits on external systems from Visualforce, it recommends asynchronous callouts rather than holding a request open.[^s4] Very large data jobs belong in Batch Apex, where each chunk gets a fresh set of limits.[^s1]

## Connections

This node is a member of `kt:governor-limits` and, like its siblings, protects shared servers under `kt:multitenancy`.[^s2] It contrasts with `kt:apex-cpu-time-limit`: one counts wall-clock time including waits, the other only application-server CPU.[^s1][^s2] It sits alongside `kt:concurrent-long-running-apex-limit`, which reacts to long synchronous transactions much earlier and org-wide.[^s1][^s3] Its biggest consumers of elapsed time are `kt:apex-callouts`, whose cumulative timeout is capped within it.[^s1] `kt:asynchronous-apex` does not raise it, while `kt:batch-apex` sidesteps it by resetting limits per chunk.[^s1]

## Sources
[^s1]: Salesforce Developers, "Execution Governors and Limits (Apex Reference Guide, Winter '27, API 68.0)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_gov_limits.htm (accessed 2026-12-18)
[^s2]: Salesforce Developers Blog, Josh Kaplan, "Script Limits, Begone!" (2013). https://developer.salesforce.com/blogs/engineering/2013/09/script-limits-begone (accessed 2026-12-18)
[^s3]: Salesforce Developers, "Concurrent Long-Running Apex Limit Event Type". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_eventlogfile_concurrentlongrunningapexlimit.htm (accessed 2026-12-18)
[^s4]: Trailhead, "App Development Without Limits: Concurrency unit". https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-concurrency (accessed 2026-12-18)
