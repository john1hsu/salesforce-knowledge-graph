---
id: kt:b2c-commerce-architect-certification
type: Certification
title: B2C Commerce Architect Certification
aliases: [Salesforce Certified B2C Commerce Architect, B2C Commerce Architect credential, B2C Commerce Technical Solution Designer]
domain: clouds-and-products
summary: >-
  A product-specific Salesforce credential for technical leads who design global, multi-brand, multi-channel B2C Commerce
  sites; it requires the B2C Commerce Developer certification, and its exam closed on August 31, 2026 ahead of the
  credential's retirement on February 1, 2027, with no successor certification named.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program, kt:salesforce-architect]
related: [kt:b2c-commerce, kt:storefront-reference-architecture, kt:composable-storefront, kt:data-migration-strategy]
relations:
  - {predicate: dependsOn, object: kt:b2c-commerce-developer-certification}
  - {predicate: contrastsWith, object: kt:b2c-solution-architect-certification}
sources:
  - id: s1
    title: "Salesforce Certified B2C Commerce Architect Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298936&language=en_US&type=1
    type: official-learning
    accessed: 2026-11-29
  - id: s2
    title: "2027 Certification Retirements FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005360289&type=1&language=en_US
    type: official-learning
    accessed: 2026-11-29
  - id: s3
    title: "Certification - Salesforce Certified B2C Solution Architect"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/credentials/b2csolutionarchitect
    type: official-learning
    accessed: 2026-11-29
  - id: s4
    title: "Storefront Reference Architecture (SFRA)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfra/guide/sfra-overview.html
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "Headless Commerce with Salesforce Commerce API (Composable Storefront)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pwa-scapi.html
    type: official-docs
    accessed: 2026-11-29
  - id: s6
    title: "Salesforce Certified B2C Commerce Technical Solution Designer Exam Guide (Winter '19)"
    publisher: Salesforce
    url: https://developer.salesforce.com/resources2/certification-site/files/SGCertifiedB2CCommerceTechnicalSolutionDesigner.pdf
    type: official-learning
    accessed: 2026-11-29
created: 2026-11-29
---

# B2C Commerce Architect Certification

The Salesforce Certified B2C Commerce Architect credential is aimed at people who design global B2C Commerce sites that serve several brands and channels. Salesforce targets it at customers, partners and employees in roles such as technical lead, solution architect, senior developer or technical director.[^s1] The typical candidate has five or more years of ecommerce experience and already holds the B2C Commerce Developer certification, which is the formal prerequisite.[^s1] The exam guide also expects leadership of a technical team, at least one full-cycle Commerce Cloud implementation, familiarity with SFRA, and knowledge of DNS and embedded CDN configuration.[^s1]

## Lifecycle: retiring with no successor

The credential is one of 24 certifications that Salesforce retires on February 1, 2027. Registration closed on July 24, 2026, and the last day to sit the exam was August 31, 2026, so it can no longer be earned.[^s1][^s2] Holders keep a valid credential. Its maintenance requirement has been removed, and from the retirement date it appears as retired on the Trailblazer profile. Printed and downloadable certificates stop being available after that date.[^s2] Salesforce names no successor certification for this one. In its place the retirements FAQ points to comparable Trailhead content, the B2C Commerce documentation, and the Trailhead Academy courses CCD102 (B2C Commerce Developer with SFRA) and CCM101 (B2C Commerce Merchant).[^s2]

An earlier Salesforce exam guide, labelled Winter '19, described the same role under the name B2C Commerce Technical Solution Designer. That version had the same Developer prerequisite and a 60-question, 105-minute format, but a 70% passing score.[^s6]

## Exam format (as last published)

The final exam guide lists 60 scored multiple-choice or multiple-select questions plus up to five unscored ones. Candidates had 105 minutes, needed 65% to pass, and the questions were aligned to the Spring '24 release.[^s1] Registration cost US$400 and a retake US$200, plus applicable taxes. The exam was proctored onsite or online, with no reference materials allowed.[^s1]

## What the exam covers

The guide splits the exam into five sections:[^s1]

- **Design/Discovery (29%)**: turning business requirements into technical specifications and artifacts, and evaluating third-party and AppExchange integrations.[^s1]
- **Build (19%)**: checking work against the spec, guiding developers through hard problems, supporting load tests, and defining how cartridges are compiled and deployed.[^s1]
- **Monitoring/Troubleshooting (14%)**: custom logging with Log Center, quota violations, cache use, service timeouts and root-cause analysis.[^s1]
- **Integrations and Customizations (22%)**: SOAP versus REST, real-time versus batch, the Job and Service Frameworks, and moving legacy Pipelines to Controllers.[^s1]
- **Launch (16%)**: SEO-friendly aliases per locale and currency, launch checklists with rollback steps, replication schedules and data migration.[^s1]

Design and integration together make up just over half the exam. That mix shows the credential is about owning the technical design of a storefront rather than writing every line of it.[^s1]

## Platform context

The exam assumes the SFRA model. SFRA is Salesforce's storefront blueprint, built on JavaScript controllers in an MVC pattern with the Bootstrap UI framework, and it reaches platform services through an API layer.[^s4] Composable Storefront is the headless alternative. It pairs the open-source React-based PWA Kit with Managed Runtime hosting, and both sit on the Salesforce Commerce API.[^s5] The exam guide's objectives focus on cartridges, controllers and productized frameworks, and none of its objectives address headless delivery. Architects working on PWA Kit projects therefore need learning beyond this exam's scope.[^s1][^s5]

## Gotchas

- **Not the B2C Solution Architect.** Trailhead lists B2C Commerce Architect as a related credential of the multi-cloud B2C Solution Architect, not as one of its prerequisites. That exam requires Platform App Builder and Platform Integration Architect instead.[^s3]
- **Third-party study material may be stale.** The passing score changed between the Winter '19 and final guides, so older prep material can be wrong.[^s1][^s6]
- **Hiring signal after 2027.** Because no successor exists, the credential will keep marking past experience but will no longer show current skills.[^s2]

## Connections

- **broader → `kt:salesforce-certification-program`, `kt:salesforce-architect`**: it is part of Salesforce's credential catalogue and its lifecycle of building and retiring credentials, and it sits on the technical-architect side of that catalogue.[^s1][^s2]
- **dependsOn → `kt:b2c-commerce-developer-certification`**: the Developer credential is the stated prerequisite.[^s1]
- **contrastsWith → `kt:b2c-solution-architect-certification`**: Trailhead treats them as related but separate credentials, one product-specific and one multi-cloud.[^s3]
- **related → `kt:b2c-commerce`, `kt:storefront-reference-architecture`, `kt:composable-storefront`**: the exam tests B2C Commerce sites built on SFRA, and Composable Storefront is the headless alternative.[^s1][^s4][^s5]
- **related → `kt:data-migration-strategy`**: the Launch section includes planning and supporting data migration.[^s1]

## Sources

[^s1]: Salesforce Help, "Salesforce Certified B2C Commerce Architect Exam Guide". https://help.salesforce.com/s/articleView?id=005298936&language=en_US&type=1 (accessed 2026-11-29)
[^s2]: Salesforce Help, "2027 Certification Retirements FAQ". https://help.salesforce.com/s/articleView?id=005360289&type=1&language=en_US (accessed 2026-11-29)
[^s3]: Trailhead, "Certification - Salesforce Certified B2C Solution Architect". https://trailhead.salesforce.com/en/credentials/b2csolutionarchitect (accessed 2026-11-29)
[^s4]: Salesforce Developers, "Storefront Reference Architecture (SFRA)". https://developer.salesforce.com/docs/commerce/sfra/guide/sfra-overview.html (accessed 2026-11-29)
[^s5]: Salesforce Developers, "Headless Commerce with Salesforce Commerce API". https://developer.salesforce.com/docs/commerce/pwa-kit-managed-runtime/guide/pwa-scapi.html (accessed 2026-11-29)
[^s6]: Salesforce, "Salesforce Certified B2C Commerce Technical Solution Designer Exam Guide" (Winter '19). https://developer.salesforce.com/resources2/certification-site/files/SGCertifiedB2CCommerceTechnicalSolutionDesigner.pdf (accessed 2026-11-29)
