---
id: kt:data-360-connect-rest-api
type: API
title: Data 360 Connect REST API
aliases: [Data Cloud Connect REST API, Data 360 Connect API, Data Cloud Connect API, Connect REST API for Data 360, ssot resources]
domain: data-cloud-and-ai
summary: >-
  The family of Connect REST API resources (under the ssot path) for building custom solutions on Data 360:
  querying data and profiles, configuring data streams, data model objects, identity resolution and transforms,
  and running segments, activations, calculated insights and data actions through the org's My Domain.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:connect-api]
related: [kt:data-360-query-api, kt:data-cloud-segmentation, kt:calculated-insights, kt:identity-resolution, kt:data-streams, kt:data-kits]
relations:
  - {predicate: alternativeTo, object: kt:ingestion-api}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: dependsOn, object: kt:my-domain}
  - {predicate: consumedBy, object: kt:salesforce-hosted-mcp-servers}
  - {predicate: consumedBy, object: kt:data-cloud-activation}
sources:
  - id: s1
    title: "Data 360 Connect REST API (overview)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/connectapi/overview
    type: official-docs
    accessed: 2026-12-09
  - id: s2
    title: "Get Started with Data 360 Connect API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/connectapi/guide
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "Custom App Development (Data 360 Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-dev/guide/custom-app-dev.html
    type: official-docs
    accessed: 2026-12-09
  - id: s4
    title: "Data Cloud Calculated Insight, Run (Connect REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.246.0.chatterapi.meta/chatterapi/connect_resources_calculated_insight_run.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s5
    title: "Data 360 MCP Server (Hosted MCP Servers)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/data360-mcp.html
    type: official-docs
    accessed: 2026-12-09
created: 2026-12-09
---

# Data 360 Connect REST API

The **Data 360 Connect REST API** is the set of Connect REST API resources that Salesforce provides for building
custom solutions on top of Data 360 (the product called Data Cloud until its October 2025 rebrand).[^s1][^s2] It
gives developers one consistent, platform-integrated surface for reading Data 360 data and for configuring and
operating most of the product programmatically, with shared implementation and testing practices across
resources.[^s1]

## What it covers

Salesforce groups the resources into three families.[^s1]

- **Query and retrieve**: run SQL, search unified profiles, look up metadata, and read rows from data lake objects, data model objects, segments and calculated insights.[^s1]
- **Configure pipelines and models**: manage data model objects, data streams, connections, identity resolution rulesets and data transforms.[^s1]
- **Activate and automate**: create and publish segments, run audience activations, and manage data actions and predictive models.[^s1]

Resources live under the `ssot` path of the Connect REST API. For example, a calculated insight is triggered with a
POST to `/ssot/calculated-insights/{apiName}/actions/run`, which takes no parameters or body and has been
available since API version 57.0.[^s4] Most resources follow the same pattern of list, get, create, update and
delete operations on a named Data 360 object, plus action endpoints such as run or publish.[^s1][^s4]

## How it works and authentication

Connect REST API calls go to the Salesforce org's My Domain after a normal Salesforce OAuth flow, which is why
Salesforce describes the API as integrated with the platform and recommends it for apps that use platform
features.[^s3] This differs from the **Data 360 API** (also called the Direct API), which talks straight to the
Data 360 tenant: there, the app exchanges its Salesforce access token for a Data 360 access token and a
tenant-specific endpoint, in a two-step OAuth process.[^s3] The direct API is positioned for optimized
performance but does not expose segments or identity resolution rulesets.[^s3]

From Apex, the **Connect API in Apex** (`ConnectApi` namespace) offers a subset of the same resources; it omits
profile and universal ID lookups.[^s3] Salesforce publishes a Postman collection so developers can try the
resources with their own org variables, and links use-case examples and the component types supported for
data kit deployment from the getting-started guide.[^s2]

## Agents and MCP

The hosted **Data 360 MCP Server** exposes this Connect API to AI agents through MCP. Rather than loading every
endpoint as a tool, it offers search, payload-example and execute meta-tools that find the right Connect API
resource at runtime.[^s5] The server requires a Data 360 license, an OAuth-configured MCP client, and either the
Manage Data 360 or View Data 360 permission, and it is available from API version 66.0.[^s5] Its calls count as
calls to the underlying Connect API endpoints for limits and Flex Credit consumption, so agent traffic is
metered like any other client.[^s5]

## When to use it (and gotchas)

- Choose it for admin automation, CI/CD of Data 360 configuration, or apps that also use CRM features; choose the direct Data 360 API for high-volume reads.[^s3]
- Segment and identity-resolution work must go through this API, because the direct tenant API lacks those resources.[^s3]
- Every call, including those an MCP-connected agent makes, counts toward API limits and Flex Credit usage.[^s5]
- Resource availability depends on API version, so pin the version per resource; the calculated insight run action starts at 57.0.[^s4]
- Older documentation and SDKs still say "Data Cloud"; the rebrand did not change the underlying API.[^s2]

For SQL access specifically, the query resources sit alongside dedicated query endpoints described in
`kt:data-360-query-api`, while pushing external records in is the job of `kt:ingestion-api`.[^s1][^s3]

## Connections

- **broader** `kt:data-cloud` — it is the main programmatic surface of Data 360 — and `kt:connect-api`, the presentation-oriented Salesforce API family it belongs to.[^s1][^s3]
- **related** `kt:data-360-query-api`, `kt:data-cloud-segmentation`, `kt:calculated-insights`, `kt:identity-resolution`, `kt:data-streams` and `kt:data-kits`: the features its resources query, configure or deploy.[^s1][^s2]
- **alternativeTo** `kt:ingestion-api`: Ingestion API loads data into Data 360, while this API reads and configures it.[^s1]
- **dependsOn** `kt:oauth-2-0` and `kt:my-domain`: callers authenticate with Salesforce OAuth and call the org's My Domain.[^s3]
- **consumedBy** `kt:salesforce-hosted-mcp-servers` (the Data 360 MCP Server wraps it) and `kt:data-cloud-activation`, whose audience activations it automates.[^s5][^s1]

## Sources

[^s1]: Salesforce Developers, "Data 360 Connect REST API (overview)". https://developer.salesforce.com/docs/platform/connectapi/overview (accessed 2026-12-09)
[^s2]: Salesforce Developers, "Get Started with Data 360 Connect API". https://developer.salesforce.com/docs/data/connectapi/guide (accessed 2026-12-09)
[^s3]: Salesforce Developers, "Custom App Development (Data 360 Developer Guide)". https://developer.salesforce.com/docs/data/data-cloud-dev/guide/custom-app-dev.html (accessed 2026-12-09)
[^s4]: Salesforce Developers, "Data Cloud Calculated Insight, Run (Connect REST API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.246.0.chatterapi.meta/chatterapi/connect_resources_calculated_insight_run.htm (accessed 2026-12-09)
[^s5]: Salesforce Developers, "Data 360 MCP Server (Hosted MCP Servers)". https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/data360-mcp.html (accessed 2026-12-09)
