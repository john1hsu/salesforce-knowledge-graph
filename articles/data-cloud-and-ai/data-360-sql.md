---
id: kt:data-360-sql
type: Language
title: Data 360 SQL
aliases: [Data Cloud SQL, CDP SQL, Data 360 SQL dialect]
domain: data-cloud-and-ai
summary: >-
  The SQL dialect used to query data in Data 360 (formerly Data Cloud). It reads data lake objects, data model
  objects and calculated insight objects, supports joins, CTEs, subqueries, window functions and aggregations, and is
  shared by Query Editor, the Query APIs, Apex (sfsqlquery), JDBC/ODBC tools and the Tableau Hyper API.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:sql]
related: [kt:data-360-query-editor, kt:data-lake-objects, kt:data-model-objects, kt:calculated-insights, kt:soql, kt:sql-for-crm-analytics]
relations:
  - {predicate: consumedBy, object: kt:data-360-query-api}
  - {predicate: consumedBy, object: kt:data-360-query-editor}
  - {predicate: consumedBy, object: kt:apex}
  - {predicate: consumedBy, object: kt:tableau}
sources:
  - id: s1
    title: "Data 360 SQL and Tableau Hyper API (Data 360 SQL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/data-cloud-sql-context.html
    type: official-docs
    accessed: 2026-12-20
  - id: s2
    title: "Syntax (Data 360 SQL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/syntax.html
    type: official-docs
    accessed: 2026-12-20
  - id: s3
    title: "FROM Clause (Data 360 SQL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/select-from.html
    type: official-docs
    accessed: 2026-12-20
  - id: s4
    title: "Data 360 SQL Query APIs (Data 360 Query Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/dc-sql-query-apis.html
    type: official-docs
    accessed: 2026-12-20
  - id: s5
    title: "Write Simple Data 360 SQL Queries"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-exploration-with-data-360-sql-queries/write-simple-data-360-sql-queries
    type: official-learning
    accessed: 2026-12-20
  - id: s6
    title: "Query Data 360 Data with Apex (Data 360 Query Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/dc-apex-query.html
    type: official-docs
    accessed: 2026-12-20
created: 2026-12-20
---

# Data 360 SQL

**Data 360 SQL** is the SQL language for querying data held in Data 360 (formerly Data Cloud), used to answer
analytical questions and derive insights from unified customer data.[^s1] Salesforce documents it as the language
behind both the Data 360 Query API and the Tableau Hyper API, and it runs from integrated tools such as Query
Editor, DBeaver and Tableau as well as from custom applications built on language libraries.[^s1] It is not SOQL:
it is a full analytical SQL dialect with joins, subqueries, window functions and aggregations.[^s4]

## What you can query

In Data 360 SQL the queryable "tables" are data model objects (DMOs), data lake objects (DLOs) and calculated
insight objects (CIOs).[^s2] Trailhead frames a basic query as `SELECT` plus a `FROM` that always names one of those
three object kinds, for example `ssot__Individual__dlm` for the standard Individual DMO.[^s5] DMO rows are unique by
their primary ID together with the key qualifier field `KQ_Id__c`, an internal identifier that matters when you
join or deduplicate.[^s5]

## Syntax essentials

- **Identifiers fold to lowercase unless quoted.** Quoted identifiers keep their case; Salesforce recommends always double-quoting table and column names because Data 360 names usually contain capitals.[^s2]
- **Keyword collisions.** An unquoted column name such as `column` collides with a keyword, so quoting also avoids parse errors.[^s2]
- **Strings** use single quotes (a doubled `''` escapes a quote); C-style `E''` escapes and dollar quoting also work, and `--` and `/* */` comments are supported.[^s2][^s5]
- **FROM items** can be tables, aliases (`AS` is optional), parenthesized subqueries, `WITH` (CTE) names, function calls and `LATERAL` items.[^s3]
- **Joins**: `CROSS`, `INNER`, `LEFT`/`RIGHT`/`FULL OUTER` and `NATURAL` joins with `ON` or `USING`; without parentheses, joins nest left to right and bind more tightly than commas.[^s3]
- **No user-defined table functions**, but built-in set-returning functions such as `generate_series` and `result_scan` (to re-query an earlier result) are available.[^s3]
- **DDL is limited.** The syntax reference notes that `CREATE` exists only in the Tableau Hyper API context, so treat Data 360 SQL in the org as a query language rather than a way to change data.[^s2]

## Where it runs

The Query APIs are the most flexible route: they accept custom SQL across DMOs and DLOs, support asynchronous
execution for long-running queries and pagination for large result sets, and cover unified, engagement and profile
data.[^s4] They need a Data 360 license, the right permissions and OAuth authentication through an external client
app; numeric limits are published separately in the Data 360 limits and guidelines.[^s4] Analysts usually start in
Query Editor, which saves queries inside workspaces.[^s5]

In Apex, the `sfsqlquery` namespace runs Data 360 SQL with the running user's session and permissions. `SqlStatement`
executes a new query, `QueryHandle` resumes a previous result with an offset, and `SqlQueueable` processes large
results in chained asynchronous chunks.[^s6] Salesforce recommends `sfsqlquery` over the older `ConnectApi.CdpQuery`
for new code, asynchronous patterns for long queries to stay within governor limits, and testing with `LIMIT`
first.[^s6]

## Gotchas and when to use it

- Avoid `SELECT *`; Trailhead calls it rarely a best practice, and wide DMOs make it expensive.[^s5]
- Case folding is the most common surprise: a table created as unquoted `mytable` won't match `"myTable"`.[^s2]
- Use Data 360 SQL for cross-object analysis, aggregations and large extracts of Data 360 data; use SOQL for core CRM records, and object-specific Data 360 APIs when one already fits the job.[^s4]

## Connections

Data 360 SQL is a dialect of **SQL** that sits under **Data 360**.[^s1] It reads **data lake objects**, **data model
objects** and **calculated insights**.[^s2] It is consumed by the **Data 360 Query API**, by **Data 360 Query
Editor**, by **Apex** through `sfsqlquery`, and by **Tableau** through the Hyper API and connectors.[^s1][^s6] It
plays the same role for Data 360 that **SOQL** plays for core objects and **SQL for CRM Analytics** plays for
analytics datasets.[^s4]

## Sources

[^s1]: Salesforce Developers, "Data 360 SQL and Tableau Hyper API". https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/data-cloud-sql-context.html (accessed 2026-12-20)
[^s2]: Salesforce Developers, "Syntax (Data 360 SQL Reference)". https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/syntax.html (accessed 2026-12-20)
[^s3]: Salesforce Developers, "FROM Clause (Data 360 SQL Reference)". https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/select-from.html (accessed 2026-12-20)
[^s4]: Salesforce Developers, "Data 360 SQL Query APIs". https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/dc-sql-query-apis.html (accessed 2026-12-20)
[^s5]: Trailhead, "Write Simple Data 360 SQL Queries". https://trailhead.salesforce.com/content/learn/modules/data-exploration-with-data-360-sql-queries/write-simple-data-360-sql-queries (accessed 2026-12-20)
[^s6]: Salesforce Developers, "Query Data 360 Data with Apex". https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/dc-apex-query.html (accessed 2026-12-20)
