---
id: kt:privacy-act-of-1974
type: ExternalConcept
title: Privacy Act of 1974
aliases: [Privacy Act, "5 U.S.C. 552a", "5 U.S.C. § 552a", "Pub. L. 93-579", US Privacy Act, federal Privacy Act]
domain: public-sector-and-compliance
summary: >-
  The US federal statute (5 U.S.C. § 552a) that sets fair information practices for federal executive-branch
  agencies: it limits disclosure of records kept in a "system of records", gives individuals rights to see and
  correct their records, and requires agencies to publish system of records notices; it applies to agency systems
  that contractors such as Salesforce operate, so federal Salesforce orgs holding retrievable personal data must
  be covered by a SORN.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:e-government-act, kt:privacy-impact-assessment, kt:government-cloud-plus, kt:records-management]
relations:
  - {predicate: hasPart, object: kt:system-of-records-notice}
  - {predicate: contrastsWith, object: kt:general-data-protection-regulation}
sources:
  - id: s1
    title: "5 U.S. Code § 552a - Records maintained on individuals"
    publisher: Legal Information Institute, Cornell Law School
    url: https://www.law.cornell.edu/uscode/text/5/552a?DB=uscode
    type: academic
    accessed: 2026-12-19
  - id: s2
    title: "Overview of the Privacy Act of 1974 (2020 Edition): Introduction"
    publisher: U.S. Department of Justice, Office of Privacy and Civil Liberties
    url: https://www.justice.gov/opcl/overview-privacy-act-1974-2020-edition/introduction
    type: government
    accessed: 2026-12-19
  - id: s3
    title: "Privacy Act of 1974: Policy Objectives"
    publisher: U.S. Department of Justice, Office of Privacy and Civil Liberties (archived)
    url: https://www.justice.gov/opcl/policy-objectives
    type: government
    accessed: 2026-12-19
  - id: s4
    title: "OMB Circular A-108: Federal Agency Responsibilities for Review, Reporting, and Publication under the Privacy Act"
    publisher: Office of Management and Budget
    url: https://www.whitehouse.gov/wp-content/uploads/legacy_drupal_files/omb/circulars/A108/omb_circular_a_108_12_12_16.pdf
    type: government
    accessed: 2026-12-19
  - id: s5
    title: "Privacy Impact Assessment for the VA IT System: Salesforce VA Privacy Service Customer Support (SF-VAPSCS)"
    publisher: U.S. Department of Veterans Affairs
    url: https://department.va.gov/privacy/wp-content/uploads/sites/5/2025/06/FY25SalesforceVAPrivacyServiceCustomerSupportSFVAPSCSPIA.pdf
    type: government
    accessed: 2026-12-19
  - id: s6
    title: "Privacy Impact Assessment: HRSA National Practitioner Data Bank Salesforce"
    publisher: U.S. Department of Health and Human Services
    url: https://www.hhs.gov/sites/default/files/pia-hrsa-national-practitioner-data-bank-salesforce.pdf
    type: government
    accessed: 2026-12-19
created: 2026-12-19
---

# Privacy Act of 1974

The Privacy Act of 1974 (Pub. L. 93-579, 88 Stat. 1896) was signed on 31 December 1974, is codified at 5 U.S.C.
§ 552a, and took effect on 27 September 1975.[^s2] The Department of Justice calls it the principal law
governing how the federal government handles personal information.[^s2] It binds federal executive-branch
agencies.[^s2] Congress later
amended it with the Computer Matching and Privacy Protection Act of 1988 (Pub. L. 100-503), which added rules for
computerized matching programs.[^s2]

DOJ summarizes four policy objectives: restrict disclosure of personally identifiable records held by agencies,
give individuals access to their own records, let them seek amendment of records that are inaccurate, irrelevant,
untimely or incomplete, and impose a code of fair information practices on how agencies collect, keep and share
records.[^s3] DOJ ties the law's origins to concern over surveillance abuses revealed by Watergate and over
government computers and universal identifiers such as the Social Security number.[^s3]

## Key definitions

The Act's duties attach to a **record**: any item or grouping of information about an individual that an agency
maintains and that carries the person's name or an identifying number or symbol.[^s1] A **system of records** is a
group of records from which the agency actually retrieves information by the person's name or another identifier.[^s1]
An **individual** is a US citizen or a lawful permanent resident.[^s1] The retrieval test is what matters for
Salesforce designs: a case or contact object that staff search by a member of the public's name usually makes the
org part of a system of records.[^s1][^s6]

## Core requirements

- **Conditions of disclosure.** Under subsection (b), an agency may not disclose a record from a system of records without the person's written consent unless a listed exception applies, such as need-to-know staff, a published routine use, Congress or a court order.[^s1]
- **Accounting of disclosures.** Subsection (c) requires a log of the date, nature, purpose and recipient of most disclosures, kept for at least five years or the life of the record, whichever is longer.[^s1]
- **Access and amendment.** Subsection (d) lets people see their records and request corrections; the agency must acknowledge an amendment request within 10 working days and handle an appeal of a refusal within 30 working days.[^s1]
- **Privacy Act statements.** Under (e)(3), a form that collects information must state the authority, the principal purposes, the routine uses, and the effect of not providing the information.[^s1][^s4]
- **Safeguards.** Subsection (e)(10) requires appropriate administrative, technical and physical safeguards for record security and confidentiality.[^s1]
- **Penalties.** Individuals can sue for refusals of access or amendment and for other violations; willful violations carry actual damages with a $1,000 floor, and employees who knowingly disclose protected records commit a misdemeanor fined up to $5,000.[^s1]

## System of records notices

Subsection (e)(4) requires an agency to publish a notice in the Federal Register describing each system of records
when it is created or revised, including categories of people and records, routine uses, storage, retention and
access procedures.[^s1] A new routine use needs at least 30 days' published notice for public comment, and
subsection (r) requires advance notice of new or significantly changed systems to OMB and Congress.[^s1] OMB
Circular A-108 implements these duties: it defines significant changes that trigger a revised SORN, gives OMB 30
days to review a proposal before Federal Register publication, and requires a Privacy Act statement that also cites
the applicable SORN.[^s4]

## Contractors and Salesforce systems

Subsection (m) makes an agency that contracts for operation of a system of records apply the Act's requirements to
that system, and treats contractor employees as agency employees for the criminal penalties.[^s1] A-108 tells
agencies to publish the SORN, set up a routine use for disclosure to the contractor, include enforceable contract
clauses, and have the Senior Agency Official for Privacy review such contracts before award.[^s4]

Federal Salesforce deployments show the pattern. The VA's 2025 PIA for its Salesforce Privacy Service customer
support system cites the Privacy Act, maps the system to SORN 75VA001B (Case and Correspondence Management), and
describes hosting in Salesforce Government Cloud Plus on FedRAMP-authorized AWS GovCloud.[^s5] HHS's 2025 PIA for
the National Practitioner Data Bank's Salesforce CRM says records are retrieved by name, email or phone, cites
SORN 09-15-0054, and states that the contracts include FAR and other privacy clauses.[^s6] For delivery teams,
this means search and retrieval design, routine-use integrations, retention, and access-request handling should
match what the SORN and PIA say, and a new data flow can require a SORN update first.[^s1][^s4]

## Connections

The Act sits under `kt:security-compliance-frameworks` as a core US federal privacy law. It **has part**
`kt:system-of-records-notice`, the Federal Register notice that subsection (e)(4) requires.[^s1] It relates to
`kt:e-government-act`, whose Section 208 privacy impact assessments sit alongside it, and to
`kt:privacy-impact-assessment`, since federal Salesforce PIAs name the governing SORN.[^s5][^s6] It relates to
`kt:government-cloud-plus`, the environment agencies such as the VA use for these systems, and to
`kt:records-management`, because SORNs state retention and disposal.[^s1][^s5] It **contrasts with**
`kt:general-data-protection-regulation`: the Privacy Act covers only federal agencies and their contractors and
protects only US citizens and permanent residents.[^s1][^s2]

## Sources

[^s1]: Legal Information Institute, "5 U.S. Code § 552a - Records maintained on individuals". https://www.law.cornell.edu/uscode/text/5/552a?DB=uscode (accessed 2026-12-19)
[^s2]: U.S. Department of Justice, "Overview of the Privacy Act of 1974 (2020 Edition): Introduction". https://www.justice.gov/opcl/overview-privacy-act-1974-2020-edition/introduction (accessed 2026-12-19)
[^s3]: U.S. Department of Justice, "Privacy Act of 1974: Policy Objectives" (archived). https://www.justice.gov/opcl/policy-objectives (accessed 2026-12-19)
[^s4]: Office of Management and Budget, "OMB Circular A-108". https://www.whitehouse.gov/wp-content/uploads/legacy_drupal_files/omb/circulars/A108/omb_circular_a_108_12_12_16.pdf (accessed 2026-12-19)
[^s5]: U.S. Department of Veterans Affairs, "Privacy Impact Assessment: Salesforce VA Privacy Service Customer Support (SF-VAPSCS)" (2025). https://department.va.gov/privacy/wp-content/uploads/sites/5/2025/06/FY25SalesforceVAPrivacyServiceCustomerSupportSFVAPSCSPIA.pdf (accessed 2026-12-19)
[^s6]: U.S. Department of Health and Human Services, "Privacy Impact Assessment: HRSA National Practitioner Data Bank Salesforce" (2025). https://www.hhs.gov/sites/default/files/pia-hrsa-national-practitioner-data-bank-salesforce.pdf (accessed 2026-12-19)
