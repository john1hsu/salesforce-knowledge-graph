---
id: kt:mulesoft-agent-fabric
type: Product
title: MuleSoft Agent Fabric
aliases: [Agent Fabric, MuleSoft Agent Broker, MuleSoft Agent Registry, MuleSoft Agent Visualizer, MuleSoft Agent Governance]
domain: integration
summary: >-
  MuleSoft's control plane for AI agents built on any platform: it catalogs agents, MCP servers and APIs in a
  registry, routes work across A2A-compliant agents with an LLM-driven Agent Broker, enforces A2A and MCP policies
  at Omni Gateway, and maps live agent traffic in Agent Visualizer.
release: "Winter '27"
status: current
exam_checked: 2026-12-30
broader: [kt:mulesoft-anypoint-platform]
related: [kt:multi-agent-orchestration, kt:agent-script, kt:anypoint-exchange, kt:anypoint-monitoring, kt:cloudhub-2, kt:runtime-fabric]
relations:
  - {predicate: implements, object: kt:agent-to-agent-protocol}
  - {predicate: implements, object: kt:model-context-protocol}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: dependsOn, object: kt:omni-gateway}
  - {predicate: configuredVia, object: kt:anypoint-code-builder}
sources:
  - id: s1
    title: "Agent Fabric Overview"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/agent-fabric/
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Learn About Agent Fabric"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/agent-fabric/learning-map-agent-fabric
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "MuleSoft Agent Fabric - Deep Dive"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/fundamentals/mulesoft-agent-fabric-deep-dive
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "MuleSoft Agent Fabric | Agent Governance and Orchestration"
    publisher: MuleSoft
    url: https://www.mulesoft.com/ai/agent-fabric
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Salesforce Launches MuleSoft Agent Fabric to Orchestrate and Govern Any AI Agent Across the Agentic Enterprise"
    publisher: Salesforce News
    url: https://www.salesforce.com/news/stories/mulesoft-agent-fabric-announcement/?blaid=7921331
    type: news
    accessed: 2026-12-13
created: 2026-12-13
---

# MuleSoft Agent Fabric

MuleSoft Agent Fabric is a control plane for the AI agents an enterprise runs, wherever they were built. Its job is to tackle "agent sprawl": agents arriving from Agentforce, hyperscaler platforms and SaaS vendors with no shared inventory, routing or policy.[^s3] Salesforce frames it around four verbs: discover, orchestrate, govern and observe any agent.[^s5] The MuleSoft docs widen the scope to APIs, MCP servers and LLM traffic too, describing it as the place to see AI assets, let agents act in existing systems, enforce policy at runtime and track AI cost.[^s1]

Salesforce announced it on September 25, 2025, with Agent Governance available at launch and the Registry, Broker and Visualizer slated for general availability from October 2025.[^s5] MuleSoft's product page now describes the product as generally available, with new capabilities shipping monthly.[^s4]

## How it works

The architecture guide maps the four pillars to components:[^s3]

- **Agent Registry (discover):** one catalog of agents and tools, whether internal, embedded in SaaS or external.[^s3] In Anypoint it appears as the Portfolio, with catalogs for agents, MCP servers, model proxies, APIs and gateways.[^s1]
- **Scanners:** connectors to outside platforms that find agents, APIs and MCP servers and register them automatically, set up under Platform > Providers.[^s1]
- **Agent Broker (orchestrate):** an LLM-powered router that splits a request into tasks and hands each to the best agent or tool.[^s3]
- **Agent Governance (govern):** A2A and MCP policies enforced at **Omni Gateway**, the product formerly called Flex Gateway.[^s3]
- **Agent Visualizer (observe):** a live map of agents, MCP servers and LLMs, showing flows, latency, throughput and error rates.[^s1]

A broker is written in Agent Script as a `.agent` file inside an agent network project, created in Anypoint Code Builder. It is compiled into an application that deploys to CloudHub 2.0 (shared or private space) or Runtime Fabric.[^s1][^s3] The network itself is declared in `agent-network.yaml` and published to Exchange as an asset.[^s3] Brokers reach agents over A2A and tools over MCP, and their broker cards follow the A2A v1.0.0 specification.[^s3]

The Broker delegates only to A2A-compliant agents. Agents that don't speak A2A natively, Agentforce agents among them, join through an **A2A Bridge** that wraps them without changes to the source agent.[^s1] An **MCP Bridge** does the same for tools, exposing existing APIs or SaaS systems as MCP servers without custom code, and A2A and MCP connectors let a Mule app act as server or client.[^s1][^s2]

## Limits and gotchas

- **Avoid flat networks.** One broker facing many agents loses accuracy and predictability; the guide calls this option paralysis.[^s3]
- **Build hierarchies instead.** Each broker sees only the agents or sub-brokers directly beneath it, with specialist agents and MCP servers at the leaves.[^s3]
- **Trim tool lists.** A broker can call every tool on an MCP server by default, so use allowed lists. The guide puts modern LLMs at about 20–25 tools per context before accuracy drops.[^s3]
- **All traffic goes through the gateway.** Every A2A and MCP call passes through Omni Gateway, even calls to unsecured targets, and policies declared in a broker's spec are applied automatically.[^s3]
- **Visualizer needs published, gateway-fronted services.** Runtime traffic appears only for services published to Exchange with an Omni Gateway instance.[^s1]
- **Pillars are separable.** Registry and governance can be adopted without orchestration.[^s3]

## When to use it (and when not)

Agent Fabric pays off when agents span several vendors or orgs and need one inventory, one routing layer and one set of policies. Salesforce positions it as the way Agentforce coordinates with third-party agents that don't run through Agentforce.[^s5] When every agent lives in one Salesforce org, Agentforce's own multi-agent orchestration is the lighter option. The architecture guide suggests splitting broker domains along business domains rather than the org chart, because domain-based designs survive reorganizations better.[^s3]

## Connections

Agent Fabric is part of the **MuleSoft Anypoint Platform**. It **implements** the **Agent2Agent (A2A) Protocol** for agent-to-agent calls and the **Model Context Protocol** for tool access.[^s3] It **integrates with** **Agentforce** through the A2A Bridge, and extends Agentforce's in-org **multi-agent orchestration** across vendors.[^s1][^s5] Brokers are written in **Agent Script** and **configured via** **Anypoint Code Builder**. They are published to **Anypoint Exchange** and run on **CloudHub 2.0** or **Runtime Fabric**.[^s3] Governance **depends on** **Omni Gateway**, and the learning map pairs Agent Visualizer with **Anypoint Monitoring** for observability.[^s2][^s3]

## Sources

[^s1]: MuleSoft Documentation, "Agent Fabric Overview". https://docs.mulesoft.com/agent-fabric/ (accessed 2026-12-13)
[^s2]: MuleSoft Documentation, "Learn About Agent Fabric". https://docs.mulesoft.com/agent-fabric/learning-map-agent-fabric (accessed 2026-12-13)
[^s3]: Salesforce Architects, "MuleSoft Agent Fabric - Deep Dive". https://architect.salesforce.com/fundamentals/mulesoft-agent-fabric-deep-dive (accessed 2026-12-13)
[^s4]: MuleSoft, "MuleSoft Agent Fabric | Agent Governance and Orchestration". https://www.mulesoft.com/ai/agent-fabric (accessed 2026-12-13)
[^s5]: Salesforce News, "Salesforce Launches MuleSoft Agent Fabric to Orchestrate and Govern Any AI Agent Across the Agentic Enterprise". https://www.salesforce.com/news/stories/mulesoft-agent-fabric-announcement/?blaid=7921331 (accessed 2026-12-13)
