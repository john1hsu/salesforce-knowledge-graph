---
id: kt:dml-statement-limits
type: Limit
title: DML Statement Limits
aliases: ["Too many DML statements: 151", Too many DML rows, DML rows limit, 150 DML statement limit, DML governor limits]
domain: platform-architecture
summary: >-
  The two per-transaction governors on database writes: at most 150 DML statements issued and 10,000 records
  processed, in synchronous and asynchronous Apex alike, shared by all code and flows in the transaction.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:apex-dml, kt:bulkification, kt:flow-bulkification, kt:limit-exception, kt:per-namespace-governor-limits, kt:batch-apex]
relations:
  - {predicate: queriedWith, object: kt:limits-class}
  - {predicate: dependsOn, object: kt:transaction-control}
  - {predicate: coveredBy, object: kt:platform-developer-certification}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-gov-limits.html
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Limits Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-methods-system-limits.html
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "Running Apex within Governor Execution Limits (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-limits-tips.html
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Transaction Control (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/langcon-apex-transaction-control.html
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "Per-Transaction Flow Limits"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.flow_considerations_limit_transaction.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Avoid Flow Limits (Flow Implementation module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-implementation-1/avoid-flow-limits
    type: official-learning
    accessed: 2026-12-17
  - id: s7
    title: "LimitException: Too many DML statements: 151 during CPQ Order Creation"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000394004&type=1
    type: official-docs
    accessed: 2026-12-17
  - id: s8
    title: "Salesforce Certified Platform Developer Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298965&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-17
created: 2026-12-17
---

# DML Statement Limits

Salesforce meters database writes in two ways within each Apex transaction. One governor counts **statements**: a transaction may issue at most 150 DML statements. The other counts **rows**: at most 10,000 records may be processed by DML, `Approval.process` or `Database.emptyRecycleBin`.[^s1] Both values are the same for synchronous and asynchronous Apex, unlike the SOQL query limit, which rises from 100 to 200 in async.[^s1]

## What counts as a statement

The statement counter covers more than `insert` and `update`. The Winter '27 governor table lists these calls as consuming it:[^s1]

- **Record writes:** insert, update, upsert, delete, undelete and merge, whether written as statements or as `Database` methods.[^s1]
- **Other operations:** `Database.convertLead`, `Database.emptyRecycleBin` and `Approval.process`.[^s1]
- **Transaction control:** `Database.setSavepoint` and `Database.rollback`.[^s1]
- **Events:** `EventBus.publish`, but only for platform events configured to publish after commit. Events that publish immediately have their own cap of 150 calls.[^s1]
- **Tests:** `System.runAs` also uses up a statement each time it is called.[^s1]

One operation on a list counts as one statement, however many records the list holds. That is why a loop that updates records one at a time fails on its 151st `update`, while a single `update` of the whole list uses one statement.[^s3] The rows in that list still count toward the 10,000 total.[^s1]

## Who shares the budget

The counters belong to the transaction, not to a class or a flow. In Flow, every execution of a Create, Update or Delete Records element counts toward the same 150 statements and 10,000 rows.[^s5] A flow started by Apex shares the limits of the transaction that launched it.[^s6]

Certified managed packages are the exception. Each one that passed AppExchange security review gets its own 150 statements, up to a cumulative 1,650 across all namespaces, or 11 times the single-namespace limit.[^s1] In Batch Apex, the counters reset for each execution of a batch.[^s1]

## Limits and gotchas

- **No recovery.** Exceeding a governor raises a runtime exception that code can't handle.[^s1] In a flow, a fault path doesn't help either: the whole transaction rolls back.[^s5]
- **Savepoints aren't free.** Setting a savepoint and rolling back each use a statement. They don't use DML rows, although before API version 60.0 they also raised the row count.[^s4]
- **Large batches can hit a product's own DML.** When Salesforce CPQ creates orders with the quote's Order By field, each order inserts a price calculation job. Salesforce puts the ceiling at 148 orders, and other automation can lower it.[^s7]
- **The row limit needs a different fix.** Combining calls saves statements but not rows. To save rows, filter to fewer records or split the work across transactions.[^s1][^s6]

## Staying under them

In Apex, loop to collect changed records into a list, then issue one DML call after the loop.[^s3] In Flow, do the same with a record collection variable and a single Create or Update Records element placed after the loop.[^s6] Trailhead also suggests tighter filters, so the flow touches fewer records, and a Wait element to start a new transaction as a last resort.[^s6]

To see how close code is, call `Limits.getDMLStatements()` and `Limits.getDMLRows()`, and compare them with `getLimitDMLStatements()` and `getLimitDMLRows()`. The older `getRunAs`, `getSavepoints` and `getSavepointRollbacks` methods are deprecated and now return the DML statement count.[^s2]

## When to redesign

Bulkify first when the statement limit is the problem, since the usual cause is DML inside a loop.[^s3] Moving to ordinary async code doesn't raise either cap.[^s1] If a job must write more than 10,000 records, choose Batch Apex, because each batch execution starts with fresh counters.[^s1]

## Connections

These caps are part of `kt:governor-limits`. They constrain the operations described in `kt:apex-dml`, and breaching them ends in a `kt:limit-exception`.[^s1] `kt:bulkification` and `kt:flow-bulkification` are the main defenses, and `kt:batch-apex` gives each chunk a new budget.[^s1][^s3][^s6] The limits depend on `kt:transaction-control` because the transaction is the unit being counted, and savepoints spend from it.[^s4] `kt:per-namespace-governor-limits` explains the managed package allowance, and `kt:limits-class` reads usage at runtime.[^s1][^s2] The exam guide for `kt:platform-developer-certification` lists governor limits and their effect on Apex transactions as an objective.[^s8]

## Sources
[^s1]: Salesforce Developers, "Execution Governors and Limits (Apex Developer Guide, Winter '27)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-gov-limits.html (accessed 2026-12-17)
[^s2]: Salesforce Developers, "Limits Class (Apex Reference Guide)". https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-methods-system-limits.html (accessed 2026-12-17)
[^s3]: Salesforce Developers, "Running Apex within Governor Execution Limits (Apex Developer Guide, Winter '27)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-limits-tips.html (accessed 2026-12-17)
[^s4]: Salesforce Developers, "Transaction Control (Apex Developer Guide, Winter '27)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/langcon-apex-transaction-control.html (accessed 2026-12-17)
[^s5]: Salesforce Help, "Per-Transaction Flow Limits". https://help.salesforce.com/s/articleView?language=en_US&id=sf.flow_considerations_limit_transaction.htm&amp=&type=5 (accessed 2026-12-17)
[^s6]: Trailhead, "Avoid Flow Limits (Flow Implementation module)". https://trailhead.salesforce.com/content/learn/modules/flow-implementation-1/avoid-flow-limits (accessed 2026-12-17)
[^s7]: Salesforce Help, "LimitException: Too many DML statements: 151 during CPQ Order Creation". https://help.salesforce.com/s/articleView?id=000394004&type=1 (accessed 2026-12-17)
[^s8]: Salesforce Help, "Salesforce Certified Platform Developer Exam Guide". https://help.salesforce.com/s/articleView?id=005298965&language=en_US&type=1 (accessed 2026-12-17)
