---
id: kt:historical-trending
type: Feature
title: Historical Trending
aliases: [historical trend reporting, historical tracking reports, historical trending reports]
domain: data-model
summary: >-
  A reporting feature that keeps daily-level history of up to eight chosen fields on Opportunities, Cases,
  Forecasting Items and up to three custom objects in a separate "(Historical)" table, so a special report type
  can compare values across up to five snapshot dates in the last three months plus the current month.
release: "Winter '27"
status: current
broader: [kt:reports-and-dashboards]
related: [kt:field-history-tracking, kt:report-types, kt:collaborative-forecasts, kt:reporting-snapshots, kt:custom-objects]
relations:
  - {predicate: consumedBy, object: kt:pipeline-inspection}
  - {predicate: governedBy, object: kt:data-and-file-storage-allocations}
  - {predicate: dependsOn, object: kt:field-level-security}
  - {predicate: configuredVia, object: kt:reports-and-dashboards-rest-api}
sources:
  - id: s1
    title: "Track Changes Over Time with Historical Trend Reporting"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.reports_historical_concepts.htm&type=5
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Set Up Historical Trend Reporting"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?id=sf.reports_historical_setup.htm&type=5&language=en_US
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Limitations on Historical Trend Reporting"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?language=en_US&id=analytics.reports_historical_limits.htm&type=5
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "How to Manage and Delete Salesforce Historical Trending Data to Recover Storage Space"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?id=000382005&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Filter Historical Report Data"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?id=sf.reports_historical_filter.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-13
created: 2026-12-13
---

# Historical Trending

**Historical Trending** (historical trend reporting) lets admins keep the past values of selected fields so users can see how records changed over time. It works through a special custom report type that highlights changes between up to five snapshot dates, and the results can be charted and placed on dashboards.[^s1] Typical questions it answers are "which deals shrank this month?" or "how did forecast amounts move since the start of the quarter?"[^s1]

## How it works

Setup lives under **Historical Trending** in Setup. An admin picks an object (Opportunities, Cases, Forecasting Items, or up to 3 custom objects), selects **Enable Historical Trending**, optionally narrows the captured records with filters, picks fields and saves.[^s2] Each object can trend up to 8 fields. On Opportunities, Amount, Close Date, Forecast Category, Probability and Stage are preselected, leaving room for three more; on Forecasting Items all eight are preselected.[^s2] Filters such as "Stage not equal to Closed" keep closed records out of the history; Forecasting Items data is preselected and cannot be filtered.[^s2]

Enabling an object creates a report type such as "Opportunities with Historical Trending."[^s2] The history itself is stored in a separate table per object, named like "Case (Historical)."[^s4] Opportunity history is collected even before the feature is turned on, so new reports can include earlier data within the limits; collection for a record starts from its last modification.[^s2][^s3] The feature is on by default in orgs created in Winter '14 or later, and reports can also be built through the Metadata API and the Reports and Dashboards REST API.[^s1]

When building a report, users pick snapshot dates and can add historical filters. A historical filter pairs a past date or range with an operator and value, for example deals whose Close Date was in the next 30 days one month ago.[^s5] A historical field shares the field-level security of its parent field.[^s2]

## Limits and gotchas

- Data covers the previous 3 months plus the current month; with Historical Trending for Pipeline Inspection, up to 12 months of Opportunity history is kept.[^s3]
- Each object holds up to 5 million rows. Admins are emailed at 70 percent, and capture stops once the cap is passed.[^s3]
- A report allows up to 5 snapshot dates, 4 historical filters and 100 fields.[^s3]
- Only Number, Currency, Date, Picklist and Lookup fields can be trended; formula fields are not supported.[^s3]
- Reports cannot be subscribed to or exported, the summary format and row-limit filters are unsupported, and a static (possibly outdated) exchange rate is used.[^s3]
- In Lightning Experience the snapshot date must be the primary row grouping.[^s3]
- Salesforce advises against durations longer than days or weeks, since long ranges can time out.[^s1]
- The feature needs Enterprise, Performance, Unlimited or Developer Edition.[^s2]

**Storage.** History adds to data storage, and records that change often consume more.[^s2] To recover space, export the "(Historical)" table first, then turn trending off. Disabling a field deletes its history, and disabling an object deletes all its history, its report type and every report built on it.[^s4]

## When to use it (and when not)

Use Historical Trending for short-term, day-by-day comparisons of a few key fields, such as pipeline movement during a quarter.[^s1] For an audit trail of who changed what, field history tracking is a better fit, and for long-term trends beyond the retention window, reporting snapshots that copy summary data into a custom object are the usual alternative. Keep trended fields and filters tight to control storage.[^s2][^s4]

## Connections

Historical Trending is a capability of `kt:reports-and-dashboards` and adds a dedicated report type alongside the standard `kt:report-types`.[^s2] `kt:pipeline-inspection` consumes Opportunity trending data for its change highlighting and can extend retention to 12 months.[^s3] Its history is bounded by `kt:data-and-file-storage-allocations`, and each historical field inherits `kt:field-level-security` from its source field.[^s2][^s4] Reports can be managed via the `kt:reports-and-dashboards-rest-api`, and it can trend Forecasting Items from `kt:collaborative-forecasts` and fields on `kt:custom-objects`.[^s1][^s2]

## Sources

[^s1]: Salesforce, "Track Changes Over Time with Historical Trend Reporting". https://help.salesforce.com/s/articleView?language=en_US&id=sf.reports_historical_concepts.htm&type=5 (accessed 2026-12-13)
[^s2]: Salesforce, "Set Up Historical Trend Reporting". https://help.salesforce.com/s/articleView?id=sf.reports_historical_setup.htm&type=5&language=en_US (accessed 2026-12-13)
[^s3]: Salesforce, "Limitations on Historical Trend Reporting". https://help.salesforce.com/s/articleView?language=en_US&id=analytics.reports_historical_limits.htm&type=5 (accessed 2026-12-13)
[^s4]: Salesforce, "How to Manage and Delete Salesforce Historical Trending Data to Recover Storage Space". https://help.salesforce.com/s/articleView?id=000382005&language=en_US&type=1 (accessed 2026-12-13)
[^s5]: Salesforce, "Filter Historical Report Data". https://help.salesforce.com/s/articleView?id=sf.reports_historical_filter.htm&language=en_US&type=5 (accessed 2026-12-13)
