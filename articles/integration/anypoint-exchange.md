---
id: kt:anypoint-exchange
type: Tool
title: Anypoint Exchange
aliases: [MuleSoft Exchange, Exchange public portal]
domain: integration
summary: >-
  The curated catalog of reusable assets in MuleSoft Anypoint Platform: teams publish, version, discover and reuse
  API specifications, connectors, templates, policies, agents and MCP servers there, and published REST APIs get an
  auto-generated portal with documentation, an interactive console and a mocking service.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:api-led-connectivity, kt:mulesoft-agent-fabric, kt:api-experience-hub]
relations:
  - {predicate: integratesWith, object: kt:anypoint-code-builder}
  - {predicate: integratesWith, object: kt:anypoint-api-manager}
  - {predicate: integratesWith, object: kt:api-community-manager}
sources:
  - id: s1
    title: "Anypoint Exchange Overview"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/exchange/
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Creating an Asset"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/exchange/to-create-an-asset
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Publishing Assets Using the Exchange API"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/exchange/exchange-api
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "Anypoint Exchange Release Notes"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/release-notes/exchange/anypoint-exchange-release-notes
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Understanding Anypoint Exchange for API Development (Anypoint Platform Basics)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/it/content/learn/modules/anypoint-platform-basics/explore-anypoint-exchange
    type: official-learning
    accessed: 2026-12-13
  - id: s6
    title: "Enhance Visibility and Collaboration by Publishing APIs (API Design with MuleSoft)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/api-design-with-mulesoft/publish-and-share-apis
    type: official-learning
    accessed: 2026-12-13
created: 2026-12-13
---

# Anypoint Exchange

Anypoint Exchange is the asset catalog of MuleSoft Anypoint Platform. MuleSoft's documentation calls it "a curated catalog of reusable assets" that teams publish, share, discover and reuse inside their organization.[^s1] Trailhead presents it as the central library where developers, integrators and architects look for an existing API, connector or template before building a new one, so its value grows with every asset an organization publishes.[^s5]

## What lives in Exchange

Exchange holds far more than API specifications. The asset types include REST, SOAP, HTTP, AsyncAPI, gRPC and GraphQL APIs, API spec fragments, API groups, connectors, policies, templates, examples, rulesets, custom assets, and, more recently, agents, LLMs and MCP servers.[^s2][^s4] Accepted REST specification formats include RAML, OAS 2.0, 3.0 and 3.1, WSDL and AsyncAPI.[^s2] Full OAS 3.1 support arrived in October 2026; Exchange generates a RAML version of each OAS 3.1 asset.[^s4]

Content splits into two worlds. Assets in the "Provided by MuleSoft" organization, such as MuleSoft and partner connectors, are public to every customer. Assets an organization publishes in its own Exchange are private to that organization, and each business group has its own set.[^s1] Searches can be scoped to all assets, MuleSoft-provided assets or one business group.[^s1]

## How publishing works

Each asset is identified by Maven-style coordinates: a group ID, an asset ID and a version, which Exchange generates and lets you edit.[^s2] An asset's type is permanent once set.[^s2] The publishing route depends on the type:

- Specs and many other types can be published from the "Publish new asset" dialog in the Exchange UI.[^s2]
- REST APIs and fragments usually come from Anypoint Code Builder or Design Center; connectors, policies, templates and examples are typically published with Maven.[^s2]
- Automation pipelines can call the Exchange API (REST, v2), which accepts multipart form data or a POM file and can publish synchronously or asynchronously.[^s3]

Versions are immutable. Publishing to an existing version returns a 409 conflict, so you publish a new patch version instead.[^s3] A version starts in the development state or the default stable (published) state, and it must be stable before it can be deprecated.[^s3] API groups take major versions only.[^s2] New assets count toward the organization's asset limit.[^s3]

## Portals, mocking and reuse

When a REST API is published, Exchange validates the specification and generates an API portal with reference documentation, an interactive console and contact details.[^s6] A mocking service in the portal lets consumers send test requests to an API before any implementation exists.[^s1][^s5] Trailhead also notes that Exchange generates a REST Connect connector for each published REST API, so Mule applications can call it.[^s5]

Making an asset public does not open the API itself. Runtime policies such as client ID enforcement or OAuth still control who can call it.[^s6] In a typical operating model, a Center for Enablement publishes approved APIs and templates to Exchange so project teams reuse them.[^s5]

## Recent direction

Through 2026 Exchange became a registry for AI assets as well as APIs. Release notes added an Exchange MCP server endpoint (March), A2A Protocol v1.0 agent cards (July), and scanners that discover agents and MCP servers from other platforms, including Microsoft 365 Copilot (November).[^s4] Public MCP servers from the official MCP registry now appear automatically under "Provided by MuleSoft."[^s1]

## Limits and gotchas

- Asset type and version contents can't be changed after publishing; plan coordinates and use semantic versions.[^s2][^s3]
- Custom-asset SVG files are limited to 100 KB, and the LLM asset type supports only OpenAI and Gemini.[^s2]
- Exchange doesn't resolve `$dynamicRef` or custom `$schema` dialects in OAS 3.1 specs.[^s2]

## Connections

Exchange is a component of MuleSoft Anypoint Platform and, in Trailhead's words, a building block of the organization's application network, which is what API-led connectivity aims to grow through reuse.[^s1][^s5] Anypoint Code Builder publishes specs to Exchange and imports specs, templates and connectors from it.[^s5] Anypoint API Manager creates API groups as Exchange assets.[^s2] MuleSoft Agent Fabric relies on Exchange as its catalog of agents, brokers and MCP servers.[^s1][^s4] Exchange's own public portal shares assets outside the organization; for fuller external developer communities, see API Community Manager and API Experience Hub.[^s2]

## Sources

[^s1]: MuleSoft Documentation, "Anypoint Exchange Overview". https://docs.mulesoft.com/exchange/ (accessed 2026-12-13)
[^s2]: MuleSoft Documentation, "Creating an Asset". https://docs.mulesoft.com/exchange/to-create-an-asset (accessed 2026-12-13)
[^s3]: MuleSoft Documentation, "Publishing Assets Using the Exchange API". https://docs.mulesoft.com/exchange/exchange-api (accessed 2026-12-13)
[^s4]: MuleSoft Documentation, "Anypoint Exchange Release Notes". https://docs.mulesoft.com/release-notes/exchange/anypoint-exchange-release-notes (accessed 2026-12-13)
[^s5]: Trailhead, "Understanding Anypoint Exchange for API Development". https://trailhead.salesforce.com/it/content/learn/modules/anypoint-platform-basics/explore-anypoint-exchange (accessed 2026-12-13)
[^s6]: Trailhead, "Enhance Visibility and Collaboration by Publishing APIs". https://trailhead.salesforce.com/content/learn/modules/api-design-with-mulesoft/publish-and-share-apis (accessed 2026-12-13)
