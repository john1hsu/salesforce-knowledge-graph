---
id: kt:amazon-route-53
type: Product
title: Amazon Route 53
aliases: [Route 53, AWS Route 53, Route 53 private hosted zone, Route 53 VPC Resolver]
domain: integration
summary: >-
  Amazon Web Services' managed DNS service for domain registration, DNS routing and health checking; in Salesforce
  integrations it supplies the private hosted zone that resolves an org's My Domain hostname to a Private Connect
  endpoint inside the customer's VPC.
release: "Winter '27"
status: current
broader: [kt:cloud-computing]
related: [kt:my-domain, kt:aws-direct-connect, kt:hyperforce, kt:integration-security]
relations:
  - {predicate: integratesWith, object: kt:aws-privatelink}
  - {predicate: consumedBy, object: kt:salesforce-private-connect}
sources:
  - id: s1
    title: "What is Amazon Route 53? (Amazon Route 53 Developer Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html
    type: partner
    accessed: 2026-12-08
  - id: s2
    title: "Amazon Route 53 concepts (Amazon Route 53 Developer Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html
    type: partner
    accessed: 2026-12-08
  - id: s3
    title: "Considerations when working with a private hosted zone (Amazon Route 53 Developer Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-considerations.html
    type: partner
    accessed: 2026-12-08
  - id: s4
    title: "What is Route 53 VPC Resolver? (Amazon Route 53 Developer Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html
    type: partner
    accessed: 2026-12-08
  - id: s5
    title: "Establish an Inbound Connection with AWS"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=private_connect_inbound_aws.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-08
  - id: s6
    title: "Provision and Use Inbound Connections (Private Connect Inbound Connections)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/private-connect-inbound-connections/provision-and-use-inbound-connections
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# Amazon Route 53

Amazon Route 53 is AWS's managed Domain Name System service. It offers three functions that can be combined freely: registering domain names, routing traffic for a domain to resources, and health checking whether those resources are reachable and working.[^s1] Alongside these, AWS lists VPC Resolver for recursive DNS inside VPCs and hybrid networks, DNS Firewall for filtering outbound queries, Traffic Flow for global traffic policies, and Profiles for sharing DNS settings across many VPCs and accounts.[^s1] Route 53 is not a Salesforce product, but Salesforce integration architects meet it whenever an AWS-hosted system must reach an org privately: it is the DNS half of a Salesforce Private Connect inbound connection.[^s5]

## How it works

Records live in a **hosted zone**, a container named after a domain that holds the routing records for that domain and its subdomains.[^s2] Records such as A (IPv4) and AAAA (IPv6) map names to addresses, and alias records point straight at AWS resources such as CloudFront distributions or S3 buckets.[^s2] Each record's TTL sets how long resolvers cache the answer: longer values cut query charges, shorter ones let changes propagate faster.[^s2] Routing policies decide which answer is returned; AWS lists simple, failover, geolocation, geoproximity, latency, IP-based, multivalue answer, weighted and AZ-affinity routing.[^s2] Health checks can monitor an endpoint, other health checks or a CloudWatch alarm, and drive DNS failover away from unhealthy targets.[^s2]

A **private hosted zone** answers only for clients inside the VPCs associated with it. Those VPCs must have both `enableDnsHostnames` and `enableDnsSupport` set to true.[^s3] Private zones support most routing policies but not IP-based routing.[^s3] Creating a public and a private zone with the same name gives **split-view DNS**: internet clients get the public records, while clients in the associated VPCs get the private ones.[^s3] **VPC Resolver**, on by default in every VPC, resolves public names, VPC-specific names and private hosted zones. Its inbound and outbound endpoints, plus per-domain forwarding rules, extend that resolution to on-premises networks connected by VPN or Direct Connect.[^s4]

## Role in Salesforce Private Connect

For an inbound connection, the AWS admin creates a VPC endpoint using the region's Private Connect service name, and the Salesforce admin registers that endpoint as an inbound connection.[^s5] Route 53 then makes the org's hostname resolve privately. The AWS admin creates a private hosted zone tied to the endpoint's VPC and adds a record mapping the org's My Domain name to the endpoint subnet's IP address, so traffic from that VPC to the org takes the private path.[^s5][^s6] Salesforce suggests verifying with `nslookup` from inside the VPC: the answer should be the record's private IP, not Salesforce's public address.[^s5] The admin then provisions the connection and syncs it; inbound traffic flows only once its status is Ready.[^s6]

## Limits and gotchas

- Zone naming differs between sources: Help names the zone after the My Domain, while Trailhead names it `my.salesforce.com`.[^s5][^s6]
- With overlapping zones, VPC Resolver uses the most specific match; a name absent there returns NXDOMAIN unless public DNS fallback is enabled.[^s3]
- If a Resolver forwarding rule and a private hosted zone cover the same domain, the rule wins and queries leave the VPC.[^s3]
- Custom DNS servers in a VPC must forward private-zone queries to the VPC's Amazon-provided resolver at the range base plus two.[^s3]
- Even after a Private Connect connection shows Ready, runtime callouts can take a few more minutes to work.[^s5]

## When to use it (and when not)

Use a Route 53 private hosted zone when AWS workloads must call Salesforce APIs over Private Connect rather than the public internet: once the My Domain name resolves to the endpoint, clients need no code change.[^s5] Use VPC Resolver endpoints and forwarding rules when on-premises systems must resolve the same private names across a hybrid link.[^s4]

## Connections

Amazon Route 53 sits under `kt:cloud-computing` as an AWS managed service.[^s1] It **integrates with** `kt:aws-privatelink`, whose interface endpoint gets private IPs that the hosted zone's record points to, and is **consumed by** `kt:salesforce-private-connect` inbound connections.[^s5] It is **related** to `kt:my-domain`, the hostname it remaps; to `kt:aws-direct-connect`, the dedicated link over which VPC Resolver endpoints forward hybrid DNS;[^s4] to `kt:hyperforce` as part of the Salesforce-to-AWS connectivity picture; and to `kt:integration-security`, because private name resolution keeps API traffic off the public internet.[^s6]

## Sources
[^s1]: Amazon Web Services, "What is Amazon Route 53?". https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/Welcome.html (accessed 2026-12-08)
[^s2]: Amazon Web Services, "Amazon Route 53 concepts". https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/route-53-concepts.html (accessed 2026-12-08)
[^s3]: Amazon Web Services, "Considerations when working with a private hosted zone". https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/hosted-zone-private-considerations.html (accessed 2026-12-08)
[^s4]: Amazon Web Services, "What is Route 53 VPC Resolver?". https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/resolver.html (accessed 2026-12-08)
[^s5]: Salesforce Help, "Establish an Inbound Connection with AWS". https://help.salesforce.com/s/articleView?id=private_connect_inbound_aws.htm&language=en_US&type=5 (accessed 2026-12-08)
[^s6]: Trailhead, "Provision and Use Inbound Connections". https://trailhead.salesforce.com/content/learn/modules/private-connect-inbound-connections/provision-and-use-inbound-connections (accessed 2026-12-08)
