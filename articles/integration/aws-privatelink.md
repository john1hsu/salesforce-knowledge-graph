---
id: kt:aws-privatelink
type: Product
title: AWS PrivateLink
aliases: [PrivateLink, Amazon PrivateLink, AWS PrivateLink endpoint, interface VPC endpoint]
domain: integration
summary: >-
  Amazon Web Services' private-connectivity service that lets a virtual private cloud (VPC) reach services and
  resources in other VPCs or accounts through endpoints inside the VPC, keeping traffic on the AWS network instead of
  the public internet; it is the transport underneath Salesforce Private Connect's inbound and outbound connections.
release: "Winter '27"
status: current
broader: [kt:cloud-computing, kt:integration-security]
related: [kt:hyperforce, kt:my-domain, kt:amazon-appflow, kt:named-credentials]
relations:
  - {predicate: consumedBy, object: kt:salesforce-private-connect}
  - {predicate: consumedBy, object: kt:private-connect-for-data-360}
  - {predicate: integratesWith, object: kt:amazon-route-53}
  - {predicate: alternativeTo, object: kt:aws-direct-connect}
sources:
  - id: s1
    title: "What is AWS PrivateLink? (Amazon Virtual Private Cloud)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html?ref=faun
    type: partner
    accessed: 2026-12-06
  - id: s2
    title: "AWS PrivateLink concepts (Amazon Virtual Private Cloud)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpc-endpoints.html
    type: partner
    accessed: 2026-12-06
  - id: s3
    title: "AWS PrivateLink (Amazon Virtual Private Cloud Connectivity Options whitepaper)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/aws-technical-content/latest/aws-vpc-connectivity-options/aws-privatelink.html
    type: partner
    accessed: 2026-12-06
  - id: s4
    title: "Differentiate Between Inbound and Outbound Connections (Trailhead, Private Connect for AWS)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/differentiate-between-inbound-and-outbound-connections
    type: official-learning
    accessed: 2026-12-06
  - id: s5
    title: "Salesforce Private Connect for AWS is Available Worldwide"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/11/salesforce-private-connect-for-aws-is-available-worldwide.html
    type: official-blog
    accessed: 2026-12-06
  - id: s6
    title: "Using Private Connect to Securely Connect Salesforce and AWS"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/10/using-private-connect-to-securely-connect-data-between-salesforce-and-aws
    type: official-blog
    accessed: 2026-12-06
created: 2026-12-06
---

# AWS PrivateLink

AWS PrivateLink is an Amazon Web Services networking service that connects a VPC privately to services and resources as though they lived inside that VPC. Private subnets need no internet gateway, NAT device, public IP address, AWS Direct Connect link or Site-to-Site VPN to use it, and it covers AWS services, endpoint services run by other accounts, AWS Marketplace partner services, VPC resources and VPC Lattice service networks.[^s1] It is not a Salesforce product, but Salesforce practitioners meet it as the plumbing under Salesforce Private Connect, which builds every private connection between an org and a customer's AWS VPC on PrivateLink.[^s4]

## How it works

PrivateLink has two sides. A **service provider** publishes an *endpoint service* fronted by a load balancer that receives consumer requests; an endpoint service is not open to consumers by default, so the provider grants permission to specific principals.[^s2] A **service consumer** creates a *VPC endpoint* that points at the endpoint service; the consumer initiates the connection and the provider accepts or rejects it, so a new endpoint starts in PendingAcceptance when requests are accepted manually, or Pending when they are auto-accepted.[^s2]

The main endpoint types documented by AWS are:

- **Interface** endpoints send TCP or UDP traffic to an endpoint service, with the destination resolved through DNS.[^s2]
- **Gateway Load Balancer** endpoints steer traffic, via route tables, to a fleet of virtual appliances over private IPs.[^s2]
- **Resource** endpoints reach a shared resource in another VPC, such as a database or an IP or domain-name target, without a load balancer.[^s2]
- **Service network** endpoints let one endpoint reach the many services and resources associated with a service network.[^s2]

Separately, *gateway* endpoints for Amazon S3 and DynamoDB are a different mechanism that does not use PrivateLink at all.[^s2]

An interface endpoint gets one elastic network interface per subnet you choose, with private addresses from that subnet, so ordinary VPC security groups control who can reach it.[^s2][^s3] Traffic between the endpoint and the endpoint service stays on the AWS network and never crosses the public internet.[^s2] Amazon Route 53 private hosted zones and split-horizon DNS let a public hostname resolve to the endpoint's private IPs inside the consumer VPC.[^s2]

## How Salesforce Private Connect uses it

Salesforce runs an inbound transit VPC and an outbound transit VPC in each supported AWS region; the customer joins its own VPC to the matching transit VPC with PrivateLink and then records the connection in Setup under Private Connect.[^s4] Each additional customer VPC needs its own private connection.[^s4]

- **Inbound (AWS → Salesforce):** the customer copies the Salesforce endpoint service name for its region from Setup, creates a VPC endpoint with it in the chosen VPC, subnets and security groups, and hands the endpoint ID to the Salesforce admin for a new inbound connection.[^s6]
- **Inbound DNS:** a Route 53 record maps the org's My Domain hostname to the endpoint's IP inside the customer VPC, so SOAP, REST and Bulk calls take the private path.[^s4][^s6]
- **Outbound (Salesforce → AWS):** Salesforce creates PrivateLink endpoints in its outbound transit VPC on the customer's behalf; the customer allowlists a Salesforce-provided IAM role on its endpoint service.[^s4]
- **Outbound acceptance:** depending on the endpoint service's settings, the AWS admin may need to accept the Salesforce-created endpoint before the connection reaches Ready.[^s4][^s6]

Outbound callouts are routed onto the private connection by selecting it as the outbound network connection on a Named Credential, which Apex, External Services and Salesforce Connect then use.[^s6]

## Limits and gotchas

- Private Connect is offered only in specific AWS regions, and it reaches Hyperforce orgs in a region once that region is supported.[^s5]
- An endpoint policy is an IAM resource policy whose default allows every action by every principal, so tighten it deliberately.[^s2]
- Only one endpoint policy attaches per endpoint, and it never overrides IAM or service-specific policies such as S3 bucket policies.[^s3]
- PrivateLink supports IPv6, but only when the VPCs, subnets, Network Load Balancer and DNS names are all set up for dual-stack.[^s3]

PrivateLink is billed by AWS separately from any Salesforce license; AWS documents pricing on its own pricing page rather than in the service guide.[^s1]

## When to use it (and when not)

AWS recommends PrivateLink when a VPC needs private-IP access to a service in another VPC, including when the two VPCs' IP ranges overlap.[^s3] For Salesforce integrations, choose it (via Private Connect) when security policy forbids AWS-hosted systems from calling Salesforce, or receiving Salesforce callouts, over the public internet.[^s4] PrivateLink itself removes the need for Direct Connect or a Site-to-Site VPN to reach a service privately, although those links remain separate AWS options for other connectivity needs.[^s1]

## Connections

AWS PrivateLink sits under `kt:cloud-computing` and `kt:integration-security` as a cloud networking control for private traffic paths.[^s1] It is consumed by `kt:salesforce-private-connect`, whose transit VPCs and inbound and outbound connections are all PrivateLink endpoints, and by `kt:private-connect-for-data-360`, the separate Data 360 offering built on the same mechanism.[^s4] It integrates with `kt:amazon-route-53`, which points the `kt:my-domain` hostname at the endpoint, and its outbound path is selected on `kt:named-credentials`.[^s4][^s6] `kt:amazon-appflow` can automate Private Connect provisioning, and regional availability tracks `kt:hyperforce` orgs in supported regions.[^s5] It is an alternative to `kt:aws-direct-connect` for private paths that do not need a dedicated network link.[^s1]

## Sources

[^s1]: Amazon Web Services, "What is AWS PrivateLink?". https://docs.aws.amazon.com/vpc/latest/privatelink/what-is-privatelink.html?ref=faun (accessed 2026-12-06)
[^s2]: Amazon Web Services, "AWS PrivateLink concepts". https://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/vpc-endpoints.html (accessed 2026-12-06)
[^s3]: Amazon Web Services, "AWS PrivateLink" (VPC Connectivity Options whitepaper). https://docs.aws.amazon.com/aws-technical-content/latest/aws-vpc-connectivity-options/aws-privatelink.html (accessed 2026-12-06)
[^s4]: Trailhead, "Differentiate Between Inbound and Outbound Connections". https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/differentiate-between-inbound-and-outbound-connections (accessed 2026-12-06)
[^s5]: Salesforce Developers Blog, "Salesforce Private Connect for AWS is Available Worldwide". https://developer.salesforce.com/blogs/2022/11/salesforce-private-connect-for-aws-is-available-worldwide.html (accessed 2026-12-06)
[^s6]: Salesforce Developers Blog, "Using Private Connect to Securely Connect Salesforce and AWS". https://developer.salesforce.com/blogs/2020/10/using-private-connect-to-securely-connect-data-between-salesforce-and-aws (accessed 2026-12-06)
