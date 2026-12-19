---
id: kt:soql-query-limits
type: Limit
title: SOQL Query Limits
aliases: ["Too many SOQL queries: 101", SOQL governor limits, 100 SOQL query limit, SOQL row limit]
domain: platform-architecture
summary: >-
  The caps on SOQL: per Apex transaction at most 100 queries (200 in async) and 50,000 retrieved rows,
  plus per-statement limits such as 100,000 characters, 55 child-to-parent and 20 parent-to-child relationships,
  a 2,000-row OFFSET and a 2,000-row API batch.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:soql, kt:soql-for-loops, kt:bulkification, kt:limit-exception, kt:batch-apex, kt:spanning-relationships-limit]
relations:
  - {predicate: queriedWith, object: kt:limits-class}
  - {predicate: dependsOn, object: kt:per-namespace-governor-limits}
  - {predicate: alternativeTo, object: kt:custom-metadata-types}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_gov_limits.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "SOQL and SOSL Limits for Search Queries (Salesforce Developer Limits and Allocations Quick Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-soslsoql.html
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "SOQL Object Limits and Limitations (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-limits.html
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "Running Apex within Governor Execution Limits (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_limits_tips.htm
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# SOQL Query Limits

SOQL is limited at two levels. Inside Apex, governor limits cap how many queries a transaction may issue and how many rows they may return. For every caller, including the APIs, the platform also caps the size and shape of a single SOQL statement.[^s1][^s2] The first set causes most runtime failures; the second usually shows up as a query that won't compile or run.

## Per-transaction limits in Apex

The Winter '27 governor table sets these values for each Apex transaction:[^s1]

- **Queries issued:** 100 in synchronous Apex and 200 in asynchronous Apex. The 101st synchronous query throws a limit exception.[^s1]
- **Rows retrieved:** 50,000 across all SOQL queries in the transaction, in sync and async alike.[^s1]
- **Query locator rows:** 10,000 records retrieved through `Database.getQueryLocator`.[^s1]
- **Batch Apex scope:** a `Database.QueryLocator` used as a batch job's start query can return up to 50 million records.[^s1]

The Database methods `query`, `queryWithBinds`, `countQuery`, `countQueryWithBinds`, `getQueryLocator` and `getQueryLocatorWithBinds` count as SOQL statements, just like static SOQL in brackets.[^s1] Each parent-child subquery also counts as an extra query, under a separate subquery limit that is three times the top-level limit. Rows returned by relationship queries count toward the 50,000-row total.[^s1]

Queries on custom metadata types are exempt from the query-count limit, so a transaction can read them as often as it needs.[^s1] Certified managed packages get their own allowance of 100 synchronous queries each, up to a cumulative 1,100 across namespaces, which is 11 times the per-namespace limit. Code from non-certified packages shares the org's allowance.[^s1] In Batch Apex the counters reset for each execution of the `execute` method.[^s1]

## Per-statement limits

These apply to every SOQL statement, wherever it runs:[^s2]

- **Length:** 100,000 characters by default. Many formula or currency fields can trigger `QUERY_TOO_COMPLICATED` below that size. Dynamic SOQL in Apex is exempt from the character limit.[^s2]
- **WHERE strings:** each string in a WHERE clause can hold up to 4,000 characters.[^s2]
- **Relationships:** up to 55 child-to-parent and 20 parent-to-child relationships per query, and up to 5 levels in a child-to-parent path.[^s2]
- **Nested subqueries:** API 58.0 and later allow parent-to-child nesting up to 5 levels through REST, SOAP and Apex, but not for big objects, external objects or Bulk API.[^s2]
- **OFFSET:** a maximum of 2,000 rows. A larger offset returns `NUMBER_OUTSIDE_VALID_RANGE`.[^s2]
- **Batch size and timeout:** API calls return 2,000 rows per request by default from API 28.0. A query can take 2 minutes to execute and 30 more to process results.[^s2]

Some objects add their own rules. `ContentDocumentLink` queries must filter on `Id`, `ContentDocumentId` or `LinkedEntityId`, and `UserRecordAccess` returns at most 200 records.[^s3] Subqueries on external objects fetch up to 1,000 rows and allow only `COUNT()` among aggregates.[^s3]

## Gotchas

The classic cause of the 101st query is SOQL inside a loop. Salesforce's own example is a trigger that queries child line items once per parent record; with more than 100 records in the batch, it fails.[^s4] Exceeding a governor limit raises an exception that code can't catch, so the whole transaction rolls back.[^s1] The limits are per transaction, so other triggers, flows and packages in the same save share the same budget.[^s4]

## Staying under them

Move the query outside the loop. Use one query with a child relationship subquery, filtered by the set of IDs in the trigger, then work through the results in memory.[^s4] For large result sets, use a SOQL for loop, which hands back records in batches of 200 and keeps heap use down.[^s4] A SOQL for loop saves heap, not rows. To read more than 50,000 records, move the work to Batch Apex, where each `execute` call gets fresh counters.[^s1]

## Connections

These caps belong to `kt:governor-limits` and restrict the language described in `kt:soql`.[^s1] Breaching them ends in a `kt:limit-exception`.[^s1] `kt:bulkification` and `kt:soql-for-loops` are the main ways to stay inside them, and `kt:batch-apex` resets them per chunk.[^s1][^s4] `kt:per-namespace-governor-limits` explains the separate allowance for certified packages.[^s1] `kt:custom-metadata-types` is the exempt alternative for configuration reads.[^s1] `kt:spanning-relationships-limit` is a separate cap on cross-object references in declarative logic, so don't confuse it with the 55 child-to-parent relationships a SOQL statement allows.[^s2] `kt:limits-class` reports usage at runtime; its `getLimitAggregateQueries()` value matches the subquery limit.[^s1]

## Sources
[^s1]: Salesforce Developers, "Execution Governors and Limits (Apex Developer Guide, Winter '27)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_gov_limits.htm (accessed 2026-12-19)
[^s2]: Salesforce Developers, "SOQL and SOSL Limits for Search Queries". https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-soslsoql.html (accessed 2026-12-19)
[^s3]: Salesforce Developers, "SOQL Object Limits and Limitations". https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-limits.html (accessed 2026-12-19)
[^s4]: Salesforce Developers, "Running Apex within Governor Execution Limits (Apex Developer Guide, Winter '27)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_limits_tips.htm (accessed 2026-12-19)
