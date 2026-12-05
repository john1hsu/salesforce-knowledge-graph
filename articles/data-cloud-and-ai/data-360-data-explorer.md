---
id: kt:data-360-data-explorer
type: Tool
title: Data Explorer (Data 360)
aliases: [Data 360 Data Explorer, Data Cloud Data Explorer, Data Explorer tab]
domain: data-cloud-and-ai
summary: >-
  The Data 360 (formerly Data Cloud) record viewer for browsing data lake objects, data model objects,
  calculated insight objects and data graphs inside a data space, with column, filter, chart and Copy SOQL options.
release: "Winter '27"
status: current
broader: [kt:data-cloud]
related: [kt:data-lake-objects, kt:data-model-objects, kt:calculated-insights, kt:data-graphs, kt:data-cloud-segmentation, kt:data-360-query-editor]
relations:
  - {predicate: dependsOn, object: kt:data-spaces}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: alternativeTo, object: kt:data-360-query-api}
sources:
  - id: s1
    title: "View Your Data in Data Explorer"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.c360_a_view_your_data.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Query Data using SOQL"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.c360_a_membership_data_soql.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Data 360 Glossary of Terms"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=data.c360_a_glossary_guide.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Create an Insight (Explore Data Cloud Core Functionality)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-an-insight
    type: official-learning
    accessed: 2026-12-05
  - id: s5
    title: "Use Insights in Data 360"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/customer-data-platform-insights/use-insights-in-customer-data-platform
    type: official-learning
    accessed: 2026-12-05
created: 2026-12-05
---

# Data Explorer (Data 360)

**Data Explorer** is the built-in record viewer of Data 360 (formerly Data Cloud). The Data 360 glossary defines it
as the tool for viewing data held in data model objects, data lake objects or calculated insights objects.[^s3] The
help documentation adds data graphs to that list and describes changing the visible columns and filtering the results
for whichever object is selected; it is available in every edition that supports Data 360.[^s1] It is the quickest
way to confirm that ingestion, mapping, unification or an insight actually produced the rows you expected, without
writing a query or building a report.

## How it works

Navigation is a three-step drill-down: choose a **data space**, then an **object type**, then the specific object;
clicking a column header sorts the table by that column.[^s1] In the current navigation, Trailhead reaches the tool
through **Explore & Optimize > Data Explorer**, and older module text refers to a Data Explorer tab where the data
space is picked first.[^s4][^s5] Because the data space is the first choice, a user only sees objects from data
spaces their permissions reach.

Each object type has its own presentation:

- **Data lake and data model objects** show as a sortable table of records with configurable columns.[^s1]
- **Calculated insight objects** can also be switched to a chart view through a pie-chart icon.[^s1]
- **Data graphs** render each record as a copyable JSON block, with a toggle between cached and real-time data.[^s1]

A **Copy SOQL** action copies the query behind the current table so it can be run elsewhere. The help article says to
paste it into the Data 360 Query Editor and, if needed, remove its `LIMIT 100` clause before running it.[^s1] A
separate help article on segment membership uses the same action on a data model object such as Individual and runs
the copied statement in the Developer Console.[^s2]

## Validating insights and data

Trailhead uses Data Explorer as the check step after publishing a calculated insight: select **Calculated Insights**
as the object type, pick the insight, and confirm its dimensions and measures appear; results may take a few minutes
after the insight turns Active.[^s4] The insights module recommends this spot check before using an insight in a
segment, for example to catch decimal formatting problems, and suggests cloning the insight to fix it.[^s5]

## Limits and gotchas

The help article lists several display behaviors that can mislead a reviewer:[^s1]

- The view shows at most 100 rows; use the Query Editor for larger result sets.[^s1]
- If the table has more than 10 columns, Copy SOQL includes only the 10 that are visible.[^s1]
- Null or empty Boolean fields always display as false, so don't use the view to audit missing Booleans.[^s1]
- Dates and times follow the org time zone; an ingested 01/01/0001 date shows as 01/01/1901.[^s1]
- Numbers are truncated to two decimal places, which hides precision in currency or score fields.[^s1]

Access is permission-driven: the SOQL help article states that viewing data in Data Explorer and running the copied
query requires the Data Cloud Architect or Data Cloud Activation Manager permission set.[^s2]

## When to use it (and when not)

Use Data Explorer for interactive spot checks: confirming that a data stream landed in its data lake object, that
mappings populated a data model object, that a calculated insight returns sensible measures, or what a data graph
record looks like.[^s1][^s4] Its 100-row view, two-decimal truncation and Boolean display make it unsuitable for
reconciliation or exports; copy the SOQL and run it in a query tool, or use the Query API for programmatic,
full-volume access.[^s1]

## Connections

Data Explorer is a tool within `kt:data-cloud`. It reads `kt:data-lake-objects`, `kt:data-model-objects`,
calculated insight objects produced by `kt:calculated-insights`, and `kt:data-graphs`, and every view is scoped by
`kt:data-spaces`.[^s1][^s3] Access depends on `kt:permission-sets` such as Data Cloud Architect.[^s2] Its Copy SOQL
output ties it to `kt:soql`, and for large or automated queries `kt:data-360-query-api` is the programmatic
alternative.[^s1] Checking insights here is the recommended step before using them in
`kt:data-cloud-segmentation`.[^s5]

## Sources
[^s1]: Salesforce Help, "View Your Data in Data Explorer". https://help.salesforce.com/s/articleView?id=sf.c360_a_view_your_data.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s2]: Salesforce Help, "Query Data using SOQL". https://help.salesforce.com/s/articleView?id=sf.c360_a_membership_data_soql.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s3]: Salesforce Help, "Data 360 Glossary of Terms". https://help.salesforce.com/s/articleView?id=data.c360_a_glossary_guide.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s4]: Trailhead, "Create an Insight". https://trailhead.salesforce.com/content/learn/projects/explore-data-cloud-core-functionality/create-an-insight (accessed 2026-12-05)
[^s5]: Trailhead, "Use Insights in Data 360". https://trailhead.salesforce.com/content/learn/modules/customer-data-platform-insights/use-insights-in-customer-data-platform (accessed 2026-12-05)
