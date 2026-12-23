---
id: kt:tableau-metadata-api
type: API
title: Tableau Metadata API
aliases: [Tableau GraphQL Metadata API, Tableau Catalog API]
domain: data-cloud-and-ai
summary: >-
  The read-only GraphQL API at /api/metadata/graphql that exposes the schema and lineage index of a Tableau Cloud or
  Tableau Server site (content plus the databases, tables and columns it uses), shares REST API authentication, is
  disabled by default on Server and needs Data Management on Tableau Cloud.
release: "Winter '27"
status: current
broader: [kt:tableau, kt:tableau-data-management]
related: [kt:tableau-catalog, kt:graphql-api, kt:data-governance, kt:crm-analytics-rest-api]
relations:
  - {predicate: partOf, object: kt:tableau-data-management}
  - {predicate: consumedBy, object: kt:tableau-catalog}
  - {predicate: dependsOn, object: kt:tableau-rest-api}
sources:
  - id: s1
    title: "Introduction to Tableau Metadata API"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/metadata_api/en-us/
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Get Started (Tableau Metadata API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/metadata_api/en-gb/docs/meta_api_start.html
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Understand the Metadata Model (Tableau Metadata API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/metadata_api/fr-ca/docs/meta_api_model.html
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Common Errors (Tableau Metadata API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/metadata_api/en-us/docs/meta_api_errors.html
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Release Notes (Tableau Metadata API)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/metadata_api/en-us/docs/meta_api_release_notes.html
    type: official-docs
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau Metadata API

The Tableau Metadata API discovers and indexes the content on a Tableau Cloud or Tableau Server site (workbooks, data
sources, flows and metrics) together with its schema and lineage, and it identifies the databases, files and tables
that content relies on.[^s1] Its main uses are finding external assets, tracing lineage and running impact analysis
through upstream and downstream relationships.[^s1] It is the engine behind Tableau Catalog's lineage and data
dictionary, and it shipped with Tableau Server 2019.3 and Tableau Cloud in September 2019.[^s5]

## How it works

The API uses GraphQL behind one endpoint, `/api/metadata/graphql`, rather than many REST resources.[^s1][^s2] Clients
can POST a JSON body, POST with the `application/graphql` content type, or send a GET with a `query` URL parameter.[^s2]
It reuses the authentication process and token of the Tableau REST API, so an integration signs in through the REST
API first and then sends GraphQL queries.[^s2] For exploration, the in-browser GraphiQL tool lives at
`/metadata/graphiql/`, needs a signed-in user, and can also be opened from the External Assets page.[^s2]

The API itself reads; changes to external assets, such as adding or removing them or setting descriptions,
certifications and data quality warnings, go through the REST API and need a Data Management licence.[^s1]

## The metadata model

The model splits objects into two groups.[^s3]

- **Content**: published and embedded data sources, workbooks, sheets, dashboards, fields, filters, parameters, flows, virtual connections and their tables, plus site, project, user and certification objects.[^s3]
- **External assets**: databases (local files, database servers, web data connectors) and tables, including custom SQL tables; cube data sources are not supported.[^s3]

Lineage is navigated with prefixed fields such as `upstreamTablesConnection` or `downstreamSheetsConnection`, and
fields ending in `Connection` are the paginated forms of a collection.[^s3] Workbook lineage returns only databases
whose fields a sheet actually uses, which keeps impact analysis focused on live dependencies.[^s3]

## Enabling and licensing

On Tableau Server the API is installed but off by default; a server admin enables it with
`tsm maintenance metadata-services enable` on the initial node.[^s2] That command restarts some services, builds a new
metadata index that replaces any earlier one, and starts initial ingestion, so plan it for a maintenance window.[^s2]
The REST API must also stay enabled, and Server does not require Data Management.[^s2] On Tableau Cloud, the API now
requires Data Management (or an edition that includes it) from the October 2026 release; sites already using it
without the licence may continue until June 2027.[^s2] Sites with Data Management have it on automatically, but a site
upgraded from Standard needs an admin to turn Catalog on once.[^s2]

## Limits and gotchas

- Results are trimmed to what the caller may see; any signed-in user can query, but only within their permissions.[^s2]
- Heavy queries can return warnings such as NODE_LIMIT_EXCEEDED, TIME_LIMIT_EXCEEDED or MAX_PAGE_SIZE_EXCEEDED, so page through results instead of pulling a whole site in one query.[^s4]
- Queries are throttled with RATE_EXCEEDED; on Cloud the throttle cannot be changed, while Server admins can tune the `metadata.query.throttling` settings.[^s4][^s5]
- Cursor (`after`) and `offset` pagination cannot be mixed, and a cursor from another site or type is rejected.[^s4]
- A BACKFILL_RUNNING warning means the index is still being built, so results may be incomplete after enabling it.[^s4]
- Some fields are deprecated, such as `virtualConnection.connectionType`, which returns null; use `upstreamDatabases` instead.[^s5]

## When to use it

Use the Metadata API to automate governance across Tableau: for example, list every workbook downstream of a table
before a schema change, or export lineage into an enterprise catalog.[^s1][^s3] For interactive questions, Tableau
Catalog's Lineage tab covers the same index without code.[^s1] For changing metadata, pair it with the REST API.[^s1]

## Connections

The API is **part of** `kt:tableau-data-management` on Tableau Cloud, where that licence is now required, and it sits
under `kt:tableau`.[^s2] It is **consumed by** `kt:tableau-catalog`, whose lineage and dictionary are built on its
index.[^s1] It **depends on** `kt:tableau-rest-api` for sign-in and for every write.[^s1][^s2] Like Salesforce's
`kt:graphql-api`, it uses one GraphQL endpoint, and it supports `kt:data-governance` work such as impact analysis.[^s1]
`kt:crm-analytics-rest-api` is the comparable programmatic surface for CRM Analytics rather than Tableau.

## Sources

[^s1]: Tableau, "Introduction to Tableau Metadata API". https://help.tableau.com/current/api/metadata_api/en-us/ (accessed 2026-12-23)
[^s2]: Tableau, "Get Started" (Metadata API). https://help.tableau.com/current/api/metadata_api/en-gb/docs/meta_api_start.html (accessed 2026-12-23)
[^s3]: Tableau, "Understand the Metadata Model". https://help.tableau.com/current/api/metadata_api/fr-ca/docs/meta_api_model.html (accessed 2026-12-23)
[^s4]: Tableau, "Common Errors" (Metadata API). https://help.tableau.com/current/api/metadata_api/en-us/docs/meta_api_errors.html (accessed 2026-12-23)
[^s5]: Tableau, "Release Notes" (Metadata API). https://help.tableau.com/current/api/metadata_api/en-us/docs/meta_api_release_notes.html (accessed 2026-12-23)
