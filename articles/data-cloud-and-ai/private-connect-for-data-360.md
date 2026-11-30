---
id: kt:private-connect-for-data-360
type: Feature
title: Private Connect for Data 360
aliases: [Private Connect for Data Cloud, Data 360 Private Connect, Data 360 private network route, Data Cloud private network route]
domain: data-cloud-and-ai
summary: >-
  A separately priced Data 360 capability that routes traffic between a Data 360 tenant and an external data
  platform such as Snowflake, Amazon Redshift or Azure Databricks over a private network route instead of the public
  internet, for zero copy federation and data share setup.
release: "Winter '27"
status: current
broader: [kt:data-cloud]
related: [kt:zero-copy-data-federation, kt:zero-copy-data-sharing, kt:data-streams, kt:salesforce-private-connect]
relations:
  - {predicate: dependsOn, object: kt:aws-privatelink}
  - {predicate: consumedBy, object: kt:zero-copy-data-federation}
  - {predicate: governedBy, object: kt:data-cloud-limits}
  - {predicate: contrastsWith, object: kt:data-kits}
sources:
  - id: s1
    title: "Private Connect Considerations (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-private-connect-considerations.html
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Create a Private Network Route for Amazon Redshift (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-create-a-pnr-redshift.html
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Add a PNR for Snowflake on Amazon Web Services (AWS) (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-add-network-route-snowflake.html
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Databricks Private Connect Integrations (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-private-connect-databricks-integrations.html
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Enhance Agentforce Data Security With Private Connect for Data Cloud"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2024/enhance-agentforce-data-security-with-private-connect-for-data-cloud
    type: official-blog
    accessed: 2026-11-30
  - id: s6
    title: "Enhance Agentforce data security with Private Connect for Salesforce Data Cloud and Amazon Redshift – Part 3"
    publisher: AWS Big Data Blog
    url: https://aws.amazon.com/blogs/big-data/enhance-agentforce-data-security-with-private-connect-for-salesforce-data-cloud-and-amazon-redshift-part-3
    type: partner
    accessed: 2026-11-30
created: 2026-11-30
---

# Private Connect for Data 360

Private Connect for Data 360 lets a Data 360 (formerly Data Cloud) tenant reach an external data platform over a private, tenant-exclusive network route rather than the public internet.[^s1] It became generally available in late 2024 for Snowflake on AWS and Amazon Redshift, built on AWS PrivateLink, with the connection specific to one Data 360 tenant and one target.[^s5] The integration guide now also lists GA self-managed and Salesforce-managed routes for Snowflake on Azure and for Azure Databricks.[^s4] It is not the same product as Salesforce Private Connect, the older core-platform offering: the two are priced separately, and Salesforce Private Connect does not work with Data 360.[^s1]

## How it works

The unit of configuration is a **private network route (PNR)**, created in Data Cloud Setup under Private Connect by a user with the Data 360 Architect permission set, Manage External Connections or Customize Application.[^s2][^s3] Once the route is provisioned, the admin creates a federated connection or data share and switches on the option to use the private network route.[^s5]

- **Snowflake on AWS**: enter the Snowflake account URL and the VPC endpoint ID returned by Snowflake's PrivateLink configuration function, then update the Snowflake network policy after provisioning.[^s3]
- **Amazon Redshift**: the customer builds a PrivateLink endpoint service behind a network load balancer, adds the Data 360 principal ID as an allowed principal, enters the service name and accepts the connection request in AWS.[^s2]
- **Azure Databricks**: choose a self-managed route (you configure the endpoint service) or a Salesforce-managed route, then create a file or query federated data stream with the private route turned on.[^s4]

For Redshift, only self-managed PrivateLink is supported; the Redshift-managed endpoint option is not yet available to Data 360.[^s2][^s6] AWS's reference build uses an internal load balancer with a TCP listener on port 5439, cross-zone load balancing turned on, and PrivateLink inbound-rule enforcement turned off.[^s6]

## Limits and gotchas

- **One route per target**: at most one PNR per Snowflake URL per Data 360 functional domain, and Redshift routes map one-to-one to instances, so two Redshift instances in one VPC cannot share a route.[^s1][^s3]
- **Licensed maximum**: when an org reaches its licensed number of routes, the New button disappears and an account representative must raise the allocation.[^s3]
- **Allowlisting**: allowlist the Data 360 VPC endpoint ID or the 10.0.0.0/8 range in the target's network policy; specific IP addresses are not supported for Snowflake.[^s1]
- **Credits**: zero copy federation costs 70 credits per million rows accessed, and a private connection adds 500 credits per GB transferred.[^s1]
- **Data kits**: data kits don't support Private Connect; Snowflake and Redshift need a documented manual workaround after deployment.[^s1]
- **Changing IPs**: single-AZ RA3 and Redshift Serverless endpoint IPs can change, so the load balancer target group needs updating or automation.[^s6]
- **Scope**: the Snowflake and Databricks integrations are listed for commercial orgs only, not Government Cloud; Databricks support covers Azure only.[^s4]

## When to use it (and when not)

Use it when security or compliance policy forbids exposing a warehouse to public endpoints and the warehouse feeds Data 360 through zero copy federation, which also grounds Agentforce on that data.[^s5] It is not needed everywhere: Amazon S3 works without it (same-region traffic already uses a private IP through the Data 360 VPC endpoint), sharing data out to Redshift needs no route, and Snowflake data shares use it only when the share target is created.[^s1][^s2] Weigh the per-GB credit surcharge against the security benefit for high-volume federated queries.[^s1]

## Connections

The feature is part of `kt:data-cloud` and is consumed by `kt:zero-copy-data-federation`, whose connections and federated `kt:data-streams` carry the private-route toggle; `kt:zero-copy-data-sharing` uses it only for Snowflake target creation.[^s1][^s4] It depends on AWS PrivateLink for its AWS routes and is governed by Data 360 credit consumption and route allocations (`kt:data-cloud-limits`).[^s1][^s5] It contrasts with `kt:data-kits`, which cannot carry the private-route setting and need a manual workaround, and is a separate product from core-platform Salesforce Private Connect.[^s1]

## Sources

[^s1]: Salesforce Developers, "Private Connect Considerations". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-private-connect-considerations.html (accessed 2026-11-30)
[^s2]: Salesforce Developers, "Create a Private Network Route for Amazon Redshift". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-create-a-pnr-redshift.html (accessed 2026-11-30)
[^s3]: Salesforce Developers, "Add a PNR for Snowflake on Amazon Web Services (AWS)". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-add-network-route-snowflake.html (accessed 2026-11-30)
[^s4]: Salesforce Developers, "Databricks Private Connect Integrations". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-private-connect-databricks-integrations.html (accessed 2026-11-30)
[^s5]: Salesforce Admins Blog, "Enhance Agentforce Data Security With Private Connect for Data Cloud" (2024-12-18). https://admin.salesforce.com/blog/2024/enhance-agentforce-data-security-with-private-connect-for-data-cloud (accessed 2026-11-30)
[^s6]: AWS Big Data Blog, "Enhance Agentforce data security with Private Connect for Salesforce Data Cloud and Amazon Redshift – Part 3" (2025-04-07). https://aws.amazon.com/blogs/big-data/enhance-agentforce-data-security-with-private-connect-for-salesforce-data-cloud-and-amazon-redshift-part-3 (accessed 2026-11-30)
