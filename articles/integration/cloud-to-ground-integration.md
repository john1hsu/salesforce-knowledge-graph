---
id: kt:cloud-to-ground-integration
type: Pattern
title: Cloud-to-Ground Integration
aliases: [cloud to ground, ground-to-cloud integration, on-premises integration with Salesforce, hybrid cloud integration, integrating Salesforce with systems behind a firewall]
domain: integration
summary: >-
  The set of network and middleware patterns for connecting Salesforce, a public multitenant cloud, with systems that
  run on premises behind a corporate firewall, covering both Salesforce-originated (cloud-to-ground) and
  on-premises-originated (ground-to-cloud) traffic.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns]
related: [kt:middleware-selection, kt:remote-call-in, kt:named-credentials, kt:salesforce-connect, kt:hyperforce, kt:runtime-fabric]
relations:
  - {predicate: dependsOn, object: kt:mutual-tls-authentication}
  - {predicate: alternativeTo, object: kt:salesforce-private-connect}
  - {predicate: integratesWith, object: kt:aws-direct-connect}
  - {predicate: integratesWith, object: kt:runtime-manager-agent}
sources:
  - id: s1
    title: "Integration Architecture for the Salesforce Platform"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/developer-relations/2014/11/salesforce-integration-architecture
    type: official-blog
    accessed: 2026-12-24
  - id: s2
    title: "Salesforce Core Services - IP Addresses and Domains to Allow"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000003652
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Discover Private Connect with AWS (Private Connect with AWS Integration)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/discover-private-connect-with-aws
    type: official-learning
    accessed: 2026-12-24
  - id: s4
    title: "Establish private connectivity between Salesforce and your on-premises network using AWS Direct Connect"
    publisher: Amazon Web Services (Networking & Content Delivery Blog)
    url: https://aws.amazon.com/blogs/networking-and-content-delivery/establish-private-connectivity-between-salesforce-and-your-on-premises-network-using-aws-direct-connect
    type: partner
    accessed: 2026-12-24
  - id: s5
    title: "Deployment Options"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/runtime-manager/deployment-strategies
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "Runtime Manager Agent"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/runtime-manager/runtime-manager-agent
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Cloud-to-Ground Integration

Cloud-to-ground integration is the problem of connecting Salesforce, which runs in Salesforce's (or, on Hyperforce, a public cloud provider's) data centers, with systems that live on premises behind a corporate firewall: ERPs, mainframes, databases and internal services. Architects split it by who opens the connection. In **cloud-to-ground** flows Salesforce initiates the call (an Apex callout, an outbound message, a Salesforce Connect query); in **ground-to-cloud** flows an on-premises system calls Salesforce's APIs. The direction in which a connection is established, not the direction data moves, is what decides which firewall rules are needed.[^s1]

## How it works

**Salesforce-initiated traffic.** Opening the corporate firewall to inbound web traffic is a serious security risk, so the classic design terminates Salesforce's calls in a DMZ: a firewall, services gateway appliance or reverse proxy that authenticates the caller and relays the request to an ESB or service layer on the trusted network.[^s1] The DMZ endpoint can authenticate Salesforce with allowlisted IP addresses, two-way (mutual) SSL or basic HTTP credentials.[^s1] The same applies to on-demand reads such as Salesforce Connect external objects, which fetch data from the external system through web-service callouts each time it is viewed.[^s1]

**On-premises-initiated traffic.** Calls into Salesforce face no inbound firewall problem on the corporate side, but the blog recommends routing them through centralized middleware rather than letting each internal application call Salesforce directly, because one controlled integration tier is much easier to secure and govern.[^s1]

**Hybrid middleware.** MuleSoft supports this by letting the Mule runtime run inside the customer's own network while being managed from Anypoint Platform. Its hybrid option requires the customer to supply the hosting infrastructure, and Runtime Fabric runs on customer-managed AWS, Azure, virtual-machine or bare-metal infrastructure.[^s5] The Runtime Manager agent connects such a runtime to Anypoint by first making an outbound HTTPS connection that becomes a WebSocket, so management does not need an inbound firewall opening; its optional REST transport, by contrast, accepts inbound connections.[^s6]

## Network choices and gotchas

- **IP allowlisting is discouraged.** Salesforce says allowing designated IPs is not its recommended method, does not offer static IPs per instance, and for Hyperforce strongly recommends mutual TLS instead.[^s2]
- **If you must allowlist, allow everything and keep it current.** Salesforce's best practice is to allow its entire set of IP ranges, warns the addresses are likely to change, and publishes Hyperforce ranges in a machine-readable JSON file.[^s2]
- **Private routing is AWS-centric.** Private Connect gives an org a privately routed, bidirectional path to APIs in AWS regions instead of the public internet.[^s3]
- **Reaching on premises privately takes extra plumbing.** One documented design combines AWS Direct Connect, Transit Gateway and Private Connect, routing outbound Salesforce calls to an internal load balancer that targets on-premises addresses.[^s4]
- **Private paths cover data, not users.** That Direct Connect design needs a Private Connect license, a connection in each direction, My Domain and a Hyperforce org, and it carries API traffic only, not access to the Salesforce UI.[^s4]

## When to use which approach

Use a DMZ reverse proxy or API gateway with mutual TLS when a few Salesforce callouts must reach internal services and public-internet transport is acceptable.[^s1][^s2] Put a hybrid MuleSoft runtime or Runtime Fabric on premises when many systems are involved, when protocols need translation, or when the integration logic itself must stay inside the trust boundary.[^s5] Choose Private Connect, optionally extended over Direct Connect, when regulation requires API traffic to avoid the public internet entirely.[^s3][^s4]

## Connections

Cloud-to-ground integration is a specialization of the broader `kt:integration-patterns`: it adds network placement to the usual choice of request-reply or fire-and-forget, and ground-to-cloud calls follow `kt:remote-call-in`.[^s1] It depends on `kt:mutual-tls-authentication`, which Salesforce prefers over IP allowlisting, and is shaped by `kt:hyperforce`, whose changing IP ranges make static rules brittle.[^s2] `kt:salesforce-private-connect` is the private-network alternative to internet transport, and `kt:aws-direct-connect` extends it to an on-premises network.[^s3][^s4] On the middleware side, `kt:runtime-fabric` and the `kt:runtime-manager-agent` are how MuleSoft places integration runtimes on the ground while keeping central management, a factor in `kt:middleware-selection`.[^s5][^s6] Salesforce-side callouts typically use `kt:named-credentials`, and on-demand reads use `kt:salesforce-connect`.[^s1]

## Sources

[^s1]: Salesforce Developers Blog, "Integration Architecture for the Salesforce Platform". https://developer.salesforce.com/blogs/developer-relations/2014/11/salesforce-integration-architecture (accessed 2026-12-24)
[^s2]: Salesforce Help, "Salesforce Core Services - IP Addresses and Domains to Allow". https://help.salesforce.com/HTViewSolution?id=000003652 (accessed 2026-12-24)
[^s3]: Trailhead, "Discover Private Connect with AWS". https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/discover-private-connect-with-aws (accessed 2026-12-24)
[^s4]: Amazon Web Services, "Establish private connectivity between Salesforce and your on-premises network using AWS Direct Connect". https://aws.amazon.com/blogs/networking-and-content-delivery/establish-private-connectivity-between-salesforce-and-your-on-premises-network-using-aws-direct-connect (accessed 2026-12-24)
[^s5]: MuleSoft Documentation, "Deployment Options". https://docs.mulesoft.com/runtime-manager/deployment-strategies (accessed 2026-12-24)
[^s6]: MuleSoft Documentation, "Runtime Manager Agent". https://docs.mulesoft.com/runtime-manager/runtime-manager-agent (accessed 2026-12-24)
