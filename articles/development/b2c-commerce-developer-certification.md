---
id: kt:b2c-commerce-developer-certification
type: Certification
title: B2C Commerce Developer Certification
aliases: [Salesforce Certified B2C Commerce Developer, B2C Commerce Cloud Developer certification, Comm-Dev-101]
domain: development
summary: >-
  Salesforce's credential for full-stack developers on B2C Commerce: a proctored 60-question, 105-minute exam with a
  65% passing score and no prerequisite, weighted heavily toward application development (cartridges, ISML, controllers,
  hooks, jobs, OCAPI); Trailhead lists B2C Commerce Architect as its related next credential.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program]
related: [kt:b2c-commerce, kt:storefront-reference-architecture, kt:business-manager, kt:composable-storefront, kt:javascript-developer-certification]
relations:
  - {predicate: enables, object: kt:b2c-commerce-architect-certification}
sources:
  - id: s1
    title: "Salesforce Certified B2C Commerce Developer Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298941&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-01
  - id: s2
    title: "Certification - Salesforce Certified B2C Commerce Developer"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/credentials/b2ccommercedeveloper
    type: official-learning
    accessed: 2026-12-01
  - id: s3
    title: "Salesforce Certified B2C Commerce Developer Certification Exam Guide (Winter '19)"
    publisher: Salesforce
    url: https://developer.salesforce.com/resources2/certification-site/files/SGCertifiedB2CCommerceDeveloper.pdf
    type: official-learning
    accessed: 2026-12-01
  - id: s4
    title: "Cartridges (B2C Commerce Storefront Reference Architecture)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/sfra/guide/b2c-cartridges.html
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "B2C Commerce Cartridges: Get to Know B2C Commerce Cartridges"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-cartridges/b2c-cartridges-explore
    type: official-learning
    accessed: 2026-12-01
  - id: s6
    title: "B2C Commerce Developer Certification Maintenance (Spring '26)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-commerce-cloud-developer-certification-maintenance-spring-26
    type: official-learning
    accessed: 2026-12-01
created: 2026-12-01
---

# B2C Commerce Developer Certification

The Salesforce Certified B2C Commerce Developer credential validates hands-on development skills for Salesforce B2C Commerce. Trailhead describes holders as people with full-stack developer experience on the product.[^s2] The exam guide targets ecommerce developers with at least one year of general development experience plus three to six months in a B2C Commerce developer role, and lists roles such as front-end, full-stack and web application developer, Java or JavaScript programmer, and support engineer.[^s1]

## Exam format

The current guide specifies 60 multiple-choice questions plus up to five unscored ones, 105 minutes, and a 65% passing score. Questions are aligned to the Spring '23 release.[^s1] Registration costs US$200 and a retake US$100, plus applicable taxes. The exam is proctored onsite or online, no reference materials are allowed, and there is no prerequisite.[^s1] Holders keep the credential current by completing a B2C Commerce Developer maintenance module on Trailhead once a year; the Spring '26 module is a short, single-unit review of product updates.[^s1][^s6]

The exam is older than its alignment date suggests. A Winter '19 guide already described a 60-question, 105-minute exam at the same US$200 fee, but with a 70% passing score and objectives written around SiteGenesis and the UX Studio Eclipse tooling.[^s3] Study material from that era can therefore be wrong on both the pass mark and the tooling.[^s1][^s3]

## What the exam covers

The current guide splits the exam into four sections:[^s1]

- **B2C Commerce Setup (11%)**: deploying code over WebDAV, importing data, sequencing the cartridge path, and configuring a site.[^s1]
- **Work With a B2C Site (12%)**: product data, payment and shipping setup, and content through Content Assets, Content Slots and Page Designer.[^s1]
- **Data Management Using Business Manager (24%)**: search preferences and refinements, logging, custom objects, performance, and OCAPI permissions.[^s1]
- **Application Development (53%)**: ISML templates, JavaScript controllers, Page Designer components, forms and CSRF protection, localization, service integrations, hooks and jobs.[^s1]

More than half the exam is application development, so the credential is a coding exam first and a configuration exam second.[^s1] The Winter '19 guide had a similar shape, with application development at 56%.[^s3]

## The cartridge model it assumes

Much of the setup and development content rests on cartridges. Salesforce defines a cartridge as the unit for packaging and deploying code and data, holding controllers, templates, scripts, form definitions and static content.[^s4] Cartridges are either generic, reusable across many sites, or application-specific to one storefront.[^s4] Each site has a cartridge path set in Business Manager; the platform searches it from left to right and uses the first matching file, so custom cartridges sit to the left of plug-ins and the Salesforce-maintained base cartridge.[^s5] The developer guide advises overriding or extending base cartridges rather than editing them, and only one code version is active at a time.[^s4][^s5]

## Preparation

The guide recommends the Trailhead trails Develop for Salesforce B2C Commerce, Build Your Ecommerce Site with Salesforce B2C Commerce, and B2C Commerce Basics, plus Trailhead Academy courses CCD102 (B2C Commerce Developer with SFRA) and CCM101 (merchandising a B2C Commerce store).[^s1] The objectives centre on SFRA-style controllers and cartridges. None of them address headless storefronts, so PWA Kit and Composable Storefront work needs study beyond this exam.[^s1][^s5]

## Gotchas

- **Status check.** The exam guide and credential page opened on 2026-12-01 carry no retirement notice, but confirm current status before registering.[^s1][^s2]
- **Outdated alignment.** Questions track Spring '23, so newer features such as the B2C CLI may not appear on the exam.[^s1][^s5]
- **Architect path.** The Trailhead credential page lists B2C Commerce Architect as the related next step.[^s2]

## Connections

- **broader → `kt:salesforce-certification-program`**: one of Salesforce's role-based credentials, with annual Trailhead maintenance.[^s1][^s6]
- **enables → `kt:b2c-commerce-architect-certification`**: Trailhead lists the Architect credential as the related step after this one; the Architect node records the prerequisite from its own exam guide.[^s2]
- **related → `kt:b2c-commerce`, `kt:storefront-reference-architecture`, `kt:business-manager`**: the exam tests building B2C Commerce sites with SFRA-style cartridges and administering them in Business Manager.[^s1][^s4]
- **related → `kt:composable-storefront`**: the headless alternative that the exam's objectives do not cover.[^s1]
- **related → `kt:javascript-developer-certification`**: B2C Commerce controllers and scripts are server-side JavaScript, and the guide lists JavaScript programmers among target roles.[^s1]

## Sources

[^s1]: Salesforce Help, "Salesforce Certified B2C Commerce Developer Exam Guide". https://help.salesforce.com/s/articleView?id=005298941&language=en_US&type=1 (accessed 2026-12-01)
[^s2]: Trailhead, "Certification - Salesforce Certified B2C Commerce Developer". https://trailhead.salesforce.com/en/credentials/b2ccommercedeveloper (accessed 2026-12-01)
[^s3]: Salesforce, "Salesforce Certified B2C Commerce Developer Certification Exam Guide" (Winter '19). https://developer.salesforce.com/resources2/certification-site/files/SGCertifiedB2CCommerceDeveloper.pdf (accessed 2026-12-01)
[^s4]: Salesforce Developers, "Cartridges" (B2C Commerce SFRA guide). https://developer.salesforce.com/docs/commerce/sfra/guide/b2c-cartridges.html (accessed 2026-12-01)
[^s5]: Trailhead, "Get to Know B2C Commerce Cartridges". https://trailhead.salesforce.com/content/learn/modules/b2c-cartridges/b2c-cartridges-explore (accessed 2026-12-01)
[^s6]: Trailhead, "B2C Commerce Developer Certification Maintenance (Spring '26)". https://trailhead.salesforce.com/content/learn/modules/b2c-commerce-cloud-developer-certification-maintenance-spring-26 (accessed 2026-12-01)
