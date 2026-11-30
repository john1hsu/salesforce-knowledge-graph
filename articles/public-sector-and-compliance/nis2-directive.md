---
id: kt:nis2-directive
type: ExternalConcept
title: NIS2 Directive
aliases: [NIS 2, NIS2, Directive (EU) 2022/2555, Network and Information Security Directive 2, EU NIS2 cybersecurity directive]
domain: public-sector-and-compliance
summary: >-
  The EU's Directive (EU) 2022/2555 on a high common level of cybersecurity, which replaced the 2016 NIS Directive,
  widened scope to medium and large entities in critical sectors (including cloud computing and managed service
  providers), and imposes risk-management measures, 24h/72h/one-month incident reporting, management accountability
  and turnover-based fines; Salesforce customers in scope treat their cloud providers as part of supply chain security.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:gdpr-international-transfers, kt:iso-iec-27001, kt:governance-risk-and-compliance]
relations:
  - {predicate: contrastsWith, object: kt:nist-cybersecurity-framework}
  - {predicate: contrastsWith, object: kt:dora}
  - {predicate: dependsOn, object: kt:shared-responsibility-model}
sources:
  - id: s1
    title: "Directive on measures for a high common level of cybersecurity across the Union (NIS2 Directive) - FAQs"
    publisher: European Commission
    url: https://digital-strategy.ec.europa.eu/en/faqs/directive-measures-high-common-level-cybersecurity-across-union-nis2-directive-faqs
    type: government
    accessed: 2026-11-30
  - id: s2
    title: "Directive (EU) 2022/2555 (NIS 2 Directive)"
    publisher: EUR-Lex, Publications Office of the European Union
    url: https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng
    type: government
    accessed: 2026-11-30
  - id: s3
    title: "Commission Implementing Regulation (EU) 2024/2690"
    publisher: EUR-Lex, Publications Office of the European Union
    url: https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj/eng/pdf
    type: government
    accessed: 2026-11-30
  - id: s4
    title: "New rules to boost cybersecurity of EU's critical entities and networks"
    publisher: European Commission
    url: https://digital-strategy.ec.europa.eu/en/news/new-rules-boost-cybersecurity-eus-critical-entities-and-networks
    type: government
    accessed: 2026-11-30
  - id: s5
    title: "NIS2 Technical Implementation Guidance"
    publisher: ENISA (European Union Agency for Cybersecurity)
    url: https://www.enisa.europa.eu/publications/nis2-technical-implementation-guidance
    type: government
    accessed: 2026-11-30
  - id: s6
    title: "Trust and Compliance Documentation"
    publisher: Salesforce
    url: https://www.salesforce.com/company/legal/trust-and-compliance-documentation/
    type: official-docs
    accessed: 2026-11-30
created: 2026-11-30
---

# NIS2 Directive

The **NIS2 Directive** is Directive (EU) 2022/2555 of the European Parliament and of the Council, adopted on 14 December 2022, on measures for a high common level of cybersecurity across the Union. It was published on 27 December 2022, entered into force on 16 January 2023, and repeals the first NIS Directive, (EU) 2016/1148.[^s2] As a directive rather than a regulation, it had to be written into each Member State's national law; the transposition deadline was 17 October 2024, and from 18 October 2024 Member States must apply the national measures, including supervision and enforcement.[^s1][^s4]

## Scope: who it applies to

NIS2 keeps the three pillars of NIS1 but greatly widens its reach, and it drops NIS1's split between "operators of essential services" and "digital service providers".[^s1] As a rule, all medium and large companies in the listed sectors are in scope, and Member States can add smaller entities with a high risk profile.[^s1] The high-criticality sectors include energy, transport, banking, health, drinking water, public administration, space, **digital infrastructure** (which explicitly includes cloud computing service providers and data centre service providers) and **ICT service management** (managed service and managed security service providers). Other critical sectors include postal services, chemicals, food, manufacturing and digital providers such as online marketplaces and search engines.[^s1] In-scope organisations are classed as **essential** or **important** entities, and each class gets a different supervisory regime; authorities can use audits, on-site and off-site inspections and requests for information or evidence.[^s1]

## Core obligations

- **Risk management**: entities must take measures covering ten minimum elements, among them incident handling, supply chain security, vulnerability handling and disclosure, and cryptography or encryption where appropriate.[^s1]
- **Incident reporting**: send an early warning to the CSIRT or competent authority within 24 hours of becoming aware of a significant incident, a full notification within 72 hours, and a final report within one month.[^s1]
- **Management accountability**: senior managers can be held personally liable, so that accountability for cybersecurity is real.[^s1]
- **Fines**: Member States must allow maximum fines of at least €10 million or 2% of worldwide annual turnover for essential entities, and at least €7 million or 1.4% for important entities, whichever is higher.[^s1]

## Implementing rules for digital providers

For cloud, data centre, CDN, managed service, managed security service, DNS, TLD, trust service and online platform providers, Commission Implementing Regulation (EU) 2024/2690 of 17 October 2024 sets out the technical and methodological requirements for the Article 21(2) measures. It also spells out when an incident counts as significant.[^s3][^s4] Its annex covers areas such as security policy, risk management policy, incident handling, business continuity and crisis management, supply chain security, and secure acquisition, development and maintenance.[^s3] In general, an incident is significant if direct financial loss exceeds €500,000 or 5% of annual turnover, whichever is lower.[^s3] For a cloud computing service, it is also significant if the service is completely unavailable for more than 30 minutes, or if availability is limited for more than 5% of its EU users (or more than 1 million users, whichever is smaller) for over an hour.[^s3] In June 2025 ENISA published technical implementation guidance for this regulation, with practical advice, examples of evidence and mappings of security requirements.[^s5]

## How Salesforce fits

NIS2 puts obligations on the in-scope entity, not on the software it buys. An EU organisation that runs Salesforce still has to cover its CRM, integrations and data under its own risk-management, incident-response and supply-chain measures.[^s1] Its suppliers are part of that supply chain.[^s1] To assess Salesforce as a supplier, customers can use Salesforce's Trust and Compliance Documentation. This includes per-service Security, Privacy and Architecture (SPARC) documents on audits, certifications and administrative, technical and physical controls, plus Infrastructure & Sub-processors documents that list where customer data is stored and processed.[^s6] That page does not itself address NIS2, so customers must map its content to their own NIS2 controls and contracts.[^s6]

## Connections

NIS2 sits under **Security and Compliance Frameworks** as binding regulation: compliance teams map their controls to it, but it is not a control catalogue of its own.[^s1] It is the EU's cybersecurity counterpart to the data-protection rules in **GDPR International Data Transfers**, and the same EU compliance teams often own both. It relates to **ISO/IEC 27001** because a certified information security management system is a common way to evidence risk-management measures, and ENISA's guidance maps the implementing regulation's requirements to other frameworks.[^s5] It relates to **Governance, Risk and Compliance**, where management approval and accountability for cybersecurity measures are tracked.[^s1] It contrasts with the voluntary US **NIST Cybersecurity Framework**, because NIS2 is binding EU law backed by fines.[^s1] It also contrasts with **DORA**, the act the Commission FAQ names for cybersecurity risk management and reporting by financial entities.[^s1] Compliance depends on the **Shared Responsibility Model**: when a cloud service like Salesforce is involved, controls the provider evidences in its SPARC and sub-processor documentation must be separated from the controls the customer configures.[^s6]

## Sources

[^s1]: European Commission, "Directive on measures for a high common level of cybersecurity across the Union (NIS2 Directive) - FAQs". https://digital-strategy.ec.europa.eu/en/faqs/directive-measures-high-common-level-cybersecurity-across-union-nis2-directive-faqs (accessed 2026-11-30)
[^s2]: EUR-Lex, "Directive (EU) 2022/2555 (NIS 2 Directive)". https://eur-lex.europa.eu/eli/dir/2022/2555/oj/eng (accessed 2026-11-30)
[^s3]: EUR-Lex, "Commission Implementing Regulation (EU) 2024/2690". https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj/eng/pdf (accessed 2026-11-30)
[^s4]: European Commission, "New rules to boost cybersecurity of EU's critical entities and networks". https://digital-strategy.ec.europa.eu/en/news/new-rules-boost-cybersecurity-eus-critical-entities-and-networks (accessed 2026-11-30)
[^s5]: ENISA, "NIS2 Technical Implementation Guidance". https://www.enisa.europa.eu/publications/nis2-technical-implementation-guidance (accessed 2026-11-30)
[^s6]: Salesforce, "Trust and Compliance Documentation". https://www.salesforce.com/company/legal/trust-and-compliance-documentation/ (accessed 2026-11-30)
