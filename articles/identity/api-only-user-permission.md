---
id: kt:api-only-user-permission
type: SecurityControl
title: API Only User Permission
aliases: [API Only User, API-only users, API only access, API-only user permission]
domain: identity
summary: >-
  A system permission that confines a Salesforce user to the APIs: the user can call REST, SOAP or Bulk API
  but cannot log in through the user interface. It is the defining trait of integration users, and it is
  locked on in the Minimum Access – API Only Integrations profile.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity, kt:integration-security]
related: [kt:security-token, kt:client-credentials-flow, kt:frontdoor-jsp-session-bridging, kt:user-management]
relations:
  - {predicate: dependsOn, object: kt:api-enabled-permission}
  - {predicate: configuredVia, object: kt:profiles}
  - {predicate: requiresLicense, object: kt:salesforce-integration-user-license}
  - {predicate: dependsOn, object: kt:permission-set-licenses}
sources:
  - id: s1
    title: "Security and the API (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_concepts_security.htm
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Best Practices for Configuring Your Integration User"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2023/best-practices-for-configuring-your-integration-user
    type: official-blog
    accessed: 2026-12-14
  - id: s3
    title: "Invoke REST APIs with the Salesforce Integration User and OAuth Client Credentials"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/02/invoke-rest-apis-with-the-salesforce-integration-user-and-oauth-client-credentials
    type: official-blog
    accessed: 2026-12-14
  - id: s4
    title: "Supported Editions and Required Permissions (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-compatible-editions.html
    type: official-docs
    accessed: 2026-12-14
  - id: s5
    title: "3 Reasons Why Every Company Needs a Dedicated Salesforce Integration User"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2020/3-reasons-why-every-company-needs-a-dedicated-salesforce-integration-user
    type: official-blog
    accessed: 2026-12-14
created: 2026-12-14
---

# API Only User Permission

**API Only User** is a system permission that turns a Salesforce account into a machine account. A user who holds it can reach the org only through the REST, SOAP or Bulk APIs; the browser login is closed to them.[^s2] Salesforce's guidance treats it as the hallmark of a system-to-system integration user, the account an ETL tool, middleware platform or partner app uses to read and write data.[^s3][^s5]

## How it works

API Only User narrows access rather than granting it. To make any API call, a user also needs the **API Enabled** permission, and the org itself must have API access.[^s4] API access is on by default in Enterprise, Performance, Unlimited and Developer Edition orgs, and Professional Edition can buy it as an add-on. An org without it answers calls with `API_DISABLED_FOR_ORG`.[^s4] Once a call is accepted, the client can only query or change the objects and fields that the logged-in user can already see, so the user's profile and permission sets still set the data boundary.[^s1]

The permission can be set on any profile or permission set, but Salesforce builds it into the **Salesforce Integration** user license. That license comes with the **Minimum Access – API Only Integrations** profile. On that profile, API Enabled and API Only User are both on and cannot be turned off, and the profile grants no object access.[^s2][^s3] Salesforce says the profile both enables API access and restricts the user to it.[^s3] Access is then added with permission sets built on the **Salesforce API Integration** permission set license. That license makes System Administrator-level user and object permissions available to the integration user, but each one is granted only when a permission set assigns it.[^s2][^s3]

Enterprise, Unlimited and Performance Edition orgs receive five Salesforce Integration licenses at no extra cost, and the admin blog says Developer Edition orgs receive one.[^s2] In Spring '24 the Minimum Access – API Only Integrations profile replaced the older API Only Systems Integrations profile in new orgs; existing orgs keep the old one.[^s2]

## Limits and gotchas

- **No UI login.** The account works only over the APIs. Verifying the user shows an "Access Restricted for API Only Users" notice.[^s2]
- **Security token resets.** If an admin resets the password of an API-only user, Salesforce sends no new security token. The workaround is to move the user briefly to a profile without the permission, reset the token, then move them back.[^s1]
- **Login checks still apply.** API logins pass through profile login hours, then MFA, then profile or trusted IP ranges. If MFA for API logins is set, a TOTP code replaces the security token.[^s1]
- **Not every integration fits the license.** Some products don't support the Salesforce Integration license, and some managed-package permission sets can't be assigned to its users.[^s2]

## When to use it (and when not)

Give every system-to-system integration its own user with API Only User, rather than borrowing a person's login or a System Administrator account.[^s2] A full admin account used by an integration could create users, delete records, reset passwords or log in as anyone if its credentials leak.[^s5] A dedicated user also keeps the integration running when an employee changes a password or leaves, and lets reports separate automated changes from human ones.[^s5]

Salesforce recommends keeping the profile minimal (defaults, layouts, login hours, IP ranges) and putting data access in permission sets or permission set groups, with login IP ranges set to the vendor's published ranges.[^s2] Pair the user with the **OAuth 2.0 client credentials flow**: the connected app names the API-only user as its run-as user, and each integration gets its own connected app, user and permission set, so rotating one secret affects only one integration.[^s3]

Don't apply the permission to people who sometimes use the UI. They would lose browser access entirely.[^s2]

## Connections

API Only User is a control within **Salesforce Identity**, and it puts into practice the dedicated, least-privilege user that **integration security** calls for.[^s2] It **depends on** the API Enabled permission and the org's API entitlement.[^s4] It is set in **profiles**, and it is fixed on in the profile that comes with the **Salesforce Integration user license**, whose access grows through **permission set licenses**.[^s2][^s3] It changes how the **security token** is reset, and it is usually paired with the **client credentials flow** for authentication.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "Security and the API (SOAP API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_concepts_security.htm (accessed 2026-12-14)
[^s2]: Salesforce Admins, "Best Practices for Configuring Your Integration User". https://admin.salesforce.com/blog/2023/best-practices-for-configuring-your-integration-user (accessed 2026-12-14)
[^s3]: Salesforce Developers Blog, "Invoke REST APIs with the Salesforce Integration User and OAuth Client Credentials". https://developer.salesforce.com/blogs/2024/02/invoke-rest-apis-with-the-salesforce-integration-user-and-oauth-client-credentials (accessed 2026-12-14)
[^s4]: Salesforce Developers, "Supported Editions and Required Permissions (REST API Developer Guide)". https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-compatible-editions.html (accessed 2026-12-14)
[^s5]: Salesforce Admins, "3 Reasons Why Every Company Needs a Dedicated Salesforce Integration User". https://admin.salesforce.com/blog/2020/3-reasons-why-every-company-needs-a-dedicated-salesforce-integration-user (accessed 2026-12-14)
