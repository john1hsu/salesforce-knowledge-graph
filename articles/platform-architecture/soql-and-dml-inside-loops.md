---
id: kt:soql-and-dml-inside-loops
type: AntiPattern
title: SOQL and DML Inside Loops
aliases: [DML in loops, queries inside for loops, database operations in loops, SOQL queries inside FOR loops]
domain: platform-architecture
summary: >-
  The anti-pattern of running a SOQL query or DML statement on every iteration of an Apex for loop (or a Get, Create,
  Update or Delete Records element inside a flow Loop). It works for one record but breaks on bulk input, because each
  iteration spends from the 100-query and 150-DML-statement per-transaction limits, and the resulting LimitException
  can't be caught.
release: "Winter '27"
status: current
broader: [kt:governor-limits, kt:apex]
related: [kt:bulkification, kt:soql-for-loops, kt:flow-loop-element, kt:apex-triggers, kt:limits-class, kt:peer-code-review]
relations:
  - {predicate: causes, object: kt:limit-exception}
  - {predicate: governedBy, object: kt:soql-query-limits}
  - {predicate: governedBy, object: kt:dml-statement-limits}
  - {predicate: contrastsWith, object: kt:bulkification}
sources:
  - id: s1
    title: "Running Apex within Governor Execution Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_limits_tips.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "Execution Governors and Limits (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_gov_limits.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Apex Best Practices: The 15 Apex Commandments"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/developer-relations/2015/01/apex-best-practices-15-apex-commandments
    type: official-blog
    accessed: 2026-12-30
  - id: s4
    title: "Optimize Salesforce Flow Limits & Best Practices (Flow Implementation 1)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-implementation-1/avoid-flow-limits
    type: official-learning
    accessed: 2026-12-30
  - id: s5
    title: "AvoidDatabaseOperationInLoop Rule (Retired), Salesforce Code Analyzer v4"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/avoiddatabaseoperationinloop-rule.html
    type: official-docs
    accessed: 2026-12-30
  - id: s6
    title: "Performance rules for Apex (OperationWithLimitsInLoop)"
    publisher: PMD Source Code Analyzer
    url: https://docs.pmd-code.org/latest/pmd_rules_apex_performance.html
    type: community
    accessed: 2026-12-30
  - id: s7
    title: "Limits Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apex/apex_methods_system_limits.htm
    type: official-docs
    accessed: 2026-12-30
created: 2026-12-30
---

# SOQL and DML Inside Loops

**SOQL and DML inside loops** is the most common Salesforce performance anti-pattern: code that issues a query or a
database write once per iteration of a loop instead of once per collection. Salesforce's own guidance says a query
placed in a for loop runs on every iteration and can exceed the 100-query limit, and that an `update` called inside a
loop fails on the 151st iteration because of the 150-statement DML limit.[^s1] The Developers Blog lists "no queries in
loops" and "no DML in loops" as two of its fifteen Apex commandments.[^s3]

## Why it fails

Governor limits apply per transaction, not per loop or per method. In a synchronous transaction Apex may issue 100 SOQL
queries (200 when asynchronous) and 150 DML statements, retrieve at most 50,000 rows and process at most 10,000 rows
through DML.[^s2] Parent-child subqueries count as extra queries, and the DML count includes `insert`, `update`,
`delete`, `undelete`, `merge`, `upsert`, `convertLead`, `Approval.process`, `Database.emptyRecycleBin` and
`System.runAs`.[^s2] Exceeding a limit raises an exception that the code can't handle, so a `try/catch` around the loop
does not rescue the transaction.[^s1][^s3]

The trap is that the code passes every test that inserts a single record. It breaks only when bulk input arrives, such as a
trigger receiving many records at once, or when other automation shares the same transaction.[^s1][^s4] Because the limits are shared, a loop that spends 40 queries can still break a
transaction whose other triggers and flows spend the remaining 60.[^s4]

## The same mistake in Flow

Flow Builder reproduces the pattern with clicks. Trailhead warns that a Loop processing more than a few records with a
Get, Create, Update or Delete Records element inside it can quickly reach the 100-query or 150-DML limit.[^s4] The fix
mirrors Apex: get records before the loop, add changed records to a collection variable inside it, and run one Create,
Update or Delete Records element after it.[^s4]

## How to fix it

- **Query once, then look up in memory.** Gather the keys in a set, run one query before the loop, and index the results in a `Map<Id, SObject>`.[^s3]
- **Use relationship queries.** A parent-to-child subquery returns the related rows in one query instead of one per parent.[^s1][^s3]
- **Collect, then write once.** Add records to a list inside the loop and call a single DML statement on the list after it.[^s1][^s3]
- **Use a SOQL for loop for large result sets.** It hands records over in batches of 200, which helps with the heap limit; it is not a query inside a loop.[^s1]
- **Measure in tests.** The `Limits` class pairs each usage method with a limit method, such as `getDMLStatements()` and `getLimitDMLStatements()`.[^s7]

## Detection

Static analysis catches most cases before review. PMD's `OperationWithLimitsInLoop` rule, part of its Apex
performance category since PMD 6.29.0, flags DML, SOQL, SOSL, `Database` and `Approval` methods, email sending and
async scheduling or queueing inside loops.[^s6] Salesforce Code Analyzer v4 also had a Graph Engine rule,
`AvoidDatabaseOperationInLoop`, that traced database operations reached from a loop; v4 was retired in August 2025,
and the page directs users to Code Analyzer v5.[^s5] Both suggest the same two fixes: a SOQL for loop, or building a
list inside the loop and running one database operation after it.[^s5]

## Connections

The anti-pattern sits **broader** under `kt:governor-limits` and `kt:apex`, and it is **governed by** the SOQL query and
DML statement limits (`kt:soql-query-limits`, `kt:dml-statement-limits`).[^s2] It **causes** `kt:limit-exception` when
bulk input arrives.[^s1] It **contrasts with** `kt:bulkification`, the pattern that removes it, and with
`kt:soql-for-loops`, a legitimate loop construct that is often confused with it.[^s1] It is most often found in
`kt:apex-triggers` and in flows built with the `kt:flow-loop-element`.[^s3][^s4] `kt:limits-class` makes the cost
visible in tests, and `kt:peer-code-review`, backed by static analysis, is where teams catch it.[^s6][^s7]

## Sources

[^s1]: Salesforce Developers, "Running Apex within Governor Execution Limits". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_limits_tips.htm (accessed 2026-12-30)
[^s2]: Salesforce Developers, "Execution Governors and Limits". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_gov_limits.htm (accessed 2026-12-30)
[^s3]: Salesforce Developers Blog, "Apex Best Practices: The 15 Apex Commandments". https://developer.salesforce.com/blogs/developer-relations/2015/01/apex-best-practices-15-apex-commandments (accessed 2026-12-30)
[^s4]: Trailhead, "Optimize Salesforce Flow Limits & Best Practices". https://trailhead.salesforce.com/content/learn/modules/flow-implementation-1/avoid-flow-limits (accessed 2026-12-30)
[^s5]: Salesforce Developers, "AvoidDatabaseOperationInLoop Rule (Retired)". https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/avoiddatabaseoperationinloop-rule.html (accessed 2026-12-30)
[^s6]: PMD, "Performance (Apex rules)". https://docs.pmd-code.org/latest/pmd_rules_apex_performance.html (accessed 2026-12-30)
[^s7]: Salesforce Developers, "Limits Class". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apex/apex_methods_system_limits.htm (accessed 2026-12-30)
