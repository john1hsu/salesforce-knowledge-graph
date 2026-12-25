---
id: kt:reports-and-dashboards-rest-api-limits
type: Limit
title: Reports and Dashboards REST API Limits
aliases: [Reports API limits, Analytics REST API limits, report run limits, Reports and Dashboards API via Apex limits, Reports namespace limits]
domain: integration
summary: >-
  The ceilings on running Salesforce reports and dashboards through the Reports and Dashboards REST API and its Apex
  Reports namespace: hourly and concurrent caps on synchronous and asynchronous report runs, row, column and filter
  caps per run, dashboard refresh quotas, a 24-hour window for async results, and Apex-only rules on triggers, batch
  jobs, SOQL rows and tests.
release: "Winter '27"
status: current
broader: [kt:reports-and-dashboards-rest-api, kt:api-request-limits]
related: [kt:reports-and-dashboards, kt:reporting-and-analytics-strategy, kt:soql-query-limits, kt:apex-testing, kt:crm-analytics-rest-api]
relations:
  - {predicate: dependsOn, object: kt:governor-limits}
  - {predicate: contrastsWith, object: kt:bulk-api-allocations}
  - {predicate: consumedBy, object: kt:batch-apex}
  - {predicate: consumedBy, object: kt:apex-triggers}
sources:
  - id: s1
    title: "Requirements and Limitations (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/sforce_analytics_rest_api_limits_limitations.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "Requirements and Limitations (Apex Developer Guide, Reports and Dashboards API via Apex)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_analytics_limitations.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "Salesforce Reports and Dashboards API via Apex (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_analytics_intro.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Run Reports Synchronously or Asynchronously (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/salesforce-analytics-rest-api/guide/sforce-analytics-rest-api-get-reportdata.html
    type: official-docs
    accessed: 2026-12-25
  - id: s5
    title: "Run Reports (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_analytics_run_reports.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s6
    title: "Instances List (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/salesforce-analytics-rest-api/guide/sforce-analytics-rest-api-instances-resource.html
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Reports and Dashboards REST API Limits

Running a report from code is not metered like an ordinary record query. The Reports and Dashboards REST API, and the
same capability exposed to Apex through the `Reports` namespace, carries its own quotas that sit on top of the org's
general API request allocation.[^s1] The API is available to any org with API access enabled and needs an
authenticated OAuth session, and every limit that applies to a report or dashboard built in the report builder also
applies when it is run through the API.[^s1][^s3] The figures below were checked against the Winter '27 (API 68.0)
documentation.[^s2]

## The ceilings

Report runs are capped per org, per hour and per moment:

- **Synchronous runs:** up to 500 per hour per org, with at most 20 synchronous run requests in flight at once.[^s1][^s2]
- **Asynchronous runs:** up to 1,200 run requests per hour per org, and up to 200 concurrent requests to fetch async results.[^s1][^s2]
- **Async history:** results stay available for a rolling 24 hours, and a list call returns up to 2,000 async instances of a report.[^s1][^s3]
- **Shape of a run:** only the first 2,000 rows come back, a report may have at most 100 fields as columns, and a run accepts up to 20 custom field filters.[^s2]
- **Dashboards:** up to 200 refreshes per hour per org, and results for up to 5,000 dashboards per hour per org.[^s1]
- **Other per-user caps:** each user can subscribe to up to 5 reports, create up to 5 Analytics notifications, and make 3 concurrent asset download requests.[^s1]

Some report features cannot be driven through the API at all. Cross filters, standard report filters and filtering by
row limit are unavailable, historical tracking reports work only in matrix format and cannot be subscribed to, and a
recently viewed list returns at most 200 reports.[^s1] When an Apex test runs as the automated process user, only
required custom fields are returned.[^s1]

## Synchronous versus asynchronous budgets

The two run modes draw on separate quotas, and the async quota is more than twice the sync one.[^s1] Salesforce advises
running synchronously only when a report should finish quickly; long-running reports belong on the async path, because
the overall two-minute API timeout does not apply to async runs and more async requests can be handled at once.[^s4]
An async run is started with a POST to the report's `instances` resource and its results are read from the returned
instance, whose status moves from `New` through `Running` to `Success` or `Error`.[^s4][^s6] The REST guide notes that
a run returns data for the same number of records as running the report in the user interface.[^s4]

## Extra rules in Apex

Apex calls share all of the limits above and add several of their own.[^s2] Async report calls are not allowed in batch
Apex, and no report call of either kind is allowed in a trigger.[^s2] Rows processed by a synchronous run count toward
the per-transaction SOQL limit of 50,000 rows, while async runs are exempt, so a large report run inside other
query-heavy logic should go async.[^s2] Apex offers `Reports.ReportManager.runReport` for sync runs and
`runAsyncReport` for async ones, but no method to list recently run reports.[^s5][^s2] In tests, report runs always
ignore the `SeeAllData` annotation, whatever its value, and async runs execute only after `Test.stopTest`; like other
Apex, report code needs test coverage.[^s2][^s3]

## Design guidance

Treat the 2,000-row cap as the defining constraint: the API returns a report's answer, not its data set, so narrow
results with filters and use record APIs for extraction.[^s2] Spread polling and refresh jobs so that scheduled
integrations do not exhaust the hourly run or dashboard refresh quotas, and prefer async runs for heavy reports to
avoid both the API timeout and the Apex SOQL row budget.[^s4][^s2] Because the API and the UI share report-builder
limits, a report that times out or truncates in the browser will do the same through code.[^s1]

## Connections

These limits are a facet of `kt:reports-and-dashboards-rest-api` and sit alongside the org-wide
`kt:api-request-limits`, which still apply to every call.[^s1] In Apex they **depend on** `kt:governor-limits`,
specifically the SOQL row budget described in `kt:soql-query-limits`, which synchronous runs consume.[^s2] They
constrain how `kt:batch-apex` and `kt:apex-triggers` may call reports, and they shape `kt:apex-testing` through the
`SeeAllData` and `Test.stopTest` rules.[^s2] They **contrast with** `kt:bulk-api-allocations`, the quota for moving
records in volume, which is the right tool once a report's row cap is too small.[^s2] They inherit the limits of
`kt:reports-and-dashboards`, matter to any `kt:reporting-and-analytics-strategy` that feeds external systems, and are
the standard-report counterpart of the quotas on `kt:crm-analytics-rest-api`.[^s1]

## Sources

[^s1]: Salesforce Developers, "Requirements and Limitations", Salesforce Reports and Dashboards REST API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/sforce_analytics_rest_api_limits_limitations.htm (accessed 2026-12-25)
[^s2]: Salesforce Developers, "Requirements and Limitations", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_analytics_limitations.htm (accessed 2026-12-25)
[^s3]: Salesforce Developers, "Salesforce Reports and Dashboards API via Apex", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_analytics_intro.htm (accessed 2026-12-25)
[^s4]: Salesforce Developers, "Run Reports Synchronously or Asynchronously", Salesforce Reports and Dashboards REST API Developer Guide. https://developer.salesforce.com/docs/analytics/salesforce-analytics-rest-api/guide/sforce-analytics-rest-api-get-reportdata.html (accessed 2026-12-25)
[^s5]: Salesforce Developers, "Run Reports", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_analytics_run_reports.htm (accessed 2026-12-25)
[^s6]: Salesforce Developers, "Instances List", Salesforce Reports and Dashboards REST API Developer Guide. https://developer.salesforce.com/docs/analytics/salesforce-analytics-rest-api/guide/sforce-analytics-rest-api-instances-resource.html (accessed 2026-12-25)
