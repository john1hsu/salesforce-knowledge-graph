---
id: kt:apex-heap-size-limit
type: Limit
title: Apex Heap Size Limit
aliases: [total heap size, Apex heap size too large, heap size limit exceeded, Apex heap limit]
domain: platform-architecture
summary: >-
  The per-transaction Apex governor on memory held by a transaction's variables and objects: 10 MB synchronous,
  25 MB asynchronous and 50 MB for email services in the current Execution Governors table; exceeding it throws an
  uncatchable System.LimitException.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:apex-cpu-time-limit, kt:asynchronous-apex, kt:batch-apex, kt:soql-for-loops, kt:apex-callouts, kt:apex-email-services, kt:limit-exception]
relations:
  - {predicate: queriedWith, object: kt:limits-class}
  - {predicate: dependsOn, object: kt:multitenancy}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_gov_limits.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "Running Apex within Governor Execution Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_limits_tips.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Working with Very Large SOQL Queries (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_SOQL_VLSQ.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Tune Transactions (Trailhead module: App Development Without Limits)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-transactions
    type: official-learning
    accessed: 2026-12-01
created: 2026-12-01
---

# Apex Heap Size Limit

The Apex heap size limit caps how much memory a single Apex transaction may hold in its variables, collections and objects at once. In the per-transaction table of the Apex Developer Guide's "Execution Governors and Limits" page, the "Total heap size" row allows 10 MB for synchronous transactions and 25 MB for asynchronous ones, and a footnote raises it to 50 MB for Apex email services.[^s1] A transaction that goes over receives a `System.LimitException`, which code cannot catch, so the whole transaction fails.[^s1] Like the other per-transaction governors, the limit resets for every transaction, and in Batch Apex it resets for each run of the `execute` method.[^s1]

## Why it exists

Trailhead explains that memory and CPU on the shared application servers are each protected by one governor: the heap size limit and the CPU timeout. A transaction that consumes too much memory endangers every tenant on that app server, not just its own org.[^s4] The platform therefore stops the offending transaction instead of letting it degrade the server.

## What counts

Everything a transaction keeps in memory counts: query results assigned to lists, maps and sets, deserialized JSON, strings built in loops, and similar structures.[^s2][^s3] HTTP callouts are a less obvious contributor. The guide states that callout request and response bodies count toward total heap, separately from the callout size limits of 6 MB synchronous and 12 MB asynchronous.[^s1] Certified managed packages get their own allowance for many per-transaction limits, but total heap size is one of the exceptions. Heap is counted for the entire transaction regardless of how many packages run in it.[^s1]

## Limits and gotchas

- **Uncatchable.** A heap overrun ends in `System.LimitException`, so a `try/catch` block cannot recover; the fix has to be in how much data the code holds.[^s1]
- **Heap and CPU interact.** The guide notes that more heap use means more time spent on heap checks, so code near both limits may fail on CPU time first.[^s1]
- **Big queries.** A query that returns very many sObjects into a list can exceed heap and raise a runtime exception.[^s3]
- **Conflicting figures in the docs.** The current governor table gives 10 MB synchronous, while the guide's tips page still mentions a 6 MB synchronous heap limit. Treat the table as authoritative and check it before you design around a number.[^s1][^s2]
- **Larger async budget.** Asynchronous Apex gets a larger heap. Moving memory-heavy work to async can help, but it does not remove the need to process data in chunks.[^s1][^s4]

## Staying under it

The standard pattern is the SOQL `for` loop. Instead of loading a whole result set into one list, the loop processes records in batches of 200, so the list in each iteration holds at most 200 records and is rebuilt for each batch.[^s2] Trailhead lists the same technique for saving heap, alongside fewer queries and better-optimized DML.[^s4] Under the hood the loop calls `query` and `queryMore` to fetch successive batches.[^s3] That costs extra CPU and can mean more DML calls, so for mass updates the guide recommends Batch Apex.[^s3] Batch Apex is also helpful because each `execute` call gets a fresh heap budget.[^s1]

## When to use it (and when not)

The heap limit is not something you opt into; it's a design constraint. Plan for it whenever a transaction may load an unbounded set of records, parse large payloads, or build documents in memory. If the data can't be bounded, use Batch Apex or another asynchronous pattern that splits the work.[^s3][^s4]

## Connections

This node belongs to `kt:governor-limits` and, like its peers, exists because of `kt:multitenancy`: the app servers' memory is shared by every tenant.[^s4] Its sibling `kt:apex-cpu-time-limit` protects server CPU, and the guide warns the two interact.[^s1] Running out of heap ends in the uncatchable error described in `kt:limit-exception`, and `kt:limits-class` is the runtime API for reading governor consumption.[^s1] `kt:asynchronous-apex` and `kt:batch-apex` give a larger or per-chunk budget, `kt:soql-for-loops` is the main way to cut heap use in a single transaction, `kt:apex-callouts` add payloads that count toward heap, and `kt:apex-email-services` gets the 50 MB allowance.[^s1][^s2][^s3]

## Sources
[^s1]: Salesforce Developers, "Execution Governors and Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_gov_limits.htm (accessed 2026-12-01)
[^s2]: Salesforce Developers, "Running Apex within Governor Execution Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_limits_tips.htm (accessed 2026-12-01)
[^s3]: Salesforce Developers, "Working with Very Large SOQL Queries (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_SOQL_VLSQ.htm (accessed 2026-12-01)
[^s4]: Trailhead, "Tune Transactions". https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-transactions (accessed 2026-12-01)
