---
id: kt:omni-gateway
type: Product
title: Omni Gateway
aliases: [MuleSoft Omni Gateway, Flex Gateway, Anypoint Flex Gateway, Managed Omni Gateway]
domain: integration
summary: >-
  MuleSoft's Envoy-based, lightweight API gateway, formerly called Flex Gateway, that secures and manages Mule and
  non-Mule APIs (including MCP and A2A agent traffic) anywhere, either managed on CloudHub 2.0 or Runtime Fabric or
  self-managed on Linux, Docker and Kubernetes, in Connected or Local Mode.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:api-led-connectivity, kt:integration-security, kt:agent-to-agent-protocol, kt:anypoint-monitoring]
relations:
  - {predicate: partOf, object: kt:mulesoft-anypoint-platform}
  - {predicate: configuredVia, object: kt:anypoint-api-manager}
  - {predicate: integratesWith, object: kt:anypoint-runtime-manager}
  - {predicate: integratesWith, object: kt:kubernetes}
  - {predicate: consumedBy, object: kt:mulesoft-agent-fabric}
  - {predicate: alternativeTo, object: kt:anypoint-mule-gateway}
sources:
  - id: s1
    title: "Omni Gateway Overview"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/gateway/latest/
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Omni Gateway Deployment Models"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/gateway/latest/gateway-architecture-basic-deployments
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Anypoint Platform Gateways Overview"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/policies/policies-availability-by-gateway
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# Omni Gateway

**Omni Gateway** is the MuleSoft API gateway built on the Envoy proxy. It was previously named **Flex Gateway**, and older docs, URLs and blog posts still use that name. MuleSoft describes it as an ultrafast, lightweight gateway that can manage and secure APIs running anywhere, whether or not they are built on Mule.[^s1] It is one of the two gateways in Anypoint Platform. The other, Mule Gateway, is embedded in the Mule runtime and protects a single Mule API.[^s3]

## How it works

Omni Gateway splits into a MuleSoft-hosted control plane and a runtime that handles traffic. The runtime talks to the control plane over mTLS and HTTPS.[^s1] It can front HTTP, WebSocket, SOAP, gRPC, GraphQL and OpenAPI 3 instances, and it also understands the Model Context Protocol (MCP) and the Agent2Agent (A2A) protocol, so the same gateway can govern AI agent and tool traffic.[^s1]

There are two ways to run it:[^s1]

- **Managed Omni Gateway** is hosted by MuleSoft on CloudHub 2.0 or Runtime Fabric and deployed through Runtime Manager, with high availability, autoscaling and automatic patching.[^s1]
- **Self-managed** gateways run on infrastructure you operate: Linux packages, Docker (standalone or as a sidecar), Kubernetes, OpenShift on IBM Power, or Heroku.[^s1]

Self-managed gateways also run in one of two modes. In **Connected Mode**, the gateway is fully attached to the control plane: API Manager handles API lifecycle and policies, and Runtime Manager handles deployment. In **Local Mode**, the gateway is mostly disconnected. It reads policies and routes from declarative configuration files stored locally and contacts Anypoint only to register and report usage metrics. MuleSoft positions Local Mode for CI/CD pipelines.[^s1]

## Deployment models

The docs describe four topologies, available in both modes:[^s2]

- **Standalone**: a single gateway in front of APIs.[^s2]
- **Ingress**: the most common model, usually placed behind a load balancer to protect inbound traffic.[^s2]
- **Egress**: the gateway governs calls that leave your network, such as calls to third-party APIs.[^s2]
- **Sidecar**: one gateway replica sits beside each protected service, so each new service adds a replica.[^s2]

Routing can come from the control plane (Connected Mode only), from Kubernetes custom resources such as APIinstance and PolicyBinding, or from a standard Kubernetes Ingress resource. In that last case, used only in Local Mode on Kubernetes, the gateway acts as an Ingress controller.[^s2]

## Limits and gotchas

- MuleSoft states that one Omni Gateway can support up to 1,000 backend APIs.[^s1]
- WebSocket API instances do not support SLA tiers.[^s1]
- Policies are not portable between gateways. Omni Gateway custom policies use Envoy's Rust WebAssembly SDK, while Mule Gateway policies use Java and Mule DSL.[^s3]
- Policy availability varies by deployment. For example, the A2A policies and the Amazon Bedrock Guardrails policy are available on Managed and Connected Mode Omni Gateway but not in Local Mode or on Mule Gateway.[^s3]
- Self-managed gateways ship with Fluent Bit for log forwarding. An external Redis is optional and supports distributed rate limiting and caching across replicas.[^s1]

## When to use it (and when not)

Choose Omni Gateway when you need to protect non-Mule services, run a small-footprint gateway close to workloads in Kubernetes, manage gateways declaratively from a pipeline (Local Mode), or apply agent-era policies to MCP and A2A traffic.[^s1][^s3] Mule Gateway remains a fit when the API is itself a Mule application. It supports API Autodiscovery and some policies that Omni Gateway lacks, such as tokenization and Mule OAuth enforcement, but it runs in Connected Mode only.[^s3]

## Connections

Omni Gateway is part of the MuleSoft Anypoint Platform (`kt:mulesoft-anypoint-platform`). In Connected Mode it is configured through Anypoint API Manager (`kt:anypoint-api-manager`) and deployed through Anypoint Runtime Manager (`kt:anypoint-runtime-manager`). Its managed form runs on CloudHub 2.0 and Runtime Fabric.[^s1] It integrates natively with Kubernetes (`kt:kubernetes`) as an Ingress controller or through custom resources.[^s2] Its MCP and A2A policies make it the enforcement point that MuleSoft Agent Fabric (`kt:mulesoft-agent-fabric`) relies on to govern agents (`kt:agent-to-agent-protocol`), and its traffic feeds Anypoint Monitoring (`kt:anypoint-monitoring`).[^s1][^s3] Its alternative inside Anypoint is Mule Gateway (`kt:anypoint-mule-gateway`).[^s3] As the policy layer for experience, process and system APIs, it supports API-led connectivity (`kt:api-led-connectivity`) and broader integration security (`kt:integration-security`).[^s3]

## Sources

[^s1]: MuleSoft Documentation (Salesforce), "Omni Gateway Overview". https://docs.mulesoft.com/gateway/latest/ (accessed 2026-12-15)
[^s2]: MuleSoft Documentation (Salesforce), "Omni Gateway Deployment Models". https://docs.mulesoft.com/gateway/latest/gateway-architecture-basic-deployments (accessed 2026-12-15)
[^s3]: MuleSoft Documentation (Salesforce), "Anypoint Platform Gateways Overview". https://docs.mulesoft.com/policies/policies-availability-by-gateway (accessed 2026-12-15)
