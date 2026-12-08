---
id: kt:iso-iec-17020
type: ExternalConcept
title: ISO/IEC 17020
aliases: [ISO/IEC 17020:2026, ISO/IEC 17020:2012, ISO 17020, requirements for bodies performing inspection, inspection body standard]
domain: public-sector-and-compliance
summary: >-
  The ISO/CASCO conformity-assessment standard setting requirements for the competence, impartiality and consistent
  operation of inspection bodies; accreditation against it (through A2LA's Cybersecurity Inspection Body Program) is the
  foundation of FedRAMP recognition for independent assessors (3PAOs).
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:third-party-assessment-organization, kt:fedramp, kt:fedramp-20x, kt:iso-iec-27001, kt:soc-2]
relations:
  - {predicate: consumedBy, object: kt:fedramp}
sources:
  - id: s1
    title: "ISO/IEC 17020:2026 Conformity assessment — Requirements for bodies performing inspection"
    publisher: ISO
    url: https://www.iso.org/standard/17020
    type: standards-body
    accessed: 2026-12-08
  - id: s2
    title: "2026 Revision of ISO/IEC 17020: What Changes Are Coming and How ANAB Is Preparing Inspection Bodies"
    publisher: ANSI National Accreditation Board (ANAB)
    url: https://blog.ansi.org/anab/iso-iec-17020-2026-revision-changes-inspection/
    type: standards-body
    accessed: 2026-12-08
  - id: s3
    title: "Adaptation of the accreditation of inspection bodies to the new ISO/IEC 17020:2026 standard"
    publisher: State Secretariat for Economic Affairs (SECO), Switzerland
    url: https://www.seco.admin.ch/en/adaptation-accreditation-inspection-bodies-new-standard-17020-2026
    type: government
    accessed: 2026-12-08
  - id: s4
    title: "A2LA Launches Cybersecurity Inspection Body Program"
    publisher: A2LA (American Association for Laboratory Accreditation)
    url: https://a2la.org/a2la-launches-cybersecurity-inspection-body-program/
    type: standards-body
    accessed: 2026-12-08
  - id: s5
    title: "FedRAMP Recognition of Independent Assessment Services (FedRAMP Consolidated Rules for 2026)"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/2026/assessors/rules/fedramp-recognition/
    type: government
    accessed: 2026-12-08
created: 2026-12-08
---

# ISO/IEC 17020

**ISO/IEC 17020** is the international conformity-assessment standard for inspection bodies. Published by ISO through its conformity-assessment committee, ISO/CASCO, it specifies requirements for the competence, impartiality and consistent operation of organizations that inspect things.[^s1] Inspection here is broad: ISO describes it as examining an item and determining its conformity with requirements, and the scope covers materials, products, plants, installations, processes and services across their lifecycle, from design through operation and maintenance.[^s1] The standard is written to serve as the requirements document for accreditation, peer assessment or other assessments of an inspection body.[^s1] For Salesforce practitioners in the public sector it matters indirectly but decisively: the independent assessors who test cloud offerings for FedRAMP are accredited as inspection bodies under it.[^s4][^s5]

## Editions and the 2026 revision

The current text is the third edition, ISO/IEC 17020:2026, a 23-page standard published in March 2026; the earlier edition dated from 2012.[^s1][^s3] The revision renamed it "Requirements for bodies performing inspection", which ANAB, a US accreditation body, says reflects wider applicability and alignment with the rest of the ISO/IEC 17000 family.[^s2] ANAB also describes strengthened impartiality and confidentiality requirements (identifying, managing and documenting risks), clarified complaints and appeals handling, and management-system elements harmonized with ISO/IEC 17025 and ISO/IEC 17065.[^s2] ISO's own FAQ names the biggest change as the independence classification: the old three types of inspection body (A, B and C) collapse into two, Type A and Type non-A, alongside added risk-based thinking, more flexible requirements and new provisions on controlling data and information.[^s1]

Accredited bodies do not switch overnight. Switzerland's accreditation service, for example, announced a three-year transition period from the March 27, 2026 publication date, with its own guidance documents issued in October 2026.[^s3] Check your accreditation body's transition plan rather than assuming one date applies everywhere.[^s2][^s3]

## Why it underpins FedRAMP assessors

In 2018 A2LA launched a Cybersecurity Inspection Body Program: third-party accreditation that independently reviews an organization's compliance with ISO/IEC 17020 plus technical requirements for a chosen scope such as SOC 2, HIPAA/HITECH or PCI.[^s4] Applicants also pass a technical proficiency exercise at the Baltimore Cyber Range, and the release said a firm wanting FedRAMP 3PAO status had to hold that accreditation for at least a year and meet FedRAMP-specific requirements in A2LA's R311.[^s4] FedRAMP's Consolidated Rules for 2026, effective July 4, 2026, keep that foundation: assessors must obtain and maintain accreditation through A2LA's Cybersecurity Inspection Body Program to be recognized, recognition is removed immediately when A2LA reports a lapse, and assessors must complete at least two assessments for Class B, C or D certifications every two years.[^s5]

## Practical notes

- Ask an assessor which edition of ISO/IEC 17020 its accreditation currently covers during the 2026 transition window.[^s2][^s3]
- ISO/IEC 17020 accredits the inspecting body, not your system; it is not a security control catalogue like ISO/IEC 27001 or NIST SP 800-53.[^s1][^s4]
- A lapsed A2LA accreditation ends FedRAMP recognition, so confirm an assessor's status before contracting.[^s5]

## Connections

ISO/IEC 17020 sits among the security and compliance frameworks (`kt:security-compliance-frameworks`) but at a different layer: it governs who may assess, while frameworks such as ISO/IEC 27001 (`kt:iso-iec-27001`) define what is assessed.[^s1][^s4] It is `consumedBy` FedRAMP (`kt:fedramp`), whose recognition of a Third Party Assessment Organization (`kt:third-party-assessment-organization`) depends on A2LA accreditation built on it; the 2026 recognition rules keep that requirement, which is why it remains relevant next to the FedRAMP 20x modernization (`kt:fedramp-20x`) described in its own node.[^s4][^s5] The same inspection-body accreditation can cover attestation scopes such as SOC 2 (`kt:soc-2`).[^s4]

## Sources

[^s1]: ISO, "ISO/IEC 17020:2026 Conformity assessment — Requirements for bodies performing inspection". https://www.iso.org/standard/17020 (accessed 2026-12-08)
[^s2]: ANAB, "2026 Revision of ISO/IEC 17020: What Changes Are Coming and How ANAB Is Preparing Inspection Bodies". https://blog.ansi.org/anab/iso-iec-17020-2026-revision-changes-inspection/ (accessed 2026-12-08)
[^s3]: SECO, "Adaptation of the accreditation of inspection bodies to the new ISO/IEC 17020:2026 standard". https://www.seco.admin.ch/en/adaptation-accreditation-inspection-bodies-new-standard-17020-2026 (accessed 2026-12-08)
[^s4]: A2LA, "A2LA Launches Cybersecurity Inspection Body Program" (2018). https://a2la.org/a2la-launches-cybersecurity-inspection-body-program/ (accessed 2026-12-08)
[^s5]: FedRAMP, "FedRAMP Recognition of Independent Assessment Services", Consolidated Rules for 2026. https://www.fedramp.gov/2026/assessors/rules/fedramp-recognition/ (accessed 2026-12-08)
