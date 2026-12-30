---
id: kt:runtime-fabric
type: Product
title: Anypoint Runtime Fabric
aliases: [Runtime Fabric, RTF, MuleSoft Runtime Fabric]
domain: integration
summary: >-
  MuleSoft's customer-managed runtime plane that deploys Mule applications and API proxies onto a Kubernetes cluster the
  customer owns, while Anypoint Platform's cloud control plane manages them through an in-cluster agent.
release: "Winter '27"
status: current
exam_checked: 2026-12-30
broader: [kt:mulesoft-anypoint-platform]
related: [kt:cloudhub-2, kt:anypoint-runtime-manager, kt:anypoint-monitoring, kt:data-residency, kt:kubernetes]
relations:
  - {predicate: partOf, object: kt:mulesoft-anypoint-platform}
  - {predicate: configuredVia, object: kt:anypoint-runtime-manager}
  - {predicate: dependsOn, object: kt:mule-runtime-engine}
  - {predicate: dependsOn, object: kt:mutual-tls-authentication}
  - {predicate: alternativeTo, object: kt:cloudhub-2}
sources:
  - id: s1
    title: "Anypoint Runtime Fabric Overview"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-fabric/latest/
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Installing Runtime Fabric Using RTFCTL"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-fabric/latest/install-self-managed
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Anypoint Runtime Fabric Security Architecture"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-fabric/latest/security-architecture
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Deployment Options"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-manager/deployment-strategies
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Learn Deployment Models for Mule Applications (Anypoint Platform Deployment and Management of APIs)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/learn-deployment-models-for-mule-applications
    type: official-learning
    accessed: 2026-11-30
created: 2026-11-30
---

# Anypoint Runtime Fabric

Anypoint Runtime Fabric (RTF) is the MuleSoft deployment option for teams that want to run Mule applications and API proxies on infrastructure they own. It deploys workloads onto a Kubernetes cluster that the customer creates, configures and manages, giving each application its own Mule runtime server and supporting horizontal scaling across replicas with automated fail-over.[^s1] Trailhead positions it as the customer-managed counterpart to the fully managed CloudHub options, aimed at enterprises with strict security requirements, regional data regulations or complex network topologies, and usable in cloud, on-premises and hybrid environments.[^s5]

## How it works

Runtime Fabric splits responsibilities along the control-plane/runtime-plane line. Applications run inside the customer's cluster, while management happens centrally from Anypoint Platform's cloud services, such as Runtime Manager, API Manager, Anypoint Monitoring and Access Management. Application data flows stay inside the installation; only limited metadata travels to the cloud.[^s3]

The bridge between the two is the **RTF agent**, a pod running in the cluster. It opens an mTLS connection to the control plane that the agent itself initiates, and it translates deployment requests into Kubernetes resources such as deployments, pods, ReplicaSets and ingress objects.[^s1][^s3] During activation, the customer presents an activation token; the agent stores its certificate and registry credentials as Kubernetes Secrets and later renews the certificate through the existing tunnel.[^s3] Other in-cluster components include a cluster IP service for Mule peer discovery, a resource cache for application dependencies, and an optional Persistence Gateway that backs Object Store v2 when configured.[^s1]

Each application deploys into a namespace derived from its Anypoint environment: the agent looks for a namespace labelled with the environment ID, then one named after it, and creates one if neither exists.[^s1] Because a separate Mule runtime runs per application, several Mule runtime versions can share the same cluster resources.[^s1]

## Installation and supported platforms

The documented flow is to create the Runtime Fabric in Runtime Manager, which generates activation data, then download the `rtfctl` command-line tool and run its validate and install commands against the cluster. The fabric should then show as Active in Runtime Manager.[^s2] The install page notes that `rtfctl` always installs the latest agent version and recommends Helm for larger deployments.[^s2] The overview lists managed Kubernetes services (EKS, AKS, GKE, OKE and others), Red Hat OpenShift variants and bare-metal distributions such as EKS Anywhere and RKE2; all nodes must run Linux.[^s1]

## Limits and gotchas

- **Shared responsibility is real.** MuleSoft ships the agent and Mule runtime, but the customer runs the cluster, ingress controller, external load balancing, log forwarding, monitoring, network ports, NAT gateways and proxies.[^s1]
- **Not every Anypoint feature is available.** The overview's feature table marks Anypoint Security Edge and Anypoint Security Tokenization as not supported.[^s1]
- **High availability needs replicas.** Automatic fail-over only gives HA when an application runs two or more replicas.[^s4]
- **Agent outages don't stop traffic.** If the agent stops or loses connectivity, Mule apps and API gateways keep running, though management actions wait until it reconnects.[^s3]
- **Hardened containers.** No containers run as root, and application containers get no Kubernetes service account.[^s3]

## When to use it (and when not)

Choose Runtime Fabric when data residency, network placement or existing Kubernetes investment requires that integrations run in your own environment, while still keeping central governance in Anypoint Platform.[^s5] Choose CloudHub 2.0 when you would rather not operate infrastructure: Trailhead contrasts the two as fully managed versus customer-managed container platforms.[^s5] Both support horizontal scaling across replicas, so the decision is mostly about operational ownership, not runtime capability.[^s1][^s4]

## Connections

Runtime Fabric is part of the `kt:mulesoft-anypoint-platform` and is configured via `kt:anypoint-runtime-manager`, where fabrics are created and applications deployed.[^s2] It depends on the `kt:mule-runtime-engine`, which runs once per application, and on `kt:mutual-tls-authentication` for the agent's link to the control plane.[^s1][^s3] It is the customer-managed alternative to `kt:cloudhub-2`, and it is typically chosen to satisfy `kt:data-residency` constraints.[^s5] It reports into `kt:anypoint-monitoring` and runs on `kt:kubernetes`, which the customer supplies and operates.[^s1][^s3]

## Sources

[^s1]: MuleSoft, "Anypoint Runtime Fabric Overview". https://docs.mulesoft.com/runtime-fabric/latest/ (accessed 2026-11-30)
[^s2]: MuleSoft, "Installing Runtime Fabric Using RTFCTL". https://docs.mulesoft.com/runtime-fabric/latest/install-self-managed (accessed 2026-11-30)
[^s3]: MuleSoft, "Anypoint Runtime Fabric Security Architecture". https://docs.mulesoft.com/runtime-fabric/latest/security-architecture (accessed 2026-11-30)
[^s4]: MuleSoft, "Deployment Options". https://docs.mulesoft.com/runtime-manager/deployment-strategies (accessed 2026-11-30)
[^s5]: Trailhead, "Learn Deployment Models for Mule Applications". https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/learn-deployment-models-for-mule-applications (accessed 2026-11-30)
