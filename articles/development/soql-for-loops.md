---
id: kt:soql-for-loops
type: Feature
title: SOQL For Loops
aliases: [SOQL for loop, SOQL query for loop, list-batch SOQL for loop, Apex SOQL loop]
domain: development
summary: >-
  An Apex for-loop form that iterates directly over a SOQL query, either one sObject at a time or in lists of 200,
  fetching rows in chunks through query and queryMore so large result sets don't blow the heap limit; the list form
  is the recommended pattern when the loop body performs DML.
release: "Winter '27"
status: current
broader: [kt:static-soql, kt:apex]
related: [kt:soql, kt:bulkification, kt:apex-dml, kt:apex-cursors, kt:batch-apex]
relations:
  - {predicate: governedBy, object: kt:apex-heap-size-limit}
  - {predicate: governedBy, object: kt:apex-cpu-time-limit}
  - {predicate: dependsOn, object: kt:soap-api}
  - {predicate: alternativeTo, object: kt:apex-cursors}
sources:
  - id: s1
    title: "SOQL For Loops (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_loops_for_SOQL.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Working with Very Large SOQL Queries (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/langCon_apex_SOQL_VLSQ.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Apex Cursors (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_cursors.htm
    type: official-docs
    accessed: 2026-12-18
created: 2026-12-18
---

# SOQL For Loops

A **SOQL for loop** is an Apex loop whose source is a SOQL query rather than a collection already in memory. Instead of assigning the full result to a list and then looping over it, the code iterates straight over the bracketed query, and the platform pulls rows from the database in chunks as the loop advances. The Apex Developer Guide (Winter '27, API version 68.0) documents it as one of the standard for-loop forms and the recommended way to process query results that could be too large to hold at once.[^s1][^s2]

## How it works

There are two syntax forms.[^s1]

- **Single-record form**: `for (Account a : [SELECT Id, Name FROM Account])` runs the body once per sObject.[^s1]
- **List (batch) form**: `for (List<Account> batch : [SELECT Id, Name FROM Account])` runs the body once per list of up to 200 sObjects.[^s1]

In both forms the loop variable's type must match the queried object, and `break` and `continue` behave as in any other loop.[^s1] Behind the scenes the loop retrieves rows with efficient chunking through the `query` and `queryMore` calls of SOAP API, which an ordinary list assignment does not do. Because only the current chunk is held in memory, the pattern avoids the heap size limit when a query returns many records, at the cost of somewhat more CPU time.[^s1][^s2]

The guide's very-large-query page shows the problem it solves: assigning an unbounded query to an `Account[]` can exceed the heap limit and fail, while the same query driven through a for loop does not.[^s2]

## Choosing the form

The choice turns on whether the loop body changes data. With no DML, the single-record form is simplest. When the body updates or inserts records, the guide calls the single-record form grossly inefficient, since each DML statement would handle one record and quickly exhaust the DML statement limit. The list form is the optimal choice: collect changes for each 200-record batch and issue one DML statement per batch, as in `update as user accts;` inside the outer loop.[^s1][^s2] A single DML statement can process up to 10,000 records, so a list loop that inserts several child rows per returned row can still hit limits.[^s1]

## Limits and gotchas

- Aggregate queries don't support `queryMore`, so a for loop over an aggregate query that returns more than 2,000 rows throws a run-time exception.[^s1]
- Reading 200 or more child records directly through a relationship subquery, such as `acct.Contacts` or its `size()`, raises a `QueryException` that tells you to use a FOR loop; iterate the child list in a nested loop instead.[^s1]
- `JSON.serialize()` on a looped record includes only the child records retrieved so far, not the full set.[^s1]
- The loop saves heap, not query or row allowances: the query still counts against the transaction's SOQL limits, and long loops can push CPU time up.[^s1][^s2]
- For very large mass updates, the guide steers developers to batch Apex rather than one long synchronous loop.[^s1][^s2]

## When to use it vs alternatives

Use a SOQL for loop whenever a query's result size isn't tightly bounded and the work fits in one transaction. When code needs fine-grained control over which slice of a large result it reads, the guide points to **Apex cursors**, created with `Database.getCursor()` and read with `Cursor.fetch(position, count)`.[^s1][^s3] A cursor can span up to 50 million rows and be passed across chained Queueable jobs, but each transaction allows at most 100 `fetch` calls, and fetches count against SOQL query and row limits.[^s3] Batch Apex remains the option for jobs too large for a single transaction's limits.[^s1][^s2]

## Connections

SOQL for loops are a specialised use of **static SOQL** inside **Apex**, their broader nodes, and run queries written in **SOQL**.[^s1] They are **governed by the Apex heap size limit**, which they help code stay under, and trade that saving for extra use of the **CPU time limit**.[^s1][^s2] Their chunked retrieval **depends on SOAP API's** `query` and `queryMore` mechanics.[^s1] The list form is a core **bulkification** technique for **Apex DML**, and **Apex cursors** and **batch Apex** are the **alternatives** when finer control or larger volumes are needed.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "SOQL For Loops", Apex Developer Guide (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_loops_for_SOQL.htm (accessed 2026-12-18)
[^s2]: Salesforce Developers, "Working with Very Large SOQL Queries", Apex Developer Guide (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/langCon_apex_SOQL_VLSQ.htm (accessed 2026-12-18)
[^s3]: Salesforce Developers, "Apex Cursors", Apex Developer Guide (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_cursors.htm (accessed 2026-12-18)
