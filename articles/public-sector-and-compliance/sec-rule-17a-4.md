---
id: kt:sec-rule-17a-4
type: ExternalConcept
title: SEC Rule 17a-4
aliases: [Rule 17a-4, SEA Rule 17a-4, Exchange Act Rule 17a-4, 17a-4(f), SEC 17a-4 electronic recordkeeping]
domain: public-sector-and-compliance
summary: >-
  U.S. Securities Exchange Act rule that sets how broker-dealers preserve their books, records and business
  communications; since amendments adopted in October 2022 (compliance date May 3, 2023), electronic records must be
  kept either in WORM form or in a system with a complete, time-stamped audit trail that can recreate any altered record.
release: "Winter '27"
status: concept
broader: [kt:records-management, kt:security-compliance-frameworks]
related: [kt:financial-services-cloud, kt:field-audit-trail, kt:salesforce-archive, kt:archiving-strategy, kt:shared-responsibility-model]
relations:
  - {predicate: contrastsWith, object: kt:nydfs-cybersecurity-regulation}
  - {predicate: contrastsWith, object: kt:gramm-leach-bliley-act}
sources:
  - id: s1
    title: "SEC Adopts Rule Amendments to Modernize How Broker-Dealers Preserve Electronic Records and Enhance the Electronic Recordkeeping Requirements for Security-Based Swap Entities"
    publisher: U.S. Securities and Exchange Commission
    url: https://www.sec.gov/news/press-release/2022-187
    type: government
    accessed: 2026-12-19
  - id: s2
    title: "Amendments to Electronic Recordkeeping Requirements for Broker-Dealers (Small Entity Compliance Guide)"
    publisher: U.S. Securities and Exchange Commission
    url: https://sec.gov/investment/amendments-electronic-recordkeeping-requirements-broker-dealers
    type: government
    accessed: 2026-12-19
  - id: s3
    title: "4511. General Requirements"
    publisher: FINRA
    url: https://www.finra.org/rules-guidance/rulebooks/finra-rules/4511
    type: government
    accessed: 2026-12-19
  - id: s4
    title: "Books and Records — 2026 FINRA Annual Regulatory Oversight Report"
    publisher: FINRA
    url: https://www.finra.org/rules-guidance/guidance/reports/2026-finra-annual-regulatory-oversight-report/books-and-records
    type: government
    accessed: 2026-12-19
  - id: s5
    title: "Field Audit Trail — Field Audit Trail Implementation Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/field-history-retention/guide/field-audit-trail.html
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# SEC Rule 17a-4

Rule 17a-4 under the U.S. Securities Exchange Act of 1934 tells broker-dealers which books, records and communications they must preserve and how electronic copies must be stored. Its paragraph (f) governs electronic storage, and its paragraph (b)(4) brings business communications, including email, text, chat and instant messages, into the preservation duty.[^s4] FINRA, the self-regulatory organization for most U.S. broker-dealers, layers its own Rule 4511 on top: members must keep FINRA-required records in a format and media that complies with Rule 17a-4, and keep records with no stated retention period for at least six years.[^s3] For a Salesforce team, the rule matters whenever an org at a brokerage, wealth manager or similar firm holds customer communications or account records that count as required books and records.

## The 2022 amendments

On October 12, 2022, the SEC voted to modernize the electronic recordkeeping rule for broker-dealers, and to apply matching requirements to security-based swap dealers and major security-based swap participants through Rule 18a-6.[^s1] The amendments took effect on January 3, 2023, and broker-dealers had to comply by May 3, 2023.[^s2] The main changes were:

- **Audit-trail alternative to WORM.** Before 2022, electronic records had to sit on write-once, read-many (WORM) media. A firm may now instead use a system that keeps a complete, time-stamped audit trail and can recreate an original record after it is modified or deleted.[^s2]
- **Usable production format.** Firms must be able to produce electronic records to regulators in a reasonably usable electronic format.[^s1]
- **Undertakings.** A broker-dealer may designate one of its own executive officers, rather than a third party, to give the regulator the required undertakings about access to records.[^s2]
- **Cloud providers.** An alternative undertaking from a cloud service provider is allowed, subject to conditions such as the firm keeping independent access to its records.[^s2]
- **Notice.** Firms no longer have to notify their designated examining authority before using an electronic recordkeeping system.[^s2]

## What examiners look for

FINRA's 2026 oversight report shows where firms still fall short. Recurring findings include failing to keep non-email electronic communications through firm-approved channels, and contacting customers on "off-channel" tools not authorized for business use.[^s4] FINRA also cites weak due diligence on third-party vendors that capture or monitor communications, and suggests testing a vendor by simulating an exam request.[^s4] The report restates that Rule 17a-4(f) requires either WORM storage or the audit-trail option for electronic records.[^s4]

## What it means on Salesforce

Salesforce is not itself a 17a-4 recordkeeping system out of the box; the broker-dealer remains responsible for showing that required records are preserved in a compliant form. Two native capabilities often appear in the design. Standard field history tracking keeps changes for 18 to 24 months and covers up to 20 fields per object.[^s5] Field Audit Trail, sold with Shield or as its own license, archives field history to the FieldHistoryArchive big object, keeps it until deleted, and tracks up to 200 fields per object under a retention policy set through Metadata API.[^s5] That history helps reconstruct how a record changed, but archived data can still be deleted through the API, so it does not by itself prove WORM-style immutability.[^s5] Firms commonly add a dedicated archiving or capture product for emails, chats and files, and must vet that vendor as FINRA expects.[^s4]

Design questions to settle early include which Salesforce objects and messages are required records, which channels (Email-to-Case, Digital Engagement, Slack) carry business communications, how long each record class must be kept, and how records will be exported in a usable format for an examination.[^s1][^s3]

## Connections

The rule sits under `kt:records-management`, the general discipline of controlling records through their life, and `kt:security-compliance-frameworks`.[^s3] It is most relevant to `kt:financial-services-cloud` orgs. `kt:field-audit-trail` supplies long-term change history, while `kt:salesforce-archive` and `kt:archiving-strategy` cover moving old data out of the live org.[^s5] `kt:shared-responsibility-model` applies because the firm, not Salesforce, owns compliance with the rule.[^s2] It `contrastsWith` `kt:nydfs-cybersecurity-regulation` and `kt:gramm-leach-bliley-act`: those govern cybersecurity programs and customer privacy, whereas 17a-4 governs preservation and production of records.[^s1]

## Sources
[^s1]: U.S. Securities and Exchange Commission, "SEC Adopts Rule Amendments to Modernize How Broker-Dealers Preserve Electronic Records and Enhance the Electronic Recordkeeping Requirements for Security-Based Swap Entities". https://www.sec.gov/news/press-release/2022-187 (accessed 2026-12-19)
[^s2]: U.S. Securities and Exchange Commission, "Amendments to Electronic Recordkeeping Requirements for Broker-Dealers (Small Entity Compliance Guide)". https://sec.gov/investment/amendments-electronic-recordkeeping-requirements-broker-dealers (accessed 2026-12-19)
[^s3]: FINRA, "4511. General Requirements". https://www.finra.org/rules-guidance/rulebooks/finra-rules/4511 (accessed 2026-12-19)
[^s4]: FINRA, "Books and Records — 2026 FINRA Annual Regulatory Oversight Report". https://www.finra.org/rules-guidance/guidance/reports/2026-finra-annual-regulatory-oversight-report/books-and-records (accessed 2026-12-19)
[^s5]: Salesforce Developers, "Field Audit Trail — Field Audit Trail Implementation Guide". https://developer.salesforce.com/docs/platform/field-history-retention/guide/field-audit-trail.html (accessed 2026-12-19)
