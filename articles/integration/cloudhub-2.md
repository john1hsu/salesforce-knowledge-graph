---
id: kt:cloudhub-2
type: Product
title: CloudHub 2.0
aliases: [MuleSoft CloudHub 2.0, CH2, Anypoint CloudHub 2.0]
domain: integration
summary: >-
  MuleSoft's fully managed, container-based iPaaS runtime plane, in which each Mule application runs as one or more
  isolated replicas in shared spaces or in private spaces with their own network, firewall rules and TLS contexts.
release: "Winter '27"
status: current
exam_checked: 2026-12-30
broader: [kt:mulesoft-anypoint-platform]
related: [kt:anypoint-runtime-manager, kt:runtime-fabric, kt:anypoint-monitoring, kt:mule-runtime-engine]
relations:
  - {predicate: partOf, object: kt:mulesoft-anypoint-platform}
  - {predicate: configuredVia, object: kt:anypoint-runtime-manager}
  - {predicate: dependsOn, object: kt:mule-runtime-engine}
  - {predicate: alternativeTo, object: kt:runtime-fabric}
  - {predicate: contrastsWith, object: kt:cloudhub}
sources:
  - id: s1
    title: "CloudHub 2.0 Overview"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub-2/
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "CloudHub 2.0 Architecture"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub-2/ch2-architecture
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Limits in CloudHub 2.0"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub-2/ch2-limits
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "CloudHub 2.0 for CloudHub 1.0 Users"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub-2/ch2-comparison
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Private Spaces"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub-2/ps-about
    type: official-docs
    accessed: 2026-11-30
  - id: s6
    title: "Clustering (CloudHub 2.0)"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub-2/ch2-clustering
    type: official-docs
    accessed: 2026-11-30
  - id: s7
    title: "Learn Deployment Models for Mule Applications (Anypoint Platform Deployment and Management of APIs)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/learn-deployment-models-for-mule-applications
    type: official-learning
    accessed: 2026-11-30
created: 2026-11-30
---

# CloudHub 2.0

CloudHub 2.0 is MuleSoft's fully managed, containerized integration platform as a service: you deploy APIs and integrations to it as lightweight containers, and MuleSoft runs the infrastructure. It is available in every MuleSoft region, scales infrastructure and built-in services dynamically, encrypts certificates, passwords and sensitive configuration at rest and in transit, and isolates each Mule instance and service in its own container.[^s1] Trailhead positions it as the next-generation, container-based successor to the original CloudHub, aimed at teams that need high availability, regional control or fine-grained resource sizing while staying fully managed.[^s7]

## How it works

You deploy and operate CloudHub 2.0 apps through Anypoint Runtime Manager, alongside platform services such as Anypoint Monitoring, alerting, logging and load balancing.[^s2] The unit of execution is the **replica**: a dedicated Mule runtime instance in its own container, deployed and monitored independently in a specific region. CloudHub 2.0 watches replicas and restarts apps automatically when needed.[^s2] Replica sizes run from 0.1 vCore (1.4 GB memory, 480 MB heap) to 4 vCores (15 GB memory, 7.5 GB heap). Replicas under 1 vCore get limited CPU and I/O and may burst briefly, but bursting is not guaranteed. Only running apps consume vCores.[^s2]

Apps deploy into one of two kinds of space:

- **Shared spaces**: multitenant capacity in shared global regions in North America, South America, the EU and Asia-Pacific, which needs no setup.[^s2][^s4]
- **Private spaces**: virtual, isolated areas that each define a private network, an Anypoint VPN or transit gateway link to your network, TLS contexts, firewall rules, allowed environments and business groups, and a log destination.[^s5]

In a private space all inbound traffic is blocked until firewall rules open it, and the space load-balances inbound requests across an app's replicas.[^s5] The region you choose sets the app's domain and is not the same as the control plane: deploying to a Canadian region from the US control plane does not make the app Canada Cloud, and moving regions means redeploying.[^s2]

Mule clustering is set per app and needs at least two replicas. Clustered replicas share data through a distributed in-memory grid, and schedulers run only on the primary replica. You can deploy up to 8 replicas, or up to 16 with the Anypoint Integration Advanced package or a Platinum or Titanium subscription.[^s6]

## Limits and gotchas

The CloudHub 2.0 limits page (checked for Winter '27) gives 100 private spaces per organization, 150 environments per business group, 10 VPNs and 50 custom TLS contexts per private space, 300 inbound and 300 outbound firewall rules, a 350 MB application size, 300 application properties, a 1 GB maximum HTTP request, and a 300-second read-request timeout. In private spaces the read-response timeout can be raised to 3600 seconds.[^s3] A private space also allows at most 95 route table entries, whatever its connections.[^s5]

Behaviour differs from CloudHub 1.0 in ways that break naive lifts:

- Only Mule 4.3.0 and later run. Persistent VM queues are not supported, so use Anypoint MQ instead.[^s4]
- Inbound protocols are limited to HTTP, HTTPS and TCP. TLS 1.0, custom JVM truststores, JVM parameter overrides and the CloudHub Connector are not supported.[^s4]
- Local disk is cleared when an app restarts or redeploys, so persistent object stores need Object Store v2. With clustering on, all object store traffic goes to Object Store v2, which can create metered usage.[^s6]
- Secure properties sit in encrypted vaults and cannot be read back, only overwritten. The shutdown grace period is 5 minutes instead of 2.[^s4]

## When to use it (and when not)

Choose CloudHub 2.0 when you want MuleSoft to run the infrastructure but need more scaling and resilience than classic CloudHub. Choose Runtime Fabric when you need full control over where apps run, including on premises or in your own cloud, for strict security, data residency or complex network topologies.[^s7] Classic CloudHub remains widely used and supported, so moving to 2.0 is a planned migration. Private spaces replace CloudHub 1.0 VPCs, transit gateway attachments replace VPC peering and Direct Connect, and you cannot build a VPN between a 1.0 VPC and a 2.0 private space.[^s4]

## Connections

CloudHub 2.0 is part of the `kt:mulesoft-anypoint-platform` and executes apps on the `kt:mule-runtime-engine` (4.3.0 or later).[^s4] It is configured and operated through `kt:anypoint-runtime-manager` and observed with `kt:anypoint-monitoring`, both listed among its platform services.[^s2] It is the managed alternative to customer-hosted `kt:runtime-fabric`, and it contrasts with the original VM-based CloudHub (`kt:cloudhub`), whose workers, VPCs and persistent queues map to replicas, private spaces and Anypoint MQ.[^s7][^s4]

## Sources
[^s1]: MuleSoft (Salesforce), "CloudHub 2.0 Overview". https://docs.mulesoft.com/cloudhub-2/ (accessed 2026-11-30)
[^s2]: MuleSoft (Salesforce), "CloudHub 2.0 Architecture". https://docs.mulesoft.com/cloudhub-2/ch2-architecture (accessed 2026-11-30)
[^s3]: MuleSoft (Salesforce), "Limits in CloudHub 2.0". https://docs.mulesoft.com/cloudhub-2/ch2-limits (accessed 2026-11-30)
[^s4]: MuleSoft (Salesforce), "CloudHub 2.0 for CloudHub 1.0 Users". https://docs.mulesoft.com/cloudhub-2/ch2-comparison (accessed 2026-11-30)
[^s5]: MuleSoft (Salesforce), "Private Spaces". https://docs.mulesoft.com/cloudhub-2/ps-about (accessed 2026-11-30)
[^s6]: MuleSoft (Salesforce), "Clustering". https://docs.mulesoft.com/cloudhub-2/ch2-clustering (accessed 2026-11-30)
[^s7]: Trailhead, "Learn Deployment Models for Mule Applications". https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-deployment-and-management-of-apis/learn-deployment-models-for-mule-applications (accessed 2026-11-30)
