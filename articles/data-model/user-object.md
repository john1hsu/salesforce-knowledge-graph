---
id: kt:user-object
type: StandardObject
title: User Object
aliases: [User sObject, User standard object, User record, Salesforce User record]
domain: data-model
summary: >-
  The standard User object stores one record per person who can log in to an org, holding the username, profile,
  role, manager, locale settings and SSO identifiers; it supports create and update but never delete, and DML on it
  counts as setup-object DML that can't be mixed with ordinary record DML in one transaction.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:user-management, kt:permission-sets, kt:role-hierarchy, kt:record-ownership, kt:user-visibility-settings, kt:experience-cloud]
relations:
  - {predicate: dependsOn, object: kt:user-licenses}
  - {predicate: dependsOn, object: kt:profiles}
  - {predicate: causes, object: kt:mixed-dml-error}
  - {predicate: consumedBy, object: kt:single-sign-on-saml}
sources:
  - id: s1
    title: "User (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-user.html
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "sObjects That Can't Be Used Together in DML Operations (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_dml_non_mix_sobjects.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "User Setup and Management: Add Users"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt/lex_implementation_user_setup_mgmt_adding_users-hoc
    type: official-learning
    accessed: 2026-12-31
  - id: s4
    title: "Users May Come and Go, But Records Must Live On"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2015/users-may-come-go-records-must-live
    type: official-blog
    accessed: 2026-12-31
created: 2026-12-31
---

# User Object

`User` is the standard object behind every login in a Salesforce org. Each record represents one person (or, for
Experience Cloud, one external user tied to a contact) and carries the identity, access and locale settings the
platform needs to authenticate that person and render data for them.[^s1] Because users are real people rather than
business data, the object behaves differently from ordinary records: it has no owner, it can be created and updated
but not deleted, and writes to it are treated as setup changes.[^s1][^s2]

## Key fields

The object reference lists many fields; the ones that shape design decisions are these.[^s1]

- **Username** must be in email form and unique across every Salesforce org, not just yours; Trailhead adds that it need not be a working mailbox.[^s1][^s3]
- **Email** is required but, unlike Username, can repeat across orgs; a username may equal the email only if that address is globally unique.[^s3]
- **Alias** is required; by default Setup builds it from the first letter of the first name plus four letters of the last name.[^s1][^s3]
- **ProfileId** is required, and because each profile belongs to exactly one license type, changing it also changes the user's license.[^s1]
- **UserRoleId** places the user in the role hierarchy; roles are optional and a user can hold only one.[^s3]
- **ManagerId** points to the user's manager, and **IsActive** (default false) controls whether the user can log in.[^s1]
- **FederationIdentifier** holds the value matched against the SAML assertion when single sign-on is set to identify users by Federation ID.[^s1]
- **TimeZoneSidKey**, **LocaleSidKey**, **LanguageLocaleKey** and **EmailEncodingKey** are all required; time zone and locale affect UI display only, not values read or written through the API.[^s1]
- **ContactId** and **AccountId** link Experience Cloud users to their contact and account, are null for internal users, and a contact without an account causes an error.[^s1]
- **CommunityNickname** is the unique name that identifies the user in an Experience Cloud site.[^s1]

## How it behaves

The supported API calls include create, update, upsert, query, retrieve and search, but delete is absent from the
list: users can be deactivated, never deleted, because removing them could orphan the records they own.[^s1][^s3]
Deactivation does not reassign ownership; a deactivated user keeps owning opportunities and still appears in
forecasts and territories until an admin transfers the records.[^s4] Freezing blocks login immediately without
releasing the license, which is why the Admins blog recommends freezing as the first step before deactivating.[^s3][^s4]
Some users can't be deactivated while they fill a system role, such as the default lead owner or the default
workflow user, or while they receive a workflow email alert.[^s4]

Creating or editing internal users requires the Manage Internal Users permission; external users need Manage
Customer Users or Manage External Users instead.[^s1] Passwords can't be queried.[^s1]

## Mixed DML and other gotchas

`User` is a setup object, so in Apex its DML generally can't share a transaction with DML on non-setup objects such
as accounts.[^s2] The Winter '27 Apex Developer Guide spells out the exceptions for API 15.0 and later.[^s2]

- **Insert** can be mixed with other objects only when `UserRoleId` is null.[^s2]
- **Update** can be mixed only if none of `UserRoleId`, `IsActive`, `ForecastEnabled`, `IsPortalEnabled`, `Username` or `ProfileId` changes.[^s2]
- **Activity sync** also blocks mixing when the user is in a Lightning Sync or Einstein Activity Capture configuration.[^s2]

The documented workarounds are to move one of the operations into an `@future` method, or, in tests, to wrap the
setup DML in `System.runAs`; setup DML is also not allowed in tests marked `@IsTest(IsParallel=true)`.[^s2]
Visualforce controllers hit the same rule within one request, so setup and data changes belong in separate actions.[^s2]

## When to use it (and when not)

Query and update `User` for provisioning, reporting on who has which profile or role, and integrations that sync
identities from an HR system or identity provider, keyed on Federation ID or Username.[^s1] Don't design processes
that expect to delete users; plan for deactivation and ownership transfer instead.[^s3][^s4] Grant extra access
through permission sets rather than by cloning profiles, which Trailhead pairs with the Minimum Access profile.[^s3]

## Connections

`User` is one of the **standard objects**, and its lifecycle in Setup is covered by **user management**.[^s3] Every
record **depends on** a **user license** and a **profile**, gets more access from **permission sets**, and sits in the
**role hierarchy** through UserRoleId.[^s1][^s3] Users are the owners in **record ownership**, which is why they are deactivated
rather than deleted; **user visibility settings** are the related sharing controls for user records themselves.[^s3][^s4] Its DML is the
classic **cause** of the **mixed DML error**, and **SAML single sign-on** consumes its Federation ID.[^s1][^s2]
External users in **Experience Cloud** are User records linked to contacts.[^s1]

## Sources

[^s1]: Salesforce Developers, "User" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-user.html (accessed 2026-12-31)
[^s2]: Salesforce Developers, "sObjects That Can't Be Used Together in DML Operations" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_dml_non_mix_sobjects.htm (accessed 2026-12-31)
[^s3]: Trailhead, "User Setup and Management: Add Users". https://trailhead.salesforce.com/content/learn/modules/lex_implementation_user_setup_mgmt/lex_implementation_user_setup_mgmt_adding_users-hoc (accessed 2026-12-31)
[^s4]: Salesforce Admins Blog, "Users May Come and Go, But Records Must Live On". https://admin.salesforce.com/blog/2015/users-may-come-go-records-must-live (accessed 2026-12-31)
