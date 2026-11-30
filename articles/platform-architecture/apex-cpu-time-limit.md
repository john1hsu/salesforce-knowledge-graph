---
id: kt:apex-cpu-time-limit
type: Limit
title: Apex CPU Time Limit
aliases: [maximum CPU time on the Salesforce servers, Apex CPU timeout, CPU time limit exceeded, Apex CPU time limit exceeded]
domain: platform-architecture
summary: >-
  The per-transaction Apex governor that caps application-server CPU time at 10,000 ms for synchronous and
  60,000 ms for asynchronous transactions; it replaced the script statement limit in Winter '14 and counts
  declarative automation and package code but not database time or callout waits.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:asynchronous-apex, kt:bulkification, kt:order-of-execution, kt:apexguru, kt:apex-heap-size-limit]
relations:
  - {predicate: contrastsWith, object: kt:concurrent-long-running-apex-limit}
  - {predicate: queriedWith, object: kt:limits-class}
  - {predicate: dependsOn, object: kt:multitenancy}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Script Limits, Begone!"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2013/09/script-limits-begone
    type: official-blog
    accessed: 2026-11-30
  - id: s3
    title: "Tune Transactions (Trailhead module: App Development Without Limits)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-transactions
    type: official-learning
    accessed: 2026-11-30
  - id: s4
    title: "Meet ApexGuru (Trailhead module: Optimize Apex Code with ApexGuru Insights)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apexguru/meet-apexguru
    type: official-learning
    accessed: 2026-11-30
created: 2026-11-30
---

# Apex CPU Time Limit

The Apex CPU time limit is the per-transaction governor listed in the Apex Developer Guide as "Maximum CPU time on the Salesforce servers". It allows 10,000 milliseconds for a synchronous transaction and 60,000 milliseconds for an asynchronous one.[^s1] When a transaction goes over, the platform throws a "CPU time limit exceeded" error and the transaction fails.[^s4] Like most governors it resets with every transaction, and in Batch Apex it resets for each `execute` batch.[^s1]

## Origin

The limit dates from Winter '14, when Salesforce dropped the old Apex script statement counter. In its place came a timeout based on how much CPU the transaction uses.[^s2] Salesforce engineering said the existing 10-minute transaction timeout would stop an infinite loop eventually, but too slowly to protect a shared server when several runaway transactions run at once. The CPU timeout cuts such work off much sooner.[^s2] Trailhead gives the same reasoning: the 10-second synchronous ceiling catches infinite loops, and it is roughly as long as a user will wait on a blank screen.[^s3]

## What counts

CPU time adds up every execution on the application servers within one Apex transaction. That includes the running Apex and anything it calls, such as package code and workflows.[^s1] The 2013 post makes clear that declarative work counts too. For example, if a DML statement fires a validation rule, the time spent evaluating its formula is charged to the transaction.[^s2]

Some work is excluded. Database time for DML, SOQL and SOSL is not counted, and neither is time spent waiting for Apex callouts to return.[^s1] Code compilation was also left out because developers can't control it.[^s2] Application-server CPU spent processing DML is still counted.[^s1] Bulk API and Bulk API 2.0 loads have their own CPU governor, capped at 60,000 ms.[^s1]

## Limits and gotchas

- **Shared across namespaces.** Certified managed packages get their own SOQL and DML limits, but not their own CPU time. CPU time is one budget for the whole transaction.[^s1][^s2]
- **Automation adds up.** Triggers, flows, validation rules and package code that run in the same save all draw from the same 10-second budget, so slow processing on one busy object can fail a save that looks simple.[^s1][^s2]
- **Related to heap.** The guide warns that code close to both the CPU and heap limits may hit the CPU limit first.[^s1]
- **Not wall-clock time.** Database and callout waits don't count, so a transaction can run longer than 10 seconds of elapsed time and still pass. The separate 10-minute maximum execution time still applies.[^s1][^s2]
## Staying under it

The main remedy is to move slow or non-urgent work off the synchronous path. Async gets six times the budget. Salesforce built in that gap on purpose so developers would push heavy processing to queued jobs, which the platform can throttle at peak load.[^s2][^s3] Within a transaction, Trailhead recommends querying in bulk, using aggregate queries, saving records as collections, and using SOQL `for` loops that work in 200-record chunks. It also recommends testing at realistic data volumes before go-live.[^s3] The Winter '14 post gives a specific anti-pattern: repeated expensive calls such as `JSON.serialize()` inside a loop.[^s2] For orgs already in production, ApexGuru in Scale Center uses runtime profiles to point out Apex that risks this limit and suggests code fixes.[^s4]

## Connections

This node is a member of `kt:governor-limits`. Like the other governors, it exists because of `kt:multitenancy`: one org's runaway loop can't be allowed to tie up shared application servers.[^s2] People often confuse it with `kt:concurrent-long-running-apex-limit`, which is an org-wide cap on transactions that run for a long time. This limit is a per-transaction CPU budget.[^s1] Code reads its usage at runtime through `kt:limits-class`. Many CPU overruns come from automation stacking up within `kt:order-of-execution`, and `kt:bulkification` is the main coding discipline that helps.[^s2][^s3] `kt:asynchronous-apex` raises the ceiling to 60,000 ms.[^s1] `kt:apexguru` finds problem code from production profiles.[^s4] The `kt:apex-heap-size-limit` sibling governor interacts with this one, as the guide notes.[^s1]

## Sources
[^s1]: Salesforce Developers, "Execution Governors and Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm (accessed 2026-11-30)
[^s2]: Salesforce Developers Blog, Josh Kaplan, "Script Limits, Begone!" (2013). https://developer.salesforce.com/blogs/engineering/2013/09/script-limits-begone (accessed 2026-11-30)
[^s3]: Trailhead, "Tune Transactions". https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-transactions (accessed 2026-11-30)
[^s4]: Trailhead, "Meet ApexGuru". https://trailhead.salesforce.com/content/learn/modules/apexguru/meet-apexguru (accessed 2026-11-30)
