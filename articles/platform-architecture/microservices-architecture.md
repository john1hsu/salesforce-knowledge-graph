---
id: kt:microservices-architecture
type: ExternalConcept
title: Microservices Architecture
aliases: [microservices, microservice architecture, microservices-based application]
domain: platform-architecture
summary: >-
  An architectural style that builds an application as a set of small, loosely coupled services, each owning one
  business capability and its own data, deployed and scaled independently and talking over lightweight protocols;
  in the Salesforce ecosystem such services typically run off-platform and connect through MuleSoft APIs and events.
release: "Winter '27"
status: concept
broader: [kt:distributed-computing, kt:cloud-computing]
related: [kt:service-oriented-architecture, kt:event-driven-architecture, kt:kubernetes, kt:domain-driven-design]
relations:
  - {predicate: contrastsWith, object: kt:enterprise-service-bus}
  - {predicate: integratesWith, object: kt:mulesoft-anypoint-platform}
sources:
  - id: s1
    title: "Security Strategies for Microservices-based Application Systems: NIST Publishes SP 800-204"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/news/2019/nist-publishes-sp-800-204
    type: standards-body
    accessed: 2026-12-09
  - id: s2
    title: "Security strategies for microservices-based application systems (NIST SP 800-204)"
    publisher: National Institute of Standards and Technology
    url: https://www.nist.gov/publications/security-strategies-microservices-based-application-systems-0
    type: standards-body
    accessed: 2026-12-09
  - id: s3
    title: "Towards an Understanding of Microservices"
    publisher: "Shadija, Rezai (Sheffield Hallam University) and Hill (University of Huddersfield), arXiv:1709.06912"
    url: https://arxiv.org/pdf/1709.06912
    type: academic
    accessed: 2026-12-09
  - id: s4
    title: "Microservices: Architecture, Design Principles, and Benefits"
    publisher: Salesforce
    url: https://www.salesforce.com/in/blog/microservice-design-principles/
    type: official-blog
    accessed: 2026-12-09
  - id: s5
    title: "MuleSoft Announces Anypoint Service Mesh, Extending the Power of Anypoint Platform to Any Microservice"
    publisher: Salesforce News
    url: https://www.salesforce.com/news/?p=21781
    type: news
    accessed: 2026-12-09
created: 2026-12-09
---

# Microservices Architecture

Microservices architecture is a way of structuring an application as many small services rather than one large deployable unit. NIST describes microservices as relatively small, loosely coupled components that talk to each other over lightweight communication protocols, and notes that a smaller codebase per service speeds up development.[^s1] Academic definitions converge on the same idea: Newman's often-cited phrasing is "small autonomous services that work together, modelled around a business domain."[^s3] Each service should be deployable, scalable and testable on its own and carry a single responsibility.[^s3]

## Key characteristics

Following Lewis and Fowler's widely used list, Shadija, Rezai and Hill identify the traits that distinguish the style: services organised around business capabilities, teams that own products rather than projects, "smart endpoints and dumb pipes" (logic lives in the services, not in the messaging layer), and decentralised data management and governance.[^s3] Because each service keeps its own data model, the paper notes that replicating data across stores is hard and that work spanning several databases needs distributed transactions.[^s3] Salesforce's own explainer lists the design principles practitioners apply: single responsibility, loose coupling, decentralised data, fault isolation through circuit breakers, retries and timeouts, and API-first contracts.[^s4]

## Benefits and costs

The main payoff is independent change: an updated service can ship without redeploying the rest of the application, individual services can be scaled or replaced, and the design can evolve piece by piece.[^s3] The price is distributed complexity. Architects must draw bounded contexts correctly, per-service monitoring adds processing and storage overhead, and for strictly decoupled contracts and interoperability the authors still consider service-oriented architecture the purer approach.[^s3]

Security also gets harder because the attack surface is many network endpoints instead of one process. NIST SP 800-204, written by Ramaswamy Chandramouli and published in August 2019, sets out strategies for the core features such systems need: authentication and access management, service discovery, secure communication, security monitoring, resiliency techniques such as circuit breakers, load balancing and throttling, integrity checks when new services are added, and session persistence.[^s1][^s2] It analyses two frameworks that implement these features, the API gateway and the service mesh.[^s1]

## Microservices and Salesforce

Salesforce itself is a multitenant platform, not a microservices runtime, so in Salesforce solutions microservices usually live off-platform (for example on Heroku or a Kubernetes cluster) and are wired to the org through APIs and events. Salesforce's explainer positions MuleSoft Anypoint Platform as the connectivity, API management and orchestration layer, using System, Process and Experience APIs to connect external microservices to Salesforce CRM, Data 360 and Agentforce, with Anypoint MQ and platform events for asynchronous messaging.[^s4] In October 2019 MuleSoft announced Anypoint Service Mesh, built on the open-source Istio framework, to discover, manage and secure microservices whatever their language or deployment model; it added an application network graph, traffic control for resiliency, API analytics and mutual TLS for all traffic.[^s5]

## When to use it (and when not)

Choose microservices when independently changing, scaling or owning parts of a system outweighs the overhead of running many services, and when the team can operate distributed monitoring, discovery and security.[^s3][^s1] For a domain that is still unclear, getting the bounded contexts wrong is the costliest mistake, so a modular monolith or plain platform customisation is often the safer start.[^s3] Inside Salesforce, logic that belongs to the CRM data model generally stays on-platform, and microservices handle compute or capabilities the org can't host.[^s4]

## Connections

Microservices are a form of **distributed computing** delivered on **cloud computing** infrastructure.[^s1] The style grew out of, and is routinely compared with, **service-oriented architecture**, and it is shaped by **domain-driven design**'s bounded contexts.[^s3] It **contrasts with the enterprise service bus**, because it pushes logic into endpoints instead of a central pipe.[^s3] Asynchronous messaging links it to **event-driven architecture**, and services are commonly hosted on **Kubernetes**.[^s4] In the Salesforce ecosystem it **integrates with MuleSoft Anypoint Platform**, which provides the API layer and, through Anypoint Service Mesh, governance for the services themselves.[^s4][^s5]

## Sources

[^s1]: NIST Computer Security Resource Center, "Security Strategies for Microservices-based Application Systems: NIST Publishes SP 800-204". https://csrc.nist.gov/news/2019/nist-publishes-sp-800-204 (accessed 2026-12-09)
[^s2]: National Institute of Standards and Technology, "Security strategies for microservices-based application systems" (SP 800-204, R. Chandramouli). https://www.nist.gov/publications/security-strategies-microservices-based-application-systems-0 (accessed 2026-12-09)
[^s3]: D. Shadija, M. Rezai and R. Hill, "Towards an Understanding of Microservices", arXiv:1709.06912. https://arxiv.org/pdf/1709.06912 (accessed 2026-12-09)
[^s4]: Salesforce, "Microservices: Architecture, Design Principles, and Benefits". https://www.salesforce.com/in/blog/microservice-design-principles/ (accessed 2026-12-09)
[^s5]: Salesforce News, "MuleSoft Announces Anypoint Service Mesh, Extending the Power of Anypoint Platform to Any Microservice" (October 10, 2019). https://www.salesforce.com/news/?p=21781 (accessed 2026-12-09)
