---
id: kt:service-oriented-architecture
type: ExternalConcept
title: Service-Oriented Architecture
aliases: [SOA, service oriented architecture, service-orientation]
domain: integration
summary: >-
  An enterprise-wide architectural style that exposes business capabilities as reusable, loosely coupled services
  behind standardized contracts, so applications integrate by calling services instead of each other. It is the
  lineage behind the enterprise service bus and, in the Salesforce ecosystem, behind MuleSoft's API-led connectivity.
release: "Winter '27"
status: concept
broader: [kt:enterprise-architecture, kt:distributed-computing]
related: [kt:api-led-connectivity, kt:soap-api, kt:rest-api, kt:event-driven-architecture, kt:mulesoft-anypoint-platform]
relations:
  - {predicate: hasPart, object: kt:enterprise-service-bus}
  - {predicate: alternativeTo, object: kt:point-to-point-integration}
  - {predicate: contrastsWith, object: kt:microservices-architecture}
sources:
  - id: s1
    title: "Service-Oriented Architecture (SOA) - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/service_oriented_architecture
    type: standards-body
    accessed: 2026-12-10
  - id: s2
    title: "Service-Oriented Architecture – What Is SOA?"
    publisher: The Open Group SOA Working Group
    url: https://www.opengroup.org/soa/source-book/soa/p1.htm
    type: standards-body
    accessed: 2026-12-10
  - id: s3
    title: "What is Service-Oriented Architecture (SOA)?"
    publisher: IBM
    url: https://www.ibm.com/topics/soa
    type: partner
    accessed: 2026-12-10
  - id: s4
    title: "8 Principles of Service-Oriented Architecture"
    publisher: Salesforce (Michael Park)
    url: https://www.salesforce.com/blog/soa-principles/
    type: official-blog
    accessed: 2026-12-10
  - id: s5
    title: "API-led Connectivity vs. SOA"
    publisher: MuleSoft Blog (Hilmar Schuschel)
    url: https://blogs.mulesoft.com/biz/connectivity/api-led-connectivity-vs-soa/
    type: official-blog
    accessed: 2026-12-10
created: 2026-12-10
---

# Service-Oriented Architecture

Service-oriented architecture (SOA) is an architectural style in which software is designed and built as interoperable services, each one a well-defined business function packaged as a reusable component; that is how NIST SP 800-53 Rev. 5 frames it, while NIST SP 800-95 gives the shorter reading of a collection of services that communicate with each other.[^s1] The Open Group describes SOA as the architectural style that supports service-orientation, a way of thinking in terms of services and their business outcomes.[^s2] In its model a service represents a repeatable business activity, is self-contained, may be composed of other services, and is a "black box" to its consumers.[^s2]

## Core principles

IBM explains SOA as a way to make software components reusable and interoperable by putting service interfaces in front of them; the interface acts as a contract between provider and consumer and gives loose coupling, so callers need little or no knowledge of the implementation.[^s3] Services are published in a registry so that other teams can discover and reuse them.[^s3] A Salesforce explainer lists eight principles that are commonly cited together:[^s4]

- **Standardized service contract**: early contracts were SOAP with WSDL; REST later offered a lighter style.[^s4]
- **Loose coupling**: a service sits between a client app and the system it fronts, so either side can change.[^s4]
- **Abstraction**: a service hides its underlying technology from the consumer.[^s4]
- **Reusability, autonomy and statelessness**: services are built once, run independently and keep no client session state.[^s4]
- **Discoverability**: consumers find services through catalogs or portals such as MuleSoft Exchange or API Community Manager.[^s4]
- **Composability**: orchestration and choreography assemble larger processes from smaller services.[^s4]

The Open Group adds that SOA work needs open standards for interoperability and location transparency, strong governance, and an explicit test for what makes a good service.[^s2]

## History and the ESB

IBM dates SOA to the late 1990s, as a response to complex point-to-point integration in which every application had to be wired to every other.[^s3] Services were typically described in WSDL and exposed over SOAP/HTTP, later also as RESTful JSON over HTTP, and legacy systems were often wrapped as services.[^s3] Many SOA programmes used an enterprise service bus, a central component that performs the integrations between applications; IBM notes that SOA can exist without one, but that the two became so intertwined the terms were sometimes treated as synonyms.[^s3] The same source warns that the heavily centralized ESB pattern tended to become a bottleneck, which pushed later approaches toward decentralized, agile integration.[^s3]

## SOA, microservices and API-led connectivity

IBM distinguishes the scopes: SOA is an enterprise-wide integration style, whereas microservices are an application-scoped style for building one application from independently deployable services, so the two are only loosely related.[^s3] MuleSoft's comparison with API-led connectivity points out that its System, Process and Experience API tiers resemble classic SOA service layers, but argues that the layering should not be rigid and that API-led connectivity avoids the central, non-distributed bus of older SOA programmes.[^s5] MuleSoft also identifies dependency growth from shared services as a recurring problem that earlier SOA efforts struggled with.[^s5] The Salesforce explainer uses a system API that abstracts an SAP back end as a modern example of SOA principles at work, and notes that SOA on its own does not address automation of the business processes built on top of services.[^s4]

## Why it matters for Salesforce architects

Salesforce orgs rarely run alone; they consume and expose services. The SOA principles of standardized contracts, abstraction and discoverability are the design reasoning behind keeping back-end details out of Salesforce and calling them through stable service interfaces, whether those are SOAP or REST endpoints or MuleSoft-managed APIs.[^s4][^s5] Knowing the history also explains common review-board trade-offs: a central bus gives governance and reuse, but concentrates change risk, which is why API-led and event-driven designs distribute the integration logic.[^s3][^s5]

## Connections

SOA sits under **enterprise architecture** and **distributed computing**, because it organizes an enterprise's systems as networked services.[^s1][^s2] The **enterprise service bus** is a frequent part of SOA implementations, and SOA is the structured **alternative to point-to-point integration**.[^s3] It **contrasts with microservices architecture** in scope.[^s3] **API-led connectivity** on the **MuleSoft Anypoint Platform** is its modern descendant in the Salesforce ecosystem.[^s5] The Salesforce **SOAP API** and **REST API** are examples of the contract styles SOA relies on, and **event-driven architecture** extends its loose coupling to asynchronous messaging.[^s3][^s4]

## Sources

[^s1]: NIST CSRC, "Service-Oriented Architecture (SOA) - Glossary" (definitions from NIST SP 800-53 Rev. 5 and SP 800-95). https://csrc.nist.gov/glossary/term/service_oriented_architecture (accessed 2026-12-10)
[^s2]: The Open Group SOA Working Group, "Service-Oriented Architecture – What Is SOA?". https://www.opengroup.org/soa/source-book/soa/p1.htm (accessed 2026-12-10)
[^s3]: IBM, "What is Service-Oriented Architecture (SOA)?". https://www.ibm.com/topics/soa (accessed 2026-12-10)
[^s4]: Salesforce (Michael Park), "8 Principles of Service-Oriented Architecture" (2023). https://www.salesforce.com/blog/soa-principles/ (accessed 2026-12-10)
[^s5]: MuleSoft Blog (Hilmar Schuschel), "API-led Connectivity vs. SOA" (2020). https://blogs.mulesoft.com/biz/connectivity/api-led-connectivity-vs-soa/ (accessed 2026-12-10)
