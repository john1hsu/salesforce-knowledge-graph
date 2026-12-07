---
id: kt:serverless-computing
type: ExternalConcept
title: Serverless Computing
aliases: [serverless, function as a service, FaaS, serverless cloud computing]
domain: platform-architecture
summary: >-
  A cloud computing model in which the provider runs and scales the servers behind an application, so developers
  ship functions or use managed back-end services and pay only for the resources actually consumed; in the
  Salesforce ecosystem it shows up as AWS Lambda behind Event Relay and AppFlow and in the retired Salesforce Functions.
release: "Winter '27"
status: concept
broader: [kt:cloud-computing]
related: [kt:platform-as-a-service, kt:event-driven-architecture, kt:heroku-applink, kt:kubernetes]
relations:
  - {predicate: hasPart, object: kt:aws-lambda}
  - {predicate: contrastsWith, object: kt:infrastructure-as-a-service}
  - {predicate: consumedBy, object: kt:salesforce-functions}
  - {predicate: integratesWith, object: kt:event-relay}
sources:
  - id: s1
    title: "Cloud Programming Simplified: A Berkeley View on Serverless Computing (UCB/EECS-2019-3)"
    publisher: EECS Department, University of California, Berkeley
    url: https://www2.eecs.berkeley.edu/Pubs/TechRpts/2019/EECS-2019-3.html
    type: academic
    accessed: 2026-12-07
  - id: s2
    title: "Serverless Computing"
    publisher: Communications of the ACM
    url: https://cacm.acm.org/magazines/2023/9/275695-serverless-computing
    type: peer-reviewed
    accessed: 2026-12-07
  - id: s3
    title: "Overview and Architecture (Salesforce Functions Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/functions/guide/overview.html
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "Salesforce Functions Retirement"
    publisher: Heroku Dev Center
    url: https://devcenter.heroku.com/articles/salesforce-functions-retirement
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Event Relay"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/event-relay/overview
    type: official-docs
    accessed: 2026-12-07
  - id: s6
    title: "Building Salesforce integrations with Amazon EventBridge and Amazon AppFlow"
    publisher: AWS Compute Blog
    url: https://aws.amazon.com/blogs/compute/building-salesforce-integrations-with-amazon-eventbridge
    type: partner
    accessed: 2026-12-07
created: 2026-12-07
---

# Serverless Computing

Serverless computing is a cloud model in which the provider, not the customer, takes care of the servers that run an application. A 2019 Berkeley technical report by Jonas, Stoica, Patterson and colleagues describes it as handing almost all system administration to the cloud provider, and compares the shift to moving from assembly language to high-level languages.[^s1] The name does not mean there are no servers: a 2023 Communications of the ACM article explains that developers simply stop managing the virtualized servers, a property it calls NoOps.[^s2]

## Key characteristics

The CACM article notes that the industry still lacks one agreed definition, but it settles on a few recurring properties.[^s2]

- **NoOps.** Provisioning, patching, capacity planning and other operations are fully automated by the platform.[^s2]
- **Utilization-based billing.** Customers pay for resources actually used, not for capacity allocated and left idle.[^s2]
- **Provider-run elasticity.** The platform scales instances up and down with load; the authors treat this as common but not defining.[^s2]

The best-known form is **function as a service (FaaS)**, in which the unit of computation is a function run in response to triggers; managed **back-end as a service (BaaS)** offerings such as storage or databases are the other half of the model.[^s2] AWS introduced Lambda, the archetypal FaaS product, in 2014.[^s2]

## Limits and gotchas

Serverless shifts operational work rather than removing trade-offs. The CACM survey lists **cold-start latency** (the delay while the platform allocates resources for an idle function), autoscaling behaviour, workflow coordination and fine-grained resource management as open performance problems, and adds security isolation on shared multi-tenant hosts and immature tooling for porting existing applications.[^s2] Today's FaaS platforms assume small, stateless, event-driven units, so long-running or stateful work has to be redesigned around external storage.[^s2] The Berkeley report likewise frames its discussion around obstacles and research opportunities, while predicting that serverless will come to dominate cloud computing.[^s1]

## Serverless in the Salesforce ecosystem

**Salesforce Functions** was Salesforce's own FaaS offering. Functions lived in a Salesforce DX project, ran in Salesforce-managed compute environments separate from the org, scaled automatically with load, and did not count against the org's request limits.[^s3] Heroku describes itself as the technology that powered it.[^s4] Functions is retired: the last day to buy new subscriptions was October 31, 2023 and the last day to renew was January 31, 2024, and customers must move to an alternative before their order term ends.[^s4] Heroku points them to **Heroku AppLink**, which adds multi-org connectivity and enforces Salesforce user permissions.[^s4]

Customers more often reach serverless through AWS. **Event Relay** streams platform events and change data capture events natively to Amazon EventBridge, and can return events to Salesforce through EventBridge API destinations.[^s5] AWS also documents a no-code route in which Amazon AppFlow creates a partner event source for Salesforce events, and an EventBridge rule targets a Lambda function that processes them.[^s6] In that design, events larger than 256 KB arrive as an S3 object URL rather than an inline payload.[^s6]

## When to use it (and when not)

Serverless suits bursty, event-driven work such as reacting to Salesforce events, enrichment calls, or file processing, where paying per use and avoiding server operations outweigh cold starts.[^s2][^s6] It fits poorly for latency-critical synchronous paths or stateful long-running jobs, where a container platform or a managed PaaS app is usually simpler.[^s2] Inside Salesforce, logic that only needs org data normally stays in Apex or Flow; serverless compute earns its place when work needs other runtimes or must leave the org's governor limits behind, which was the original pitch of Salesforce Functions.[^s3]

## Connections

Serverless computing sits **broader** under `kt:cloud-computing` as one of its service models, and **contrasts with** `kt:infrastructure-as-a-service`, which the CACM article rules out as serverless because customers still run the servers.[^s2] It is **related** to `kt:platform-as-a-service` and `kt:kubernetes`, the other managed-compute choices it is weighed against.[^s2] `kt:aws-lambda` is its canonical FaaS **part**, reached from Salesforce through `kt:event-relay` and `kt:event-driven-architecture` patterns.[^s5][^s6] It was **consumed by** the retired `kt:salesforce-functions`, whose migration path runs to `kt:heroku-applink`.[^s3][^s4]

## Sources

[^s1]: EECS Department, University of California, Berkeley, "Cloud Programming Simplified: A Berkeley View on Serverless Computing (UCB/EECS-2019-3)". https://www2.eecs.berkeley.edu/Pubs/TechRpts/2019/EECS-2019-3.html (accessed 2026-12-07)
[^s2]: Communications of the ACM, "Serverless Computing" (September 2023). https://cacm.acm.org/magazines/2023/9/275695-serverless-computing (accessed 2026-12-07)
[^s3]: Salesforce Developers, "Overview and Architecture (Salesforce Functions Developer Guide)". https://developer.salesforce.com/docs/platform/functions/guide/overview.html (accessed 2026-12-07)
[^s4]: Heroku Dev Center, "Salesforce Functions Retirement". https://devcenter.heroku.com/articles/salesforce-functions-retirement (accessed 2026-12-07)
[^s5]: Salesforce Developers, "Event Relay". https://developer.salesforce.com/docs/platform/event-relay/overview (accessed 2026-12-07)
[^s6]: AWS Compute Blog, "Building Salesforce integrations with Amazon EventBridge and Amazon AppFlow". https://aws.amazon.com/blogs/compute/building-salesforce-integrations-with-amazon-eventbridge (accessed 2026-12-07)
