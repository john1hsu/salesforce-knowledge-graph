---
id: kt:account-partners
type: Feature
title: Account Partners
aliases: [Partners related list, Partner object, AccountPartner, OpportunityPartner, opportunity partners, partner roles, PartnerRole]
domain: data-model
summary: >-
  The standard Partners related list on accounts and opportunities, which records which other account works with
  you on a customer or deal and in what role, stored through the Partner object and surfaced as auto-created,
  reciprocal AccountPartner and OpportunityPartner records.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:object-relationships]
related: [kt:contact-roles, kt:opportunity-object, kt:person-accounts, kt:data-loader, kt:opportunity-competitors]
relations:
  - {predicate: contrastsWith, object: kt:partner-accounts}
  - {predicate: contrastsWith, object: kt:contacts-to-multiple-accounts}
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
  - {predicate: consumedBy, object: kt:sales-cloud}
sources:
  - id: s1
    title: "Drive Sales with Partners"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sales.partners.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Add Partner Relationships"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.partners_edit.htm&type=5
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Object Reference for the Salesforce Platform: Partner"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_partner.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "Object Reference for the Salesforce Platform: AccountPartner"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_accountpartner.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s5
    title: "Salesforce Field Reference Guide: OpportunityPartner"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.202.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_OpportunityPartner.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s6
    title: "Create a partner relationship between Accounts and Opportunities with Data Loader"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385479&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-31
created: 2026-12-31
---

# Account Partners

**Account partners** are the standard way to record which other companies help you win or serve a customer. Account and opportunity pages carry a **Partners** related list in which each row names a partner and the role it plays, such as consultant or distributor.[^s1][^s3] Every partner must already exist as an account in the org.[^s1] The feature is available in Essentials, Group, Professional, Enterprise, Performance, Unlimited and Developer Editions, in Lightning Experience, Salesforce Classic and the Salesforce mobile app.[^s2]

## How it works

A user clicks **New** on the Partners related list, picks one or more partner accounts (Lightning Experience allows several at once), and chooses a **Role** for each; on an opportunity the user can also tick **Primary**.[^s2] Saving one relationship automatically creates its reverse: the chosen role describes the partner account, and the matching reverse role describes the current account.[^s2] Admins define the list of roles and each role's reverse value; under the hood these live in the **PartnerRole** object, which feeds the Role picklist and its `ReverseRole`.[^s2][^s3]

The data model has three objects:

- **Partner** is the object you write to. It links two accounts or an opportunity and an account, and supports create, delete, query and retrieve but not update.[^s3]
- **AccountPartner** holds account-to-account relationships. Inserting one Partner row with `AccountFromId` produces two AccountPartner rows, one per direction.[^s3][^s4]
- **OpportunityPartner** holds opportunity-to-account relationships, with `OpportunityId`, `AccountToId`, `Role`, `IsPrimary` and `ReversePartnerId` fields.[^s5][^s3]

On Partner, `AccountToId` is always required. A row must have either `AccountFromId` (account partner) or `OpportunityId` (opportunity partner), never both.[^s3] `IsPrimary` is valid only for opportunity partners and defaults to false; an opportunity has at most one primary partner, so inserting a new primary clears the flag on the others.[^s3] `ReversePartnerId`, added in API version 12.0, points to the reciprocal record.[^s3]

## Loading and maintaining partners

Bulk loads use a Data Loader **Insert** on the Partner object. Opportunity partners need `OpportunityId`, `AccountToId`, `Role` and `IsPrimary`; account partners swap in `AccountFromId`.[^s6] Collect all account and opportunity IDs first. If several rows for one opportunity set `IsPrimary` to true, the last row loaded becomes the primary.[^s6] Because Partner has no update call, changing a role means deleting the relationship and inserting a new one.[^s3]

## Limits and gotchas

- **Access:** adding a partner to an account needs Edit on accounts and Read on opportunities; adding one to an opportunity needs Read on accounts and Edit on opportunities.[^s2]
- **Visibility:** without access to a partner account, users still see its name in the related list but no other details.[^s2]
- **Account changes:** changing an opportunity's account deletes all of that opportunity's partners, a silent data loss to plan for.[^s2]
- **Reporting:** partners marked as primary appear in opportunity reports, so set the flag deliberately.[^s2]
- **Portal access:** Customer Portal users can't access the Partner object.[^s3]
- **Mobile:** partner records can't be opened from the Partners related list in the Salesforce mobile app.[^s2]

## When to use it vs. alternatives

Use account partners for a lightweight, two-way "who works with whom" link between companies, including deal-level partner credit on opportunities. Don't confuse it with **partner accounts**: those are business accounts that a channel manager enables to manage partner organizations, partner users and portal activity. Salesforce Help calls the two features completely separate.[^s1] The legacy partner portal isn't available to orgs that weren't already using it as of Summer '13; Experience Cloud sites replace it.[^s1] Partner roles can also link person accounts, for example as spouse or sibling.[^s1] For people rather than companies, use contact roles or Contacts to Multiple Accounts instead. If you need custom fields, validation or updates on the relationship, a custom junction object is the usual alternative, because the Partner object can only be created and deleted.[^s3]

## Connections

Account partners are a set of **standard objects** that model a built-in, two-way **object relationship** between accounts, or between an opportunity and an account.[^s3] They **contrast with** **partner accounts**, which enable channel partners and their users rather than recording a relationship[^s1], and with **Contacts to Multiple Accounts**, which links people to companies. **Contact roles** fill the same role-on-a-record slot for contacts, and partners attach to the **Opportunity object** with an optional primary flag.[^s3] **Person accounts** can be linked through partner roles.[^s1] What users see of a partner account **depends on** the **Salesforce sharing model**.[^s2] The feature is **consumed by** **Sales Cloud** partner selling, and bulk loads go through **Data Loader**.[^s6] **Opportunity competitors** is a sibling way to record other companies on a deal.

## Sources

[^s1]: Salesforce Help, "Drive Sales with Partners". https://help.salesforce.com/s/articleView?id=sales.partners.htm&language=en_US&type=5 (accessed 2026-12-31)
[^s2]: Salesforce Help, "Add Partner Relationships". https://help.salesforce.com/s/articleView?language=en_US&id=sales.partners_edit.htm&type=5 (accessed 2026-12-31)
[^s3]: Salesforce Developers, "Object Reference for the Salesforce Platform: Partner". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_partner.htm (accessed 2026-12-31)
[^s4]: Salesforce Developers, "Object Reference for the Salesforce Platform: AccountPartner". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_accountpartner.htm (accessed 2026-12-31)
[^s5]: Salesforce Developers, "Salesforce Field Reference Guide: OpportunityPartner". https://developer.salesforce.com/docs/atlas.en-us.202.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_OpportunityPartner.htm (accessed 2026-12-31)
[^s6]: Salesforce Help, "Create a partner relationship between Accounts and Opportunities with Data Loader". https://help.salesforce.com/s/articleView?id=000385479&language=en_US&type=1 (accessed 2026-12-31)
