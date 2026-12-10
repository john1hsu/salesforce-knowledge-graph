---
id: kt:general-data-protection-regulation
type: ExternalConcept
title: General Data Protection Regulation
aliases: [GDPR, EU GDPR, Regulation (EU) 2016/679, EU General Data Protection Regulation, GDPR compliance on Salesforce]
domain: public-sector-and-compliance
summary: >-
  The European Union's data protection law, adopted in 2016 and applied from 25 May 2018, which sets seven principles
  for processing personal data, gives individuals rights such as access, rectification, erasure and portability, and
  splits duties between controllers and processors; Salesforce acts as a processor, while customers use tools such as
  Privacy Center to meet their controller obligations.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks, kt:data-governance]
related: [kt:gdpr-international-transfers, kt:ccpa-and-cpra, kt:privacy-center, kt:data-classification, kt:salesforce-data-mask]
relations:
  - {predicate: dependsOn, object: kt:shared-responsibility-model}
  - {predicate: contrastsWith, object: kt:hipaa}
sources:
  - id: s1
    title: "Principles of the GDPR"
    publisher: European Commission
    url: https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en
    type: government
    accessed: 2026-12-10
  - id: s2
    title: "The general data protection regulation"
    publisher: Council of the European Union
    url: https://www.consilium.europa.eu/en/policies/data-protection-regulation/
    type: government
    accessed: 2026-12-10
  - id: s3
    title: "Get to Know EU Privacy Law (European Union Privacy Law Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/european-union-privacy-law-basics/get-to-know-eu-privacy-law
    type: official-learning
    accessed: 2026-12-10
  - id: s4
    title: "Learn Key Principles of the GDPR (European Union Privacy Law Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/european-union-privacy-law-basics/learn-key-principles-of-the-gdpr
    type: official-learning
    accessed: 2026-12-10
  - id: s5
    title: "Implement a GDPR Compliance Program (European Union Privacy Law Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/european-union-privacy-law-basics/implement-a-gdpr-compliance-program
    type: official-learning
    accessed: 2026-12-10
  - id: s6
    title: "Handle Privacy Requests in Privacy Center"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/privacy-center/handle-privacy-requests-in-privacy-center
    type: official-learning
    accessed: 2026-12-10
created: 2026-12-10
---

# General Data Protection Regulation

The General Data Protection Regulation (GDPR) is the European Union's core data protection law. It was adopted in 2016, has applied since 25 May 2018, and updated the principles of the 1995 Data Protection Directive that it replaced.[^s2][^s3] Because it is a regulation rather than a directive, it applies directly across member states, and its 27 national supervisory authorities cooperate through the European Data Protection Board, with a one-stop-shop mechanism for cases that cross borders.[^s2] For Salesforce teams, GDPR is not a setting or certification: it is a set of legal duties the customer carries, supported by Salesforce contracts and platform features.[^s5]

## Scope: who it reaches

The law covers controllers, which decide why and how personal data is processed, and processors, which process data on a controller's instructions.[^s2][^s3] Its territorial reach goes beyond companies established in the EU: an organisation with no EU presence is in scope if it offers goods or services to people in the EU or monitors their behaviour, for example through cookies.[^s3] Trailhead's worked example shows the split in CRM terms: when a company loads a customer's details into Sales Cloud, the company is the controller and Salesforce becomes a processor of that person's data.[^s3]

## The seven principles

The European Commission groups the GDPR's processing rules into seven principles.[^s1]

- **Lawfulness, fairness and transparency**: process on a legal basis (such as consent, contract or legitimate interest) and tell people what you do.[^s1]
- **Purpose limitation**: collect data for specified purposes and don't reuse it for incompatible ones.[^s1]
- **Data minimisation**: keep only data that is adequate, relevant and limited to the purpose.[^s1]
- **Accuracy**: keep data correct, and rectify or delete inaccurate data without delay.[^s1]
- **Storage limitation**: keep data for the shortest time possible, with set erasure or review deadlines.[^s1]
- **Integrity and confidentiality**: protect data against unauthorised processing and accidental loss.[^s1]
- **Accountability**: be able to demonstrate compliance, optionally via codes of conduct or certification.[^s1]

Where data is not obtained directly from the individual, the Commission notes the person must still be informed, generally within one month.[^s1]

## Data subject rights

Trailhead summarises the rights an individual can exercise against a controller: access to their data, rectification, restriction of processing, the right to object, data portability (for example as a CSV file), and erasure, often called the right to be forgotten.[^s4] Each right becomes a business process in the CRM: find every record about one person, then export, correct, suppress or delete it.[^s4][^s6]

## Enforcement

Personal data breaches must generally be reported to the supervisory authority within 72 hours.[^s3] The most serious infringements can draw fines of up to €20 million or 4% of worldwide annual turnover; Trailhead describes the cap as whichever of the two is greater.[^s2][^s3] In November 2025 the Council adopted an additional law to streamline the handling of cross-border complaints.[^s2]

## How Salesforce fits

Salesforce's Trailhead guidance frames compliance as a program: secure executive buy-in and a team, assess the organisation with a data inventory, a register of processing activities and data protection impact assessments for high-risk processing, establish controls (privacy notices, security, data subject rights handling, vendor management, incident response, training), and document it all.[^s5] On the contractual side, Salesforce offers a data processing addendum, binding corporate rules for processors and standard contractual clauses, alongside third-party certifications such as ISO 27001 and ISO 27018 and SOC reports.[^s5]

Inside the org, Privacy Center operationalises the rights. Requests are tracked in a Privacy Request object; right-to-be-forgotten policies delete or mask data starting from one top-level object, such as Individual, and its related records; portability policies compile a person's data into a JSON file whose link stays in the Portability Log for 60 days; and holds can block processing on Individual, Person Account, Lead, Contact or User records.[^s6] Trailhead recommends testing erasure policies in a sandbox before production, because deletion is irreversible.[^s6]

## Connections

GDPR sits under **Security Compliance Frameworks** as a regulatory regime that customers map Salesforce controls to, and under **Data Governance** because its inventory, retention and accountability duties are governance practices.[^s1][^s5] Its Chapter V rules on moving data out of the EEA are covered separately in **GDPR International Data Transfers**, and **CCPA and CPRA** is the California counterpart most often compared with it. It contrasts with **HIPAA**, a US sector law limited to health information, whereas GDPR covers any personal data about an identifiable person.[^s1] Compliance depends on the **Shared Responsibility Model**, since the controller/processor split decides which duties the customer keeps.[^s3] Operationally, **Privacy Center** executes erasure, portability and holds,[^s6] while **Data Classification** and **Salesforce Data Mask** support minimisation and keep personal data out of sandboxes, in line with the security principle.[^s1]

## Sources
[^s1]: European Commission, "Principles of the GDPR". https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/principles-gdpr_en (accessed 2026-12-10)
[^s2]: Council of the European Union, "The general data protection regulation". https://www.consilium.europa.eu/en/policies/data-protection-regulation/ (accessed 2026-12-10)
[^s3]: Salesforce Trailhead, "Get to Know EU Privacy Law". https://trailhead.salesforce.com/content/learn/modules/european-union-privacy-law-basics/get-to-know-eu-privacy-law (accessed 2026-12-10)
[^s4]: Salesforce Trailhead, "Learn Key Principles of the GDPR". https://trailhead.salesforce.com/content/learn/modules/european-union-privacy-law-basics/learn-key-principles-of-the-gdpr (accessed 2026-12-10)
[^s5]: Salesforce Trailhead, "Implement a GDPR Compliance Program". https://trailhead.salesforce.com/content/learn/modules/european-union-privacy-law-basics/implement-a-gdpr-compliance-program (accessed 2026-12-10)
[^s6]: Salesforce Trailhead, "Handle Privacy Requests in Privacy Center". https://trailhead.salesforce.com/content/learn/modules/privacy-center/handle-privacy-requests-in-privacy-center (accessed 2026-12-10)
