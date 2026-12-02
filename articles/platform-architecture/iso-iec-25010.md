---
id: kt:iso-iec-25010
type: ExternalConcept
title: ISO/IEC 25010
aliases: [ISO 25010, "ISO/IEC 25010:2023", SQuaRE product quality model, software product quality model]
domain: platform-architecture
summary: >-
  The international standard in the SQuaRE (Systems and software Quality Requirements and Evaluation) series that
  defines a product quality model of nine characteristics, each split into subcharacteristics, used as a shared
  vocabulary for specifying, measuring and evaluating the quality of software and ICT products, including Salesforce
  solutions.
release: "Winter '27"
status: concept
broader: [kt:software-engineering]
related: [kt:non-functional-requirements, kt:well-architected-framework, kt:testing-strategy, kt:code-analyzer, kt:section-508-accessibility, kt:iso-iec-25019]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: contrastsWith, object: kt:iso-iec-27001}
sources:
  - id: s1
    title: "ISO/IEC 25010:2023 Systems and software engineering — SQuaRE — Product quality model"
    publisher: International Organization for Standardization
    url: https://www.iso.org/standard/78176.html
    type: standards-body
    accessed: 2026-12-02
  - id: s2
    title: "ISO/IEC 25010:2023"
    publisher: IEC Webstore
    url: https://webstore.iec.ch/en/publication/90024
    type: standards-body
    accessed: 2026-12-02
  - id: s3
    title: "ISO/IEC 25010:2023 preview (foreword and introduction)"
    publisher: ANSI Webstore
    url: https://webstore.ansi.org/preview-pages/ISO/preview_ISO+IEC+25010-2023.pdf
    type: standards-body
    accessed: 2026-12-02
  - id: s4
    title: "ISO/IEC 25019:2023 Systems and software engineering — SQuaRE — Quality-in-use model"
    publisher: International Organization for Standardization
    url: https://www.iso.org/standard/78177.html
    type: standards-body
    accessed: 2026-12-02
  - id: s5
    title: "Salesforce Well-Architected Framework"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/well-architected/guide/framework.html
    type: official-docs
    accessed: 2026-12-02
  - id: s6
    title: "ISO/IEC 25010 explained"
    publisher: Sonar
    url: https://www.sonarsource.com/resources/library/iso-iec-25010-explained/
    type: partner
    accessed: 2026-12-02
created: 2026-12-02
---

# ISO/IEC 25010

**ISO/IEC 25010** is the international standard that defines a *product quality model* for software and ICT products. It belongs to the SQuaRE family (Systems and software Quality Requirements and Evaluation) and breaks product quality into nine characteristics, each subdivided into subcharacteristics. The model is meant as a common reference for specifying quality requirements, measuring them and evaluating a product, and ISO names developers, acquirers, quality assurance staff and independent evaluators as its users across the lifecycle.[^s1] The current text is the second edition, ISO/IEC 25010:2023, published in November 2023 by joint committee ISO/IEC JTC 1/SC 7 (Software and systems engineering); it runs to 22 pages.[^s1][^s2]

For Salesforce teams the standard matters less as something to certify against and more as a checklist and vocabulary. It turns vague goals ("the org should be fast and secure") into named qualities that can be written as measurable non-functional requirements and tested.[^s1][^s6]

## The nine characteristics

The 2023 model lists these product quality characteristics:[^s6]

- **Functional suitability**: completeness, correctness and appropriateness of the functions provided.[^s6]
- **Performance efficiency**: time behaviour, resource utilization and capacity.[^s6]
- **Compatibility**: co-existence with other products and interoperability.[^s6]
- **Interaction capability** (formerly usability): learnability, operability, user error protection, user engagement, inclusivity, user assistance and self-descriptiveness, among others.[^s3][^s6]
- **Reliability**: faultlessness (formerly maturity), availability, fault tolerance and recoverability.[^s3][^s6]
- **Security**: confidentiality, integrity, non-repudiation, accountability, authenticity and the new resistance subcharacteristic.[^s3][^s6]
- **Maintainability**: modularity, reusability, analysability, modifiability and testability.[^s6]
- **Flexibility** (formerly portability): adaptability, installability, replaceability and the new scalability subcharacteristic.[^s3][^s6]
- **Safety**: operational constraint, risk identification, fail safe, hazard warning and safe integration.[^s3][^s6]

## What changed in the 2023 edition

The 2023 edition cancels and replaces ISO/IEC 25010:2011. It revises only the product quality part: the old quality-in-use model moved to a separate standard, ISO/IEC 25019, and the overview of how to use quality models moved to ISO/IEC 25002.[^s3] Its scope widened from software to many kinds of ICT products and information systems. Safety became a new top-level characteristic, usability was replaced by interaction capability and portability by flexibility. Accessibility was split into inclusivity and user assistance, and user interface aesthetics became user engagement.[^s3] The result is nine characteristics where the 2011 model had eight.[^s6]

The companion ISO/IEC 25019:2023 defines a quality-in-use model of three characteristics. It describes the effect a product has on stakeholders when it is used in a specified context of use, rather than properties of the product itself.[^s4] An architect therefore uses 25010 to describe what the delivered system must be like, and 25019 to describe the outcomes users and the business should experience.

## Using it on Salesforce projects

Salesforce publishes its own quality framework, the Well-Architected Framework. It organizes guidance into five pillars: Trust, Reliability, Operational Excellence, Resource and Cost Optimization, and Fairness, each with design principles and patterns for review and trade-off discussions.[^s5] The pillars overlap heavily with ISO characteristics. Trust covers identity, data governance and secure development, which correspond to ISO's security. Reliability covers governor-limit headroom, asynchronous processing, load testing and disaster recovery, which touch ISO's reliability and performance efficiency. Fairness includes accessibility to WCAG 2.2 AA, which echoes interaction capability's inclusivity.[^s5][^s6]

A practical pattern is to use the ISO list as a completeness check during requirements gathering: walk each characteristic and ask whether the solution has a measurable target for it. Then express each target in platform terms, such as a page load goal, a governor-limit ceiling or a recovery time objective, and map it to the matching Well-Architected guidance.[^s1][^s5]

## Gotchas

- Older Salesforce material and many templates still use 2011 terms such as usability, portability and maturity; map them to the 2023 names rather than treating them as different qualities.[^s3]
- The standard names qualities but does not set target values. Thresholds still have to be agreed with stakeholders and verified by tests.[^s1]
- Tooling claims vary. Vendors such as Sonar present static analysis as evidence for some characteristics (for example maintainability and security), but no tool covers the whole model.[^s6]

## Connections

ISO/IEC 25010 is a narrower part of `kt:software-engineering`, the discipline whose quality knowledge area it formalizes. It gives a standard vocabulary for `kt:non-functional-requirements`, which **implement** it. It is related to `kt:well-architected-framework`, Salesforce's own pillar-based view of solution quality, and to `kt:testing-strategy` and `kt:code-analyzer`, which produce the evidence that quality targets are met. It is related to `kt:section-508-accessibility` because inclusivity and user assistance cover accessibility. It is **used by** `kt:salesforce-architect` when framing quality requirements. It is related to `kt:iso-iec-25019`, the companion quality-in-use model split out of it in 2023. It **contrasts with** `kt:iso-iec-27001`, which certifies an organization's security management system rather than describing a product's qualities.[^s1][^s3][^s4][^s5]

## Sources
[^s1]: International Organization for Standardization, "ISO/IEC 25010:2023 Systems and software engineering — SQuaRE — Product quality model". https://www.iso.org/standard/78176.html (accessed 2026-12-02)
[^s2]: IEC Webstore, "ISO/IEC 25010:2023". https://webstore.iec.ch/en/publication/90024 (accessed 2026-12-02)
[^s3]: ANSI Webstore, "ISO/IEC 25010:2023 preview (foreword and introduction)". https://webstore.ansi.org/preview-pages/ISO/preview_ISO+IEC+25010-2023.pdf (accessed 2026-12-02)
[^s4]: International Organization for Standardization, "ISO/IEC 25019:2023 Systems and software engineering — SQuaRE — Quality-in-use model". https://www.iso.org/standard/78177.html (accessed 2026-12-02)
[^s5]: Salesforce Architects, "Salesforce Well-Architected Framework". https://architect.salesforce.com/docs/architect/well-architected/guide/framework.html (accessed 2026-12-02)
[^s6]: Sonar, "ISO/IEC 25010 explained". https://www.sonarsource.com/resources/library/iso-iec-25010-explained/ (accessed 2026-12-02)
