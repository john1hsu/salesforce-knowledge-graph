---
id: kt:query-plan-tool
type: Tool
title: Query Plan Tool
aliases: [Developer Console Query Plan, Query Plan, Get Query Plan, SOQL query plan, query explain plan]
domain: platform-architecture
summary: >-
  A diagnostic in the Developer Console (and, as Get Query Plan, in the Web Console and the Salesforce Extensions for
  VS Code) that shows the execution plans the Salesforce query optimizer considers for a SOQL query, with each plan's
  leading operation, estimated cardinality and cost relative to the selectivity threshold.
release: "Winter '27"
status: current
broader: [kt:developer-console, kt:large-data-volumes]
related: [kt:query-optimizer-selectivity, kt:custom-indexes, kt:soql, kt:web-console, kt:salesforce-extensions-for-vs-code]
relations:
  - {predicate: partOf, object: kt:developer-console}
  - {predicate: dependsOn, object: kt:query-optimizer-selectivity}
  - {predicate: alternativeTo, object: kt:rest-api}
sources:
  - id: s1
    title: "Developer Console Query Plan Tool FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000199003
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "Query Performance Feedback (Beta) | REST API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api/resources_query_performance_feedback.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Retrieve Query Plans | Web Console"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/webconsole/guide/retrieve-query-plans.html
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "Retrieve Query Plans | Salesforce Extensions for Visual Studio Code"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/soql-plans.html
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# Query Plan Tool

The **Query Plan tool** is a built-in diagnostic that lets a developer see, before running a SOQL query in
production code, how Salesforce's optimizer intends to execute it. It lists the candidate plans the optimizer
evaluated, which access path each would lead with (an index, a sharing index or a full table scan), how many rows
each path is expected to touch, and a cost figure measured against the selectivity threshold. The classic home of the
tool is the Developer Console, where it is switched off by default.[^s1] Newer developer surfaces expose the same idea
as a **Get Query Plan** command.[^s3][^s4]

## How to open it

In the Developer Console, open **Help > Preferences** and set **Enable Query Plan** to true. A **Query Plan** button
then appears in the Query Editor tab: type a SOQL statement there and click it instead of Execute.[^s1] In the
browser-based Web Console, a plan can be requested from the SOQL query builder or from a **Get Query Plan** link shown
above a query in the text editor, and the result opens in the Output tab, which lists every note for the
top-ranked plan, the one the optimizer would actually use.[^s3] The Salesforce Extensions for VS Code offer the same
two entry points from SOQL Builder and the code editor, again writing the plan to the Output panel.[^s4]

## Reading the output

The Developer Console returns one row per candidate plan, with these columns:[^s1]

- **Cardinality**: the optimizer's estimate of how many records the leading operation would return, for example rows read from an index table.[^s1]
- **Fields**: the indexed field or fields that drive the plan when the operation is Index; otherwise empty.[^s1]
- **Leading Operation Type**: Index (an index on the object), Sharing (an index built from the running user's sharing), TableScan (every record of the object) or Other (internal Salesforce optimizations).[^s1]
- **Cost**: the plan's cost relative to the optimizer's selectivity threshold, where anything above 1 is not selective.[^s1]
- **sObject Cardinality** and **sObject Type**: the approximate record count of the queried object and its name.[^s1]

Costs are computed from database statistics and the lowest-cost plan wins, so a top plan with a cost above 1 means
the optimizer will fall back to a full table scan.[^s1] The REST API's Query resource returns the same structure as
JSON or XML when called with an `explain` parameter, accepting a SOQL string or the ID of a report or list view. Its
plans come back ordered from best to worst, with fields named `cardinality`, `fields`, `leadingOperationType`,
`relativeCost`, `sobjectCardinality` and `sobjectType`, and a `relativeCost` above 1.0 again marks a non-selective
query.[^s2] From API version 33.0 each plan can also carry `notes` that explain, for example, why a filter was not
usable; the resource itself has existed since version 30.0 and is still labeled a Beta Service.[^s2]

## Limits and gotchas

The help article that documents the tool repeats the thresholds the cost is measured against: standard indexes
qualify under 30% of the first million records and 15% beyond, capped at 1 million targeted records, while custom
indexes qualify under 10% and 5%, capped at 333,333.[^s1] Custom indexes are never used for not-equal filters,
comparisons with an empty value, leading-wildcard LIKE, or OR conditions where any field is unindexed or too broad;
an OR that does use indexes shows up as Other rather than Index.[^s1] The tool reports statistics only for fields that
already have indexes and does not recommend new ones, so deciding what to index remains a design task.[^s1] Results
are estimates for the data and bind values supplied: the help article shows a query that is selective for one value
but scans the table when the value matches more than 10% of rows, so test with realistic, skewed values.[^s1]

## When to use it

Use the tool during development and code review whenever a query, report filter or list view will run against an
object with large or fast-growing data, and before asking Salesforce Support for a custom index, to show which filter
is failing the threshold.[^s1] Prefer the REST `explain` call when the check needs to be scripted or applied to reports
and list views, keeping in mind its beta status.[^s2] Use the Web Console or VS Code command when that is already
where the team writes SOQL.[^s3][^s4]

## Connections

The tool is a feature **part of** the **Developer Console** and a practical instrument of **large data volumes**
design.[^s1] Its cost column only makes sense in terms of **query optimizer selectivity**, on which it **depends**,
and its findings usually lead to **custom indexes** or rewritten **SOQL** filters.[^s1] The **REST API** `explain`
parameter is an **alternative** programmatic route to the same plans.[^s2] The **Web Console** and **Salesforce
Extensions for VS Code** carry it forward as Get Query Plan.[^s3][^s4]

## Sources

[^s1]: Salesforce Help, "Developer Console Query Plan Tool FAQ". https://help.salesforce.com/apex/HTViewSolution?id=000199003 (accessed 2026-12-12)
[^s2]: Salesforce Developers, "Query Performance Feedback (Beta) | REST API Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api/resources_query_performance_feedback.htm (accessed 2026-12-12)
[^s3]: Salesforce Developers, "Retrieve Query Plans | Web Console". https://developer.salesforce.com/docs/platform/webconsole/guide/retrieve-query-plans.html (accessed 2026-12-12)
[^s4]: Salesforce Developers, "Retrieve Query Plans | Salesforce Extensions for Visual Studio Code". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/soql-plans.html (accessed 2026-12-12)
