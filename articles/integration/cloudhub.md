---
id: kt:cloudhub
type: Product
title: CloudHub
aliases: [CloudHub 1.0, MuleSoft CloudHub, CH1, Anypoint CloudHub]
domain: integration
summary: >-
  MuleSoft's original fully managed iPaaS runtime plane, which runs each Mule application on one or more dedicated,
  VM-based workers in regional worker clouds, with platform services for load balancing, persistent queues, VPCs and logging.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:anypoint-runtime-manager, kt:mule-runtime-engine, kt:anypoint-monitoring, kt:anypoint-mq]
relations:
  - {predicate: partOf, object: kt:mulesoft-anypoint-platform}
  - {predicate: configuredVia, object: kt:anypoint-runtime-manager}
  - {predicate: dependsOn, object: kt:mule-runtime-engine}
  - {predicate: alternativeTo, object: kt:runtime-fabric}
  - {predicate: contrastsWith, object: kt:cloudhub-2}
sources:
  - id: s1
    title: "CloudHub Architecture"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub/cloudhub-architecture
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "CloudHub High Availability Features"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/runtime-manager/cloudhub-fabric
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "CloudHub FAQ"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub/cloudhub-faq
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Plan the Migration (Migrate from CloudHub to CloudHub 2.0)"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub-2/ch2-migration-plan
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "When to use CloudHub vs. Runtime Fabric"
    publisher: Salesforce (MuleSoft)
    url: https://www.salesforce.com/blog/cloudhub-vs-runtime-fabric/
    type: official-blog
    accessed: 2026-12-01
created: 2026-12-01
---

# CloudHub

CloudHub (now often called CloudHub 1.0 to distinguish it from its container-based successor) is MuleSoft's original managed integration platform as a service. It has two major parts: a worker cloud that runs your Mule applications, and a layer of Anypoint platform services (Insight, alerting, logging, account management, virtual private cloud and secure data gateway, and load balancing) that coordinate deployment, monitoring, data storage and scheduled jobs. You operate it through the Runtime Manager console.[^s1] Its compute model is virtualization on AWS EC2 instances, in contrast to the containerized pools used by Runtime Fabric.[^s5]

## How it works

The unit of execution is the **worker**: a dedicated Mule runtime instance, deployed and monitored independently, living in one regional worker cloud. The worker cloud is multitenant, but each application gets its own VM, while the console and platform services are shared.[^s1] Workers come in seven fixed sizes, from 0.1 vCore (1 GB memory, 500 MB heap, 8 GB disk) up to 16 vCores (64 GB memory, 32 GB heap, 328 GB disk). The 0.1 and 0.2 vCore sizes have limited CPU and I/O and can only burst briefly; 1 vCore and above give consistent performance.[^s1] The fractional sizes run on burstable EC2 instances that accrue CPU credits and run in unlimited mode for their first hour, so MuleSoft advises waiting an hour after deployment before performance testing.[^s5]

Worker clouds exist in North America, South America, the EU and Asia-Pacific, and the chosen region determines the app's domain (for example `myapp.ca-c1.cloudhub.io` for Canada Central); the load balancer sits in the same region as the app.[^s1] Workers always run in UTC.[^s3]

For high availability you can scale an app out to up to 8 workers, up to 128 vCores per application depending on subscription, and CloudHub spreads them across two or more data centers. An internal reverse proxy load-balances requests sent to the app's `cloudhub.io` address across the workers.[^s2] Platform services themselves run in at least two data centers at least 60 miles apart, intelligent healing moves apps off failed hardware, and updates are zero-downtime: the domain keeps pointing at the old version until the new one has fully started.[^s1]

**Persistent queues** are a per-app setting that keeps VM queue messages durable and distributes work across workers. Messages are retained for up to 4 days with no limit on size or count, and data-at-rest encryption can be enabled.[^s2]

## Limits and gotchas

- Persistent queues do not guarantee exactly-once delivery, so duplicates are possible; design consumers to be idempotent.[^s2]
- Batch jobs run on one worker at a time and are not distributed; MuleSoft recommends disabling persistent queues for batch and using Cloud Object Store for persistent batch state.[^s2]
- The load balancers time out a request after 300 seconds without data being read.[^s3]
- By default you get static IPs equal to twice your production vCores. They are lost when an app is deleted and change on a region change, a VPC migration or a move from Sandbox to Production.[^s3]
- After a subscription expires you cannot restart or create apps, and running apps may stop without notice.[^s3]

## When to use it (and when not)

MuleSoft's guidance is to pick a deployment target on functional and connectivity needs first, then size it; networking and security models usually decide. CloudHub needs little to no setup and includes hosting, scaling and support, while Runtime Fabric gives more granular control and density on customer-hosted infrastructure.[^s5] For new work, CloudHub 2.0 is the managed successor, and MuleSoft publishes a staged migration path. That path matters for existing estates: CloudHub 2.0 has no 8 or 16 vCore sizes, so large workers become multiple replicas; it does not run Mule 3.x; and it drops persistent VM queues in favour of Anypoint MQ. The plan also asks you to decommission old VPCs and their dedicated load balancers within six months of upgrading.[^s4] The MuleSoft pages checked for Winter '27 give no end-of-support date for CloudHub itself.[^s1][^s4]

## Connections

CloudHub is part of the `kt:mulesoft-anypoint-platform`, runs apps on the `kt:mule-runtime-engine`, and is deployed and managed through `kt:anypoint-runtime-manager`, with Insight, alerting and logging among its platform services that overlap `kt:anypoint-monitoring`.[^s1] It is the MuleSoft-hosted alternative to customer-hosted `kt:runtime-fabric`.[^s5] It contrasts with `kt:cloudhub-2`, which replaces VM workers with container replicas and, for durable messaging, points users to `kt:anypoint-mq` instead of persistent VM queues.[^s4]

## Sources
[^s1]: MuleSoft (Salesforce), "CloudHub Architecture". https://docs.mulesoft.com/cloudhub/cloudhub-architecture (accessed 2026-12-01)
[^s2]: MuleSoft (Salesforce), "CloudHub High Availability Features". https://docs.mulesoft.com/runtime-manager/cloudhub-fabric (accessed 2026-12-01)
[^s3]: MuleSoft (Salesforce), "CloudHub FAQ". https://docs.mulesoft.com/cloudhub/cloudhub-faq (accessed 2026-12-01)
[^s4]: MuleSoft (Salesforce), "Plan the Migration". https://docs.mulesoft.com/cloudhub-2/ch2-migration-plan (accessed 2026-12-01)
[^s5]: Salesforce (MuleSoft), "When to use CloudHub vs. Runtime Fabric". https://www.salesforce.com/blog/cloudhub-vs-runtime-fabric/ (accessed 2026-12-01)
