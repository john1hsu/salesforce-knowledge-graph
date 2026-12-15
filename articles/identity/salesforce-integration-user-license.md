---
id: kt:salesforce-integration-user-license
type: Product
title: Salesforce Integration User License
aliases: [Salesforce Integration license, Integration user license, API-only integration user license, Salesforce API Integration permission set license]
domain: identity
summary: >-
  The Salesforce user license for system-to-system accounts. It limits the user to API access through a
  minimum-access profile, and data access is added with the Salesforce API Integration permission set license.
release: "Winter '27"
status: current
broader: [kt:user-licenses, kt:salesforce-identity]
related: [kt:integration-security, kt:principle-of-least-privilege, kt:external-client-apps, kt:marketing-cloud-connect, kt:health-cloud, kt:backup-and-recover]
relations:
  - {predicate: enables, object: kt:api-only-user-permission}
  - {predicate: enables, object: kt:client-credentials-flow}
  - {predicate: dependsOn, object: kt:permission-set-licenses}
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: contrastsWith, object: kt:identity-only-license}
sources:
  - id: s1
    title: "Give Integration Users API Only Access"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.integration_user.htm&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Best Practices for Configuring Your Integration User"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2023/best-practices-for-configuring-your-integration-user
    type: official-blog
    accessed: 2026-12-15
  - id: s3
    title: "Invoke REST APIs with the Salesforce Integration User and OAuth Client Credentials"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/02/invoke-rest-apis-with-the-salesforce-integration-user-and-oauth-client-credentials
    type: official-blog
    accessed: 2026-12-15
  - id: s4
    title: "Health Cloud: Cannot Assign Health Cloud Starter or Provider Relationship Management Permission Set License to Salesforce Integration License Users"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005385054&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Can Salesforce Integration User License Be Used with Marketing Cloud Connect?"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000395036&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Salesforce Integration User License (API Only)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.platform_o_integration_user_api.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s7
    title: "Platform Integration User"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.security_platform_integration_user.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# Salesforce Integration User License

The **Salesforce Integration** user license is the seat type for machine accounts: an ETL job, a middleware platform or a partner app that talks to Salesforce only through its APIs. Salesforce recommends one dedicated user per integration, so that each one holds only the access it needs, its activity can be traced, and a compromise is contained.[^s1] The license gives that user a home without consuming a full CRM seat.

## How it works

Access is assembled from three layers:

1. **The user license.** Assigning it makes one profile and one permission set license available to the user.[^s1]
2. **The profile.** *Minimum Access - API Only Integrations* enables API access and confines the user to it. That restriction cannot be switched off.[^s1]
3. **The permission set license.** *Salesforce API Integration* covers many of the user and object permissions found on the System Administrator profile.[^s1] It only makes them available: nothing is granted until a permission set built on it is assigned to the user.[^s3]

To set one up, create the user with the license and profile, then assign the Salesforce API Integration permission set license. Next, create a permission set whose License is Salesforce API Integration, grant the object permissions the integration needs, and assign it. Finally, test the access with Data Loader or an OAuth connection.[^s4]

For authentication, REST-based integrations use an external client app with an OAuth 2.0 flow, while Salesforce Help directs SOAP-based ones to the SOAP `login()` call.[^s1] With the client credentials flow, the integration user is named as the app's run-as user, and everything the client does runs as that user.[^s3]

## Availability

The license is offered in Enterprise, Unlimited, Performance and Developer Editions.[^s1] Enterprise, Unlimited and Performance orgs are provisioned with five, and Developer Edition with one.[^s2] More can be bought through a Salesforce account executive.[^s1] The Company Information page in Setup shows the licenses your org holds.[^s2]

## Limits and gotchas

- **Industry clouds are out of scope.** The license doesn't support Industry Cloud permission set licenses such as Health Cloud Starter, or the Manage Health Cloud permission. Salesforce calls this a hard platform constraint, and stricter validation in Spring '26 blocks the assignment consistently.[^s4]
- **Marketing Cloud Connect needs a full license.** Its Salesforce System User needs permissions to work with the UI, so Salesforce recommends a Salesforce license with the System Administrator profile instead.[^s5]
- **Backup tools can miss data.** Salesforce says the license has insufficient privileges to be the Authenticated User for Backup & Recover, Archive and Seeding. Its list of missing or unsupported objects, dated February 2024, includes EmailTemplate and OrgWideEmailAddress.[^s6]
- **Two profile names exist.** Older orgs may still have the deprecated *Salesforce API Only System Integrations* profile, which newly provisioned orgs don't get.[^s1] The older profile had a known problem with create, read, update and delete access on custom objects.[^s3]
- **Cloning the older profile doesn't open the UI.** API-only restrictions from the license and that profile persist on its clones.[^s1]
- **It is not the Platform Integration User.** That one is an internal account built into every org that admins can't create, edit or log in as. An integration user is created and managed by an admin.[^s7]

## When to use it (and when not)

Use it by default for server-to-server work on standard CRM objects, the case Salesforce designed it for.[^s4] Check with the vendor first, because not every packaged integration works with the license.[^s2] Keep the profile bare, restrict login IP ranges to the provider's published addresses, and put all data access in permission sets or permission set groups.[^s2]

Choose a full Salesforce license when the integration needs Health Cloud objects or any UI step. That uses up a paid seat, and the API-only restriction no longer comes built in. Salesforce suggests login hours, login IP ranges or a permission set without UI access to compensate.[^s4][^s5]

## Connections

This is one of the **user licenses** a Salesforce user can hold, and it supports **Salesforce Identity** by giving machine accounts their own identity.[^s7] It **enables** the **API Only User permission**, which its profile locks on, and it supplies a suitable run-as user for the **client credentials flow**.[^s1][^s3] It **depends on** a **permission set license** for any meaningful data access, **configured via** **permission sets**.[^s3] The pattern puts **least privilege** and **integration security** into practice.[^s1] **Marketing Cloud Connect**, **Health Cloud** and **Backup & Recover** are linked because each documents a case the license doesn't cover.[^s4][^s5][^s6] It contrasts with the **Identity Only license**: that one serves people who sign in, while this one serves software that never sees the UI.[^s1]

## Sources

[^s1]: Salesforce Help, "Give Integration Users API Only Access". https://help.salesforce.com/s/articleView?language=en_US&id=platform.integration_user.htm&type=5 (accessed 2026-12-15)
[^s2]: Salesforce Admins, "Best Practices for Configuring Your Integration User". https://admin.salesforce.com/blog/2023/best-practices-for-configuring-your-integration-user (accessed 2026-12-15)
[^s3]: Salesforce Developers Blog, "Invoke REST APIs with the Salesforce Integration User and OAuth Client Credentials". https://developer.salesforce.com/blogs/2024/02/invoke-rest-apis-with-the-salesforce-integration-user-and-oauth-client-credentials (accessed 2026-12-15)
[^s4]: Salesforce Help, "Health Cloud: Cannot Assign Health Cloud Starter or Provider Relationship Management Permission Set License to Salesforce Integration License Users". https://help.salesforce.com/s/articleView?id=005385054&language=en_US&type=1 (accessed 2026-12-15)
[^s5]: Salesforce Help, "Can Salesforce Integration User License Be Used with Marketing Cloud Connect?". https://help.salesforce.com/s/articleView?id=000395036&language=en_US&type=1 (accessed 2026-12-15)
[^s6]: Salesforce Help, "Salesforce Integration User License (API Only)". https://help.salesforce.com/s/articleView?id=platform.platform_o_integration_user_api.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s7]: Salesforce Help, "Platform Integration User". https://help.salesforce.com/s/articleView?id=sf.security_platform_integration_user.htm&amp=&type=5 (accessed 2026-12-15)
