---
id: kt:dora
type: ExternalConcept
title: Digital Operational Resilience Act (DORA)
aliases: [DORA, Regulation (EU) 2022/2554, EU Digital Operational Resilience Act, DORA regulation]
domain: public-sector-and-compliance
summary: >-
  Regulation (EU) 2022/2554, applicable since 17 January 2025, which sets uniform ICT risk-management, incident-reporting,
  resilience-testing and ICT third-party risk rules for EU financial entities and creates direct EU oversight of critical
  ICT third-party providers; Salesforce customers in scope address it through contract terms and shared responsibility.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:financial-services-cloud, kt:governance-risk-and-compliance, kt:penetration-testing, kt:hyperforce]
relations:
  - {predicate: contrastsWith, object: kt:nis2-directive}
  - {predicate: dependsOn, object: kt:shared-responsibility-model}
  - {predicate: contrastsWith, object: kt:gramm-leach-bliley-act}
sources:
  - id: s1
    title: "Digital operational resilience for the financial sector (summary of Regulation (EU) 2022/2554)"
    publisher: EUR-Lex, Publications Office of the European Union
    url: https://eur-lex.europa.eu/EN/legal-content/summary/digital-operational-resilience-for-the-financial-sector.html
    type: government
    accessed: 2026-12-12
  - id: s2
    title: "The European Supervisory Authorities designate critical ICT third-party providers under the Digital Operational Resilience Act"
    publisher: European Securities and Markets Authority (ESMA)
    url: https://www.esma.europa.eu/press-news/esma-news/european-supervisory-authorities-designate-critical-ict-third-party-providers
    type: government
    accessed: 2026-12-12
  - id: s3
    title: "DORA oversight"
    publisher: European Banking Authority (EBA)
    url: https://www.eba.europa.eu/activities/direct-supervision-and-oversight/digital-operational-resilience-act/dora-oversight
    type: government
    accessed: 2026-12-12
  - id: s4
    title: "Digital Operational Resilience Act (DORA) — Salesforce Compliance"
    publisher: Salesforce
    url: https://compliance.salesforce.com/en/dora
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "Building Digital Resilience Now: What Salesforce Customers Need to Know About the EU's DORA"
    publisher: Salesforce
    url: https://www.salesforce.com/news/stories/salesforce-dora-update/
    type: news
    accessed: 2026-12-12
created: 2026-12-12
---

# Digital Operational Resilience Act (DORA)

The Digital Operational Resilience Act is Regulation (EU) 2022/2554, adopted on 14 December 2022 and applicable since 17 January 2025. Instead of leaving ICT resilience to a patchwork of national rules, it gives the EU financial sector one directly applicable rulebook for managing technology risk, including the risk that comes from cloud and other ICT service providers.[^s1] For Salesforce practitioners it matters because banks, insurers and investment firms running Sales Cloud, Service Cloud or Financial Services Cloud must treat Salesforce as an ICT third-party provider whose contract, resilience and exit path they can evidence to supervisors.[^s5]

## Who is in scope

The regulation covers a broad list of financial entities: credit, payment and e-money institutions, investment firms, crypto-asset and crowdfunding service providers, fund managers, credit rating agencies, trading venues, central counterparties and depositories, and insurance and reinsurance undertakings and intermediaries, among others. Most ICT risk-management duties apply to all of them except microenterprises.[^s1] ICT providers are not regulated as financial entities, but their contracts with in-scope firms are, and the largest of them can be pulled into direct EU oversight (see below).[^s1]

## The main requirement areas

DORA groups its obligations into a handful of pillars.[^s1]

- **ICT risk management**: an internal governance and control framework for identifying, protecting against and recovering from ICT risk.[^s1]
- **Incident management and reporting**: major ICT-related incidents go to the national competent authority, which passes them on to EU-level bodies.[^s1]
- **Digital operational resilience testing**: a risk-based testing programme, including advanced penetration testing at least every three years by certified testers.[^s1]
- **ICT third-party risk**: contractual arrangements must spell out each party's rights and obligations.[^s1]
- **Information sharing**: firms may exchange cyber-threat intelligence among themselves under set conditions.[^s1]

Penalties for financial entities are imposed by national competent authorities under national law, and the Commission must review the regulation by 17 January 2028.[^s1]

## Oversight of critical ICT third-party providers

DORA's most novel feature is direct oversight of providers that the European Supervisory Authorities (EBA, EIOPA and ESMA) designate as critical. Designation follows a two-step test: quantitative criteria such as how many financial entities and systemic institutions rely on the provider and how substitutable it is, then qualitative criteria such as systemic impact and the criticality of the functions supported.[^s1] Each critical provider is assigned a Lead Overseer from among the ESAs and a Joint Examination Team that can request information, run examinations and issue recommendations; an Oversight Forum coordinates the work, and providers not designated can apply to opt in.[^s3] The ESAs published their first designation decisions on 18 November 2025, using data from the registers of information that financial entities file about their ICT contracts.[^s2]

## How Salesforce customers approach it

Salesforce describes itself as an ICT third-party service provider to EU financial entities and, at the January 2025 compliance date, pointed customers to a DORA FAQ, a contractual mapping resource and a DORA-ready Financial Services Addendum obtainable through the account team or a support case.[^s5] Its compliance site keeps a DORA page with a per-service table of applicable assurance documents, organized by the infrastructure each service runs on, including first-party data centres, AWS and Hyperforce.[^s4] These materials help with the contract and evidence side; the customer still owns its own ICT risk framework, incident classification, testing scope and exit planning for its org.[^s5]

## Connections

DORA sits under `kt:security-compliance-frameworks`. It is commonly confused with `kt:nis2-directive`, the EU's cross-sector cybersecurity directive, whereas DORA is a regulation specific to finance with its own incident and third-party regime.[^s1] It also contrasts with the US `kt:gramm-leach-bliley-act`, which focuses on customer financial privacy rather than operational resilience. Meeting DORA on Salesforce `dependsOn` the `kt:shared-responsibility-model`, because the provider's controls and the customer's configuration together determine resilience.[^s5] Related nodes include `kt:financial-services-cloud` (the typical in-scope workload), `kt:penetration-testing` (resilience testing), `kt:hyperforce` (the infrastructure listed on the compliance page) and `kt:governance-risk-and-compliance`.[^s4]

## Sources
[^s1]: EUR-Lex, "Digital operational resilience for the financial sector (summary of Regulation (EU) 2022/2554)". https://eur-lex.europa.eu/EN/legal-content/summary/digital-operational-resilience-for-the-financial-sector.html (accessed 2026-12-12)
[^s2]: ESMA, "The European Supervisory Authorities designate critical ICT third-party providers under the Digital Operational Resilience Act". https://www.esma.europa.eu/press-news/esma-news/european-supervisory-authorities-designate-critical-ict-third-party-providers (accessed 2026-12-12)
[^s3]: EBA, "DORA oversight". https://www.eba.europa.eu/activities/direct-supervision-and-oversight/digital-operational-resilience-act/dora-oversight (accessed 2026-12-12)
[^s4]: Salesforce, "Digital Operational Resilience Act (DORA) — Salesforce Compliance". https://compliance.salesforce.com/en/dora (accessed 2026-12-12)
[^s5]: Salesforce, "Building Digital Resilience Now: What Salesforce Customers Need to Know About the EU's DORA". https://www.salesforce.com/news/stories/salesforce-dora-update/ (accessed 2026-12-12)
