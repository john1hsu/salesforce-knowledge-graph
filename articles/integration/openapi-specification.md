---
id: kt:openapi-specification
type: ExternalConcept
title: OpenAPI Specification
aliases: [OpenAPI, OAS, OpenAPI document, OpenAPI spec, Swagger specification, OpenAPI 3.0, OpenAPI 2.0]
domain: integration
summary: >-
  The vendor-neutral, language-agnostic standard for describing HTTP APIs in a JSON or YAML document; on Salesforce
  it is the contract format that External Services imports, that the platform can generate for the sObjects REST
  API and for Apex REST classes, and that turns API operations into Flow and Agentforce actions.
release: "Winter '27"
status: concept
broader: [kt:data-integration]
related: [kt:rest-api, kt:apex-rest-services, kt:mulesoft-anypoint-platform, kt:api-catalog]
relations:
  - {predicate: consumedBy, object: kt:external-services}
  - {predicate: consumedBy, object: kt:agent-actions}
  - {predicate: consumedBy, object: kt:salesforce-extensions-for-vs-code}
  - {predicate: dependsOn, object: kt:json-schema}
sources:
  - id: s1
    title: "OpenAPI Specification v3.1.0"
    publisher: OpenAPI Initiative
    url: https://spec.openapis.org/oas/v3.1.0.html
    type: standards-body
    accessed: 2026-12-31
  - id: s2
    title: "ExternalServiceRegistration (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-externalserviceregistration.html
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Define an API Specification for an External Service (External Services module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/external-services/define-a-schema-for-an-external-service
    type: official-learning
    accessed: 2026-12-31
  - id: s4
    title: "Generating an OpenAPI 3.0 Document for sObjects REST API (Beta)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/openapi-beta.html
    type: official-docs
    accessed: 2026-12-31
  - id: s5
    title: "Generate OpenAPI and Metadata Documents and Configure an Agent Action"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/agent-apex-generate-spec.html
    type: official-docs
    accessed: 2026-12-31
  - id: s6
    title: "Make Apex REST APIs Available as Agent Actions"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/03/make-apex-rest-apis-available-as-agent-actions
    type: official-blog
    accessed: 2026-12-31
created: 2026-12-31
---

# OpenAPI Specification

The OpenAPI Specification (OAS) is an open standard that, in its own words, "defines a standard, programming
language-agnostic interface description for HTTP APIs". It is published by the OpenAPI Initiative, with Linux
Foundation copyright, under the Apache 2.0 licence. Version 3.1.0 is dated 15 February 2021, and the specification
site already lists later versions in the 3.1 and 3.2 lines.[^s1] An OpenAPI document lets people and tools
understand what a service does without access to its source code, and lets tools generate documentation,
clients and tests from the same contract.[^s1]

On Salesforce the specification matters in two directions. Inbound, it is how you describe an outside REST API so
the platform can call it without hand-written code (External Services). Outbound, the platform can now generate
OpenAPI documents for its own APIs and for your Apex REST classes, so other tools and agents can consume them.[^s2][^s4][^s5]

## How a document is structured

A document is a JSON or YAML file; the specification recommends YAML 1.2 for round-tripping.[^s1] The root object
needs an `openapi` field naming the specification version and an `info` object whose `title` and `version` are
required. It must also contain at least one of `paths`, `components` or `webhooks`.[^s1] `paths` lists each endpoint
and its HTTP operations with their parameters, request bodies and responses; `components` holds reusable schemas
and security schemes; `servers` gives base URLs; and `security` states which schemes apply.[^s1] Since 3.1, the
Schema Object is a superset of JSON Schema Draft 2020-12, which aligns OpenAPI data models with ordinary JSON
Schema tooling.[^s1] Salesforce still accepts the older 2.0 format alongside 3.0.[^s2]

## Where Salesforce uses it

- **External Services (consume).** You register a REST API by supplying its OpenAPI description, and Salesforce turns the operations into invocable actions for tools such as Flow Builder.[^s3]
- **ExternalServiceRegistration metadata.** The stored `schema` holds OpenAPI 2.0 or 3.0 content in JSON or YAML; the object dates from API 38.0 and links to a named credential for authentication.[^s2]
- **sObjects REST API (describe).** A beta feature, enabled in Setup under User Interface, generates an OpenAPI 3.0 document for sObjects REST resources such as `/sobjects`, `/describe` and `/query`.[^s4]
- **Apex REST classes (publish).** In VS Code or Agentforce Vibes, the command "SFDX: Create OpenAPI Document from this Class" writes a YAML spec plus a registration metadata file for a `@RestResource` class.[^s5]
- **Agentforce actions.** Deploying that registration places the API in the org's API Catalog, where each operation can become an agent action.[^s5][^s6]

Generation of the sObjects document is asynchronous: you POST resource selectors to
`/services/data/vXX.X/async/specifications/oas3`, receive a 202 response with status and results locators, and fetch
the document once the task completes. The request must use the latest API version, and a locator keeps working for
48 hours before returning 404.[^s4] For Apex REST, the generated YAML's top-level description becomes the API Catalog
description, and Salesforce-specific `x-sfdc` extensions such as `publishAsAgentAction`, `isUserInput` and
`isDisplayable` tell Agentforce how to use each operation.[^s5][^s6] The Apex REST route was announced as a beta at
TDX '25 in March 2025.[^s6]

## Limits and gotchas

- **Version support differs by feature.** External Services registrations name OpenAPI 2.0 and 3.0 only, and the generated sObjects document is 3.0; don't assume a 3.1-only feature will import.[^s2][^s4]
- **Valid isn't enough.** Registration also fails when a spec exceeds the file size limit or the limits on total objects or actions; Trailhead points to the External Services considerations for numbers.[^s3]
- **Beta document.** Salesforce warns: "Don't build production integrations based on this OpenAPI document."[^s4]
- **Selector rules.** `*` can't be combined with other selectors and selectors can't end with a slash; filtering to named sObjects keeps the document small.[^s4]
- **Apex prerequisites.** The class must be `global` with `@RestResource` and HTTP method annotations, and deployment may hit API Catalog limits.[^s5]

## When to use it (and when not)

Ask for, or write, an OpenAPI description whenever an external REST API will be called from Flow, Agentforce or
Apex, because External Services then generates typed actions instead of you hand-coding callouts.[^s3] Publish
OpenAPI documents for your own Apex REST endpoints when agents or partner teams need a machine-readable contract.[^s5][^s6]
It describes HTTP APIs only, so it is not the contract for non-HTTP interfaces; for out-of-band callbacks the
specification offers a separate `webhooks` section.[^s1]

## Connections

OpenAPI sits **broader** under data integration as a contract standard. It is **consumed by** External Services,
which imports it into registrations,[^s2][^s3] by agent actions built from API Catalog operations,[^s5] and by the
Salesforce Extensions for VS Code command that generates it from Apex.[^s5] It is **related** to the REST API, whose
sObjects resources can be described in it,[^s4] to Apex REST services, which it documents,[^s5] to MuleSoft Anypoint
Platform, a source of agent topics for these APIs,[^s6] and to the API Catalog where registrations land.[^s5] It
**depends on** JSON Schema for its data models.[^s1]

## Sources

[^s1]: OpenAPI Initiative, "OpenAPI Specification v3.1.0". https://spec.openapis.org/oas/v3.1.0.html (accessed 2026-12-31)
[^s2]: Salesforce Developers, "ExternalServiceRegistration (Tooling API Developer Guide)". https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-externalserviceregistration.html (accessed 2026-12-31)
[^s3]: Trailhead, "Define an API Specification for an External Service". https://trailhead.salesforce.com/content/learn/modules/external-services/define-a-schema-for-an-external-service (accessed 2026-12-31)
[^s4]: Salesforce Developers, "Generating an OpenAPI 3.0 Document for sObjects REST API (Beta)". https://developer.salesforce.com/docs/platform/api-rest/guide/openapi-beta.html (accessed 2026-12-31)
[^s5]: Salesforce Developers, "Generate OpenAPI and Metadata Documents and Configure an Agent Action". https://developer.salesforce.com/docs/ai/agentforce/guide/agent-apex-generate-spec.html (accessed 2026-12-31)
[^s6]: Salesforce Developers Blog, "Make Apex REST APIs Available as Agent Actions" (March 2025). https://developer.salesforce.com/blogs/2025/03/make-apex-rest-apis-available-as-agent-actions (accessed 2026-12-31)
