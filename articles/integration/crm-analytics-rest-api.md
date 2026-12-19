---
id: kt:crm-analytics-rest-api
type: API
title: CRM Analytics REST API
aliases: [Wave REST API, Tableau CRM REST API, Einstein Analytics REST API, CRM Analytics wave resources]
domain: integration
summary: >-
  The REST API under /services/data/vXX.X/wave that lets external apps and scripts work with CRM Analytics
  programmatically: run SAQL or SQL queries against datasets, manage dashboards, lenses, apps and templates, and run,
  schedule and sync dataflows, recipes and data connections.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:rest-api]
related: [kt:einstein-discovery-rest-api, kt:reports-and-dashboards-rest-api, kt:api-version-lifecycle, kt:data-cloud]
relations:
  - {predicate: partOf, object: kt:crm-analytics}
  - {predicate: dependsOn, object: kt:connect-api}
  - {predicate: queriedWith, object: kt:saql}
  - {predicate: queriedWith, object: kt:sql-for-crm-analytics}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: dependsOn, object: kt:connected-apps}
sources:
  - id: s1
    title: "CRM Analytics REST API Overview (CRM Analytics REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/crm-analytics/guide/bi-rest-overview
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "CRM Analytics REST API Resources Overview (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.bi_dev_guide_rest.meta/bi_dev_guide_rest/bi_rest_resources_overview.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "Query CRM Analytics Data with the Query API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/crm-analytics/guide/bi-rest-api-query-data
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "Run, Schedule, and Sync CRM Analytics Data with REST APIs"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/crm-analytics/guide/bi-run-schedule-sync-data
    type: official-docs
    accessed: 2026-12-19
  - id: s5
    title: "CRM Analytics REST API Quick Start"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.bi_dev_guide_rest.meta/bi_dev_guide_rest/crma_rest_api_quick_start.htm
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# CRM Analytics REST API

The CRM Analytics REST API is the programmatic interface to CRM Analytics (formerly Einstein Analytics and Tableau CRM). It gives code access to the same building blocks users see in the product: datasets, dashboards and lenses, plus apps, templates and the data pipelines that feed them.[^s1] It is built on the Connect REST API and follows that API's conventions, including OAuth-based authorization of the calling application.[^s1]

## How it works

Every resource lives under the `wave` named resource of the versioned data endpoint, in the form `https://yourInstance.salesforce.com/services/data/vXX.X/wave`, and resources are addressed by 18-character IDs, for example `/wave/datasets/<dataset ID>`.[^s2] The Winter '27 guide (API version 68.0) lists general resources such as `GET /wave` (the root listing), `POST /wave/query`, `GET /wave/limits` for the org's Analytics limits, `GET /wave/config/features`, `GET /wave/dependencies/<folderId>` and security-coverage resources that show who can see a dataset version or object.[^s2] Feature-specific resource families cover dashboards, lenses, datasets, dataflows and dataflow jobs, recipes, replicated datasets, data connectors, folders (apps), templates, XMD, collections, subscriptions, watchlists and trended reports.[^s2][^s1]

The overview groups the main jobs the API supports:[^s1]

- **Query**: send SAQL or SQL queries to datasets and get results back as JSON records with column metadata.[^s3]
- **Assets**: create and retrieve lenses, read dashboards and apps, back up and restore dashboards, lenses and dataflows, and download a dashboard or lens as an image or PDF.[^s1]
- **Templates**: create, validate and update app templates and test JSON template transformations.[^s1]
- **Data pipelines**: run, schedule and sync dataflows, recipes and connections, and inspect dataflow job nodes.[^s1][^s4]
- **Predictions**: Einstein Discovery is reached through its own `smartdatadiscovery` resources, documented alongside this API.[^s1]

## Querying data

A query is a `POST` to `wave/query` whose body holds a required `query` string, an optional `queryLanguage` (`SAQL` by default, or `SQL`) and an optional `timezone` that works only when time zone support is enabled in the org.[^s3] The two languages address datasets differently: a SAQL `load` statement must use the dataset ID and version ID, and using the dataset name returns an error, while SQL names the dataset in quotes in `FROM`.[^s3] Sending SQL without `"queryLanguage": "SQL"` fails with a syntax error, which is a common first-call mistake.[^s3] The response includes the original query, a response ID and time, results with metadata and records, and warnings only when something went wrong.[^s3]

## Running and scheduling data jobs

To start a dataflow or recipe, `POST` to `/wave/dataflowjobs` with the dataflow ID and the command `start`; for a recipe, pass its target dataflow ID. A `PATCH` with `stop` on the job ID halts a running job.[^s4] Job nodes can be listed per job, but only for job IDs beginning with 030, 03C or 0eP, and 030 jobs return an empty collection.[^s4] Schedules are set with `PUT /wave/asset/<assetId>/schedule` using frequencies such as hourly, weekly, monthly or event-driven, and removed with `DELETE` on the same path; a successful `PUT` returns an empty body.[^s4] A data connection sync runs with a `POST` to `/wave/dataConnectors/<connectorId>/ingest` and an empty body.[^s4]

## Getting started and gotchas

Salesforce's quick start walks through configuring CORS and a connected app in a Trailhead Playground, authorizing the user, and sending requests from a Postman collection.[^s5] Because the API follows Connect REST API versioning, pin an explicit API version in the URI and track it against the platform's end-of-life policy, which supports each version for at least three years.[^s1][^s2] Starting October 2026, Salesforce generates the API reference from OpenAPI specifications, so reference pages may look different from older guide versions.[^s1]

Use this API when you need CRM Analytics assets or dataset results outside the Analytics Studio UI, for example to automate data refreshes from an orchestrator or to back up and restore dashboards.[^s1][^s4] It reaches CRM Analytics datasets and assets only; standard Salesforce reports and dashboards are a separate subject with their own API (see Connections).[^s2]

## Connections

The API is **part of** `kt:crm-analytics` and sits under `kt:salesforce-apis` and `kt:rest-api`.[^s1] It **depends on** `kt:connect-api`, whose conventions it follows, and on `kt:oauth-2-0` through a `kt:connected-apps` configuration for authorization.[^s1][^s5] It is **queried with** both `kt:saql` and `kt:sql-for-crm-analytics` via the `wave/query` resource.[^s3] It is **related** to `kt:einstein-discovery-rest-api`, which covers predictions, and to `kt:reports-and-dashboards-rest-api`, its counterpart for standard reports.[^s1] Its version handling follows `kt:api-version-lifecycle`, and it is related to `kt:data-cloud` because it can map Data 360 model objects to datasets.[^s1]

## Sources

[^s1]: Salesforce Developers, "CRM Analytics REST API Overview". https://developer.salesforce.com/docs/platform/crm-analytics/guide/bi-rest-overview (accessed 2026-12-19)
[^s2]: Salesforce Developers, "CRM Analytics REST API Resources Overview" (Winter '27, API version 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.bi_dev_guide_rest.meta/bi_dev_guide_rest/bi_rest_resources_overview.htm (accessed 2026-12-19)
[^s3]: Salesforce Developers, "Query CRM Analytics Data with the Query API". https://developer.salesforce.com/docs/platform/crm-analytics/guide/bi-rest-api-query-data (accessed 2026-12-19)
[^s4]: Salesforce Developers, "Run, Schedule, and Sync CRM Analytics Data with REST APIs". https://developer.salesforce.com/docs/platform/crm-analytics/guide/bi-run-schedule-sync-data (accessed 2026-12-19)
[^s5]: Salesforce Developers, "CRM Analytics REST API Quick Start". https://developer.salesforce.com/docs/atlas.en-us.264.0.bi_dev_guide_rest.meta/bi_dev_guide_rest/crma_rest_api_quick_start.htm (accessed 2026-12-19)
