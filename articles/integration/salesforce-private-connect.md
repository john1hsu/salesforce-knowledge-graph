---
id: kt:salesforce-private-connect
type: Product
title: Salesforce Private Connect
aliases: [Private Connect, Private Connect with AWS, Private Connect for AWS, Salesforce Private Connect for AWS]
domain: integration
summary: >-
  A licensed Salesforce add-on that routes API traffic between a Salesforce org and the customer's AWS virtual private
  clouds over AWS PrivateLink instead of the public internet, using inbound connections (AWS into Salesforce) and
  outbound connections (Salesforce callouts into AWS) configured in Setup.
release: "Winter '27"
status: current
broader: [kt:integration-security]
related: [kt:hyperforce, kt:apex-callouts]
relations:
  - {predicate: dependsOn, object: kt:aws-privatelink}
  - {predicate: consumedBy, object: kt:named-credentials}
  - {predicate: integratesWith, object: kt:amazon-appflow}
  - {predicate: contrastsWith, object: kt:private-connect-for-data-360}
sources:
  - id: s1
    title: "Discover Private Connect with AWS (Trailhead, Private Connect for AWS)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/discover-private-connect-with-aws
    type: official-learning
    accessed: 2026-12-06
  - id: s2
    title: "Differentiate Between Inbound and Outbound Connections (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/differentiate-between-inbound-and-outbound-connections
    type: official-learning
    accessed: 2026-12-06
  - id: s3
    title: "Provision and Use Outbound Connections (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-outbound-connections/provision-and-use-outbound-connections
    type: official-learning
    accessed: 2026-12-06
  - id: s4
    title: "Create an Inbound Connection (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-inbound-connections/create-an-inbound-connection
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
  - id: s7
    title: "Establish private connectivity between Salesforce and your on-premises network using AWS Direct Connect"
    publisher: AWS Networking & Content Delivery Blog
    url: https://aws.amazon.com/blogs/networking-and-content-delivery/establish-private-connectivity-between-salesforce-and-your-on-premises-network-using-aws-direct-connect
    type: partner
    accessed: 2026-12-06
  - id: s8
    title: "Private Connect Considerations (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-private-connect-considerations.html
    type: official-docs
    accessed: 2026-12-06
created: 2026-12-06
---

# Salesforce Private Connect

Salesforce Private Connect gives a Salesforce org a dedicated, private network path to the customer's AWS environment, so integration traffic between Salesforce data centers and AWS regions travels over AWS PrivateLink rather than the public internet.[^s1][^s2] It works in both directions and covers the existing SOAP, REST and Bulk APIs, so integrations don't need to be rewritten to use it.[^s1] It became generally available in the Americas with Summer '20 and was announced as available worldwide in November 2022, when nine further AWS regions (Tokyo, Mumbai, Sydney, Montreal, Frankfurt, Singapore, London, Paris and São Paulo) were rolled out across Summer '22 and Winter '23.[^s6][^s5] Regions added for Private Connect also become available to Hyperforce orgs in the same region.[^s5]

## How it works

Under the hood Salesforce runs a cloud-native interface layer of transit VPCs: each supported AWS region has one inbound and one outbound transit VPC, and the customer links their own VPCs to these via PrivateLink before creating a matching private connection in Setup.[^s2] Each customer VPC needs its own private connection.[^s2]

- **Inbound** (AWS calls Salesforce): the AWS admin creates a VPC interface endpoint using the region's service name shown in Setup, then the Salesforce admin creates an inbound connection of type AWS PrivateLink with that VPC endpoint ID and region.[^s4] A Route 53 record maps the org's My Domain to the endpoint's IP addresses, after which apps keep calling the standard APIs.[^s2][^s4]
- **Outbound** (Salesforce calls AWS): Salesforce creates PrivateLink endpoints in its outbound transit VPC; the customer allowlists a Salesforce-provided IAM role on their endpoint service and, depending on its settings, accepts the endpoint request.[^s2][^s6]
- **Using an outbound connection**: a named credential's Outbound Network Connection option routes Apex callouts that reference that named credential over the private connection.[^s3][^s6]

Provisioning an outbound connection moves it through statuses such as Allocating, PendingAcceptance and PendingActivation to Ready; Salesforce can send outbound traffic only once the status is Ready, and because the displayed status is the last polled value, admins use the Sync action to refresh it.[^s3] Trailhead notes the AWS endpoint can take up to 5 minutes to become available.[^s3] Teardown of a connection is a one-click action.[^s1]

## Limits and gotchas

- **Licensing**: AWS's reference architecture states that each Private Connect license allows one provisioned connection per direction, inbound and outbound.[^s7]
- **Unprovisioned connections are free**: only provisioned connections count toward the license, you can keep as many unprovisioned ones as needed, and these can be packaged.[^s4]
- **AWS only**: the product connects Salesforce to AWS regions; it is not a general VPN or a link to other clouds.[^s1][^s2]
- **No Data 360 support**: it is a different product, priced differently, from Private Connect for Data 360, and it does not work with Data 360.[^s8]
- **Testing callouts**: running a named credential callout from Anonymous Apex to verify a connection requires the Customize Application permission.[^s3]
- **On-premises reach**: traffic can continue from the customer VPC to an on-premises network via AWS Direct Connect and Transit Gateway, using an internal Network Load Balancer for outbound targets.[^s7]

## When to use it (and when not)

Use it when security or compliance policy requires that Salesforce-to-AWS integration traffic never cross the public internet, for example Apex callouts to services in a private VPC or AWS-hosted apps calling the Salesforce APIs.[^s1][^s6] It also works with External Services, Salesforce Connect and Amazon AppFlow, which can automate provisioning for inbound flows.[^s6][^s5] AWS's reference build covers data exchange only, not routing users' browser sessions to the Salesforce UI.[^s7] If the integration target is Snowflake, Redshift or Databricks feeding Data 360, Private Connect for Data 360 is the product to use instead.[^s8]

## Connections

Salesforce Private Connect sits under `kt:integration-security` and depends on `kt:aws-privatelink` for every connection it creates.[^s2] Its outbound side is consumed by `kt:named-credentials`, whose Outbound Network Connection setting carries `kt:apex-callouts` over the private link.[^s3] It integrates with `kt:amazon-appflow`, which can provision inbound connections automatically, and its regional rollout is tied to `kt:hyperforce` orgs in the same AWS region.[^s5] It contrasts with `kt:private-connect-for-data-360`, a separately priced product for Data 360 that this one cannot replace.[^s8]

## Sources

[^s1]: Trailhead, "Discover Private Connect with AWS". https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/discover-private-connect-with-aws (accessed 2026-12-06)
[^s2]: Trailhead, "Differentiate Between Inbound and Outbound Connections". https://trailhead.salesforce.com/content/learn/modules/private-connect-for-aws/differentiate-between-inbound-and-outbound-connections (accessed 2026-12-06)
[^s3]: Trailhead, "Provision and Use Outbound Connections". https://trailhead.salesforce.com/content/learn/modules/private-connect-outbound-connections/provision-and-use-outbound-connections (accessed 2026-12-06)
[^s4]: Trailhead, "Create an Inbound Connection". https://trailhead.salesforce.com/content/learn/modules/private-connect-inbound-connections/create-an-inbound-connection (accessed 2026-12-06)
[^s5]: Salesforce Developers Blog, "Salesforce Private Connect for AWS is Available Worldwide" (2022-11-07). https://developer.salesforce.com/blogs/2022/11/salesforce-private-connect-for-aws-is-available-worldwide.html (accessed 2026-12-06)
[^s6]: Salesforce Developers Blog, "Using Private Connect to Securely Connect Salesforce and AWS" (2020-10-01). https://developer.salesforce.com/blogs/2020/10/using-private-connect-to-securely-connect-data-between-salesforce-and-aws (accessed 2026-12-06)
[^s7]: AWS Networking & Content Delivery Blog, "Establish private connectivity between Salesforce and your on-premises network using AWS Direct Connect" (2024-08-05). https://aws.amazon.com/blogs/networking-and-content-delivery/establish-private-connectivity-between-salesforce-and-your-on-premises-network-using-aws-direct-connect (accessed 2026-12-06)
[^s8]: Salesforce Developers, "Private Connect Considerations". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-private-connect-considerations.html (accessed 2026-12-06)
