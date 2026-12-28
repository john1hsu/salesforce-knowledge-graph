---
id: kt:use-any-api-client-permission
type: SecurityControl
title: Use Any API Client Permission
aliases: [Use Any API Client, Use Any API Client user permission, PermissionsUseAnyApiClient]
domain: integration
summary: >-
  A Salesforce user permission that lets its holder reach Salesforce APIs through any client, bypassing the
  API Access Control allowlist of connected apps. Since the week of December 8, 2025 it no longer lets holders
  self-authorize uninstalled connected apps in allowlisting orgs; that also needs Approve Uninstalled Connected Apps.
release: "Winter '27"
status: current
broader: [kt:integration-security, kt:api-access-control]
related: [kt:use-any-api-auth-permission, kt:connected-apps-oauth-usage, kt:external-client-apps, kt:api-enabled-permission, kt:device-flow, kt:developer-console]
relations:
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: configuredVia, object: kt:profiles}
  - {predicate: contrastsWith, object: kt:use-any-api-auth-permission}
  - {predicate: dependsOn, object: kt:connected-apps}
sources:
  - id: s1
    title: "Salesforce Platform: Security Updates to the \"Use Any API Client\" Permission"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005228838&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Salesforce Platform: Developer Console Access with API Access Control Enabled"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005132451&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "Get Ready: Changes to Connected App Usage Restrictions Coming This September"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2025/get-ready-for-changes-to-connected-app-usage-restrictions
    type: official-blog
    accessed: 2026-12-28
  - id: s4
    title: "Manage API Access for Connected Apps Effectively (Superbadge: User Authentication Settings)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/superbadges/superbadge-user-authentication-settings/superbadge-user-authentication-settings_api
    type: official-learning
    accessed: 2026-12-28
  - id: s5
    title: "Security and the API (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-concepts-security.html
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# Use Any API Client Permission

**Use Any API Client** is a Salesforce user permission that gives its holder unrestricted access to Salesforce APIs, whatever client they connect with.[^s1] It matters most in orgs that use **API Access Control**, where API calls are only allowed through connected apps an admin has allowlisted. A holder of Use Any API Client skips that allowlist.[^s1][^s3] It does not replace the basic API gate: a user still needs the **API Enabled** permission to use the API at all.[^s5]

## How it works

API Access Control is not on by default. An admin asks Salesforce Support to turn it on, then limits API access to allowlisted connected apps whose users the admin approves.[^s4] If the org never asked Support for it, those settings don't show in Setup, and the permission's changes need no action.[^s1] Admins grant Use Any API Client through a profile or a permission set, like other user permissions.[^s1]

The Salesforce Admins blog calls it a broad permission that covers both uninstalled and blocked apps. It says to grant it sparingly, to admins, developers and others who manage connected apps.[^s3]

## What changed in December 2025

In September 2025 Salesforce restricted the use of uninstalled connected apps. It added a narrower permission, **Approve Uninstalled Connected Apps**, for trusted users who must try an app before it is installed.[^s3][^s1] Starting the week of December 8, 2025, Salesforce closed a gap: in orgs where API Access Control limits admin-approved users to allowlisted apps, Use Any API Client no longer lets a user self-authorize an uninstalled connected app.[^s1] The aim is to stop phishing attacks that trick users into authorizing malicious apps.[^s1]

The resulting rules for self-authorizing an uninstalled app, with API Access Control on, are:[^s1]

- Use Any API Client only: blocked (new behavior).[^s1]
- Approve Uninstalled Connected Apps only, or both permissions: allowed.[^s1]
- Neither permission: blocked.[^s1]

The change blocks new authorization requests only; sessions that were already active keep working.[^s1] The permission's other effect, unrestricted API access, is unchanged.[^s1]

## Limits and gotchas

- **Session-based permission sets don't work for it.** If the permission comes only from a session-based permission set, it isn't active when the session starts, so the Developer Console fails with an invalid-session error. Grant it through a regular permission set or the profile.[^s2]
- **Integration users can keep it.** Salesforce says API-only and integration users don't need to lose it, and the default permission sets used by the Platform Integration User are not affected.[^s1]
- **Don't build on it.** Salesforce advises against new designs that depend on this permission, such as integrations that call SOAP API `login()`, which is set to retire in Summer '27.[^s1]
- **Audit it with SOQL.** Query `PermissionSetAssignment`, `Profile` or `PermissionSet` where `PermissionsUseAnyApiClient = true` to find who holds it.[^s1]

## When to use it vs. alternatives

The preferred path is to install and allowlist the connected apps or **external client apps** an integration needs, then approve users for them; that removes the need for this permission.[^s1] Keep Use Any API Client for a few trusted admins. When an admin only needs to self-authorize a third-party app in order to install it, Approve Uninstalled Connected Apps is the narrower choice, though it is still a bypass for highly trusted users only.[^s1][^s3]

## Connections

The permission is part of **integration security** and sits under **API Access Control**, whose allowlist it bypasses.[^s1] It is **configured via** **permission sets** and **profiles**.[^s1][^s2] It **depends on** the **connected apps** model and is closely tied to **connected app OAuth usage** restrictions and to the **device flow**, which lost access through uninstalled apps in September 2025.[^s3] It **contrasts with** the similarly named **Use Any API Auth** permission, which gates SOAP `login()` rather than client allowlisting.[^s1] It is related to **API Enabled**, the basic gate for any API use,[^s5] to **external client apps**, the recommended route for new integrations,[^s1] and to the **Developer Console**, which breaks if the permission is granted the wrong way.[^s2]

## Sources

[^s1]: Salesforce Help, "Salesforce Platform: Security Updates to the 'Use Any API Client' Permission". https://help.salesforce.com/s/articleView?id=005228838&language=en_US&type=1 (accessed 2026-12-28)
[^s2]: Salesforce Help, "Salesforce Platform: Developer Console Access with API Access Control Enabled". https://help.salesforce.com/s/articleView?id=005132451&language=en_US&type=1 (accessed 2026-12-28)
[^s3]: Salesforce Admins Blog, "Get Ready: Changes to Connected App Usage Restrictions Coming This September" (2025). https://admin.salesforce.com/blog/2025/get-ready-for-changes-to-connected-app-usage-restrictions (accessed 2026-12-28)
[^s4]: Trailhead, "Manage API Access for Connected Apps Effectively". https://trailhead.salesforce.com/content/learn/superbadges/superbadge-user-authentication-settings/superbadge-user-authentication-settings_api (accessed 2026-12-28)
[^s5]: Salesforce Developers, "Security and the API". https://developer.salesforce.com/docs/platform/api/guide/sforce-api-concepts-security.html (accessed 2026-12-28)
