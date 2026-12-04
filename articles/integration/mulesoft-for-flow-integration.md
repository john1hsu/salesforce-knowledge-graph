---
id: kt:mulesoft-for-flow-integration
type: Product
title: "MuleSoft for Flow: Integration"
aliases: [MuleSoft for Flow, MuleSoft Flow connectors, third-party connectors for Flow]
domain: integration
summary: >-
  A separately licensed MuleSoft add-on that puts prebuilt third-party connectors directly into Salesforce Flow,
  so admins can trigger flows from changes in external systems and read or write their data as Flow actions,
  without building APIs or writing code.
release: "Winter '27"
status: current
broader: [kt:data-integration]
related: [kt:flow-builder, kt:mulesoft-composer, kt:mulesoft-anypoint-platform, kt:point-to-point-integration, kt:external-system-change-triggered-flow]
relations:
  - {predicate: integratesWith, object: kt:salesforce-platform}
  - {predicate: consumedBy, object: kt:flow-builder}
  - {predicate: consumedBy, object: kt:agentforce}
  - {predicate: alternativeTo, object: kt:mulesoft-composer}
sources:
  - id: s1
    title: "Reimagine Connectivity With MuleSoft's New Low-Code Integration Solution"
    publisher: MuleSoft Blog (Salesforce)
    url: https://blogs.mulesoft.com/news/mulesoft-for-flow-integration/
    type: official-blog
    accessed: 2026-12-04
  - id: s2
    title: "MuleSoft for Flow: Integration Connectors Directory"
    publisher: MuleSoft (Salesforce)
    url: https://www.mulesoft.com/platform/flow-integration/connectors
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Explore New Integration Features for Winter '26 Release (Salesforce Architect Certification Maintenance)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-architect-certification-maintenance-winter-26/discover-whats-new-with-integration-for-winter-26
    type: official-learning
    accessed: 2026-12-04
  - id: s4
    title: "Understanding Connectors for IT Automation and Integration (IT Service Cloud Integrations)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/fr/content/learn/modules/agentforce-it-service-integrations/get-to-know-mulesoft-for-flow-connectors
    type: official-learning
    accessed: 2026-12-04
created: 2026-12-04
---

# MuleSoft for Flow: Integration

MuleSoft for Flow: Integration is a low-code integration product aimed at Salesforce admins and business users. It lets them connect Salesforce to outside systems such as NetSuite, Jira and QuickBooks and automate processes across them from within Salesforce.[^s1] MuleSoft announced its general availability in March 2025 and positioned it as a complement to Anypoint Platform rather than a replacement for it.[^s1] Rather than building an API or writing Apex callouts, an admin picks a prebuilt connector and works with the external system inside Flow, an approach the connector directory sums up as "clicks, not code".[^s2] It is licensed separately from the core platform.[^s4]

## How it works

The product adds three capabilities to Flow.[^s3] A **trigger** starts a flow when data changes in another system, for example a new NetSuite contact creating a Salesforce lead. An **action** sends data to or retrieves data from the external system, for example a Salesforce order creating a NetSuite sales order. **Field mapping** lines up Salesforce fields with the external system's fields.[^s3] The launch announcement also described in-line transformation during mapping, including data joins and formulas, and connection setup in which authentication is handled behind the scenes.[^s1]

Trigger-based automation uses an **External System Change-Triggered Flow**, which polls the other system and runs when it finds something new.[^s3] Connections are managed on the **Connections** tab of the Automation Lightning app. There an admin can check a connection's authorization settings and metadata, and the same connection can be reused across several flows.[^s3] Creating and managing these connections requires the *Manage Integration Connections* permission, which Trailhead advises granting only to the people who need it.[^s3]

From the flow's point of view, each connector operation is a prebuilt Flow action.[^s4] That makes the connectors usable by AI agents as well: in the IT service scenario Trailhead describes, an agent calls a flow, the flow invokes the connector, and the agent never connects to the external system directly.[^s4] Trailhead uses this pattern for zero-touch fulfillment of requests from the Unified Catalog.[^s4]

## Connectors

At general availability MuleSoft advertised more than 40 prebuilt connectors.[^s1] The catalogue has grown since. The current directory lists ERP and finance systems (NetSuite, QuickBooks Online, Zuora), work-management and service tools (Jira, Zendesk), messaging (Twilio), identity and device management (Okta, Microsoft Entra ID, Intune, Jamf Pro), monitoring (SolarWinds) and LLM providers (Anthropic, OpenAI, Google Gemini), along with a Salesforce connector for org-to-org syncs.[^s2] Trailhead's IT-service unit speaks of hundreds of connectors and groups them into identity and access management, monitoring and observability, development and project tools, AI/LLM, and competing ITSM platforms.[^s4] Setup steps, capabilities and supported operations for each connector are documented in Salesforce Help, linked from the directory.[^s2]

Example use cases from the launch post include creating NetSuite purchase orders when a Sales Cloud opportunity is updated, invoice and order processing, Twilio appointment reminders and surveys, and keeping Jira projects in sync with Salesforce.[^s1]

## Limits and gotchas

- **Separate licence**: the connectors are not included in Flow itself; MuleSoft for Flow is licensed on its own, and pricing sits on a separate MuleSoft page.[^s4][^s2]
- **Polling, not push**: change-triggered flows detect changes by polling the external system, so they are near-real-time at best.[^s3]
- **Security depends on the target**: what authentication and data protection are available varies with what each third-party product supports.[^s4]
- **Guard the connection permission**: anyone with *Manage Integration Connections* can create and reuse authorized connections across flows.[^s3]
- **Pick the right MuleSoft option for HR**: Trailhead points HR employee-data integrations (Workday, SAP SuccessFactors) to MuleSoft Direct instead.[^s4]

## When to use it (and when not)

Use it when an admin team owns a straightforward integration with a system that already has a connector, and the logic belongs in Flow next to the rest of the org's automation.[^s1][^s3] Trailhead recommends it as the default for standard IT automation.[^s4] For reusable APIs, heavy transformation or centrally governed integrations, the launch post frames Anypoint Platform as the developer-led counterpart.[^s1] Connector coverage is the deciding factor, so check the directory and the connector's documented operations for the target system before committing to it.[^s2]

## Connections

The product is a no-code entry point into `kt:data-integration` that `integratesWith` the `kt:salesforce-platform`, and it mostly produces `kt:point-to-point-integration` between Salesforce and one outside system.[^s1][^s2] Its connectors are `consumedBy` `kt:flow-builder` as triggers and actions, and through flows they are `consumedBy` `kt:agentforce` agents.[^s3][^s4] Its change-triggered flows form the frontier node `kt:external-system-change-triggered-flow`.[^s3] It complements `kt:mulesoft-anypoint-platform` and is an `alternativeTo` `kt:mulesoft-composer` for admin-built integrations.[^s1]

## Sources
[^s1]: MuleSoft Blog, "Reimagine Connectivity With MuleSoft's New Low-Code Integration Solution" (March 2025). https://blogs.mulesoft.com/news/mulesoft-for-flow-integration/ (accessed 2026-12-04)
[^s2]: MuleSoft, "MuleSoft for Flow: Integration Connectors Directory". https://www.mulesoft.com/platform/flow-integration/connectors (accessed 2026-12-04)
[^s3]: Trailhead, "Explore New Integration Features for Winter '26 Release". https://trailhead.salesforce.com/content/learn/modules/salesforce-architect-certification-maintenance-winter-26/discover-whats-new-with-integration-for-winter-26 (accessed 2026-12-04)
[^s4]: Trailhead, "Understanding Connectors for IT Automation and Integration". https://trailhead.salesforce.com/fr/content/learn/modules/agentforce-it-service-integrations/get-to-know-mulesoft-for-flow-connectors (accessed 2026-12-04)
