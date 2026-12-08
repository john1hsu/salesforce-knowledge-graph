---
id: kt:aws-direct-connect
type: Product
title: AWS Direct Connect
aliases: [Direct Connect, Amazon Direct Connect, AWS DX]
domain: integration
summary: >-
  Amazon Web Services' dedicated private network link from a customer's data center to an AWS Direct Connect
  location; in Salesforce integrations it carries on-premises traffic into the customer's VPC, where AWS PrivateLink
  and Salesforce Private Connect take it the rest of the way to the org without crossing the public internet.
release: "Winter '27"
status: current
broader: [kt:cloud-computing, kt:integration-security]
related: [kt:amazon-route-53, kt:my-domain]
relations:
  - {predicate: integratesWith, object: kt:salesforce-private-connect}
  - {predicate: alternativeTo, object: kt:aws-privatelink}
sources:
  - id: s1
    title: "What is Direct Connect? (AWS Direct Connect User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html
    type: partner
    accessed: 2026-12-08
  - id: s2
    title: "Direct Connect dedicated and hosted connections (AWS Direct Connect User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithConnections.html
    type: partner
    accessed: 2026-12-08
  - id: s3
    title: "AWS Direct Connect (Amazon Virtual Private Cloud Connectivity Options whitepaper)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect.html
    type: partner
    accessed: 2026-12-08
  - id: s4
    title: "Establish private connectivity between Salesforce and your on-premises network using AWS Direct Connect"
    publisher: AWS Networking & Content Delivery Blog
    url: https://aws.amazon.com/blogs/networking-and-content-delivery/establish-private-connectivity-between-salesforce-and-your-on-premises-network-using-aws-direct-connect
    type: partner
    accessed: 2026-12-08
  - id: s5
    title: "Discover Private Connect with AWS (Private Connect for AWS)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/discover-private-connect-with-aws
    type: official-learning
    accessed: 2026-12-08
  - id: s6
    title: "Differentiate Between Inbound and Outbound Connections (Private Connect for AWS)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/differentiate-between-inbound-and-outbound-connections
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# AWS Direct Connect

AWS Direct Connect is Amazon Web Services' service for linking a customer's own network to AWS over a standard Ethernet fiber cable that terminates at a Direct Connect location, a router in a colocation facility.[^s1] Over that link the customer creates virtual interfaces to public AWS services or into Amazon VPCs, so the traffic path avoids internet service providers.[^s1] Direct Connect is not a Salesforce product. Salesforce architects meet it when an on-premises system must exchange API traffic with an org privately: Salesforce Private Connect links Salesforce and AWS regions, and Direct Connect bridges the remaining gap between the customer's data center and its VPC.[^s4][^s5]

## How it works

A **connection** is the physical port. A **dedicated connection** belongs to a single customer and is requested through the console, CLI or API; a **hosted connection** is provisioned for the customer by an AWS Direct Connect Partner.[^s2] Dedicated connections run at 1, 10 or 100 Gbps, while hosted connections range from 50 Mbps to 10 Gbps.[^s3] Several dedicated ports can be bundled in a link aggregation group: up to four 1 or 10 Gbps connections, or up to two 100 Gbps connections.[^s3]

Traffic is carried by **virtual interfaces (VIFs)**, which come in three types.[^s1]

- **Private VIF**: reaches a VPC on private IP addresses, either one VPC or, through a Direct Connect gateway, several across accounts and Regions.[^s1]
- **Public VIF**: reaches all AWS public services and public IP addresses.[^s1]
- **Transit VIF**: reaches one or more Transit Gateways attached to Direct Connect gateways.[^s1]

Any AWS Region can be reached from any Direct Connect location except those in China, and VIFs support dual-stack IPv4 and IPv6 BGP sessions.[^s3]

## Role in a Salesforce integration

Private Connect itself is a PrivateLink service: Salesforce runs inbound and outbound transit VPCs in each supported region, and the customer joins its own VPC to them with PrivateLink before creating the matching connection in Salesforce Setup.[^s6] It does not reach on-premises networks directly. AWS's reference design adds Direct Connect on the customer side.[^s4]

- **Inbound** (on-premises to Salesforce): traffic crosses Direct Connect on a private or transit VIF into the customer VPC, where a custom DNS record sends the org's hostname to the PrivateLink endpoint tied to the inbound Private Connect connection.[^s4]
- **Outbound** (Salesforce to on-premises): callouts leave the Salesforce transit VPC, reach the customer's internal Network Load Balancer, and are forwarded to on-premises IPs, with a Transit Gateway routing the return path over Direct Connect.[^s4]

The prerequisites listed are a Private Connect license, My Domain, and a Transit Gateway on the AWS side.[^s4] For the inbound DNS step, Trailhead describes mapping the org's My Domain to the endpoint IP with Amazon Route 53.[^s6]

## Limits and gotchas

- Direct Connect is not encrypted by default. MACsec is offered on dedicated 10 and 100 Gbps connections; at 1 Gbps or below, run a VPN over the link instead.[^s3]
- Salesforce API calls on this path still use TLS, so the payload is encrypted end to end even without MACsec.[^s4]
- A single connection is a single point of failure; AWS recommends extra connections, ideally at two different Direct Connect locations.[^s3]
- The AWS reference design also spreads VPC endpoints across Availability Zones and puts the load balancer in two or more of them.[^s4]
- The hybrid design layers several pieces: a Private Connect license on the Salesforce side, plus the Direct Connect circuit and a Transit Gateway on the AWS side.[^s4]

## When to use it (and when not)

Choose Direct Connect when on-premises systems need predictable, private network paths into AWS, and pair it with Private Connect when those paths must continue to a Salesforce org.[^s4] When the integrating system already runs inside a VPC, PrivateLink-based Private Connect alone keeps the traffic private and no dedicated circuit is needed.[^s5][^s6]

## Connections

AWS Direct Connect sits under `kt:cloud-computing` as an AWS managed network service and under `kt:integration-security` because it keeps integration traffic off the public internet.[^s1][^s4] It **integrates with** `kt:salesforce-private-connect`, extending its private path from the customer VPC back to the data center.[^s4] It is an **alternative to** `kt:aws-privatelink` for private paths: PrivateLink connects VPCs to services, while Direct Connect connects networks outside AWS to VPCs.[^s1][^s6] It is **related** to `kt:amazon-route-53`, whose records point the org's hostname at the endpoint;[^s6] to `kt:my-domain`, a prerequisite for the private path;[^s4] and to `kt:mutual-tls-authentication`, as the API-layer protection that still applies over the private link.[^s4]

## Sources
[^s1]: Amazon Web Services, "What is Direct Connect?". https://docs.aws.amazon.com/directconnect/latest/UserGuide/Welcome.html (accessed 2026-12-08)
[^s2]: Amazon Web Services, "Direct Connect dedicated and hosted connections". https://docs.aws.amazon.com/directconnect/latest/UserGuide/WorkingWithConnections.html (accessed 2026-12-08)
[^s3]: Amazon Web Services, "AWS Direct Connect" (Amazon VPC Connectivity Options whitepaper). https://docs.aws.amazon.com/whitepapers/latest/aws-vpc-connectivity-options/aws-direct-connect.html (accessed 2026-12-08)
[^s4]: AWS Networking & Content Delivery Blog, "Establish private connectivity between Salesforce and your on-premises network using AWS Direct Connect" (2024-08-05). https://aws.amazon.com/blogs/networking-and-content-delivery/establish-private-connectivity-between-salesforce-and-your-on-premises-network-using-aws-direct-connect (accessed 2026-12-08)
[^s5]: Trailhead, "Discover Private Connect with AWS". https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/discover-private-connect-with-aws (accessed 2026-12-08)
[^s6]: Trailhead, "Differentiate Between Inbound and Outbound Connections". https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/differentiate-between-inbound-and-outbound-connections (accessed 2026-12-08)
