---
id: kt:sql-for-crm-analytics
type: Language
title: SQL for CRM Analytics
aliases: [SQL for Analytics, CRM Analytics SQL, Analytics SQL, Tableau CRM SQL]
domain: development
summary: >-
  The ANSI-style SQL dialect that CRM Analytics accepts alongside SAQL for querying its datasets, usable in a lens's
  Query Mode and through the Analytics REST Query API by setting the query language to SQL.
release: "Winter '27"
status: current
broader: [kt:crm-analytics, kt:sql]
related: [kt:saql, kt:soql, kt:salesforce-analytics, kt:lightning-web-components]
relations:
  - {predicate: alternativeTo, object: kt:saql}
  - {predicate: contrastsWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:crm-analytics-rest-api}
sources:
  - id: s1
    title: "SQL vs SAQL (SQL for Analytics Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-vs-saql.html
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Quick Start: Run Your First Query (SQL for Analytics Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-quick-start.html
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "SELECT Clause (SQL for Analytics Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-select.html
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "Date Functions (SQL for Analytics Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-date-intro.html
    type: official-docs
    accessed: 2026-12-18
  - id: s5
    title: "UNION Operator (SQL for Analytics Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-union.html
    type: official-docs
    accessed: 2026-12-18
  - id: s6
    title: "Query CRM Analytics Data with the Query API (CRM Analytics REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.bi_dev_guide_rest.meta/bi_dev_guide_rest/bi_rest_api_query_data.htm
    type: official-docs
    accessed: 2026-12-18
created: 2026-12-18
---

# SQL for CRM Analytics

SQL for CRM Analytics (documented as "SQL for Analytics") is a SQL dialect that CRM Analytics accepts as an alternative to SAQL, its native stream-based query language. It runs only against CRM Analytics datasets, not against Salesforce objects or live connections.[^s1] SAQL stays the default everywhere, so SQL has to be chosen explicitly, both in the lens editor and in API calls.[^s2][^s6]

## How it works

**In Analytics Studio.** A developer opens a lens, switches to Query Mode and selects *Switch to SQL*. Switching clears the current query, so any SAQL worth keeping must be copied first. Going back to SAQL through Chart Mode throws away the SQL edits.[^s2] A first query looks like ordinary SQL: select a few dimensions and a `count(*)` from a dataset named in double quotes, group by the dimensions, and add a `LIMIT`.[^s2]

**Through the REST API.** The Query API takes a POST to the `wave/query` resource with a `query` string and a `queryLanguage` value. Because the default is SAQL, a SQL statement sent without `"queryLanguage": "SQL"` fails with a syntax error.[^s6] A practical difference is that SQL can name the dataset directly in `FROM`, while SAQL over REST needs the dataset ID and version ID. The response returns `records` plus column metadata with labels and types such as varchar, numeric and timestamp. An optional `timezone` attribute works only in orgs with time zone support enabled.[^s6] Lightning web components can run the same queries through the `executeQuery` function of `lightning/analyticsWaveApi`, without a REST proxy.[^s6]

## Supported syntax

A statement needs a `SELECT` and may add the usual optional clauses.[^s3] The dialect supports:

- `WHERE`, `GROUP BY`, `GROUP BY ROLLUP`, `GROUPING()`, `HAVING`, `ORDER BY`, `LIKE` and `BETWEEN`.[^s3]
- `LIMIT`, `FETCH` and `OFFSET`, plus `CASE`, `COALESCE()` and `NULLIF()`.[^s3]
- Subqueries, window functions and `UNION`, with arithmetic, comparison (including `IN` and `NOT IN`) and logical operators.[^s3]

`FROM` reads a single table; multi-table selects aren't supported.[^s3] Every computed expression needs an alias, and the server raises an error instead of generating one.[^s3] For unions, only `UNION ALL` works, so duplicates are kept. The branches need the same number of columns with matching types, and adding `ORDER BY` or `LIMIT` requires wrapping the first `SELECT` in parentheses.[^s5]

Dates use three types. SAQL's `DateOnly` maps to SQL `Date`, and SAQL's `DateTime` maps to `Timestamp`. Custom time zones apply to `DateTime` and `DateOnly`, while the legacy `Date` type holds GMT dates only.[^s4][^s1] `EXTRACT()` pulls date parts for projection, filters, grouping and sorting, including custom fiscal date parts. Functions return the first or last day of a week, month, quarter or year on either the standard or the fiscal calendar.[^s4]

## Limits and gotchas

SQL doesn't cover everything SAQL can do.[^s1] Missing features include:

- Random sampling, cogrouping, and type casting with `string_to_number()` or `toString()`.[^s1]
- Relative date ranges such as two years ago to one day ago.[^s1]
- The date functions `day_in_week()`, `date_diff()`, `now()`, `date_to_epoch()` and `date_to_string()`.[^s1]

Results also differ in small ways that can break dashboards ported from SAQL. A grouped SQL query returns a group for nulls by default. Counting an empty dataset returns 0, where SAQL returns an empty response. `GROUPING()` takes several arguments, where SAQL's takes one.[^s1] A values query that mixes aggregated and non-aggregated columns without grouping is an error in SQL, though SAQL returns each row's value.[^s1] When `UNION ALL` branches have matching types but different aliases, SQL returns one column, whereas SAQL's `union` keeps all columns.[^s1]

## When to use it (and when not)

SQL suits analysts and developers who already know SQL and want quick lens queries or API reads, and it lets REST callers address datasets by name.[^s2][^s6] SAQL remains the better choice for sampling, cogroup blends, relative date filters and date arithmetic, which the SQL dialect lacks.[^s1] Neither language replaces SOQL, which queries Salesforce records rather than CRM Analytics datasets.[^s1]

## Connections

SQL for CRM Analytics sits under `kt:crm-analytics` as one of its two query languages, and under `kt:sql` as a vendor dialect of that standard.[^s1] It is an `alternativeTo` `kt:saql`: both read the same datasets, but their features and result shapes differ.[^s1] It `contrastsWith` `kt:soql`, which targets platform objects instead of datasets. It is `consumedBy` the CRM Analytics REST API through the `wave/query` resource, and `kt:lightning-web-components` can call it through the analytics wave API module.[^s6]

## Sources

[^s1]: Salesforce Developers, "SQL vs SAQL (SQL for Analytics Developer Guide)". https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-vs-saql.html (accessed 2026-12-18)
[^s2]: Salesforce Developers, "Quick Start: Run Your First Query". https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-quick-start.html (accessed 2026-12-18)
[^s3]: Salesforce Developers, "SELECT Clause". https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-select.html (accessed 2026-12-18)
[^s4]: Salesforce Developers, "Date Functions". https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-date-intro.html (accessed 2026-12-18)
[^s5]: Salesforce Developers, "UNION Operator". https://developer.salesforce.com/docs/analytics/bi-dev-guide-sql/guide/bi-sql-union.html (accessed 2026-12-18)
[^s6]: Salesforce Developers, "Query CRM Analytics Data with the Query API". https://developer.salesforce.com/docs/atlas.en-us.bi_dev_guide_rest.meta/bi_dev_guide_rest/bi_rest_api_query_data.htm (accessed 2026-12-18)
