---
id: kt:iso-iec-29100
type: ExternalConcept
title: ISO/IEC 29100
aliases: [ISO 29100, "ISO/IEC 29100:2024", "ISO/IEC 29100:2011", ISO privacy framework, ISO/IEC privacy framework]
domain: public-sector-and-compliance
summary: >-
  The ISO/IEC privacy framework: a common vocabulary for personally identifiable information (PII), four actor
  roles (PII principal, controller, processor and third party) and eleven privacy principles that later ISO/IEC
  privacy standards build on; the second edition (2024) is current.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks, kt:data-governance]
related: [kt:general-data-protection-regulation, kt:privacy-impact-assessment, kt:privacy-center, kt:shared-responsibility-model, kt:iso-iec-27001]
relations:
  - {predicate: consumedBy, object: kt:iso-iec-27018}
  - {predicate: consumedBy, object: kt:iso-iec-27701}
sources:
  - id: s1
    title: "ISO/IEC 29100:2024 Information technology — Security techniques — Privacy framework"
    publisher: ISO
    url: https://www.iso.org/standard/85938.html
    type: standards-body
    accessed: 2026-12-17
  - id: s2
    title: "ISO/IEC 29100:2024 (catalogue record and preview of the standard's text)"
    publisher: iTeh Standards
    url: https://standards.iteh.ai/catalog/standards/iso/68c5a927-d825-428e-902d-644b5ddac8fc/iso-iec-29100-2024
    type: standards-body
    accessed: 2026-12-17
  - id: s3
    title: "Privacy Design Strategies"
    publisher: Jaap-Henk Hoepman (TNO and Radboud University Nijmegen), arXiv
    url: https://arxiv.org/pdf/1210.6621
    type: academic
    accessed: 2026-12-17
  - id: s4
    title: "Standardization landscape for privacy: Part 2 — ISO/IEC"
    publisher: IAPP
    url: https://www.iapp.org/news/a/standardization-landscape-for-privacy-part-2-iso-iec
    type: community
    accessed: 2026-12-17
  - id: s5
    title: "ISO/IEC 27701:2025 (preview)"
    publisher: ISO, via ANSI Webstore
    url: https://webstore.ansi.org/preview-pages/ISO/preview_ISO+IEC+27701-2025.pdf
    type: standards-body
    accessed: 2026-12-17
  - id: s6
    title: "Data Processing Addendum (Revision April 2026)"
    publisher: Salesforce
    url: https://www.salesforce.com/wp-content/uploads/sites/4/documents/legal/Agreements/data-processing-addendum.pdf
    type: official-docs
    accessed: 2026-12-17
  - id: s7
    title: "Data Protection Impact Assessments & Salesforce Services"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/legal/Privacy/dpia-and-salesforce-services.pdf
    type: official-docs
    accessed: 2026-12-17
created: 2026-12-17
---

# ISO/IEC 29100

ISO/IEC 29100 is the international **privacy framework** for information and communication technology systems. It sets common privacy terminology, defines the actors who process personally identifiable information (PII) and their roles, describes privacy safeguarding considerations, and points to known privacy principles.[^s1] It is aimed at anyone who specifies, buys, designs, builds, tests, runs or maintains systems that need privacy controls.[^s1] For a Salesforce architect it is mostly background: it supplies the words and principles that more specific privacy standards reuse.[^s4]

## Edition and status

The current text is the second edition, ISO/IEC 29100:2024, published in February 2024 at 22 pages by the joint committee ISO/IEC JTC 1/SC 27.[^s1] It replaces the 2011 edition and folds in that edition's 2018 amendment.[^s2] The foreword calls it a minor revision: it adds a normative references clause, renames the term "secondary use" to "secondary purpose", and updates the bibliography.[^s2] Material written against the 2011 edition therefore remains largely usable.

## The actors

The standard names four kinds of actor.[^s2]

- **PII principal**: the natural person the information relates to; "data subject" is an accepted synonym.[^s2]
- **PII controller**: the party that decides the purposes and means of processing. It stays responsible even when it instructs others to process.[^s2]
- **PII processor**: a party that processes PII on behalf of a controller and under its instructions.[^s2]
- **Third party**: anyone other than the principal, the controller, the processor and the people working under their direct authority.[^s2]

PII itself is defined broadly. It covers information that can be used to link to a person, and information that is or might be linked to a person directly or indirectly. Identifiability is judged by the means reasonably available to the holder or to anyone else.[^s2]

## The eleven principles

Clause 6 lists the principles;[^s2] the short explanations below follow Hoepman's academic summary of the first edition.[^s3]

1. **Consent and choice**: present the choices and obtain consent.[^s3]
2. **Purpose legitimacy and specification**: comply with the law and tell people the purpose.[^s3]
3. **Collection limitation**: collect only what the purpose needs.[^s3]
4. **Data minimization**: minimize the PII processed and who can see it, and delete it when it is no longer needed.[^s3]
5. **Use, retention and disclosure limitation**: use, keep and share only as far as the purpose requires.[^s3]
6. **Accuracy and quality**: keep data correct, current and relevant, and check it periodically.[^s3]
7. **Openness, transparency and notice**: explain policies, processing and how to get access.[^s3]
8. **Individual participation and access**: give people a real way to review their data.[^s3]
9. **Accountability**: document policies, assign responsibility, train staff and report breaches.[^s3]
10. **Information security**: protect PII in proportion to assessed risk.[^s3]
11. **Privacy compliance**: verify and demonstrate that systems meet legal requirements.[^s3]

## Applying it to Salesforce

Salesforce's contract terms use closely matching roles. Its Data Processing Addendum defines a controller as the entity that determines the purposes and means of processing, and a processor as the entity that processes personal data on the controller's behalf.[^s6] The customer acts as controller or processor, and Salesforce processes personal data only on the customer's documented instructions.[^s6] The role definitions line up, but that alone does not mean the addendum implements ISO/IEC 29100.[^s2][^s6]

That split shows who must act on each principle. Salesforce says customers choose what data to submit and how long to keep it, and that Salesforce generally doesn't delete customer data during a subscription unless told to.[^s7] Collection limitation, minimization and retention are therefore design decisions for the org's owner, not something the platform settles by default.[^s7] Salesforce also places responsibility for data subject rights with the customer as controller.[^s7]

## Limits and gotchas

- **It is a framework, not a certificate.** For an auditable management system, look to ISO/IEC 27701, which contains requirements and normative controls for controllers and processors.[^s5]
- **The principles overlap.** Hoepman argues that collection limitation, data minimization and use limitation express much the same need, and that the set is only partly useful for system design.[^s3]
- **It does not replace law.** Legal and regulatory factors are one input to its safeguarding requirements, next to contractual and business factors.[^s2]
- **Check the edition cited.** Articles and older standards often cite the 2011 edition, which ISO now lists as withdrawn.[^s1][^s4]

## When to use it (and when not)

Use it to agree on vocabulary across legal, security and delivery teams, or as a checklist of principles when reviewing a data model. For detailed controls, use a standard that builds on it: ISO/IEC 27018 for public cloud processors, ISO/IEC 29134 for privacy impact assessments, or ISO/IEC 27701 for a full management system.[^s4]

## Connections

ISO/IEC 29100 sits under **security compliance frameworks** and informs **data governance**, because its principles cover quality, retention and accountability.[^s2] The IAPP calls it the basis for all other ISO/IEC privacy standards, so it is **consumed by** **ISO/IEC 27018** and **ISO/IEC 27701**.[^s4] The 2025 edition of 27701 includes an annex mapping to ISO/IEC 29100 and another mapping to the **General Data Protection Regulation**.[^s5] Annex A of 29100 matches its concepts to those of the ISO/IEC 27000 family, which includes **ISO/IEC 27001**.[^s2] **Privacy impact assessments** have their own guideline in the same family.[^s4] On the platform, the controller and processor split parallels the **shared responsibility model**, and **Privacy Center** is a related product for customers who must carry out retention and data subject duties themselves.[^s6][^s7]

## Sources
[^s1]: ISO, "ISO/IEC 29100:2024 Information technology — Security techniques — Privacy framework". https://www.iso.org/standard/85938.html (accessed 2026-12-17)
[^s2]: iTeh Standards, "ISO/IEC 29100:2024" (catalogue record and preview). https://standards.iteh.ai/catalog/standards/iso/68c5a927-d825-428e-902d-644b5ddac8fc/iso-iec-29100-2024 (accessed 2026-12-17)
[^s3]: Jaap-Henk Hoepman, "Privacy Design Strategies". https://arxiv.org/pdf/1210.6621 (accessed 2026-12-17)
[^s4]: IAPP, "Standardization landscape for privacy: Part 2 — ISO/IEC". https://www.iapp.org/news/a/standardization-landscape-for-privacy-part-2-iso-iec (accessed 2026-12-17)
[^s5]: ISO, via ANSI Webstore, "ISO/IEC 27701:2025" (preview). https://webstore.ansi.org/preview-pages/ISO/preview_ISO+IEC+27701-2025.pdf (accessed 2026-12-17)
[^s6]: Salesforce, "Data Processing Addendum (Revision April 2026)". https://www.salesforce.com/wp-content/uploads/sites/4/documents/legal/Agreements/data-processing-addendum.pdf (accessed 2026-12-17)
[^s7]: Salesforce, "Data Protection Impact Assessments & Salesforce Services". https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/legal/Privacy/dpia-and-salesforce-services.pdf (accessed 2026-12-17)
