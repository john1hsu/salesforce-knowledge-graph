---
id: kt:enterprise-architecture
type: ExternalConcept
title: Enterprise Architecture
aliases: [EA, enterprise architecture practice, enterprise architecture management]
domain: architecture-practice
summary: >-
  The discipline of describing an organization's business, data, applications and technology as one whole, with a
  baseline, a target and a transition plan between them; Salesforce programs in large organizations are scoped,
  sequenced and governed inside it.
release: "Winter '27"
status: concept
broader: [kt:it-governance]
related: [kt:system-landscape-diagrams, kt:current-state-assessment, kt:org-strategy]
relations:
  - {predicate: hasPart, object: kt:business-architecture}
  - {predicate: hasPart, object: kt:architecture-roadmaps}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "The TOGAF Standard: Introduction and Core Concepts, 3. Core Concepts"
    publisher: The Open Group
    url: https://pubs.opengroup.org/togaf-standard/introduction/chap03.html
    type: standards-body
    accessed: 2026-12-09
  - id: s2
    title: "enterprise architecture (EA) - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/enterprise_architecture
    type: standards-body
    accessed: 2026-12-09
  - id: s3
    title: "GAO-10-846G, Organizational Transformation: A Framework for Assessing and Improving Enterprise Architecture Management (Version 2.0)"
    publisher: U.S. Government Accountability Office
    url: https://www.gao.gov/assets/a77237.html
    type: government
    accessed: 2026-12-09
  - id: s4
    title: "federal enterprise architecture (FEA) - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/federal_enterprise_architecture
    type: standards-body
    accessed: 2026-12-09
  - id: s5
    title: "Get Support from Salesforce Architects"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-architects/get-support-from-salesforce-architects
    type: official-learning
    accessed: 2026-12-09
created: 2026-12-09
---

# Enterprise Architecture

Enterprise architecture (EA) is the practice of describing an organization as a whole system: what it does, the information it needs to do it, and the technology that supports it, together with a plan for moving from today's state to a desired one. US federal guidance, as collected in the NIST glossary, defines EA as a strategic information asset base. It covers the mission, the information and technologies the mission needs, and the transitional process for adopting new technology as needs change. It also says an EA includes a baseline architecture, a target architecture and a sequencing plan.[^s2] A second NIST definition is narrower and more technical: a description of all of an enterprise's information systems, how they are configured and how they are integrated.[^s2]

EA is not a Salesforce product. Salesforce architects meet it whenever a CRM program has to fit an enterprise's wider strategy, standards and portfolio of systems.[^s5]

## Core ideas

The Open Group's TOGAF standard frames EA as the thing an architecture framework exists to produce, use and maintain.[^s1] It borrows the ISO/IEC/IEEE 42010 definition of architecture: the fundamental concepts or properties of a system, embodied in its elements, relationships and design principles. It adds a second sense: the structure of components and the principles that govern their design and evolution over time.[^s1] TOGAF divides an EA into four commonly accepted domains, which are business, data, application and technology.[^s1] It describes EA as a framework for change that is linked to strategic direction and business value.[^s1]

GAO's management framework describes the content of an EA in a similar way. It is an "as-is" snapshot, a "to-be" snapshot and a transition road map between them. GAO calls it a blueprint for organizational transformation and IT modernization, and a living document that has to be kept current.[^s3] GAO credits well-used EAs with cost savings through consolidation and reuse, better information sharing and better service delivery. It names duplicative, poorly integrated systems as the usual result of not having one.[^s3]

## History and frameworks

GAO traces the concept to the mid-1980s, citing John Zachman's framework and a 1989 NIST publication as early milestones.[^s3] In the US government, the Clinger-Cohen Act of 1996 and the E-Government Act of 2002 made EA a management requirement. Frameworks followed, including the Federal Enterprise Architecture Framework (1999), the Treasury framework (2000) and the DoD Architecture Framework (2003).[^s3] NIST describes the Federal Enterprise Architecture as an OMB framework for improving EA across government. Its aim is to find chances to simplify processes and unify work across agencies.[^s4] In industry, TOGAF is the most widely used open framework. TOGAF itself notes that it can be combined with other frameworks such as ITIL, COBIT, CMMI and PRINCE2.[^s1]

## Governance and maturity

TOGAF says an EA practice needs a firm operational footing and treats architecture governance as central to it.[^s1] GAO's Enterprise Architecture Management Maturity Framework gives a benchmark for that. It has seven stages, from Stage 0 (creating EA awareness) to Stage 6 (continuously improving the EA to achieve corporate optimization), and 59 building-block elements of EA management.[^s3] The stages are cumulative: an organization first commits and sets up management foundations, then builds and uses initial versions, then expands the EA toward institutional transformation.[^s3]

## Salesforce context

Salesforce describes its own architects as strategic advisers for enterprise architecture. It says they help align the Salesforce roadmap to business strategy, keep architectural complexity down, and help unify data sources and Salesforce orgs.[^s5] In practice the enterprise architecture team supplies the principles, target state and governance checkpoints. The Salesforce team shows how its org design, integrations and data model fit the enterprise's systems and target state.[^s3][^s5] This is where decisions such as single-org versus multi-org, the system of record for each data entity, and the order of migrations are settled. Those questions concern the whole portfolio, not one platform.[^s1][^s5]

## Connections

EA sits under `kt:it-governance`, because GAO and TOGAF both treat it as a governed management practice, not a one-off design.[^s1][^s3] It **has part** `kt:business-architecture`, the first of TOGAF's four domains.[^s1] It also **has part** `kt:architecture-roadmaps`, the transition plan or sequencing plan that every definition above includes.[^s2][^s3] It is **used by** the `kt:salesforce-architect`, whom Salesforce positions as an enterprise architecture adviser.[^s5] Related nodes give its "as-is" view, `kt:current-state-assessment` and `kt:system-landscape-diagrams`.[^s3] They also cover `kt:org-strategy`, the Salesforce-specific decision that EA most often constrains.[^s5] The framework most often used to run it is described in `kt:togaf`.[^s1]

## Sources
[^s1]: The Open Group, "The TOGAF Standard: Introduction and Core Concepts, 3. Core Concepts". https://pubs.opengroup.org/togaf-standard/introduction/chap03.html (accessed 2026-12-09)
[^s2]: NIST CSRC, "enterprise architecture (EA) - Glossary". https://csrc.nist.gov/glossary/term/enterprise_architecture (accessed 2026-12-09)
[^s3]: U.S. GAO, "GAO-10-846G, Organizational Transformation: A Framework for Assessing and Improving Enterprise Architecture Management (Version 2.0)". https://www.gao.gov/assets/a77237.html (accessed 2026-12-09)
[^s4]: NIST CSRC, "federal enterprise architecture (FEA) - Glossary". https://csrc.nist.gov/glossary/term/federal_enterprise_architecture (accessed 2026-12-09)
[^s5]: Salesforce Trailhead, "Get Support from Salesforce Architects". https://trailhead.salesforce.com/content/learn/modules/salesforce-architects/get-support-from-salesforce-architects (accessed 2026-12-09)
