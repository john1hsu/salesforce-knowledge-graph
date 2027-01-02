---
id: kt:contact-point-address
type: StandardObject
title: Contact Point Address
aliases: [ContactPointAddress, ContactPointAddress object, Contact Point Address object, Contact Point Address DMO, ssot__ContactPointAddress__dlm]
domain: data-model
summary: >-
  A standard object that stores one billing or shipping address as a child record of an Account or Individual, with
  usage type, preference rank, active dates and best-time-to-contact fields, so a customer can have many ranked
  addresses that consent records can point to; Data 360 models the same concept as the Contact Point Address DMO.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:consent-data-model]
related: [kt:address-object, kt:compound-fields, kt:person-accounts, kt:email-phone-and-url-fields, kt:identity-resolution]
relations:
  - {predicate: dependsOn, object: kt:individual-object}
  - {predicate: contrastsWith, object: kt:address-object}
  - {predicate: consumedBy, object: kt:data-model-objects}
  - {predicate: consumedBy, object: kt:consent-management-in-data-cloud}
sources:
  - id: s1
    title: "ContactPointAddress (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contactpointaddress.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s2
    title: "ContactPointAddress (Nonprofit Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.nonprofit_cloud.meta/nonprofit_cloud/npc_fundraising_api_objects_contactpointaddress.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s3
    title: "ContactPointConsent (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contactpointconsent.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s4
    title: "Contact Point Address DMO (Data 360 Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-ref/guide/c360dm-contact-point-address-dmo.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s5
    title: "Privacy Consent Management data model (Salesforce Platform)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/assets/pdf/data-models/platform-privacy-consent-data-model.pdf
    type: official-docs
    accessed: 2027-01-02
created: 2027-01-02
---

# Contact Point Address

`ContactPointAddress` is a standard object for a customer's billing or shipping address, held as its own record and
tied to an individual or a person account.[^s1] It arrived in API version 47.0 and supports the usual calls,
including create, query, search, update, upsert, delete and undelete.[^s1] Instead of fixed address fields on one
record, it lets a customer have as many addresses as needed, each with its own purpose, ranking and active period.
Salesforce's privacy consent data model places it beside Contact Point Email and Contact Point Phone as one of the
"contact point" objects that consent records refer to.[^s5]

## How it works

Each record is a detail of a parent. `ParentId` is a polymorphic master-detail reference to **Account** or
**Individual**, and the object reference states that only those two can be the parent.[^s1][^s2] A user needs Edit
access on the parent to create or change the address.[^s1] Associated objects include
`ContactPointAddressShare`, `ContactPointAddressHistory` and a change event.[^s1]

Key fields, as the object reference and the Nonprofit Cloud guide list them:[^s1][^s2]

- `Name` (required) plus an `Address` compound field built from `Street`, `City`, `State`, `PostalCode` and `Country`.[^s1]
- `AddressType`, a picklist with the values Billing and Shipping.[^s1][^s2]
- `UsageType` (Home, Inactive, Temporary, Work) and `PreferenceRank`, both added in API version 50.0.[^s1]
- `IsDefault` and `IsPrimary` booleans that default to false, marking the preferred and primary address.[^s2]
- `ActiveFromDate` and `ActiveToDate`, so an address can be scheduled to start or lapse without deleting it.[^s1][^s2]
- Best-time-to-contact start and end times with a time-zone picklist, and a lookup to a primary `ContactPointPhone`.[^s1][^s2]
- `Latitude`, `Longitude` (up to 15 decimal places) and a restricted `GeocodeAccuracy` picklist.[^s1]
- A third-party-address flag, added in API version 57.0.[^s1]

Industry clouds extend it. In Nonprofit Cloud Fundraising (API 61.0 and later, with the FundraisingAccess license
and the Fundraising User permission) the object also carries `IsUndeliverable`, address standardization and
change-of-address status fields, and seasonal start and end month and day fields.[^s2] A seasonal address replaces
the default address for its date window, then the default address takes over again.[^s2]

## Consent and Data 360

`ContactPointConsent` records a person's consent to be contacted through one specific contact point. Its polymorphic
`ContactPoint` reference can point to a `ContactPointAddress`, as well as to email, phone, social and OTT service
contact points.[^s3] Consent for postal mail can therefore be captured per address rather than per person, with a
capture channel of MailingAddress and statuses such as OptIn and OptOut.[^s3]

Data 360 (formerly Data Cloud) has a matching **Contact Point Address DMO**, `ssot__ContactPointAddress__dlm`,
described as a party's mailing address.[^s4] Its `ssot__PartyId__c` links to an Individual or Account, and it adds
flags such as `ssot__IsUsedForBilling__c`, `ssot__IsUsedForShipping__c`, `ssot__PrimaryFlag__c` and
`ssot__IsUndeliverable__c`.[^s4] A one-to-one relationship to the Unified Link contact point connects it to the
unified profile.[^s4]

## Limits and gotchas

- **Parent choice matters.** A business account address works on Account, but a contact at a business account can't own one directly; the parent must be the Account or the contact's Individual.[^s1]
- **Not the Address object.** The Field Service `Address` object belongs to a Location; `ContactPointAddress` belongs to a customer. Pick by what the address describes.[^s1]
- **Separate from compound fields.** The object reference describes no link to `BillingAddress` or `MailingAddress` on Account or Contact, so plan any sync between them yourself.[^s1]
- **Cloud-specific fields.** Fields such as the seasonal ones appear only where the cloud that adds them is licensed, so shared code should not assume them.[^s2]

## When to use it (and when not)

Use it when a person or account needs several addresses with ranking, dates or per-address consent, or when data
will flow into Data 360, whose DMO uses the same contact point pattern.[^s4][^s5] For one business address per
record, the standard compound fields are simpler.[^s1]

## Connections

Contact Point Address sits under **standard objects** and the **consent data model**, where it is one of the contact
point objects.[^s5] It **depends on** the **Individual object** (or Account) as its master-detail parent,[^s1] and
relates to **person accounts**, the other parent it names.[^s1] It **contrasts with** the **Address object**, the
location-based record, and relates to **compound fields**.[^s1] It is **consumed by** Data 360 **data model objects**
through the Contact Point Address DMO and by **consent management in Data 360**, and the unified link ties it to
**identity resolution**.[^s4][^s3] It relates to **email, phone and URL fields**, the single-field alternatives to its
sibling contact point objects.[^s5]

## Sources

[^s1]: Salesforce Developers, "ContactPointAddress (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contactpointaddress.htm (accessed 2027-01-02)
[^s2]: Salesforce Developers, "ContactPointAddress (Nonprofit Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.nonprofit_cloud.meta/nonprofit_cloud/npc_fundraising_api_objects_contactpointaddress.htm (accessed 2027-01-02)
[^s3]: Salesforce Developers, "ContactPointConsent (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contactpointconsent.htm (accessed 2027-01-02)
[^s4]: Salesforce Developers, "Contact Point Address DMO (Data 360 Reference)". https://developer.salesforce.com/docs/data/data-cloud-ref/guide/c360dm-contact-point-address-dmo.htm (accessed 2027-01-02)
[^s5]: Salesforce Architects, "Privacy Consent Management data model (Salesforce Platform)". https://architect.salesforce.com/assets/pdf/data-models/platform-privacy-consent-data-model.pdf (accessed 2027-01-02)
