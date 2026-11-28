---
id: kt:privacy-center
type: Product
title: Privacy Center
aliases: [Salesforce Privacy Center, Customer 360 Privacy Center, Privacy Centre]
domain: security-and-sharing
summary: >-
  A paid Salesforce add-on that automates data privacy work in production orgs: data management policies
  that mask or delete aging personal data, Right to Be Forgotten and portability (DSAR) policies for individual
  requests, privacy holds, an off-platform Hyperforce retention store, and consent capture.
release: "Winter '27"
status: current
broader: [kt:data-governance, kt:data-management]
related: [kt:ccpa-and-cpra, kt:gdpr-international-transfers, kt:consent-management-in-data-cloud, kt:archiving-strategy, kt:field-history-tracking, kt:field-audit-trail]
relations:
  - {predicate: dependsOn, object: kt:hyperforce}
  - {predicate: dependsOn, object: kt:salesforce-connect}
  - {predicate: contrastsWith, object: kt:salesforce-data-mask}
  - {predicate: contrastsWith, object: kt:backup-and-recover}
  - {predicate: integratesWith, object: kt:experience-cloud}
  - {predicate: integratesWith, object: kt:data-cloud}
sources:
  - id: s1
    title: "Get to Know Privacy Center"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/privacy-center/get-to-know-privacy-center
    type: official-learning
    accessed: 2026-11-28
  - id: s2
    title: "Handle Privacy Requests in Privacy Center"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/privacy-center/handle-privacy-requests-in-privacy-center
    type: official-learning
    accessed: 2026-11-28
  - id: s3
    title: "Create a Data Management Policy in Privacy Center"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/privacy-center/create-a-data-management-policy-in-privacy-center
    type: official-learning
    accessed: 2026-11-28
  - id: s4
    title: "Privacy Center Software"
    publisher: Salesforce
    url: https://www.salesforce.com/platform/privacy-center/
    type: official-docs
    accessed: 2026-11-28
created: 2026-11-28
---

# Privacy Center

**Privacy Center** is a Salesforce add-on that automates the operational side of data privacy inside a production org: keeping only the personal data a business still needs, answering data subject requests, and recording consent.[^s1][^s4] Salesforce prices it as a percentage of the customer's annual order value, so it is purchased separately rather than included with any edition.[^s4] Trailhead describes it as a suite of tools organised around three jobs: privacy policies for sensitive data, portability policies for data subject access requests (DSARs), and a Preference Manager for consent and contact preferences.[^s1]

## How it works

The core building block is a **policy**: a declarative definition of which records to act on and what to do with them.[^s1] Privacy Center has three kinds.

- **Data management policies** run across the whole org, for example to strip or delete personal data from contacts whose accounts closed long ago.[^s3]
- **Right to Be Forgotten (RTBF) policies** run for one individual, starting from a single parent record ID and following child objects.[^s2]
- **Portability policies** gather an individual's data into a file so the data subject can receive a copy of it.[^s2]

Building a data management policy takes three steps.[^s3] First, a **filter** selects records using record-level conditions, criteria on a parent object, or a cross-object query; the Trailhead example adds the Contact object several times with different filters to apply staged rules at different ages.[^s3] Second, **data handling** chooses between deleting and masking. Masking blanks optional fields and writes a static value such as "REDACTED" into required ones, and options cover deleting related history records, permanent delete that skips the Recycle Bin, and whether files and attachments are left alone, deleted, or deleted only when not shared elsewhere.[^s3][^s4] Third, optional **retention rules** decide whether processed data is copied to the Hyperforce Data Retention Store before it leaves production.[^s3]

Before activation, a preview estimates how many records the policy will touch; once active it can run on demand or on a schedule, and Trailhead advises off-peak hours.[^s3] Execution status, errors and blocked updates are visible for monitoring.[^s4]

## Handling privacy requests

Trailhead frames each request as a lifecycle: receive it (tracked on a customizable Privacy Request object), verify the requester and check for legal or other holds, execute the matching RTBF or portability policy, then respond to the data subject.[^s2] **Privacy holds** are fields on Individual, Person Account, Lead, Contact and User records that flag a record as held and give the reason, and policy filters can use them to stop processing.[^s2]

An RTBF policy accepts only one top-level object because it is driven by a record ID rather than a filter, but it can reach child objects at several levels.[^s2] Requests run from the RTBF Request tab or through a daily job.[^s2] For portability, an admin selects the policy in DSAR Policy Manager in Setup and enters a record ID; the resulting JSON file is available from the Portability Log for 60 days.[^s2] The product page adds that requests can span CRM and Data 360 data.[^s4]

## Retention store and consent

Masked or deleted data can be kept in an off-platform **Hyperforce Data Retention Store** for audit, legal and residency needs.[^s1][^s3] It is configured in the Data Stores tab and surfaced back in the org as an external object through Salesforce Connect, so authorised users can still look records up.[^s3]

For consent, **Preference Manager** provides custom forms for consent and contact preferences that can be hosted on a website or an Experience Cloud site.[^s1] The product page also lists a Global Consent Manager with an immutable audit trail, consent stored in Data 360, and Agentforce features that scan for privacy gaps against frameworks such as GDPR.[^s4]

## Gotchas and when to use it

- Test RTBF policies in a sandbox before running them against production data, because they act on real records.[^s2]
- Permanent delete bypasses the Recycle Bin, so pair destructive policies with a retention rule if regulators or litigation may need the data later.[^s3][^s4]
- Retention ages and request deadlines in Trailhead (30, 60, 120, 365 days) are scenario examples, not product limits; set them from your own legal obligations.[^s2][^s3]

Use Privacy Center when production data itself must be minimised or erased on a schedule or on request; Salesforce positions it for de-identifying data in production and lists Data Mask & Seed and Backup & Recover as separate, related products.[^s4]

## Connections

Privacy Center sits under `kt:data-governance` and `kt:data-management`, turning retention and erasure rules into executable policies.[^s1][^s3] It is a practical control for obligations described in `kt:ccpa-and-cpra` and `kt:gdpr-international-transfers`, and its consent features overlap with `kt:consent-management-in-data-cloud` and **integrate with** `kt:data-cloud` (Data 360).[^s4] Its retention store **depends on** `kt:hyperforce` and on `kt:salesforce-connect` external objects, which makes it one implementation option inside an `kt:archiving-strategy`.[^s3] Policies can also clear `kt:field-history-tracking` and `kt:field-audit-trail` records.[^s4] It **contrasts with** `kt:salesforce-data-mask` and `kt:backup-and-recover`, which Salesforce sells alongside it as separate products: Privacy Center's job is minimising and erasing production data, not masking copies or restoring it.[^s4] Preference forms **integrate with** `kt:experience-cloud` sites.[^s1]

## Sources

[^s1]: Salesforce Trailhead, "Get to Know Privacy Center". https://trailhead.salesforce.com/content/learn/modules/privacy-center/get-to-know-privacy-center (accessed 2026-11-28)
[^s2]: Salesforce Trailhead, "Handle Privacy Requests in Privacy Center". https://trailhead.salesforce.com/content/learn/modules/privacy-center/handle-privacy-requests-in-privacy-center (accessed 2026-11-28)
[^s3]: Salesforce Trailhead, "Create a Data Management Policy in Privacy Center". https://trailhead.salesforce.com/content/learn/modules/privacy-center/create-a-data-management-policy-in-privacy-center (accessed 2026-11-28)
[^s4]: Salesforce, "Privacy Center Software". https://www.salesforce.com/platform/privacy-center/ (accessed 2026-11-28)
