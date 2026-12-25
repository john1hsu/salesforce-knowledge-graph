---
id: kt:reports-and-dashboards-rest-api
type: API
title: Reports and Dashboards REST API
aliases: [Salesforce Reports and Dashboards REST API, Analytics REST API (reports), Salesforce Analytics REST API, Reports REST API, Dashboards REST API]
domain: integration
summary: >-
  The REST API under /services/data/vXX.X/analytics/ that runs, describes, creates, saves and deletes Salesforce
  reports and dashboards, returning report data as a JSON fact map; it is also callable from Apex, and is bounded by
  row, column, filter and hourly run limits of its own on top of the org's API allocation.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:rest-api]
related: [kt:reports-and-dashboards, kt:salesforce-analytics, kt:report-types, kt:connect-api, kt:crm-analytics, kt:asynchronous-apex, kt:reports-and-dashboards-rest-api-limits]
relations:
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: consumedBy, object: kt:apex}
sources:
  - id: s1
    title: "Examples (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/examples_analytics_rest_api_intro.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Requirements and Limitations (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/sforce_analytics_rest_api_limits_limitations.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "Run Reports Synchronously or Asynchronously (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/salesforce-analytics-rest-api/guide/sforce-analytics-rest-api-get-reportdata.html
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "Reports Resource Reference (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/analytics/salesforce-analytics-rest-api/guide/sforce-analytics-rest-api-resource-reference.html
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Dashboards Examples (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/examples_analytics_rest_api_dashboards_intro.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s6
    title: "Requirements and Limitations (Apex Developer Guide, Reports and Dashboards API via Apex)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_analytics_limitations.htm
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# Reports and Dashboards REST API

The Reports and Dashboards REST API gives programs the same access to Salesforce's built-in reports and dashboards that users get in the Lightning report and dashboard builders. Its guide groups the work into four areas: running, creating, editing and deleting reports; refreshing, creating, editing, copying and deleting dashboards; downloading reports, dashboards and lenses as images or PDFs; and managing Analytics notifications.[^s1] It is available to any org with API access enabled, needs an OAuth-authenticated session, and speaks JSON only, so POST bodies must be sent as `application/json`.[^s2]

## How it works

Report resources hang off `/services/data/<version>/analytics/reports`. The **Describe** resource (GET) returns a report's metadata: detail columns, summaries, custom summary formulas, filters and groupings. **Report** (PATCH, DELETE) saves or removes a report; **Report List** (GET) lists recently viewed reports and (POST) copies one; **Report Fields** (POST) returns the fields that several reports share, which helps when wiring dashboard filters.[^s4]

Reports run in two modes. A **synchronous** run is a GET or POST on the report's URI; adding `includeDetails=true` returns detail rows as well as summaries, and a POST can override filters, groupings and aggregates for that run only. The response carries the report metadata plus a `factMap` of aggregates keyed by grouping, along with `groupingsDown` and `groupingsAcross`.[^s3][^s4] An **asynchronous** run is a POST to the report's `/instances` resource, which returns an instance id with status `New`; the client then polls the instance until its status reads `Success` and reads the results.[^s3] Salesforce recommends the async path because it escapes the overall two-minute API timeout, tolerates more concurrent requests and keeps results for 24 hours.[^s3]

Dashboard resources follow the same pattern: list recently used dashboards, GET results (metadata, data and component status), PUT on the results resource to refresh (including dynamic dashboards), PATCH to save, POST to clone, and apply filters on results, status or refresh calls. A sticky filter can be set as a per-user default, but a filter change in the UI overrides it.[^s5]

## Limits and gotchas

Verified against the Winter '27 guide:[^s2]

- A run returns only the first 2,000 rows; up to 100 fields can be columns and up to 20 custom field filters apply per run.[^s2]
- Each org may run 500 synchronous reports per hour (20 concurrent) and 1,200 asynchronous run requests per hour.[^s2]
- Async results live for a rolling 24 hours, and the instances list returns at most 2,000 async instances.[^s2]
- Dashboards: 200 refreshes per hour per org, and results for up to 5,000 dashboards per hour per org.[^s2]
- Cross filters, standard report filters and row-limit filters cannot be set through the API.[^s2]
- Historical trend reports work only in matrix format and cannot be subscribed to via the API.[^s2]
- Each user may subscribe to 5 reports and create 5 Analytics notifications; downloads allow 3 concurrent requests per user.[^s2]
- The Analytics Download API also needs a CRM Analytics license with Slack-related settings enabled.[^s2]

The same operations are exposed to Apex, with extra rules. Async runs are not allowed in batch Apex and report calls are not allowed in triggers. Rows returned by synchronous runs count toward the 50,000-row SOQL limit per transaction, while async runs do not.[^s6] In tests, report runs ignore `SeeAllData` either way and async runs execute only after `Test.stopTest`.[^s6] General API request limits apply on top of all of this.[^s2][^s6]

## When to use it (and when not)

Use it when an external app, portal or middleware needs a report's aggregated, grouped answer exactly as admins defined it, or must refresh and read dashboards. The report definition stays point-and-click while code consumes its output.[^s1][^s3] Because of the 2,000-row cap it is a poor extraction tool: for bulk record data, query the objects directly through the REST or Bulk APIs instead, and narrow report results with filters when you do need them.[^s2] Prefer asynchronous runs for anything non-trivial, and in Apex use them to keep large reports out of the SOQL row budget.[^s3][^s6]

## Connections

The API is one of the family of Salesforce APIs and a specialised resource set of the REST API, sharing its OAuth authentication and its org-wide request allocation.[^s2][^s4] It operates on the objects users build in Reports and Dashboards, which are in turn defined over report types, and sits within the broader Salesforce analytics portfolio, where the download features reach into CRM Analytics.[^s1][^s2] Like Connect REST API, it returns presentation-shaped JSON rather than raw records.[^s3] In Apex it is subject to governor limits, and its async mode parallels asynchronous Apex in trading immediacy for headroom.[^s6]

## Sources

[^s1]: Salesforce Developers, "Examples", Salesforce Reports and Dashboards REST API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/examples_analytics_rest_api_intro.htm (accessed 2026-12-07)
[^s2]: Salesforce Developers, "Requirements and Limitations", Salesforce Reports and Dashboards REST API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/sforce_analytics_rest_api_limits_limitations.htm (accessed 2026-12-07)
[^s3]: Salesforce Developers, "Run Reports Synchronously or Asynchronously". https://developer.salesforce.com/docs/analytics/salesforce-analytics-rest-api/guide/sforce-analytics-rest-api-get-reportdata.html (accessed 2026-12-07)
[^s4]: Salesforce Developers, "Reports" resource reference. https://developer.salesforce.com/docs/analytics/salesforce-analytics-rest-api/guide/sforce-analytics-rest-api-resource-reference.html (accessed 2026-12-07)
[^s5]: Salesforce Developers, "Dashboards Examples". https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/examples_analytics_rest_api_dashboards_intro.htm (accessed 2026-12-07)
[^s6]: Salesforce Developers, "Requirements and Limitations", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_analytics_limitations.htm (accessed 2026-12-07)
