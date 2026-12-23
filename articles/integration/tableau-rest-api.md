---
id: kt:tableau-rest-api
type: API
title: Tableau REST API
aliases: [Tableau Server REST API, Tableau Cloud REST API]
domain: integration
summary: >-
  The HTTP API for managing Tableau Cloud and Tableau Server resources (sites, users, projects, workbooks, data
  sources, permissions and tasks) under /api/<version>/, with XML or JSON payloads, a credentials token sent in the
  X-Tableau-Auth header, and sign-in by personal access token, connected app JWT or unified access token.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-metadata-api, kt:tableau-prep-conductor, kt:json-web-token, kt:rest-api, kt:crm-analytics-rest-api]
relations:
  - {predicate: consumedBy, object: kt:tableau-metadata-api}
  - {predicate: dependsOn, object: kt:tableau-connected-apps}
  - {predicate: dependsOn, object: kt:json-web-token}
sources:
  - id: s1
    title: "Fundamentals of the Tableau Server REST API"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/rest_api/de-de/REST/rest_api_concepts_fundamentals.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Signing In and Signing Out (Authentication)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_concepts_auth.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "REST API and Resource Versions"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_concepts_versions.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "What's New in the REST API"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_whats_new.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Access Scopes for Connected Apps"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server-linux/en-us/connected_apps_scopes.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s6
    title: "Automate and Integrate with Tableau (Tableau Developer Platform)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/tableau-developer-platform/automate-and-integrate-with-tableau
    type: official-learning
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau REST API

The Tableau REST API lets code manage a Tableau Server or Tableau Cloud deployment over HTTP: users, sites, projects,
workbooks, data sources, data connections and other resources.[^s1] Teams use it to build custom admin tools or to
script work that would otherwise be done by hand in the UI, such as adding new hires as users or publishing extract
files.[^s6] Tableau Server Client (TSC), a Python library that wraps the API, is the usual way to call it from
scripts.[^s6]

## How it works

Each call targets a URI such as `https://<server>/api/<version>/sites/<site-id>/...`; on Tableau Cloud the host is the
site's pod, for example `10ay.online.tableau.com`.[^s1] The verbs follow REST habits: GET reads, POST creates or
publishes, PUT updates and DELETE removes, and a successful DELETE returns 204 with an empty body.[^s1] XML is the
default format; a client gets JSON by setting both `Content-Type` and `Accept` to `application/json`.[^s1] List
methods page with `pageSize` and `pageNumber`, report a `totalAvailable` count, and some also accept `filter`, `sort`
and `fields` parameters such as `filter=siteRole:eq:Viewer`.[^s1]

## Authentication

A client first calls `POST /api/<version>/auth/signin` with credentials and the site's `contentUrl`, and gets back a
credentials token plus the site and user IDs.[^s2] Every later request carries that token in the `X-Tableau-Auth`
header.[^s1][^s2] On Server the token lasts 240 minutes by default, which admins can change through the
`wgserver.session.idle_limit` setting; Sign Out invalidates it early.[^s2] A token is bound to one site, and using it
on another returns 403.[^s2]

The supported credentials differ by platform:[^s2]

- **Personal access token (PAT)**: works on Cloud and Server and is the method Tableau recommends; a PAT expires after 15 days unused.[^s2]
- **Connected app JWT**: works on Cloud and Server; the token's scopes decide which methods the call may use.[^s2][^s5]
- **Unified access token (UAT) JWT**: Tableau Cloud only.[^s2]
- **Username and password**: Server, with limited use on Cloud; when MFA is on for Tableau authentication, use a PAT or UAT instead.[^s2]

Single sign-on is not supported for REST sign-in, and impersonating another user is a Server-only feature.[^s2]

## Scopes for connected apps

A connected app JWT lists scopes in the form `tableau:<resource>:<action>`, where actions include create, read, run,
update, download and delete.[^s5] Examples include `tableau:content:read` for reading content across workbooks, views,
data sources and projects, `tableau:users:*` for user management, and `tableau:tasks:run` for running tasks.[^s5] The
scope claim must be a list, a method can be called with a JWT only if its reference entry names a scope, and a
mismatched scope returns error 401002.[^s5]

## Versions

API versions follow the Tableau release: 3.30 matches Tableau Cloud October 2026 and Tableau Server 2026.3, and 3.28
matches Server 2026.1.[^s3][^s4] A method added in a newer version fails if the URI names an older one, so pin the
version you test against.[^s3] Tableau Cloud adds non-breaking changes to the current version.[^s3] Version 3.30
deprecated the `allowEmbeddedAuthentication` attribute on the OpenID Connect methods, while 3.29 retired the Data
Acceleration methods and added Bridge and Recycle Bin methods.[^s4]

## Limits and gotchas

- Tableau Cloud enforces periodic quotas on extract refresh and scheduled task requests and answers with HTTP 429 (error 429000) when exceeded.[^s1]
- Authentication fails on Cloud if the `contentUrl` names no site; on Server an empty value means the default site.[^s2]
- Long-running jobs should expect the credentials token to expire and sign in again, rather than reuse one token forever.[^s2]
- Some write features need extra licensing, such as editing published data sources, which needs Data Management or Tableau+.[^s4]

## When to use it

Use the REST API for administration and content lifecycle at scale: user provisioning, permission changes, publishing
workbooks and extracts, and running refresh tasks from a CI pipeline or scheduler.[^s6] For lineage and impact
analysis queries, the GraphQL Metadata API is a better fit, and for simple site admin scripts the tabcmd command-line
tool may be enough.[^s6]

## Connections

The API sits under `kt:tableau` as its main programmatic surface.[^s1] It is **consumed by** `kt:tableau-metadata-api`,
which reuses its sign-in token and relies on it for every write.[^s6] Running tasks through it needs the `tableau:tasks:run` scope, which
matters when scripting around schedules managed by `kt:tableau-prep-conductor`.[^s5] It **depends on** `kt:tableau-connected-apps` and
`kt:json-web-token` for JWT sign-in and scopes.[^s2][^s5] It follows the same REST style as Salesforce's own
`kt:rest-api`, and `kt:crm-analytics-rest-api` is the comparable surface for CRM Analytics.[^s1]

## Sources

[^s1]: Tableau, "Fundamentals of the Tableau Server REST API". https://help.tableau.com/current/api/rest_api/de-de/REST/rest_api_concepts_fundamentals.htm (accessed 2026-12-23)
[^s2]: Tableau, "Signing In and Signing Out (Authentication)". https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_concepts_auth.htm (accessed 2026-12-23)
[^s3]: Tableau, "REST API and Resource Versions". https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_concepts_versions.htm (accessed 2026-12-23)
[^s4]: Tableau, "What's New in the REST API". https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_whats_new.htm (accessed 2026-12-23)
[^s5]: Tableau, "Access Scopes for Connected Apps". https://help.tableau.com/current/server-linux/en-us/connected_apps_scopes.htm (accessed 2026-12-23)
[^s6]: Salesforce Trailhead, "Automate and Integrate with Tableau". https://trailhead.salesforce.com/content/learn/modules/tableau-developer-platform/automate-and-integrate-with-tableau (accessed 2026-12-23)
