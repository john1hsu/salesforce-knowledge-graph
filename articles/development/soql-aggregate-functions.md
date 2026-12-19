---
id: kt:soql-aggregate-functions
type: Feature
title: SOQL Aggregate Functions
aliases: [SOQL aggregate queries, SOQL GROUP BY, SOQL HAVING clause, GROUP BY ROLLUP, COUNT_DISTINCT]
domain: development
summary: >-
  The SOQL functions AVG, COUNT, COUNT_DISTINCT, MIN, MAX and SUM, used with the GROUP BY, GROUP BY ROLLUP and
  HAVING clauses to summarize Salesforce records in the query itself instead of looping over rows in code.
release: "Winter '27"
status: current
broader: [kt:soql]
related: [kt:static-soql, kt:dynamic-soql, kt:reports-and-dashboards]
relations:
  - {predicate: alternativeTo, object: kt:roll-up-summary-field}
  - {predicate: consumedBy, object: kt:apex}
sources:
  - id: s1
    title: "Aggregate Functions (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_agg_functions.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "GROUP BY ROLLUP (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_groupby_rollup.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "HAVING (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.256.0.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_having.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "Use Bind Variables and Aggregate Functions (SOQL for Admins)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/soql-for-admins/use-bind-variables-and-aggregate-functions
    type: official-learning
    accessed: 2026-12-19
created: 2026-12-19
---
# SOQL Aggregate Functions

SOQL aggregate functions summarize records inside the query, so the database returns totals, counts and extremes rather than every matching row. The SOQL reference lists six: `AVG()`, `COUNT()` (and `COUNT(fieldName)`), `COUNT_DISTINCT()`, `MIN()`, `MAX()` and `SUM()`.[^s1] An aggregate can stand alone, as in `SELECT AVG(Amount) FROM Opportunity`, or be split into groups with a `GROUP BY` clause.[^s1] Trailhead's *SOQL for Admins* module teaches them as the way to roll up and summarize data in a query.[^s4]

## What each function does

- `AVG()` and `SUM()` return the average and total of a numeric field; they work only on numeric values.[^s1][^s4]
- `COUNT()` returns the number of matching rows; `COUNT_DISTINCT()` counts distinct non-null values of a field.[^s1]
- `MIN()` and `MAX()` also work on dates, times and picklists; on a picklist they follow the picklist's sort order, not alphabetical order.[^s1][^s4]

Null handling is a common source of surprise. Every aggregate ignores nulls except `COUNT()` and `COUNT(Id)`, so `COUNT(fieldName)` counts only rows where that field has a value.[^s1] Trailhead also warns that `COUNT()` and `COUNT_DISTINCT()` treat values case-sensitively: "Cambridge" and "cambridge" count as two distinct cities.[^s4] In its DreamHouse example, `COUNT(City__c)` over 12 properties returns 12 while `COUNT_DISTINCT(City__c)` returns 2.[^s4]

## Grouping, subtotals and filtering

`GROUP BY` returns one row per distinct value of the grouping fields; for example, grouping properties by broker name returns one summary row per broker.[^s4] `GROUP BY ROLLUP` adds subtotal rows, working from right to left through the grouping columns and ending with a grand-total row; the rolled-up fields show null in subtotal rows.[^s2] A `ROLLUP` clause accepts up to three fields, and a statement can't mix plain `GROUP BY` fields with `GROUP BY ROLLUP` syntax. For subtotals on every combination of fields, the reference points to `GROUP BY CUBE` instead.[^s2]

`HAVING` filters the grouped results. It differs from `WHERE` because it can contain aggregate functions, and it supports the same comparison and logical operators.[^s3] A `HAVING` clause can't contain semi-join or anti-join subqueries, and it can only reference fields that appear in the `GROUP BY` list.[^s3] Trailhead sums up the split: `WHERE` filters records before aggregation, and `HAVING` filters after it. Its example adds `HAVING MAX(Status__c) = 'Closed'` to narrow eight broker rows to one.[^s4]

## Limits and gotchas

- A query that uses an aggregate function but no `GROUP BY` can't take a `LIMIT` clause; `SELECT MAX(CreatedDate) FROM Account LIMIT 1` is invalid.[^s1]
- `MAX()` has been available since API version 18.0, so very old integrations pinned below that version can't use it.[^s1]
- Fields used in `HAVING` must be grouped, so plan the `GROUP BY` list around the filters you need.[^s3]
- Subtotal rows from `ROLLUP` carry nulls in the grouped columns; code that reads results must tell those rows apart from groups whose real value is null.[^s2]

## When to use it (and when not)

Use aggregates when code or an integration needs a number, such as open cases per owner or the largest deal per region, rather than the records themselves; letting SOQL do the math avoids pulling every row and summing in Apex.[^s1][^s4] When the same total is needed on a record page all the time, a stored roll-up on the parent may fit better than recalculating with a query. For people who want to explore totals interactively, reports usually serve better than custom code.[^s4]

## Connections

Aggregate functions are part of the broader SOQL language (`kt:soql`) and appear in both static SOQL written inline in Apex (`kt:static-soql`) and dynamic SOQL built as strings (`kt:dynamic-soql`).[^s1] They are an alternative to roll-up summary fields (`kt:roll-up-summary-field`), when a total is needed only on demand rather than kept on the record, and they overlap with what admins get from reports and dashboards (`kt:reports-and-dashboards`).[^s4] Apex (`kt:apex`) is the most common consumer: Trailhead pairs aggregate functions with Apex bind variables in the same unit.[^s4]

## Sources
[^s1]: Salesforce Developers, "Aggregate Functions", SOQL and SOSL Reference. https://developer.salesforce.com/docs/atlas.en-us.264.0.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_agg_functions.htm (accessed 2026-12-19)
[^s2]: Salesforce Developers, "GROUP BY ROLLUP", SOQL and SOSL Reference. https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_groupby_rollup.htm (accessed 2026-12-19)
[^s3]: Salesforce Developers, "HAVING", SOQL and SOSL Reference. https://developer.salesforce.com/docs/atlas.en-us.256.0.soql_sosl.meta/soql_sosl/sforce_api_calls_soql_select_having.htm (accessed 2026-12-19)
[^s4]: Trailhead, "Use Bind Variables and Aggregate Functions", SOQL for Admins. https://trailhead.salesforce.com/content/learn/modules/soql-for-admins/use-bind-variables-and-aggregate-functions (accessed 2026-12-19)
