---
id: kt:business-architecture
type: ExternalConcept
title: Business Architecture
aliases: [business architecture domain, TOGAF Phase B, Phase B Business Architecture, business architect discipline]
domain: architecture-practice
summary: >-
  The architecture domain that models what an organization does and how it delivers value (capabilities, value
  streams, information and organization structure) and ties them to business goals; in TOGAF it is ADM Phase B,
  and on Salesforce programs it is the layer that capability maps and value-stream work anchor product decisions to.
release: "Winter '27"
status: concept
broader: [kt:enterprise-architecture]
related: [kt:capability-maps, kt:value-streams, kt:value-stream-mapping, kt:business-process-mapping, kt:architecture-roadmaps]
relations:
  - {predicate: partOf, object: kt:togaf}
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: usedBy, object: kt:business-analyst}
sources:
  - id: s1
    title: "TOGAF 9: Phase B: Business Architecture"
    publisher: The Open Group
    url: https://pubs.opengroup.org/architecture/togaf9-doc/m/chap07.html
    type: standards-body
    accessed: 2026-12-08
  - id: s2
    title: "TOGAF 9: Definitions"
    publisher: The Open Group
    url: https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap03.html
    type: standards-body
    accessed: 2026-12-08
  - id: s3
    title: "TOGAF Series Guide to Business Capabilities"
    publisher: The Open Group
    url: https://pubs.opengroup.org/togaf-standard/business-architecture/business-capabilities.html
    type: standards-body
    accessed: 2026-12-08
  - id: s4
    title: "TOGAF Series Guide to Value Streams"
    publisher: The Open Group
    url: https://pubs.opengroup.org/togaf-standard/business-architecture/value-streams.html
    type: standards-body
    accessed: 2026-12-08
  - id: s5
    title: "Capability Map (Reference Diagrams)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/reference-diagrams/guide/section-capability-map
    type: official-docs
    accessed: 2026-12-08
  - id: s6
    title: "Design a Business Capability Map (Diagramming Essentials)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/diagramming-essentials/design-a-business-capability-map
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# Business Architecture

Business architecture is the part of enterprise architecture that describes the business itself rather than its systems. The TOGAF standard defines it as a holistic, multi-dimensional set of business views covering capabilities, end-to-end value delivery, information and organizational structure.[^s1][^s2] It also relates those business elements to business goals and to elements of the other architecture domains.[^s2] For a Salesforce architect, it is the layer that explains *why* a given cloud, object model or automation exists: each technical choice should trace back to a capability or value stream the business has said matters.

## Core building blocks

TOGAF names three core techniques for describing a business, each with its own catalogs, matrices and diagrams.[^s1]

- **Business capabilities**: what the business does, stated without saying how, why or where it is done.[^s3]
- **Value streams**: end-to-end sets of value-adding activities that produce a result for a customer or stakeholder.[^s4]
- **Organization map**: the business units, partners and actors that own or take part in capabilities and value streams.[^s1]

A business capability is named in noun-verb form and is enabled by four kinds of element: people, processes, information and resources.[^s3] Capabilities are arranged into a capability map, stratified into strategic, core and supporting tiers and decomposed over three to six levels, and then shaded as heat maps for maturity, effectiveness, cost or value.[^s3] Value streams are named with an active verb-noun phrase such as "Recruit Employee", split into stages with entrance and exit criteria, and always judge value from the stakeholder's point of view.[^s4] The two views complement each other: capabilities say *what* the business can do, value streams say *how value is achieved*, and mapping stages to capabilities exposes gaps and critical capabilities.[^s4] Neither is a business process: TOGAF keeps processes separate and relates them to capabilities through their own relationship maps.[^s3][^s4]

## Place in the architecture method

In the TOGAF Architecture Development Method, business architecture is Phase B. It follows the Architecture Vision (Phase A) and is treated as the first architecture activity because the other domains depend on it.[^s1] A high-level capability map is often first sketched in Phase A; Phase B then builds baseline and target business architectures, analyses the gaps between them and proposes candidate components of the Architecture Roadmap.[^s1][^s3] Its outputs flow into the Architecture Definition Document.[^s1] The capabilities guide positions this work as a stable, organization-agnostic view that helps leaders prioritize investment.[^s3]

## On Salesforce programs

Salesforce Architects publishes capability maps as reference diagrams. It describes them as strategic planning tools that link business drivers, business and technical capabilities and the products that support them.[^s5] Its gallery includes a generic Business Capability Map template, industry-specific maps such as Loyalty Management and Data 360, and a Center of Excellence diagram showing how a CoE bridges executives and IT.[^s5] The Trailhead Diagramming Essentials unit shows the practice in miniature: an architect turns a conversation with the CEO into business drivers, groups capabilities into categories under them, marks the Salesforce technology behind each and flags new capabilities that still need to be built, then shares the diagram for leadership review.[^s6]

Practical gotchas: keep capabilities independent of today's org chart and system names, or the map will change with every reorganization.[^s3] Don't let a value stream turn into a swimlane process diagram; that is a different, more detailed artifact.[^s4] And start the business view before designing data and applications, since TOGAF treats it as the input to the other domains.[^s1]

## Connections

Business architecture is an architecture domain within `kt:enterprise-architecture`, its **broader** discipline, and TOGAF describes it in ADM Phase B, so it is **part of** `kt:togaf`.[^s1] Its main artifacts are `kt:capability-maps` and `kt:value-streams`, the latter analysed in workshops through `kt:value-stream-mapping`.[^s3][^s4] `kt:business-process-mapping` covers the processes that TOGAF relates to capabilities through capability/process maps.[^s3] Phase B's gap analysis feeds the candidate components of `kt:architecture-roadmaps`.[^s1] The discipline is **used by** the `kt:salesforce-architect`, who connects business drivers to Salesforce products, and by the `kt:business-analyst`, who works with the same stakeholders on what the business needs.[^s5][^s6]

## Sources

[^s1]: The Open Group, "TOGAF 9: Phase B: Business Architecture". https://pubs.opengroup.org/architecture/togaf9-doc/m/chap07.html (accessed 2026-12-08)
[^s2]: The Open Group, "TOGAF 9: Definitions". https://pubs.opengroup.org/architecture/togaf9-doc/arch/chap03.html (accessed 2026-12-08)
[^s3]: The Open Group, "TOGAF Series Guide to Business Capabilities". https://pubs.opengroup.org/togaf-standard/business-architecture/business-capabilities.html (accessed 2026-12-08)
[^s4]: The Open Group, "TOGAF Series Guide to Value Streams". https://pubs.opengroup.org/togaf-standard/business-architecture/value-streams.html (accessed 2026-12-08)
[^s5]: Salesforce Architects, "Capability Map (Reference Diagrams)". https://architect.salesforce.com/docs/architect/reference-diagrams/guide/section-capability-map (accessed 2026-12-08)
[^s6]: Trailhead, "Design a Business Capability Map (Diagramming Essentials)". https://trailhead.salesforce.com/content/learn/modules/diagramming-essentials/design-a-business-capability-map (accessed 2026-12-08)
