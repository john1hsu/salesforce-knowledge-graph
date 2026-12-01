---
id: kt:runtime-manager-agent
type: Tool
title: Runtime Manager Agent
aliases: [Mule agent, Mule Runtime Manager agent, amc_setup agent]
domain: integration
summary: >-
  A plugin installed inside a customer-hosted Mule runtime that connects it to Anypoint Runtime Manager, letting
  the cloud (or Private Cloud Edition) console register the server and deploy, control and monitor its applications.
release: "Winter '27"
status: current
broader: [kt:anypoint-runtime-manager]
related: [kt:mulesoft-anypoint-platform, kt:runtime-fabric, kt:cloudhub-2, kt:anypoint-monitoring]
relations:
  - {predicate: partOf, object: kt:mule-runtime-engine}
  - {predicate: consumedBy, object: kt:anypoint-runtime-manager}
  - {predicate: contrastsWith, object: kt:runtime-fabric}
  - {predicate: integratesWith, object: kt:anypoint-monitoring}
sources:
  - id: s1
    title: "Runtime Manager Agent"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-manager/runtime-manager-agent
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "Runtime Manager Agent Architecture"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-manager/runtime-manager-agent-architecture
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Install or Update the Runtime Manager Agent"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-manager/installing-and-configuring-runtime-manager-agent
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Hybrid Standalone Runtimes Overview"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/hybrid-standalone/
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "Creating Servers"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/hybrid-standalone/creating-servers
    type: official-docs
    accessed: 2026-12-01
  - id: s6
    title: "Explore Deployment Models for Mule Applications Effectively"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/learn-deployment-models-for-mule-applications
    type: official-learning
    accessed: 2026-12-01
created: 2026-12-01
---

# Runtime Manager Agent

The Runtime Manager agent is a plugin for the Mule runtime that lets Anypoint Runtime Manager, either the cloud console or Anypoint Platform Private Cloud Edition, communicate with Mule instances that customers run themselves. Through it, Runtime Manager can list, deploy, undeploy, start and stop applications, check their status, manage domains, and publish runtime metrics to external analytics tools. It works only with Enterprise Edition Mule, not the community edition, and requires a current enterprise license.[^s1]

The agent is what makes the **Hybrid Standalone** deployment model possible: runtimes hosted on a physical server, a virtual machine or a public cloud such as AWS or Azure, registered with Runtime Manager and then deployed to from the console, the API or the Maven plugin.[^s4]

## How it works

Architecturally, the agent exposes the Mule Java API as a service. Its documentation describes four building blocks: Mule services that act on the runtime without knowing how they are reached; transports that handle protocol, keep-alive and security; external message handlers that publish a web-service API and call one or more services; and internal message handlers that run on each Mule notification. Messages can be synchronous, asynchronous or pushed (for example, JMX metrics).[^s2]

Two transports are supported. With **WebSockets**, the agent opens an outbound HTTPS connection and upgrades it to a secure, full-duplex WebSocket, buffering statistics while the link is down and reconnecting automatically. With **REST**, a client connects directly to the agent, securely or not.[^s1] Over WebSockets, the agent must first send a handshake carrying its version, the Mule version and a unique ID; the console replies with HTTP 200 if the runtime is authorized or 401 if not, and other messages are ignored until the handshake is accepted.[^s2] Configuration is read at startup from `mule-agent.yml` in the runtime's `conf` folder.[^s2]

## Registering a server

In Runtime Manager you add a server, give it a name that is unique within the environment (up to 60 characters), and copy the generated `amc_setup` command. That command embeds a registration token tied to the organization and environment; you run it from `$MULE_HOME/bin`, after which the server appears with status *Created*. If Mule was running, restart it so the agent reconnects.[^s5] Key `amc_setup` options include:[^s3]

- `-H` registers with the cloud console using a token and server name; `-R` selects the region (`prod`, `eu1` or `us_gov`).[^s3]
- `-P` sets an outbound proxy; `-E` encrypts stored passwords; `--fips` enables FIPS 140-2 mode for Mule 4 on Unix-like systems.[^s3]
- `-U` updates an existing agent while keeping `mule-agent.yml`, archiving the previous plugin so it can be rolled back.[^s3]
- `-I` and `-S` configure unencrypted or TLS REST transport for an on-premises console; they cannot be combined with the Private Cloud Edition parameters.[^s3]

## Limits and gotchas

- **Version pairing matters.** MuleSoft publishes a minimum agent version for each Mule release, for example agent 2.6.0 or later for Mule 4.6.0 (Java 8, 11 or 17); older agents can cause incompatibilities.[^s3]
- **One registration per runtime.** Don't register a runtime twice, with more than one business group or environment, or with both MMC and Runtime Manager.[^s3]
- **No separate JVM.** The agent runs inside the Mule runtime and cannot run in its own JVM.[^s3]
- **Moving a server between consoles** means deleting it in the old Runtime Manager and removing the agent's YAML and keystore files from `conf` before re-registering.[^s5]
- **Updating the agent** also means uninstalling and reinstalling the Anypoint Monitoring agent.[^s3]

## When to use it (and when not)

You need the agent only for customer-hosted, standalone Mule runtimes. In MuleSoft-hosted CloudHub and CloudHub 2.0, MuleSoft runs and patches the infrastructure; Runtime Fabric is the containerized customer-managed option for teams with strict security, data-residency or network constraints.[^s6] Choose Hybrid Standalone with the agent when apps must run on existing servers or VMs you control, and plan for owning agent upgrades, certificates and proxies yourself.[^s4][^s3]

## Connections

The agent is part of the `kt:mule-runtime-engine` and is the channel through which `kt:anypoint-runtime-manager` manages hybrid servers, server groups and clusters, all within the `kt:mulesoft-anypoint-platform`.[^s1][^s4][^s5] It contrasts with `kt:runtime-fabric` and `kt:cloudhub-2`, where the runtime is managed without a per-server agent registration.[^s6] Updating it is coordinated with the `kt:anypoint-monitoring` agent installed on the same runtime.[^s3]

## Sources
[^s1]: MuleSoft (Salesforce), "Runtime Manager Agent". https://docs.mulesoft.com/runtime-manager/runtime-manager-agent (accessed 2026-12-01)
[^s2]: MuleSoft (Salesforce), "Runtime Manager Agent Architecture". https://docs.mulesoft.com/runtime-manager/runtime-manager-agent-architecture (accessed 2026-12-01)
[^s3]: MuleSoft (Salesforce), "Install or Update the Runtime Manager Agent". https://docs.mulesoft.com/runtime-manager/installing-and-configuring-runtime-manager-agent (accessed 2026-12-01)
[^s4]: MuleSoft (Salesforce), "Hybrid Standalone Runtimes Overview". https://docs.mulesoft.com/hybrid-standalone/ (accessed 2026-12-01)
[^s5]: MuleSoft (Salesforce), "Creating Servers". https://docs.mulesoft.com/hybrid-standalone/creating-servers (accessed 2026-12-01)
[^s6]: Trailhead, "Explore Deployment Models for Mule Applications Effectively". https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/learn-deployment-models-for-mule-applications (accessed 2026-12-01)
