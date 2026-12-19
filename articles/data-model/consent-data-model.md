---
id: kt:consent-data-model
type: StandardObject
title: Consent Data Model
aliases: [platform consent data model, privacy consent data model, consent management objects, ContactPointTypeConsent, ContactPointConsent, CommSubscriptionConsent]
domain: data-model
summary: >-
  The family of Salesforce platform standard objects that records who consented to what, for which purpose and
  through which channel: Individual at the top, then Contact Point Type Consent, Contact Point Consent and
  Communication Subscription Consent, tied to Data Use Purpose, Engagement Channel Type and contact point records.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:privacy-center, kt:consent-management-in-data-cloud, kt:polymorphic-relationships, kt:general-data-protection-regulation, kt:person-accounts]
relations:
  - {predicate: hasPart, object: kt:individual-object}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: consumedBy, object: kt:life-sciences-cloud}
  - {predicate: contrastsWith, object: kt:data-model-objects}
sources:
  - id: s1
    title: "Privacy Consent (Platform Data Model Gallery)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/data-models/guide/privacy-consent.html
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "Privacy Overview Data Model (Data 360 Data Model Gallery)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/data-models/guide/privacy-overview.html
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "ContactPointTypeConsent (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-contactpointtypeconsent.html
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "ContactPointConsent (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-contactpointconsent.html
    type: official-docs
    accessed: 2026-12-19
  - id: s5
    title: "CommSubscriptionConsent (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_commsubscriptionconsent.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s6
    title: "Consent Management (Life Sciences Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.258.0.life_sciences_dev_guide.meta/life_sciences_dev_guide/life_sciences_consent_management.htm
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# Consent Data Model

The **consent data model** is the set of platform standard objects Salesforce uses to record a privacy subject's consent: what they agreed to, for which purpose, through which kind of channel, and at which address or number.[^s1] The Data Model Gallery groups these entities around two questions, the "who" (the person and their roles) and the "what" (the purpose, channel, subscription or form being consented to).[^s1] It is broader than any single object: the gallery's platform privacy consent diagram spans 36 entities, including Individual, Party Consent, Data Use Purpose, Data Use Legal Basis, Engagement Channel Type, the contact point objects, communication subscriptions and authorization forms.[^s1]

## How the pieces fit

Consent is recorded at increasing levels of precision, each level a separate object that points back to the person.[^s3][^s4][^s5]

- **Contact Point Type Consent** stores consent for a whole contact method, such as email or phone; its Party lookup to Individual is required.[^s3]
- **Contact Point Consent** stores consent for one specific contact point, such as a single email address or phone number.[^s4]
- **Communication Subscription Consent** stores a customer's consent to a particular communication subscription, available since API 48.0.[^s5]
- **Purpose and channel objects**: Data Use Purpose and Engagement Channel Type qualify each consent record with the why and the how.[^s3][^s4]

The contact point that Contact Point Consent references is polymorphic: it can be a Contact Point Address, Email, OTT Service, Phone or Social record.[^s4] On Contact Point Type Consent, an Engagement Channel Type is required whenever no contact point type is selected.[^s3]

## Key fields shared by consent records

Both contact point consent objects arrived in API version 45.0, and Contact Point Type Consent is available only when Data Protection and Privacy is enabled.[^s3][^s4] They share a common shape: a required capture date, a required capture source such as a website or form, a capture channel picklist (Email, MailingAddress, Phone, Social, Web), effective-from and effective-to dates, and a double opt-in date.[^s3][^s4] Since API 53.0 each can also point to a Business Brand and a Party Role (Customer or Seller), so one person can hold different consent per brand or role.[^s3][^s4]

The consent status picklist offers NotSeen, Seen, OptIn and OptOut, and API 58.0 added pending values.[^s3] Note an asymmetry: Contact Point Type Consent lists both OptInPending and OptOutPending, while Contact Point Consent lists OptInPending only.[^s3][^s4] On Contact Point Consent the Party lookup to Individual (API 57.0) can be filtered and sorted but not set through create or update calls.[^s4]

## Limits and gotchas

- **Status values differ by object.** Code that writes OptOutPending to every consent object will fail on Contact Point Consent.[^s3][^s4]
- **Track changes with events.** ContactPointConsentChangeEvent (API 47.0) streams changes for Change Data Capture subscribers, and history and share objects support auditing and sharing.[^s3][^s4]
- **Platform and Data 360 models are not identical.** The Data 360 privacy model adds DMO-style entities such as Consent Action, Consent Status and Unified Individual, so a mapping step is needed between them.[^s2][^s1]
- **Industry clouds extend it.** Life Sciences Cloud adds a compliance snapshot object for subscription consent on top of the same core objects.[^s6]

## When to use it

Use the platform objects when consent must live with CRM records and drive sends or service processes from core Salesforce.[^s1] Use the Data 360 privacy model when consent must be unified across sources and applied to segments and activations.[^s2] Simple opt-out checkboxes on Contact or Lead cannot express purpose, channel, brand or effective dates, which is the gap this model fills.[^s3]

## Connections

- **broader** [[kt:standard-objects]]: every object in the model is documented in the platform object reference.[^s3][^s4][^s5]
- **hasPart** [[kt:individual-object]]: Individual is the party that consent records point to.[^s3][^s4]
- **related** [[kt:polymorphic-relationships]]: Contact Point Consent's contact point lookup targets several object types.[^s4]
- **integratesWith** [[kt:change-data-capture]] through consent change events.[^s3]
- **contrastsWith** [[kt:data-model-objects]] and **related** [[kt:consent-management-in-data-cloud]]: Data 360 models consent with its own DMOs.[^s2]
- **consumedBy** [[kt:life-sciences-cloud]], which builds provider consent on these objects.[^s6]
- **related** [[kt:privacy-center]], [[kt:general-data-protection-regulation]] and [[kt:person-accounts]]: the privacy tooling, regulation and person records that rely on the model.[^s1][^s4]

## Sources

[^s1]: Salesforce Developers, "Privacy Consent (Platform Data Model Gallery)". https://developer.salesforce.com/docs/platform/data-models/guide/privacy-consent.html (accessed 2026-12-19)
[^s2]: Salesforce Developers, "Privacy Overview Data Model (Data 360 Data Model Gallery)". https://developer.salesforce.com/docs/platform/data-models/guide/privacy-overview.html (accessed 2026-12-19)
[^s3]: Salesforce Developers, "ContactPointTypeConsent". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-contactpointtypeconsent.html (accessed 2026-12-19)
[^s4]: Salesforce Developers, "ContactPointConsent". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-contactpointconsent.html (accessed 2026-12-19)
[^s5]: Salesforce Developers, "CommSubscriptionConsent". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_commsubscriptionconsent.htm (accessed 2026-12-19)
[^s6]: Salesforce Developers, "Consent Management (Life Sciences Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.258.0.life_sciences_dev_guide.meta/life_sciences_dev_guide/life_sciences_consent_management.htm (accessed 2026-12-19)
