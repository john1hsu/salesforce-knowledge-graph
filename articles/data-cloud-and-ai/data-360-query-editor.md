---
id: kt:data-360-query-editor
type: Tool
title: Data 360 Query Editor
aliases: [Query Editor (Data 360), Data Cloud Query Editor, Query Editor workspaces]
domain: data-cloud-and-ai
summary: >-
  The SQL workbench inside Data 360 (formerly Data Cloud) for writing, running and saving Data 360 SQL against
  data lake objects, data model objects, calculated insight objects and data graphs, organized into workspaces
  that are each bound to one data space.
release: "Winter '27"
status: current
broader: [kt:data-cloud]
related: [kt:data-360-data-explorer, kt:data-lake-objects, kt:data-model-objects, kt:calculated-insights, kt:data-graphs, kt:data-360-code-extension]
relations:
  - {predicate: dependsOn, object: kt:data-spaces}
  - {predicate: queriedWith, object: kt:data-360-sql}
  - {predicate: alternativeTo, object: kt:data-360-query-api}
sources:
  - id: s1
    title: "Unlock Data Insights with Query Editor Capabilities (Data 360 Query Editor Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-360-query-editor-fundamentals/explore-data-360-query-editor
    type: official-learning
    accessed: 2026-12-05
  - id: s2
    title: "Create Workspaces and Execute Your Initial SQL Queries"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-360-query-editor-fundamentals/create-a-workspace-and-run-your-first-query
    type: official-learning
    accessed: 2026-12-05
  - id: s3
    title: "Write Simple Data 360 SQL Queries"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-exploration-with-data-360-sql-queries/write-simple-data-360-sql-queries
    type: official-learning
    accessed: 2026-12-05
  - id: s4
    title: "Query Data in Data 360 (Data 360 Query Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/query-guide-get-started.html
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Data 360 SQL and Tableau Hyper API (Data 360 SQL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/data-cloud-sql-context.html
    type: official-docs
    accessed: 2026-12-05
  - id: s6
    title: "Limit and Order Your Query Results"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/dc-query-guide/guide/limit-order-query-results.html
    type: official-docs
    accessed: 2026-12-05
  - id: s7
    title: "Query Code Extension Logs by Using Query Editor"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/query-logs-queryeditor.html
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# Data 360 Query Editor

**Query Editor** is the built-in SQL workbench of Data 360 (formerly Data Cloud). It lets users query Data 360 data
directly in Data 360 SQL to explore objects and answer questions quickly, without building an integration.[^s1] It
can read data lake objects (raw ingested data), data model objects (harmonized data), calculated insight objects
(aggregated metrics) and data graphs.[^s1] The developer query guide lists it as the integrated, visual option among
the ways to query Data 360 and recommends it as the place to run a first Data 360 SQL query.[^s4]

## How it works

Work is organized into **workspaces**: personal environments where queries are written, run and saved. Creating a
workspace requires choosing a data space, and that choice fixes which data the workspace's queries can reach; the
workspace also enforces that data space's security and access setup.[^s2] If the wrong data space was chosen, the
fix is to close the workspace and create a new one rather than switching it.[^s2] The Trailhead walkthrough opens
the tool from the Data Cloud app under Explore & Optimize, then New, a workspace name and a data space (Default in
the exercise).[^s3]

Inside a workspace, the left pane lists the objects in the selected data space. Selecting one fills in a basic
`SELECT * FROM` statement; queries run with **Run Query**, results appear in a Query Result panel, and **Save** keeps
the named query.[^s2][^s3] Data 360 SQL supports `--` single-line and `/* */` multi-line comments.[^s3] Records are
uniquely identified by combining the primary ID with the key qualifier field `KQ_Id__c`, which records the source.[^s3]

Query Editor is one of several integrated apps that speak Data 360 SQL, alongside DBeaver and Tableau; the same
dialect backs the Data 360 Query API and the Tableau Hyper API.[^s5] Calculated insights and streaming data
transforms use a different SQL dialect, so a query that works in Query Editor is not automatically valid there.[^s4]

## Typical uses

Common uses include ad-hoc analysis (for example, the average lifetime value of unified profiles), validating a new
data stream or transform, troubleshooting by comparing raw and harmonized data, and drafting SQL for segments or
calculated insights before using it elsewhere.[^s1] Developers also use it to read Code Extension run logs from the
`DataCustomCodeLogs__dll` data lake object; that task needs the Data Cloud Architect permission set.[^s7]

## Gotchas and good practice

- Avoid `SELECT *` outside quick checks, filter early with `WHERE`, and use `LIMIT` on large objects.[^s2][^s3]
- `LIMIT` alone returns whatever rows the store returns first; add `ORDER BY` for repeatable results and paging.[^s6]
- Join on key qualifiers and indexed fields: Profile and Other objects are indexed on primary key, Engagement on event time.[^s2]
- Secondary indexes exist only on materialized DMOs, refresh daily and consume batch-transform credits.[^s2]
- In a Data Cloud One companion org, only data spaces shared with that org are reachable, and workspaces don't sync.[^s1]

## When to use it vs. alternatives

Use Query Editor for interactive, ad-hoc SQL by people. For a quick look at records without writing SQL, the query
guide points admins to Data Explorer first.[^s4] For applications, automation or full-volume reads, use the
programmatic routes the guide lists: the Data 360 SQL Query APIs, the JDBC and Python libraries, or the Connect API
for Apex.[^s4]

## Connections

Query Editor is a tool within `kt:data-cloud`. Every workspace `dependsOn` a `kt:data-spaces` entry, which scopes
its data and security.[^s2] It reads `kt:data-lake-objects`, `kt:data-model-objects`, objects produced by
`kt:calculated-insights`, and `kt:data-graphs`.[^s1] It is `queriedWith` `kt:data-360-sql`, the dialect shared with
`kt:data-360-query-api`, its programmatic `alternativeTo`.[^s5] `kt:data-360-data-explorer` is the no-SQL sibling for
browsing records.[^s4] It is the documented way to inspect `kt:data-360-code-extension` logs,[^s7] and its behaviour in
Data Cloud One companion orgs depends on which data spaces the home org shares.[^s1]

## Sources
[^s1]: Trailhead, "Unlock Data Insights with Query Editor Capabilities". https://trailhead.salesforce.com/content/learn/modules/data-360-query-editor-fundamentals/explore-data-360-query-editor (accessed 2026-12-05)
[^s2]: Trailhead, "Create Workspaces and Execute Your Initial SQL Queries". https://trailhead.salesforce.com/content/learn/modules/data-360-query-editor-fundamentals/create-a-workspace-and-run-your-first-query (accessed 2026-12-05)
[^s3]: Trailhead, "Write Simple Data 360 SQL Queries". https://trailhead.salesforce.com/content/learn/modules/data-exploration-with-data-360-sql-queries/write-simple-data-360-sql-queries (accessed 2026-12-05)
[^s4]: Salesforce Developers, "Query Data in Data 360". https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/query-guide-get-started.html (accessed 2026-12-05)
[^s5]: Salesforce Developers, "Data 360 SQL and Tableau Hyper API". https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/data-cloud-sql-context.html (accessed 2026-12-05)
[^s6]: Salesforce Developers, "Limit and Order Your Query Results". https://developer.salesforce.com/docs/platform/dc-query-guide/guide/limit-order-query-results.html (accessed 2026-12-05)
[^s7]: Salesforce Developers, "Query Code Extension Logs by Using Query Editor". https://developer.salesforce.com/docs/data/data-cloud-code-ext/guide/query-logs-queryeditor.html (accessed 2026-12-05)
