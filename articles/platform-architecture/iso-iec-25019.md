---
id: kt:iso-iec-25019
type: ExternalConcept
title: ISO/IEC 25019
aliases: [ISO 25019, "ISO/IEC 25019:2023", SQuaRE quality-in-use model, quality in use model]
domain: platform-architecture
summary: >-
  The SQuaRE standard, split out of ISO/IEC 25010 in 2023, that defines a quality-in-use model of three
  characteristics (beneficialness, freedom from risk and acceptability) describing the effect a system has on its
  stakeholders when used in a specified context, as opposed to the properties of the product itself.
release: "Winter '27"
status: concept
broader: [kt:software-engineering]
related: [kt:non-functional-requirements, kt:user-acceptance-testing, kt:success-metrics-and-kpis, kt:well-architected-framework]
relations:
  - {predicate: contrastsWith, object: kt:iso-iec-25010}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "ISO/IEC 25019:2023 Systems and software engineering — SQuaRE — Quality-in-use model"
    publisher: International Organization for Standardization
    url: https://www.iso.org/standard/78177.html
    type: standards-body
    accessed: 2026-12-07
  - id: s2
    title: "ISO/IEC 25019:2023"
    publisher: IEC Webstore
    url: https://webstore.iec.ch/publication/90105
    type: standards-body
    accessed: 2026-12-07
  - id: s3
    title: "From Standards to Practice: A Position on Challenges in Operationalizing Software Quality-in-Use"
    publisher: Montana State University (Hastings and Reinhold)
    url: https://fdn.montana.edu/cyber/products/From%20Standards%20to%20Practice.pdf
    type: academic
    accessed: 2026-12-07
  - id: s4
    title: "ISO/IEC 25019 - Quality-in-use model"
    publisher: arc42 Quality Model
    url: https://quality.arc42.org/standards/iso-25019
    type: community
    accessed: 2026-12-07
  - id: s5
    title: "Well-Architected Framework"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/well-architected/guide/framework.html
    type: official-docs
    accessed: 2026-12-07
  - id: s6
    title: "Legacy Framework Mapping (Well-Architected)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/well-architected/guide/tea-pillar-mapping.html
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# ISO/IEC 25019

**ISO/IEC 25019** is the international standard in the SQuaRE series (Systems and software Quality Requirements and Evaluation) that defines a **quality-in-use model**. The model has three characteristics, each broken into subcharacteristics, that describe how a product or system affects its stakeholders when it is used in a specified context of use.[^s1] The first edition, ISO/IEC 25019:2023, was published on 24 November 2023 by joint committee ISO/IEC JTC 1/SC 7 (Software and systems engineering); it runs to 31 pages and sits under ICS 35.080.[^s1][^s2]

Where its companion ISO/IEC 25010 describes what a delivered product is like, 25019 describes what using it achieves: the outcome of the interaction, seen from the stakeholders' side.[^s4] The quality-in-use model used to live inside ISO/IEC 25010:2011 and was moved into this separate standard when the product quality model was revised in 2023.[^s4]

## The model

The standard frames quality in use as how far a system, used in a given context, meets or exceeds stakeholders' needs for beneficial outcomes.[^s3] Its three characteristics and their subcharacteristics are:[^s3][^s4]

- **Beneficialness**: how much benefit people get from using the product, through usability (effectiveness, efficiency, satisfaction), accessibility and suitability.[^s3][^s4]
- **Freedom from risk**: how well risks to economic status, human life, health, society, financial values, enterprise activities or the environment are mitigated.[^s4]
- **Acceptability**: how favourably people respond to accepting or installing the product, through experience, trustworthiness and compliance.[^s3][^s4]

Freedom from risk is split into freedom from economic risk, from environmental and societal risk, from health risk and from human life risk.[^s4] Note that usability is a subcharacteristic of beneficialness here, not a top-level characteristic as it was in older models.[^s3]

## Scope and intended use

ISO says the model applies across information systems and IT service systems, covering both computer systems and software products in use. It is meant for specifying, measuring, evaluating and improving quality in use.[^s1] Because quality in use only makes sense against a context of use, the context has to be specified again whenever it changes.[^s1] The intended users are developers, acquirers, quality assurance and control staff, and independent evaluators.[^s2] Listed applications include validating quality-in-use requirements, setting design objectives and acceptance criteria, defining measures for the consequences of use, ethics evaluation and supporting digitalization governance.[^s1][^s2]

## Measuring it (and a common trap)

A position paper from Montana State University argues that many studies reduce quality in use to usability testing, such as task success, errors and satisfaction questionnaires. That leaves out trust, compliance, organizational impact and risk.[^s3] Usability is necessary but not sufficient. The authors recommend three practices. First, define the context of use and each quality-in-use construct explicitly, with a table mapping concepts to instruments and data sources. Second, combine subjective feedback with objective log or performance data. Third, report results, including negative ones, against shared templates.[^s3] They also note that product metrics such as performance or reliability influence quality in use but do not on their own show that use is beneficial, acceptable or low-risk.[^s3]

## Using it on Salesforce projects

Salesforce's Well-Architected Framework does not name quality in use, but several of its five pillars touch the same ground. Fairness covers accessibility testing to WCAG 2.2 AA, transparency and human oversight. Trust covers security, privacy and governance, which bear on trustworthiness, compliance and freedom from risk.[^s5] In the legacy Trusted, Easy, Adaptable framework, the "Engaging" part of Easy carried user-experience guidance; that guidance, including device equivalence and form cognitive load, now lives mainly under Fairness.[^s6]

In practice, 25019 is a checklist for the outcome side of a project. Write acceptance criteria in user acceptance testing and adoption KPIs that test beneficialness (did users complete the work faster and more accurately?), acceptability (do they trust and keep using the solution?) and freedom from risk (does it reduce financial, compliance or safety exposure?).[^s1][^s3] Then measure them again after go-live, because quality in use is realized only in real use.[^s3]

## Connections

ISO/IEC 25019 is a narrower part of `kt:software-engineering`, alongside the rest of SQuaRE.[^s1] It **contrasts with** `kt:iso-iec-25010`, which describes product quality, while 25019 describes the effects of use; the two are often confused because they were one standard until 2023.[^s4] It is related to `kt:non-functional-requirements` and `kt:user-acceptance-testing`, where quality-in-use requirements become acceptance criteria.[^s1] It is related to `kt:success-metrics-and-kpis`, which measure outcomes after go-live.[^s3] It is related to `kt:well-architected-framework`, whose Fairness and Trust pillars cover overlapping concerns.[^s5] It is **used by** `kt:salesforce-architect` when framing outcome-based quality goals.[^s1]

## Sources
[^s1]: International Organization for Standardization, "ISO/IEC 25019:2023 Systems and software engineering — SQuaRE — Quality-in-use model". https://www.iso.org/standard/78177.html (accessed 2026-12-07)
[^s2]: IEC Webstore, "ISO/IEC 25019:2023". https://webstore.iec.ch/publication/90105 (accessed 2026-12-07)
[^s3]: Hastings and Reinhold, Montana State University, "From Standards to Practice: A Position on Challenges in Operationalizing Software Quality-in-Use". https://fdn.montana.edu/cyber/products/From%20Standards%20to%20Practice.pdf (accessed 2026-12-07)
[^s4]: arc42 Quality Model, "ISO/IEC 25019 - Quality-in-use model". https://quality.arc42.org/standards/iso-25019 (accessed 2026-12-07)
[^s5]: Salesforce Architects, "Well-Architected Framework". https://architect.salesforce.com/docs/architect/well-architected/guide/framework.html (accessed 2026-12-07)
[^s6]: Salesforce Architects, "Legacy Framework Mapping (Well-Architected)". https://architect.salesforce.com/docs/architect/well-architected/guide/tea-pillar-mapping.html (accessed 2026-12-07)
