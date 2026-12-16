---
id: kt:user-visibility-settings
type: SecurityControl
title: User Sharing and Visibility Settings
aliases: [User Sharing, user visibility settings, Site User Visibility, Community User Visibility, Portal User Visibility, Manual User Record Sharing, UserShare]
domain: security-and-sharing
summary: >-
  The sharing controls that decide which user records a person can see: organization-wide defaults on the User
  object, user sharing rules, manual user record sharing, and the portal and site visibility settings that let
  Experience Cloud members see one another.
release: "Winter '27"
status: current
broader: [kt:salesforce-sharing-model]
related: [kt:user-management, kt:guest-user-record-access, kt:high-volume-experience-cloud-users, kt:sharing-rules, kt:manual-sharing]
relations:
  - {predicate: dependsOn, object: kt:organization-wide-defaults}
  - {predicate: dependsOn, object: kt:role-hierarchy}
  - {predicate: contrastsWith, object: kt:enhanced-personal-information-management}
  - {predicate: consumedBy, object: kt:experience-cloud}
sources:
  - id: s1
    title: "Control Which Users Experience Cloud Site Users Can See"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.networks_user_sharing.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Control User Visibility in Your Experience Cloud Site"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.networks_community_user_visibility.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "SharingSettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_sharingsettings.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "UserShare (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_usershare.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "User Sharing tip sheet (last updated January 2023)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_sharing_users_tipsheet.pdf
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Set External Organization-Wide Defaults (Share CRM Data with Your Partners project)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data/set_external_owd
    type: official-learning
    accessed: 2026-12-16
created: 2026-12-16
---

# User Sharing and Visibility Settings

**User Sharing** applies the record-sharing model to the User object, so an admin can decide who sees whom in the org. It combines an organization-wide default for users, user sharing rules and manual shares.[^s5] For Experience Cloud, extra switches decide whether portal users and site members can see one another.[^s1] It matters most when customers, dealers or competing partners share one org and shouldn't be able to browse each other's names.

## How it works

**Baseline.** The initial organization-wide default for users is Public Read Only for internal users and Private for external users.[^s5] The external default can never be more permissive than the internal one.[^s6] Whatever the default, people keep full access to their own user record and Read access to users below them in the role hierarchy.[^s5] "Full" has a ceiling: Read/Write on a user record doesn't let an internal user change fields such as role, profile or permissions, and portal users can't edit user records.[^s5]

**Opening access.** Several tools widen that baseline:

- **User sharing rules** grant access by group, role or territory membership, or by criteria such as department or title.[^s5]
- **Manual User Record Sharing** lets people share their own user record. It is off by default, as `enableManualUserRecordSharing` in metadata.[^s3]
- **Manager groups**, also off by default, let people share records with their managers and manager-subordinate groups.[^s3]
- **View All Users** gives Read access to every user record regardless of sharing settings, and comes automatically with Manage Users.[^s5]

Shares are stored as `UserShare` rows. Through the API you can create, edit or delete only rows whose `RowCause` is Manual; rows from other causes are read-only.[^s4]

## Visibility in Experience Cloud

The portal and site settings have an effect only when the external default for User is **Private**. If it is Public Read Only, users can see each other anyway.[^s1]

| Setting | Scope | Effect |
|---|---|---|
| Portal User Visibility | Org-wide | Portal users in the same customer or partner account see each other[^s1] |
| Site User Visibility | Org-wide | Members of the same site see each other, whatever the default[^s3] |
| See other members of this site | One site | Turns on member visibility for authenticated users[^s2] |
| Let guest users see other members of this site | One site | Turns on member visibility for unauthenticated visitors[^s2] |

The first two live in Setup under Sharing Settings; the per-site checkboxes are under Administration, then Preferences, in the site's workspace.[^s2] With both portal and site visibility off, site users see only themselves, unless a share or permission says otherwise.[^s1]

## Limits and gotchas

- **Rule allowance.** The tip sheet gives a default of 300 user sharing rules, including up to 50 criteria-based ones. It dates from January 2023, so confirm the figure in your org.[^s5]
- **Roleless users.** High-volume site users have no role, so user sharing rules can't include them. Manual shares can extend access to them.[^s5]
- **No Apex managed sharing.** Apex sharing reasons don't apply to user records, so code is limited to manual shares.[^s5][^s4]
- **UserShare access.** Since Summer '20, only standard users or users with Customize Application can reach the `UserShare` object.[^s4]
- **Site type matters.** LWR and Aura sites limit visibility to fellow members of the same site. Tabs + Visualforce sites apply no site filter, so someone in several sites can see names from all of them.[^s1]
- **Names leak through lookups.** Created By and similar fields can reveal names. The "Require permission to view record names in lookup fields" setting closes that gap.[^s2]
- **Reports leak too.** With a Private default and Standard Report Visibility on, viewers can see the names of users listed in standard reports.[^s5]
- **Profile override.** Adding View All Users to an external profile exposes every user in the org to that profile's site users.[^s1]

## When to use it (and when not)

Keep the external default Private, which Trailhead recommends for all objects, then open only what collaboration needs.[^s6] Portal User Visibility suits colleagues at one customer account; site visibility suits open communities where members are meant to find each other.[^s1] Leave the guest checkbox off unless the public really needs to see members. If people must be visible but some of their details must not, sharing is the wrong tool, because it works on whole records; hide the fields instead.

## Connections

User sharing is the **Salesforce sharing model** applied to people. It **depends on** **organization-wide defaults** for its baseline and on the **role hierarchy** for the access managers always keep.[^s5] **Sharing rules** and **manual sharing** widen access just as they do for other records, and they work even when site and portal visibility are off.[^s1] **Experience Cloud** is the main consumer, and **high-volume Experience Cloud users** are the special case that rules can't reach.[^s5] For anonymous visitors, pair the guest checkbox with a review of **guest user record access**, since guests' defaults are always Private and can't be changed.[^s6] It **contrasts with** **Enhanced Personal Information Management**, which hides chosen fields on a user record rather than the record itself. **User management** covers creating and maintaining the accounts that these settings expose.

## Sources
[^s1]: Salesforce Help, "Control Which Users Experience Cloud Site Users Can See". https://help.salesforce.com/s/articleView?language=en_US&id=platform.networks_user_sharing.htm&type=5 (accessed 2026-12-16)
[^s2]: Salesforce Help, "Control User Visibility in Your Experience Cloud Site". https://help.salesforce.com/s/articleView?id=platform.networks_community_user_visibility.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s3]: Salesforce Developers, "SharingSettings", Metadata API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_sharingsettings.htm (accessed 2026-12-16)
[^s4]: Salesforce Developers, "UserShare", Object Reference. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_usershare.htm (accessed 2026-12-16)
[^s5]: Salesforce, "User Sharing" tip sheet. https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_sharing_users_tipsheet.pdf (accessed 2026-12-16)
[^s6]: Trailhead, "Set External Organization-Wide Defaults". https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data/set_external_owd (accessed 2026-12-16)
