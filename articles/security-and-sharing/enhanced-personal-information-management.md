---
id: kt:enhanced-personal-information-management
type: SecurityControl
title: Enhanced Personal Information Management
aliases: [EPIM, PersonalInfo_EPIM, Guest_PersonalInfo_EPIM, Independent Guest Field Masking, Hide Personal Information, View Concealed Field Data]
domain: security-and-sharing
summary: >-
  The User Management setting that conceals personal information fields on user records from other external
  users of Experience Cloud and other public sites, with the hidden fields chosen through the PersonalInfo_EPIM
  field set and, for guests, a separate Guest_PersonalInfo_EPIM field set.
release: "Winter '27"
status: current
broader: [kt:experience-cloud, kt:information-security]
related: [kt:guest-user-record-access, kt:data-classification, kt:view-all-data-and-modify-all-data, kt:setup-audit-trail, kt:user-management]
relations:
  - {predicate: configuredVia, object: kt:field-sets}
  - {predicate: dependsOn, object: kt:experience-cloud}
  - {predicate: contrastsWith, object: kt:field-level-security}
  - {predicate: contrastsWith, object: kt:organization-wide-defaults}
  - {predicate: mitigates, object: kt:data-breach-risk}
sources:
  - id: s1
    title: "Manage Personal User Information Visibility for External Users"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.users_manage_personal_info_visibility.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Personal User Information Considerations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.users_personal_info_considerations.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Personal User Information Policies and Timelines"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.users_personal_info_timeline.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Conceal Personal Information Fields from Guest Users (Release Update)"
    publisher: Salesforce Release Notes
    url: https://help.salesforce.com/s/articleView?id=release-notes.rn_experiences_conceal_pii_guests.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "UserManagementSettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_usermanagementsettings.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Comply with a User's Personal Information Visibility Settings (Experience Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.250.0.communities_dev.meta/communities_dev/communities_dev_pii_settings.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s7
    title: "User Sharing and Visibility"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=security_sharing_users.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# Enhanced Personal Information Management

Enhanced Personal Information Management (EPIM) hides personal information fields on **user records** from external users. When a customer, partner or guest searches for or opens another person's user record on a site, the protected fields are concealed.[^s1] It applies to Aura, LWR and Visualforce sites in Enterprise, Performance, Unlimited and Developer editions.[^s1]

## How it works

The fields to hide are listed in a field set on the User object named `PersonalInfo_EPIM`. Adding a field conceals it; removing a field exposes it to external users again.[^s1][^s3] What each audience sees differs:

- **Authenticated external users** can't see other users' protected fields, but can still view and update their own.[^s1]
- **Guest users** can't view or update protected fields at all, even on their own record.[^s1]
- **Internal users with broad access** (View All Users, View All Data or Modify All Data) can't see fields classified as personal information unless they also hold the **View Concealed Field Data** permission.[^s2] This rule dates from Summer '22, when that permission replaced View User Records with PII.[^s3]

Any standard or custom user field can be protected, except system fields, formula fields, Default Currency ISO Code and Information Currency.[^s2]

Orgs that enabled EPIM before Spring '22 may instead mark fields through the Compliance Categorization attribute. That older route handles only the compound fields that Object Manager shows, while field sets can also hold components such as City.[^s1][^s2]

## Separate masking for guests

Winter '27 adds **Independent Guest Field Masking**. With it on, a second field set, `Guest_PersonalInfo_EPIM`, decides what guests can't see, and `PersonalInfo_EPIM` keeps governing portal users. With it off, `PersonalInfo_EPIM` covers both.[^s4][^s5] The aim is to let admins hide more from anonymous visitors without changing what signed-in customers and partners see.[^s4]

The change arrives as a release update, "Conceal Personal Information Fields from Guest Users", which Salesforce plans to enforce in Spring '27. Until then, admins can test and activate it from Release Updates in Setup.[^s4] In the Metadata API, the matching `UserManagementSettings` field appears from version 68.0 and needs both EPIM and Digital Experiences enabled.[^s5]

## History

- **Hide Personal Information**, the predecessor, protected a fixed list of 10 user fields, including Username, Alias, Title and Employee Number.[^s3][^s5]
- **Winter '22** introduced EPIM: on by default in new orgs, opt-in for existing ones.[^s3]
- **Spring '22** moved configuration to the field set, which then blocked 30 fields by default, and added support for nicknames.[^s3]
- **Spring '23** enforced EPIM in all orgs, after a postponement from Winter '23, and retired Hide Personal Information.[^s3]

Salesforce Help now states that EPIM can't be disabled, and that it turns on automatically with Digital Experiences.[^s1] The Metadata API still documents it as a true/false setting, so don't read that field as a supported way to switch it off.[^s1][^s5]

## Limits and gotchas

- **Apex ignores it.** The setting isn't enforced in Apex, even with `WITH USER_MODE`, `WITH SECURITY_ENFORCED` or `stripInaccessible`.[^s2] Code that returns user records to a site must clear the fields itself; Salesforce's sample checks `Auth.CommunitiesUtil.isInternalUser()` and blanks them for other people's records.[^s6]
- **System-mode automation ignores it too.** Conversely, flows or workflows that send email as an external user can fail when a template merges fields from another user's record.[^s2]
- **Report subscriptions can leak.** A subscription that runs as an internal user can show protected user fields to external recipients.[^s2]
- **Integrations can break.** One that authenticates as an external user may hit errors when it syncs personal information.[^s2]
- **Addresses are all or nothing on profile pages.** If any address field is protected, the whole address is hidden.[^s2]
- **Keep the name fields in the set.** Salesforce warns against removing Name, First Name or Last Name. With nickname display on and names protected, the nickname shows instead.[^s3]
- **Auditing is coarse.** Setup Audit Trail records that the field set was updated, not which field changed. Under Compliance Categorization each change is logged.[^s2]

## When to use it (and when not)

Because EPIM is always on for orgs with Digital Experiences, the real decision is which fields belong in each field set.[^s1] Protect custom user fields that hold personal data, and leave out fields that don't, as Salesforce advises.[^s2] Review the guest field set before Spring '27 enforcement.[^s4]

EPIM is documented for user records only. For personal data on contacts, accounts or custom objects, rely on object, record and field permissions instead.[^s1][^s2]

## Connections

EPIM is a privacy layer for `kt:experience-cloud` and is **configured via** `kt:field-sets`; older orgs rely on the compliance values described in `kt:data-classification`.[^s1][^s2] It **contrasts with** `kt:field-level-security`, because it distinguishes your own record from someone else's and Apex security features don't apply it.[^s1][^s2] It also **contrasts with** `kt:organization-wide-defaults`, which decide whether a user record is visible at all, while EPIM blanks fields on a record that is visible.[^s2][^s7] It complements `kt:guest-user-record-access` by limiting which user fields anonymous visitors see.[^s4] The permissions in `kt:view-all-data-and-modify-all-data` don't override it, and `kt:setup-audit-trail` logs its changes.[^s2] Used well, it **mitigates** `kt:data-breach-risk` from member details exposed on public sites.[^s1]

## Sources

[^s1]: Salesforce Help, "Manage Personal User Information Visibility for External Users". https://help.salesforce.com/s/articleView?id=platform.users_manage_personal_info_visibility.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s2]: Salesforce Help, "Personal User Information Considerations". https://help.salesforce.com/s/articleView?id=sf.users_personal_info_considerations.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s3]: Salesforce Help, "Personal User Information Policies and Timelines". https://help.salesforce.com/s/articleView?id=sf.users_personal_info_timeline.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s4]: Salesforce Release Notes, "Conceal Personal Information Fields from Guest Users (Release Update)". https://help.salesforce.com/s/articleView?id=release-notes.rn_experiences_conceal_pii_guests.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s5]: Salesforce Developers, "UserManagementSettings (Metadata API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_usermanagementsettings.htm (accessed 2026-12-15)
[^s6]: Salesforce Developers, "Comply with a User's Personal Information Visibility Settings (Experience Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.250.0.communities_dev.meta/communities_dev/communities_dev_pii_settings.htm (accessed 2026-12-15)
[^s7]: Salesforce Help, "User Sharing and Visibility". https://help.salesforce.com/s/articleView?id=security_sharing_users.htm&language=en_US&type=5 (accessed 2026-12-15)
