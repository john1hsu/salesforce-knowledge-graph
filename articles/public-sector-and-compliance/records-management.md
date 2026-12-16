---
id: kt:records-management
type: ExternalConcept
title: Records Management
aliases: [recordkeeping, electronic records management, ERM, records and information management, ISO 15489, federal records management]
domain: public-sector-and-compliance
summary: >-
  The discipline of systematically controlling how records are created, maintained, used and disposed of, so that
  evidence of an organization's business is kept for an approved period and then destroyed or preserved; for U.S.
  federal agencies it is a legal duty overseen by the National Archives (NARA).
release: "Winter '27"
status: concept
broader: [kt:information-management]
related: [kt:archiving-strategy, kt:salesforce-archive, kt:privacy-center, kt:government-cloud, kt:controlled-unclassified-information, kt:field-audit-trail]
relations:
  - {predicate: contrastsWith, object: kt:backup-and-recover}
sources:
  - id: s1
    title: "Frequently Asked Questions about Records Management in General"
    publisher: U.S. National Archives and Records Administration
    url: https://www.archives.gov/records-mgmt/faqs/general.html
    type: government
    accessed: 2026-12-16
  - id: s2
    title: "Records Basics"
    publisher: U.S. National Archives and Records Administration
    url: https://www.archives.gov/records-mgmt/scheduling/basics
    type: government
    accessed: 2026-12-16
  - id: s3
    title: "36 CFR 1220.18 - What definitions apply to the regulations in Subchapter B?"
    publisher: Cornell Law School, Legal Information Institute
    url: https://www.law.cornell.edu/cfr/text/36/1220.18
    type: academic
    accessed: 2026-12-16
  - id: s4
    title: "36 CFR Part 1236 -- Electronic Records Management"
    publisher: eCFR, Office of the Federal Register (NARA regulations)
    url: https://www.ecfr.gov/current/title-36/chapter-XII/subchapter-B/part-1236
    type: government
    accessed: 2026-12-16
  - id: s5
    title: "M-23-07, Update to Transition to Electronic Records"
    publisher: Office of Management and Budget and NARA
    url: https://archives.gov/files/records-mgmt/pdf/m-23-07.pdf
    type: government
    accessed: 2026-12-16
  - id: s6
    title: "ISO 15489-1:2016 - Information and documentation - Records management - Part 1: Concepts and principles"
    publisher: International Organization for Standardization
    url: https://www.iso.org/standard/62542.html
    type: standards-body
    accessed: 2026-12-16
  - id: s7
    title: "Create a Data Management Policy in Privacy Center"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/privacy-center/create-a-data-management-policy-in-privacy-center
    type: official-learning
    accessed: 2026-12-16
  - id: s8
    title: "Universal Electronic Records Management (ERM) Requirements"
    publisher: U.S. National Archives and Records Administration
    url: https://www.archives.gov/records-mgmt/policy/universalermrequirements
    type: government
    accessed: 2026-12-16
  - id: s9
    title: "Data Retention Policy: Benefits to Your Business"
    publisher: Salesforce
    url: https://www.salesforce.com/platform/data-retention-policy/
    type: official-blog
    accessed: 2026-12-16
created: 2026-12-16
---

# Records Management

**Records management** is the systematic control of records from the moment they are created or received until they are destroyed or permanently preserved.[^s1] The U.S. federal definition, in 44 U.S.C. 2901, covers the planning, directing, training and other managerial work needed to document what an agency does and to run it economically.[^s1] The international reference is **ISO 15489-1:2016**, which sets out concepts and principles for records, their metadata and records systems, whatever the format or technology.[^s6]

The discipline matters to Salesforce teams because the word "record" means two things. In an org, every row is a record. In this discipline, a record is information in any format that was created or received in the course of business and is kept, or should be kept, for its evidential or informational value.[^s2] A Case row with its emails and files may meet that test; a scratch import row may not.

## How it works

NARA describes three life-cycle stages: creation or receipt, maintenance and use, and disposition.[^s1] Disposition is wider than deletion. It includes transferring records to another agency or to the National Archives, as well as disposing of temporary records when their retention period ends.[^s2]

The main disposition tool is the **records schedule**.[^s1] Federal rules define the key terms:[^s3]

- **Records schedule**: an approved Standard Form 115, a General Records Schedule issued by NARA, or a published agency manual containing those approved instructions.[^s3]
- **Temporary record**: one the Archivist has determined lacks enough value for the National Archives to preserve, so it can be disposed of under its schedule.[^s3]
- **Permanent record**: one NARA has determined warrants preservation in the National Archives, even while the agency still holds it.[^s3]
- **Unscheduled record**: one with no approved final disposition. It must be treated as permanent until NARA approves one.[^s3]

## Requirements for electronic systems

36 CFR Part 1236 applies these ideas to electronic systems. Controls must be built into the system or provided by integrating it with an external recordkeeping system. They cover reliability, authenticity, integrity, usability, content, context and structure.[^s4] A system used for electronic recordkeeping must be able to:[^s4]

- declare, capture and organize records, with each record tied to an approved schedule;[^s4]
- maintain security, including audit trails, and manage access and retrieval;[^s4]
- preserve records for their whole retention period, including by migrating them;[^s4]
- execute disposition, including applying holds that suspend it.[^s4]

NARA's Universal ERM Requirements turn these rules into a baseline for system specifications. Version 3, from June 2023, has six sections (capture, maintenance and use, disposal, transfer, metadata and reporting) and labels each item "Must Have" or "Should Have".[^s8]

OMB and NARA memo **M-23-07** set the move away from paper. Agencies had until June 30, 2024 to manage permanent records electronically to the fullest extent possible. After that date, permanent records go to NARA in electronic format with appropriate metadata, with limited exceptions.[^s5]

## Applying it to a Salesforce org

In an org, the required functions have to be mapped to platform features, process and, where the org lacks them, an integrated external recordkeeping system, which the rules allow.[^s4] Two products act on the disposition stage:

- **Privacy Center** policies filter records by criteria such as age, then delete or mask them. They can optionally keep the processed data in a Hyperforce-based retention store.[^s7]
- **Salesforce Archive** runs scheduled rules that offload data meeting set criteria, such as old cases, and lets admins choose how long it is kept.[^s9]

## Limits and gotchas

- **Backups don't count.** Federal rules say system and file backups lack recordkeeping functions and must not serve as the agency's electronic recordkeeping system.[^s4]
- **Check the schedule before purging.** Because unscheduled records are treated as permanent, an automated delete job can breach the rules if nobody has scheduled the data.[^s3]
- **Plan for exit.** Agencies must budget for migration so records stay retrievable and usable beyond the life of the system that holds them.[^s4]
- **Retention examples are not law.** Salesforce's retention guide offers sample periods by data type; the binding period comes from your own schedule or regulator.[^s9][^s3]
- **The ISO text is changing.** ISO lists the 2016 edition as published but to be revised, with a replacement under development.[^s6]

## Connections

Records management sits under `kt:information-management`, as the part concerned with evidence of business activity.[^s1] It **contrasts with** `kt:backup-and-recover`, since a backup restores data but cannot schedule or dispose of it as a record.[^s4] It relates to `kt:privacy-center`, whose policies can carry out deletion and retention, and to `kt:salesforce-archive` and `kt:archiving-strategy`, which move inactive data out of production.[^s7][^s9] `kt:field-audit-trail` is relevant to the audit-trail and integrity controls.[^s4] Agencies running on `kt:government-cloud` keep their own records duties under federal law,[^s1] and records holding `kt:controlled-unclassified-information` need access limits alongside retention rules.[^s4]

## Sources
[^s1]: U.S. National Archives and Records Administration, "Frequently Asked Questions about Records Management in General". https://www.archives.gov/records-mgmt/faqs/general.html (accessed 2026-12-16)
[^s2]: U.S. National Archives and Records Administration, "Records Basics". https://www.archives.gov/records-mgmt/scheduling/basics (accessed 2026-12-16)
[^s3]: Cornell Law School, Legal Information Institute, "36 CFR 1220.18 - What definitions apply to the regulations in Subchapter B?". https://www.law.cornell.edu/cfr/text/36/1220.18 (accessed 2026-12-16)
[^s4]: eCFR, Office of the Federal Register (NARA regulations), "36 CFR Part 1236 -- Electronic Records Management". https://www.ecfr.gov/current/title-36/chapter-XII/subchapter-B/part-1236 (accessed 2026-12-16)
[^s5]: Office of Management and Budget and NARA, "M-23-07, Update to Transition to Electronic Records". https://archives.gov/files/records-mgmt/pdf/m-23-07.pdf (accessed 2026-12-16)
[^s6]: International Organization for Standardization, "ISO 15489-1:2016 - Information and documentation - Records management - Part 1: Concepts and principles". https://www.iso.org/standard/62542.html (accessed 2026-12-16)
[^s7]: Trailhead, "Create a Data Management Policy in Privacy Center". https://trailhead.salesforce.com/content/learn/modules/privacy-center/create-a-data-management-policy-in-privacy-center (accessed 2026-12-16)
[^s8]: U.S. National Archives and Records Administration, "Universal Electronic Records Management (ERM) Requirements". https://www.archives.gov/records-mgmt/policy/universalermrequirements (accessed 2026-12-16)
[^s9]: Salesforce, "Data Retention Policy: Benefits to Your Business". https://www.salesforce.com/platform/data-retention-policy/ (accessed 2026-12-16)
