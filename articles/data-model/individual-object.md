---
id: kt:individual-object
type: StandardObject
title: Individual Object
aliases: [Individual, Individual standard object, data privacy record, data protection details]
domain: data-model
summary: >-
  The standard object that stores one person's data privacy and protection preferences, such as opting out of
  processing, profiling, tracking or solicitation, and linked to that person's leads, contacts, person accounts and users.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:privacy-center, kt:consent-management-in-data-cloud, kt:person-accounts, kt:general-data-protection-regulation, kt:ccpa-and-cpra, kt:consent-data-model]
relations:
  - {predicate: consumedBy, object: kt:privacy-center}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: dependsOn, object: kt:merge-records}
  - {predicate: configuredVia, object: kt:record-triggered-flow}
sources:
  - id: s1
    title: "Object Reference for the Salesforce Platform: Individual"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_individual.htm
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Consent Management with Salesforce: Design the Platform Consent Data Model for General Consent"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/consent-management-with-salesforce/design-the-consent-data-model-for-general-consent
    type: official-learning
    accessed: 2026-12-14
  - id: s3
    title: "Consent Management with Salesforce: Manage Your Platform Consent Data Model"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/consent-management-with-salesforce/manage-your-consent-data-model
    type: official-learning
    accessed: 2026-12-14
  - id: s4
    title: "Privacy Center: Prepare for Privacy Center"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/privacy-center/prepare-for-privacy-center
    type: official-learning
    accessed: 2026-12-14
  - id: s5
    title: "Customer Preferences in Salesforce Platform and Privacy Center"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/platform-preference/
    type: official-blog
    accessed: 2026-12-14
created: 2026-12-14
---

# Individual Object

The **Individual** object is a standard object that represents a customer's data privacy and protection preferences.[^s1] A single Individual record is the hub for one real person: the leads, contacts, person accounts and users that describe that person are associated with it, so a preference recorded once can apply across all of them.[^s1] It was introduced in API version 42.0 and is available only when Data Protection and Privacy is enabled in the org.[^s1]

## Why it exists

The same person often appears several times in an org, for example as a lead and as a contact, or as two contacts with spelling variants of a name. Salesforce positions the Individual object as the way to manage that person's preferences across those multiple records rather than on each one separately.[^s5] Salesforce ties the object to its privacy-regulation guidance, naming GDPR alongside CPRA and CCPA.[^s5]

## Key fields

Most preference fields are checkboxes that default to false.[^s1]

- **Processing opt-out**: the person prefers that their personal data not be processed, including collected, stored and shared.[^s1]
- **Profiling opt-out**: the person prefers that their data not be used to predict personal attributes.[^s1]
- **Tracking opt-out**: the person prefers not to have web activity tracked or email opens recorded.[^s1]
- **Geolocation and solicitation opt-outs**: opt-outs for mobile location tracking and for product or service solicitation.[^s1]
- **Export and deletion flags**: flags that the person asked for a copy of their data or for deletion of related records and personal data.[^s1]
- **Cross-border storage flag**: whether personally identifiable data may be stored outside the person's legislative area.[^s1]
- **Privacy Hold** (API 57.0): a read-only status flag that can be filtered, grouped and sorted on but not updated.[^s1]

The object also carries profile attributes such as birthdate, a minor picklist, occupation, credit score and influence score; last name is required, with a limit of 80 characters.[^s1]

## Platform behavior

Individual supports the usual data calls, including create, update, upsert, query, search, delete, undelete and merge.[^s1] When records are merged, the losing record's MasterRecord relationship points to the record that was kept.[^s1] Related objects include IndividualHistory for field history, IndividualShare for sharing, and IndividualChangeEvent (API 47.0) for Change Data Capture.[^s1]

## Role in the consent data model

The Individual object sits at the top of the platform consent data model. General consent, meaning binary signals about data processing, is tracked on the Individual or on Party Consent records.[^s2] Finer levels sit below it: Contact Point Type Consent for a channel such as email or phone, Contact Point Consent for a specific address or number, and Communication Subscription Consent for a specific publication.[^s2] Party Consent records link a party to a Data Use Purpose with an opt-in or opt-out status, capture source and effective dates.[^s2]

Privacy Center builds on the same model. Trailhead recommends using Individual as the single top-level object for Privacy Center policies and starting with consent at the Individual level before adding granularity on leads or contacts.[^s4] Privacy Center's Preference Manager can create and update consent records automatically when customers submit preferences.[^s3]

## Gotchas and design tips

- **Opt-outs cascade down, not opt-ins.** A flow that watches Contact Point Type Consent can push opt-outs to child consent records; run bulk cascades asynchronously.[^s3]
- **Resolve identity first.** Plan matching rules before building the model, or one person ends up with several Individual records.[^s3]
- **Decide where the universal opt-out lives.** Trailhead suggests weighing the Individual object, the Contact record or a custom field.[^s3]
- **Watch lookup children during deletion.** Privacy Center cascades deletion only to master-detail children; lookup children can be orphaned unless the policy includes them.[^s4]

## Connections

- **broader** [[kt:standard-objects]]: Individual is a standard object in the platform object reference.[^s1]
- **consumedBy** [[kt:privacy-center]], which uses Individual as the top-level object for its policies and preference forms.[^s4][^s5]
- **related** [[kt:consent-management-in-data-cloud]]: Data 360 has its own consent objects; Individual is the CRM-side anchor of the platform consent model.[^s2]
- **related** [[kt:person-accounts]]: person accounts, like leads, contacts and users, can be associated with an Individual.[^s1]
- **related** [[kt:general-data-protection-regulation]] and [[kt:ccpa-and-cpra]]: the regulations whose rights the preference fields help honor.[^s5]
- **integratesWith** [[kt:change-data-capture]] through IndividualChangeEvent, and **dependsOn** [[kt:merge-records]] for consolidating duplicates.[^s1]
- **configuredVia** [[kt:record-triggered-flow]]: flows commonly maintain opt-out cascades in the consent model.[^s3]

## Sources

[^s1]: Salesforce Developers, "Object Reference for the Salesforce Platform: Individual". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_individual.htm (accessed 2026-12-14)
[^s2]: Trailhead, "Design the Platform Consent Data Model for General Consent". https://trailhead.salesforce.com/content/learn/modules/consent-management-with-salesforce/design-the-consent-data-model-for-general-consent (accessed 2026-12-14)
[^s3]: Trailhead, "Manage Your Platform Consent Data Model". https://trailhead.salesforce.com/content/learn/modules/consent-management-with-salesforce/manage-your-consent-data-model (accessed 2026-12-14)
[^s4]: Trailhead, "Prepare for Privacy Center". https://trailhead.salesforce.com/content/learn/modules/privacy-center/prepare-for-privacy-center (accessed 2026-12-14)
[^s5]: Salesforce, "Customer Preferences in Salesforce Platform and Privacy Center". https://www.salesforce.com/blog/platform-preference/ (accessed 2026-12-14)
