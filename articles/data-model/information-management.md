---
id: kt:information-management
type: ExternalConcept
title: Information Management
aliases: [information resources management, IRM, enterprise information management, information lifecycle management]
domain: data-model
summary: >-
  The management discipline that plans, controls and governs an organization's information assets, from creation
  or collection through use, storage and final disposition, so they serve the mission; it is the wider practice
  that contains data management and records management.
release: "Winter '27"
status: concept
broader: [kt:management]
related: [kt:data-governance, kt:data-classification, kt:archiving-strategy, kt:nist-risk-management-framework]
relations:
  - {predicate: hasPart, object: kt:data-management}
  - {predicate: hasPart, object: kt:records-management}
sources:
  - id: s1
    title: "information resources management (IRM) - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/information_resources_management
    type: standards-body
    accessed: 2026-12-04
  - id: s2
    title: "information life cycle - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/information_life_cycle
    type: standards-body
    accessed: 2026-12-04
  - id: s3
    title: "Information Management Policy - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/information_management_policy
    type: standards-body
    accessed: 2026-12-04
  - id: s4
    title: "data management - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/data_management
    type: standards-body
    accessed: 2026-12-04
  - id: s5
    title: "Frequently Asked Questions about Records Management in General"
    publisher: U.S. National Archives and Records Administration
    url: https://www.archives.gov/records-mgmt/faqs/general.html
    type: government
    accessed: 2026-12-04
  - id: s6
    title: "36 CFR Part 1220 -- Federal Records; General"
    publisher: eCFR, Office of the Federal Register (NARA regulations)
    url: https://www.ecfr.gov/current/title-36/chapter-XII/subchapter-B/part-1220
    type: government
    accessed: 2026-12-04
created: 2026-12-04
---

# Information Management

Information management is the practice of treating information as an organizational resource that is planned, controlled and governed rather than left to accumulate wherever applications happen to store it. U.S. federal usage, which NIST's glossary records under the name information resources management (IRM), defines it as managing information resources to accomplish agency missions and improve agency performance; the definition traces to 44 U.S.C. 3502 via CNSSI 4009-2022.[^s1] It is broader than any single system: it covers the policies that decide what information is collected, how it is handled while in use and when it is retired.[^s1][^s3]

## The information life cycle

The organizing idea of the discipline is that information passes through a sequence of stages. NIST, drawing on OMB Circular A-130, describes the information life cycle as six stages: creation or collection, processing, dissemination, use, storage and disposition, where disposition includes destruction and deletion.[^s2] Each stage raises different questions, such as who may create a record, where it is stored and when it may be purged, and an information management program assigns an owner and a rule to each.[^s2][^s3]

Those rules are anchored in a written policy. NIST SP 800-152 describes an information management policy as an organization's top-level statement of what information is collected or created and how it is to be managed.[^s3] Lower-level standards, classification schemes and retention schedules then implement that policy.[^s3][^s6]

## Data management and records management inside it

Two narrower disciplines sit inside information management. **Data management**, in the DAMA-DMBOK wording that NIST also cites, is the development, execution and supervision of plans, policies, programs and practices that protect and enhance the value of data and information assets across their life cycles.[^s4] It focuses on structured data quality, architecture, integration and operations.[^s4]

**Records management** focuses on information that must be kept as evidence of business. NARA describes it as the systematic control of creating, maintaining, using and disposing of records, and summarizes the records life cycle as creation or receipt, maintenance and use, and disposition.[^s5] For U.S. federal agencies, 36 CFR Part 1220 sets the policies for agency records management programs and states that the regulations conform to ISO 15489-1, the international records management standard.[^s6] The same regulation defines a records schedule, a retention period and the split between temporary records, which may be destroyed when their retention period ends, and permanent records, which are preserved in the National Archives; unscheduled records must be treated as permanent until a disposition is approved.[^s6]

## Why it matters on Salesforce

A Salesforce org is one of many information systems an organization runs, so information management decisions arrive in the org as concrete design choices. The life-cycle view explains why a Salesforce data strategy needs a defined disposition stage: data retained forever inflates storage and query cost and may breach retention obligations, while data deleted too early can destroy records the organization was required to keep.[^s2][^s6] A practical gotcha follows from the regulations: for electronic records, the metadata describing a document's history, tracking and management is defined as preserved contextual information, so audit fields and history tables can matter as much as the record itself.[^s6] NARA also notes that file plans, taxonomies and data dictionaries are maintenance tools, which maps to keeping object and field documentation current.[^s5] Public-sector teams in particular should confirm whether Salesforce objects hold federal records before configuring purge jobs.[^s6]

## Connections

Information management is a branch of `kt:management`, applying planning and control to information as a resource.[^s1] It **has part** `kt:data-management`, the DAMA-defined discipline for data assets already written in this graph, and `kt:records-management`, the evidential-records discipline governed for U.S. agencies by 36 CFR 1220.[^s4][^s6] It is related to `kt:data-governance`, which supplies the accountability its policies require, and to `kt:data-classification`, which labels information so handling rules can apply.[^s3] It is related to `kt:archiving-strategy`, the Salesforce-side implementation of the storage and disposition stages, and to `kt:nist-risk-management-framework`, whose SP 800-37 glossary entry is the source of the six-stage life cycle used here.[^s2]

## Sources
[^s1]: NIST CSRC, "information resources management (IRM) - Glossary". https://csrc.nist.gov/glossary/term/information_resources_management (accessed 2026-12-04)
[^s2]: NIST CSRC, "information life cycle - Glossary". https://csrc.nist.gov/glossary/term/information_life_cycle (accessed 2026-12-04)
[^s3]: NIST CSRC, "Information Management Policy - Glossary". https://csrc.nist.gov/glossary/term/information_management_policy (accessed 2026-12-04)
[^s4]: NIST CSRC, "data management - Glossary". https://csrc.nist.gov/glossary/term/data_management (accessed 2026-12-04)
[^s5]: U.S. National Archives and Records Administration, "Frequently Asked Questions about Records Management in General". https://www.archives.gov/records-mgmt/faqs/general.html (accessed 2026-12-04)
[^s6]: eCFR, "36 CFR Part 1220 -- Federal Records; General". https://www.ecfr.gov/current/title-36/chapter-XII/subchapter-B/part-1220 (accessed 2026-12-04)
