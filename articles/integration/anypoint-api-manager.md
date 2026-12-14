---
id: kt:anypoint-api-manager
type: Tool
title: Anypoint API Manager
aliases: [MuleSoft API Manager, API Manager (MuleSoft)]
domain: integration
summary: >-
  The Anypoint Platform component that manages, governs and secures APIs and server instances: it registers API
  instances, applies policies and SLA tiers, handles client application contracts, and configures the runtime of
  Omni Gateway and Mule Gateway, including proxies and agent, MCP and LLM instances.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:api-led-connectivity, kt:integration-security, kt:mulesoft-agent-fabric, kt:anypoint-monitoring]
relations:
  - {predicate: partOf, object: kt:mulesoft-anypoint-platform}
  - {predicate: integratesWith, object: kt:anypoint-exchange}
  - {predicate: integratesWith, object: kt:anypoint-runtime-manager}
  - {predicate: integratesWith, object: kt:omni-gateway}
  - {predicate: integratesWith, object: kt:mule-runtime-engine}
sources:
  - id: s1
    title: "API Manager Overview"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/api-manager/latest/latest-overview-concept
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "API Manager 2.x Release Notes"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/release-notes/api-manager/api-manager-release-notes
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "Omni Gateway Release Notes"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/release-notes/gateway/gateway-release-notes
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "Mule Gateway Overview"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/api-manager/2.x/api-gateway-capabilities-mule4
    type: official-docs
    accessed: 2026-12-14
  - id: s5
    title: "Manage Access with API Policies (Anypoint Platform Deployment and Management of APIs)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/manage-access-with-api-policies
    type: official-learning
    accessed: 2026-12-14
  - id: s6
    title: "Explore the Role of API Proxies (Anypoint Platform Deployment and Management of APIs)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/fr/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/explore-the-role-of-api-proxies
    type: official-learning
    accessed: 2026-12-14
created: 2026-12-14
---

# Anypoint API Manager

Anypoint API Manager is the part of MuleSoft Anypoint Platform that lets an organization manage, govern and secure its APIs and server instances.[^s1] It does not run traffic itself. Instead it configures the gateways that do: Omni Gateway, Anypoint Mule Gateway, and server instances such as agents, MCP servers and LLM servers.[^s1] From one console, teams apply policies, collect analytics, manage proxies and client applications, and set up encryption and authentication, for cloud and on-premises deployments alike.[^s1]

## How it works

The unit of management is the **API instance**: a registered, governed endpoint, usually created from a specification already published in Anypoint Exchange.[^s1][^s6] Each instance has its own alerts, contracts, policies, SLA tiers, settings and governance report, and its dashboard tracks total requests, policy violations, errors and average response time.[^s1] An instance's tracking status is Active, Inactive or Unregistered; governance policies and SLA tiers need it to be Active, and an instance can drop to Unregistered after roughly 30 days without activity.[^s1]

There are two main ways to put an API under management:

- **Autodiscovery.** A Mule application you own carries an autodiscovery element that pairs its HTTP endpoint with an API instance, so Mule Gateway pulls that instance's policies from API Manager.[^s4][^s6]
- **Proxy.** API Manager deploys a proxy in front of a backend you can't or shouldn't change, such as a non-Mule service or one owned by a vendor or another team; you pick the target (for example CloudHub or Runtime Fabric), the backend URI and the policies.[^s4][^s6]

Either way, the Mule runtime or gateway needs credentials for the Anypoint organization so it can sync its configuration from the control plane.[^s4]

## Policies, contracts and SLA tiers

Policies are enforced at the gateway before traffic reaches the backend, so security and traffic rules change without touching backend code.[^s5] Trailhead highlights client ID enforcement, OAuth 2.0 access token enforcement, rate limiting and spike control, and suggests pairing them by audience: client ID plus rate limiting for partner APIs, OAuth plus rate limiting and spike control for public ones.[^s5] Automated policies apply across an environment, and organizations can also write custom policies.[^s1]

Client applications obtain **contracts** to call an instance, enforced by client ID or SLA enforcement policies. **SLA tiers** only take effect when an SLA-based rate-limiting or throttling policy is applied.[^s1] **API groups** bundle several instances so a consumer uses them as a single unit under one client ID.[^s1] API Manager also works with API Governance, which tests instances against rulesets, for example to flag missing policies or TLS contexts.[^s1]

## AI and agent management

Many of API Manager's 2026 releases targeted AI traffic. Release notes added instances for public MCP servers from Exchange (January), an MCP Bridge that exposes API instances as an MCP server (March), gRPC APIs on Omni Gateway (March), model proxies spanning multiple LLM providers (March), agent verification through Agent Name Service (April) and semantic routing for model proxies (May).[^s2] October brought multiple versions of one policy on the same instance and OAS 3.1 for Mule Gateway instances.[^s2] On the gateway side, Omni Gateway 1.15.0 (November 2026) added OAuth 2.1 token broker policies whose responses MCP clients can understand.[^s3]

## Limits and gotchas

- Each Mule application can link to only one API instance, and duplicate autodiscovery references to the same instance aren't supported.[^s1]
- The Exchange asset and the API Manager instance must sit in the same business group.[^s1]
- Since release 2.5.33 (November 2026), API-level policy configurations are capped at 1 MB each and 10 MB in total, and environment automated policies at 5 MB in total.[^s2]
- Application URLs in contracts are limited to 2,048 characters.[^s2]
- Autodiscovery needs an API ID in the application code, so it fits Mule apps you own; use a proxy otherwise.[^s6]

## Connections

API Manager is part of MuleSoft Anypoint Platform and works with Design Center, Exchange, Studio, Runtime Manager and API Governance.[^s1] Exchange supplies the specifications that instances are created from, and Runtime Manager or Runtime Fabric host the proxies it deploys.[^s1][^s6] It configures the Mule Gateway built into the Mule runtime engine and the standalone Omni Gateway, whose release notes track the policies API Manager offers.[^s1][^s3][^s4] Its policies are how API-led connectivity and broader integration security are enforced at runtime.[^s5] Its agent, MCP and LLM instances supply the governance layer that MuleSoft Agent Fabric builds on.[^s1][^s2] For deeper traffic analysis, Anypoint Monitoring complements its built-in metrics.[^s1]

## Sources

[^s1]: MuleSoft Documentation, "API Manager Overview". https://docs.mulesoft.com/api-manager/latest/latest-overview-concept (accessed 2026-12-14)
[^s2]: MuleSoft Documentation, "API Manager 2.x Release Notes". https://docs.mulesoft.com/release-notes/api-manager/api-manager-release-notes (accessed 2026-12-14)
[^s3]: MuleSoft Documentation, "Omni Gateway Release Notes". https://docs.mulesoft.com/release-notes/gateway/gateway-release-notes (accessed 2026-12-14)
[^s4]: MuleSoft Documentation, "Mule Gateway Overview". https://docs.mulesoft.com/api-manager/2.x/api-gateway-capabilities-mule4 (accessed 2026-12-14)
[^s5]: Trailhead, "Manage Access with API Policies". https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/manage-access-with-api-policies (accessed 2026-12-14)
[^s6]: Trailhead, "Explore the Role of API Proxies". https://trailhead.salesforce.com/fr/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/explore-the-role-of-api-proxies (accessed 2026-12-14)
