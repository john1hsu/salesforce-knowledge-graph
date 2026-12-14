---
id: kt:api-enabled-permission
type: SecurityControl
title: API Enabled Permission
aliases: [API Enabled, PermissionsApiEnabled, API Enabled user permission]
domain: identity
summary: >-
  The Salesforce user permission that lets a user call the platform's APIs at all. It works only in an org
  that has API access, and it opens no data by itself: every call is still limited to what the user's
  profile and permission sets allow.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity, kt:integration-security]
related: [kt:api-only-user-permission, kt:salesforce-apis, kt:security-token, kt:api-access-control, kt:experience-cloud-identity]
relations:
  - {predicate: configuredVia, object: kt:profiles}
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: dependsOn, object: kt:salesforce-editions}
  - {predicate: dependsOn, object: kt:multi-factor-authentication}
sources:
  - id: s1
    title: "Supported Editions and Required Permissions (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-compatible-editions.html
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Security and the API (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_concepts_security.htm
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "API Access in Group and Professional Editions (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/dev-packages-api-access.html
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "Add Permissions to a Profile (Mobile SDK Development Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/communities-tutorial-profile.html
    type: official-docs
    accessed: 2026-12-14
  - id: s5
    title: "Profile (Salesforce Field Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.256.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_Profile.htm
    type: official-docs
    accessed: 2026-12-14
  - id: s6
    title: "Best Practices for Configuring Your Integration User"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2023/best-practices-for-configuring-your-integration-user
    type: official-blog
    accessed: 2026-12-14
created: 2026-12-14
---

# API Enabled Permission

**API Enabled** is the user permission that admits a Salesforce user to the APIs. Without it, a user cannot issue API calls or receive their results, whatever else their profile grants.[^s2] It is the gate for any client that logs in as a user and talks to the org programmatically: middleware, data loaders, mobile apps and command-line tools all rely on it.[^s1][^s2]

## How it works

Two switches must both be on. The **org** must have API access, and the **user** must hold API Enabled through their profile or a permission set.[^s1][^s2] API access comes by default with Enterprise, Performance, Unlimited and Developer Edition orgs. Professional Edition can buy it as an add-on. A call to an org without API access fails with `API_DISABLED_FOR_ORG`.[^s1] Salesforce notes that the user permission is already on in some profiles, including many in Developer Edition orgs.[^s1]

Admins set the permission under Setup, in Profiles or Permission Sets.[^s2] In the metadata model it is the boolean Profile field `PermissionsApiEnabled`, labelled "API Enabled"; its neighbour `PermissionsApiUserOnly` is the separate API Only User permission.[^s5]

API Enabled grants entry, not data. A client app can query or update only the objects and fields the logged-in user could already reach, so object, field and record access still come from the user's profile and permission sets.[^s2] API logins also go through the usual identity checks. A user with the Multi-Factor Authentication for API Logins permission supplies a TOTP code; otherwise a password login appends the user's security token.[^s2]

## Limits and gotchas

- **Not the same as API Only User.** API Enabled adds API access on top of the UI; API Only User removes the UI. The Salesforce Integration license fixes both permissions on, and admins cannot edit them.[^s6]
- **Group and Professional Edition partner apps.** These editions don't normally support the API. An app that passed security review can get REST access by connected-app allowlisting, or SOAP access with an API token (client ID). Bulk API 2.0 stays unavailable there.[^s3]
- **Experience Cloud users need it too.** A Mobile SDK app for an Experience Cloud site uses a profile based on Customer Community User with API Enabled and Enable Chatter selected, or a permission set with both.[^s4]
- **Restricted packages.** A managed package set to restricted API access overrides certain user permissions, such as Author Apex and Manage Users, for calls made through it.[^s2]

## When to use it (and when not)

Grant API Enabled only to people and accounts that actually call the APIs. For a system-to-system integration, Salesforce recommends a dedicated user on the Salesforce Integration license, where API Enabled comes paired with API Only User and object access is added through permission sets.[^s6] Delivering the permission through a permission set, rather than a broad profile, keeps it narrow and easy to audit.[^s2][^s6] For a person who uses both the UI and tools such as a data loader, API Enabled alone is the right choice, since API Only User would lock them out of the browser.[^s6]

## Connections

API Enabled is a basic control in **Salesforce Identity** and the first step in **integration security**: a user without it has no API access at all.[^s2] It is **configured via** **profiles** and **permission sets**.[^s2][^s5] It **depends on** the org's edition, because the permission does nothing in an org without API access.[^s1] It also **depends on** the login controls that apply to API sessions, **multi-factor authentication** for API logins or the **security token**.[^s2] **API Only User** builds on it to make machine accounts.[^s6] Across the **Salesforce APIs**, which APIs a user can reach still depends on the edition, as the Group and Professional Edition rules show; **API access control** is a separate, org-level setting that works alongside the permission.[^s1][^s3] **Experience Cloud** users who reach the org from mobile apps need it as well.[^s4]

## Sources

[^s1]: Salesforce Developers, "Supported Editions and Required Permissions (REST API Developer Guide)". https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-compatible-editions.html (accessed 2026-12-14)
[^s2]: Salesforce Developers, "Security and the API (SOAP API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_concepts_security.htm (accessed 2026-12-14)
[^s3]: Salesforce Developers, "API Access in Group and Professional Editions (ISVforce Guide)". https://developer.salesforce.com/docs/platform/isvforce/guide/dev-packages-api-access.html (accessed 2026-12-14)
[^s4]: Salesforce Developers, "Add Permissions to a Profile (Mobile SDK Development Guide)". https://developer.salesforce.com/docs/platform/mobile-sdk/guide/communities-tutorial-profile.html (accessed 2026-12-14)
[^s5]: Salesforce Developers, "Profile (Salesforce Field Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.256.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_Profile.htm (accessed 2026-12-14)
[^s6]: Salesforce Admins, "Best Practices for Configuring Your Integration User". https://admin.salesforce.com/blog/2023/best-practices-for-configuring-your-integration-user (accessed 2026-12-14)
