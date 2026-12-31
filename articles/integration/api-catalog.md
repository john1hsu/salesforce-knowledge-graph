---
id: kt:api-catalog
type: Feature
title: API Catalog
aliases: [Salesforce API Catalog, API Catalog in Setup, API Catalog Connect REST API]
domain: integration
summary: >-
  The Setup registry that lists API definitions from several sources in one place, such as Apex REST classes and
  AuraEnabled methods registered through OpenAPI documents and Connect API endpoints, so admins can turn their
  operations into Agentforce agent actions and tools on Salesforce-hosted MCP servers.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:openapi-specification, kt:apex-rest-services, kt:auraenabled-annotation, kt:model-context-protocol-in-agentforce]
relations:
  - {predicate: dependsOn, object: kt:external-services}
  - {predicate: consumedBy, object: kt:agent-actions}
  - {predicate: consumedBy, object: kt:salesforce-hosted-mcp-servers}
  - {predicate: configuredVia, object: kt:agentforce-vibes}
sources:
  - id: s1
    title: "APIs from API Catalog (Hosted MCP Servers Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/api-catalog.html
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Prerequisites for Custom Agent Actions Using Apex REST (Agentforce Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/agent-apex-prerequisites.html
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Generate OpenAPI and Metadata Documents and Configure an Agent Action (Agentforce Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/agent-apex-generate-spec.html
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "Make Apex REST APIs Available as Agent Actions"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/03/make-apex-rest-apis-available-as-agent-actions
    type: official-blog
    accessed: 2026-12-31
  - id: s5
    title: "Create Agent Actions from API Operations (Agentforce Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/agent-auraenabled-generate-spec.html
    type: official-docs
    accessed: 2026-12-31
  - id: s6
    title: "AuraEnabled Apex Methods Are Now Available as Agent Actions"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/09/auraenabled-apex-methods-are-now-available-as-agent-actions
    type: official-blog
    accessed: 2026-12-31
  - id: s7
    title: "Limits on Apex REST APIs (Agentforce Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/agent-apex-limits.html
    type: official-docs
    accessed: 2026-12-31
  - id: s8
    title: "API Catalog Connect REST API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-catalog-connectapi/references
    type: official-docs
    accessed: 2026-12-31
created: 2026-12-31
---

# API Catalog

API Catalog is a Setup page that gathers API definitions from different sources into one list, so an admin can see
which operations the org can expose and reuse them.[^s4][^s6] It is the bridge between code that developers write
(Apex REST classes, `@AuraEnabled` controller methods) and the declarative tools that consume APIs: Agentforce
agent actions and tools on Salesforce-hosted MCP servers.[^s3][^s1] Salesforce's hosted MCP guide describes it as a
curated registry of REST endpoints that admins map to custom MCP tools in Setup.[^s1] To open it, enter "API
Catalog" in Setup's Quick Find box; sources appear as separate lists, such as an **Apex** tab and an
**AuraEnabled** list.[^s3][^s5]

## How APIs get into the catalog

Custom Apex does not appear on its own. A developer registers it by generating an OpenAPI description:[^s3][^s5]

1. In VS Code with the Salesforce extensions, run **SFDX: Create OpenAPI Document from this Class** on the class. It writes a `.yaml` OpenAPI document and an `.externalServiceRegistration-meta.xml` file into the `externalServiceRegistration` folder.[^s3]
2. Optionally validate the document with the MuleSoft for Agentforce tooling, then deploy the class and the XML file with **SFDX: Deploy This Source to Org**. The YAML file itself cannot be deployed.[^s3][^s5]
3. Confirm in Setup that the API is listed. For AuraEnabled sources, open the API and activate the operations you want agents to use.[^s3][^s5]

Behind the scenes the catalog stores these registrations as External Services metadata, but they are not shown on
the External Services page in Setup.[^s4][^s6] The catalog entry's description comes from the top-level description
in the YAML file, not from the XML `<description>` element, so edit the YAML before deploying.[^s3] When a class
changes and you regenerate, the command lets you overwrite the registration or merge by hand.[^s3]

An Apex REST class qualifies only if it is annotated `@RestResource`, has at least one `@HttpGet`, `@HttpPost`,
`@HttpPut`, `@HttpPatch` or `@HttpDelete` method, and declares a sharing modifier; classes from installed managed
packages do not qualify.[^s2] Salesforce's March 2025 post introduced Apex REST registration as a beta, and the
September 2025 post added AuraEnabled methods as a Winter '26 beta, noting their strong typing lets the OpenAPI
document be generated deterministically.[^s4][^s6] Users also need access to the Apex class through a profile or
permission set.[^s4][^s6]

## How the catalog is used

- **Agent actions.** A registered operation shows up as an Apex reference action when you create a custom agent action in the Agentforce Asset Library.[^s3][^s5]
- **Topic metadata.** Salesforce `x-sfdc` OpenAPI extensions can flag operations to publish as agent actions and mark inputs and outputs, so actions are configured from the document.[^s4]
- **Hosted MCP tools.** On a custom Salesforce-hosted MCP server, an admin picks one catalog endpoint, sets any fixed parameters, names the tool and publishes it.[^s1]
- **Security.** MCP tool calls run as the authenticated user and respect that user's object permissions and field-level security.[^s1]

## Limits and gotchas

- **Coverage.** Only cataloged endpoints can become MCP tools, and Salesforce says not every Salesforce API endpoint is cataloged.[^s1]
- **One endpoint per tool.** Each MCP tool maps to one REST endpoint, the agent cannot override fixed parameters, and the user's normal REST rate limits apply.[^s1]
- **Multi-step logic.** For logic that spans several calls, Salesforce points to invocable actions or flows instead of a single catalog endpoint.[^s1]
- **Active operation cap.** The org has a limit on active operations or objects. If you reach it, inactivate or delete operations you don't need in API Catalog.[^s7]
- **Remove dependents first.** Before you inactivate or delete a registration, remove it from any agent action that uses it.[^s7]
- **Programmatic access.** The API Catalog Connect REST API (v68.0, under `/api-catalog/`) lists sources, APIs, versions and operations, and creates, activates and manages MCP servers and their assets.[^s8]
- **Beta sources.** Apex REST and AuraEnabled registration were introduced as beta features, so check the current release notes before you rely on them in production.[^s4][^s6]

## When to use it

Use API Catalog when existing Apex logic should be reusable by agents or MCP clients without writing a new
invocable wrapper for each operation.[^s4][^s6] For orchestration across several steps, use a flow or invocable
action instead.[^s1]

## Connections

API Catalog is **part of** `kt:salesforce-apis`, the platform's API surface.[^s1] It **depends on**
`kt:external-services`, whose registration metadata stores each entry.[^s4] Its entries are **consumed by**
`kt:agent-actions` and by `kt:salesforce-hosted-mcp-servers`.[^s3][^s1] It is **configured via**
`kt:agentforce-vibes`, the IDE tooling that generates the registration files.[^s2] It is **related** to
`kt:openapi-specification`, the document format of each entry, to `kt:apex-rest-services` and
`kt:auraenabled-annotation`, its two code sources, and to `kt:model-context-protocol-in-agentforce`, which registers
Salesforce MCP servers through it; the catalog's Connect API also manages those servers.[^s1][^s8]

## Sources

[^s1]: Salesforce Developers, "APIs from API Catalog". https://developer.salesforce.com/docs/platform/hosted-mcp-servers/guide/api-catalog.html (accessed 2026-12-31)
[^s2]: Salesforce Developers, "Prerequisites for Custom Agent Actions Using Apex REST". https://developer.salesforce.com/docs/ai/agentforce/guide/agent-apex-prerequisites.html (accessed 2026-12-31)
[^s3]: Salesforce Developers, "Generate OpenAPI and Metadata Documents and Configure an Agent Action". https://developer.salesforce.com/docs/ai/agentforce/guide/agent-apex-generate-spec.html (accessed 2026-12-31)
[^s4]: Salesforce Developers Blog, "Make Apex REST APIs Available as Agent Actions" (2025-03-27). https://developer.salesforce.com/blogs/2025/03/make-apex-rest-apis-available-as-agent-actions (accessed 2026-12-31)
[^s5]: Salesforce Developers, "Create Agent Actions from API Operations". https://developer.salesforce.com/docs/ai/agentforce/guide/agent-auraenabled-generate-spec.html (accessed 2026-12-31)
[^s6]: Salesforce Developers Blog, "AuraEnabled Apex Methods Are Now Available as Agent Actions" (2025-09-09). https://developer.salesforce.com/blogs/2025/09/auraenabled-apex-methods-are-now-available-as-agent-actions (accessed 2026-12-31)
[^s7]: Salesforce Developers, "Limits on Apex REST APIs". https://developer.salesforce.com/docs/ai/agentforce/guide/agent-apex-limits.html (accessed 2026-12-31)
[^s8]: Salesforce Developers, "API Catalog Connect REST API". https://developer.salesforce.com/docs/platform/api-catalog-connectapi/references (accessed 2026-12-31)
