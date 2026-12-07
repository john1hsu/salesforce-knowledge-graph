---
id: kt:contact-roles
type: Feature
title: Contact Roles
aliases: [OpportunityContactRole, opportunity contact roles, ContractContactRole, CaseContactRole, AccountContactRole, primary contact role]
domain: data-model
summary: >-
  Records that state which part a contact plays on a specific opportunity, contract, case or (in Salesforce Classic)
  account, such as decision maker or influencer, stored in per-object junction objects like OpportunityContactRole,
  with an optional primary flag.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:object-relationships]
related: [kt:contacts-to-multiple-accounts, kt:junction-object, kt:opportunity-teams, kt:account-teams, kt:person-accounts, kt:picklist-fields]
relations:
  - {predicate: contrastsWith, object: kt:contacts-to-multiple-accounts}
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: consumedBy, object: kt:sales-cloud}
  - {predicate: consumedBy, object: kt:merge-records}
sources:
  - id: s1
    title: "Considerations for Using Contact Roles"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewHelpDoc?id=contactroles.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Object Reference for the Salesforce Platform: OpportunityContactRole"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.ja-jp.api.meta/api/sforce_api_objects_opportunitycontactrole.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "Leads and Opportunities for Lightning Experience: Work Your Opportunities"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/work-your-opportunities
    type: official-learning
    accessed: 2026-12-07
  - id: s4
    title: "Accounts and Contacts: Establish Contact and Account Relationships"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/understand-account-and-contact-relationships-lightning
    type: official-learning
    accessed: 2026-12-07
created: 2026-12-07
---

# Contact Roles

**Contact roles** record the part a person plays on one particular record: a decision maker on this opportunity, a business user on that contract, an executive sponsor somewhere else.[^s1] They answer a question an account's contact list cannot, namely who matters on this deal or case and why, so the team knows whom to contact, when, and for what.[^s1][^s3] The feature is available in all editions, in both Salesforce Classic and Lightning Experience.[^s1]

## How it works

Each supported object has its own contact-role setup. In Salesforce Classic, contact roles exist on accounts, opportunities, cases and contracts; in Lightning Experience, Salesforce Help lists them for opportunities, contracts and cases only.[^s1] The roles on each object are independent, so they are configured and used separately per object.[^s1]

On an opportunity, a user opens the **Contact Roles** related list, chooses **Add Contact Roles**, picks contacts (the opportunity account's contacts are offered first and others can be searched), then assigns a role to each and saves.[^s3][^s1] Every row carries three things a user sees: the contact, a **Primary** checkbox marking the opportunity's main contact, and a **Role** value.[^s3] One contact, or one person account, can hold a different role on each record it is attached to.[^s1]

Under the hood, opportunity roles are rows of the standard **OpportunityContactRole** object, a junction between Opportunity and Contact.[^s2] Its fields are `OpportunityId` (required, and fixed once the row is created), `ContactId`, `IsPrimary` (a boolean that defaults to false) and `Role`, a picklist with values such as Business User or Decision Maker.[^s2] The object supports create, update, upsert, delete, query and retrieve, plus `getUpdated` and `getDeleted` for replication.[^s2] Since API version 45.0, changes publish as `OpportunityContactRoleChangeEvent`.[^s2] The reference states that an opportunity has only one primary contact.[^s2]

## Limits and gotchas

Checked this run (Winter '27) against current Salesforce documentation:

- Up to 200 contacts can be saved at once when adding contact roles to an opportunity.[^s1]
- On cases there is no Primary option; the case's primary contact is the one in its Contact Name field.[^s1]
- Creating an opportunity from a contact's page makes that contact primary but does not assign it a role.[^s1]
- After a contact merge, roles carried over from the non-master contacts lose their primary status.[^s1]
- Users need permission and sharing access to the contacts before those contacts appear in a Contact Roles related list.[^s1]
- The API checks access to the opportunity, not the contact, so a query can return contact IDs the user cannot see or that were deleted.[^s2]
- The same contact can be linked to the same opportunity more than once; the reference allows this but recommends against it.[^s2]
- Salesforce advises against adding person accounts as account contact roles and points to the Partners related list instead.[^s1]

## When to use it (and when not)

Use opportunity contact roles whenever reporting or follow-up depends on knowing the buying committee for a deal, rather than relying on every contact at the account.[^s3] Mark one primary contact per opportunity so downstream reports have a single person to attribute.[^s2] For a person's standing relationship with an organisation as a whole (board member, consultant, former employee), use the Roles field on account-contact relationships from **Contacts to Multiple Accounts**, which an admin enables and can extend with custom fields.[^s4] When a role needs its own child records or approvals, a custom **junction object** gives full schema control.[^s2][^s4]

## Connections

Contact roles are a family of **standard objects** that act as specialised many-to-many **object relationships**, each a fixed-schema **junction object** between Contact and a parent record.[^s2] They **contrast with** **Contacts to Multiple Accounts**: both carry a role on a contact link, but contact roles describe a person's part on one transaction, whereas the account-contact relationship describes their tie to an organisation.[^s1][^s4] Visibility **depends on** the **Salesforce sharing model**, since the related list shows only contacts the user can access.[^s1] The opportunity variant **integrates with** **Change Data Capture** through its change event.[^s2] Roles are consumed by **Sales Cloud** opportunity work[^s3], and **merging records** changes their primary flags.[^s1] Related, but different, are **opportunity teams** and **account teams**, which assign internal users rather than customer contacts; **person accounts** can also hold contact roles.[^s1] The `Role` field is an ordinary **picklist field**.[^s2]

## Sources

[^s1]: Salesforce Help, "Considerations for Using Contact Roles". https://help.salesforce.com/HTViewHelpDoc?id=contactroles.htm (accessed 2026-12-07)
[^s2]: Salesforce Developers, "Object Reference for the Salesforce Platform: OpportunityContactRole". https://developer.salesforce.com/docs/atlas.ja-jp.api.meta/api/sforce_api_objects_opportunitycontactrole.htm (accessed 2026-12-07)
[^s3]: Trailhead, "Leads and Opportunities for Lightning Experience: Work Your Opportunities". https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/work-your-opportunities (accessed 2026-12-07)
[^s4]: Trailhead, "Accounts and Contacts: Establish Contact and Account Relationships". https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/understand-account-and-contact-relationships-lightning (accessed 2026-12-07)
