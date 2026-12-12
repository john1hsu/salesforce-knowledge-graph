---
id: kt:connected-apps-oauth-usage
type: Feature
title: Connected Apps OAuth Usage
aliases: [OAuth Usage page, Connected Apps OAuth Usage page, uninstalled connected app restrictions, connected app usage restrictions]
domain: identity
summary: >-
  The Setup page that lists every OAuth connected app users have connected to an org, with user counts, install status
  and denied attempts, and where admins install, block or unblock apps under the 2025 uninstalled-app restrictions.
release: "Winter '27"
status: current
broader: [kt:connected-apps, kt:integration-security]
related: [kt:api-access-control, kt:device-flow, kt:external-client-apps, kt:oauth-token-revocation-and-introspection, kt:username-password-flow]
relations:
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: mitigates, object: kt:account-takeover}
  - {predicate: dependsOn, object: kt:oauth-2-flows-in-salesforce}
sources:
  - id: s1
    title: "Prepare for Salesforce Connected App Usage Restrictions Change"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005132365&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "Manage Current OAuth Connected App Sessions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=connected_app_manage_current_sessions.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Error Accessing App After Uninstall: How to Assign the \"Approve Uninstalled Connected Apps\" Permission"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005388257&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "Salesforce Platform: Security Updates to the \"Use Any API Client\" Permission"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005228838&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "Get Ready: Changes to Connected App Usage Restrictions Coming This September"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2025/get-ready-for-changes-to-connected-app-usage-restrictions
    type: official-blog
    accessed: 2026-12-12
created: 2026-12-12
---

# Connected Apps OAuth Usage

**Connected Apps OAuth Usage** is a Setup page that inventories the OAuth connected apps people actually use against an org. It shows which apps are connected, how many users rely on each, and whether each app is installed. For apps that are not installed, it also records usage attempts that Salesforce denied for security reasons.[^s2][^s5] Since the connected app usage restrictions of September 2025, it has become the main console for deciding which third-party OAuth clients may keep working.[^s1][^s5]

## What the page shows

Each row is a connected app with a user count. Clicking the count opens a per-user view that shows when each person first connected, when they last used the app, and how many times they used it.[^s1][^s2] For an app that is not yet installed, the Action column offers an **Install** button.[^s1] Installing creates a local copy of the app in the org, so the admin can then manage its OAuth policies, such as which users are permitted.[^s2] Apps that authenticate with the username-password flow don't appear on the page, so it is not a complete inventory of API clients.[^s2]

## Actions

- **Install** brings an uninstalled app under org control. It needs Customize Application plus either Modify All Data or Manage Connected Apps.[^s1]
- **Block** ends every current user session for the app and prevents new sessions until an admin unblocks it.[^s1][^s5]
- **Unblock** reverses a block. Salesforce support points admins here when an app has been blocked org-wide.[^s3]
- **Revoke** on the per-user view ends one user's sessions, and Revoke All ends them for everyone.[^s2]

## The uninstalled-app restriction

Starting in early September 2025, Salesforce denies most attempts to use connected apps that aren't installed in the org.[^s5][^s3] The restriction is enabled automatically for all orgs and can't be turned off.[^s1] Installed apps are unaffected. For uninstalled apps, users who had already authorized the app could keep using it, but any new user is blocked.[^s1] Apps that use the OAuth 2.0 device flow got no such grandfathering, so they were blocked even for users who had authorized them earlier.[^s1][^s5]

The bypass is the **Approve Uninstalled Connected Apps** user permission. It was added automatically to the standard System Administrator profile but not to custom or cloned profiles.[^s1] Salesforce recommends reinstalling the app over granting the permission, and keeping the permission for highly trusted users such as system administrators.[^s3] It is available only to users with a full Salesforce license, not to Platform or Experience Cloud users.[^s3] From the week of December 8, 2025, in orgs that have API Access Control's allowlist option on, **Use Any API Client** no longer lets users self-authorize uninstalled apps. They now also need Approve Uninstalled Connected Apps. Sessions that were already active were not affected.[^s4]

## Gotchas

- Denied logins redirect with `error=invalid_client` and a message that the app must be installed in the org. With API Access Control on, a blocked app returns `OAUTH_APP_BLOCKED` instead.[^s1]
- The permission is not copied to cloned admin profiles, so integration users on custom profiles break silently until the app is installed.[^s1][^s3]
- Uninstalling removes the local copy and its policies, not the app itself, so users fall back under the uninstalled-app rules.[^s2]

## When to use it

Review the page before and after any integration change. Install every legitimate app that appears, set its Permitted Users policy to admin-approved users, and block apps nobody recognizes.[^s5][^s1] For new integrations, Salesforce steers developers away from mechanisms that depend on Use Any API Client, such as SOAP API login(), which is scheduled to retire in Summer '27.[^s4]

## Connections

The page is the operational view of **connected apps** and a core control in **integration security**.[^s2][^s1] It is the allowlisting surface that **API Access Control** builds on, and it interacts with the **device flow**, which lost its grandfathering under the 2025 restriction.[^s1][^s4] Access to installed apps is **configured via** **permission sets**, which is also how admins grant Approve Uninstalled Connected Apps.[^s3] Blocking and installation **mitigate** **account takeover** through consent phishing with rogue OAuth clients.[^s5] The page **depends on** the **OAuth 2.0 flows** that apps use to connect. It complements **token revocation**, offering admin-side Revoke and Block, and leaves out **username-password flow** apps.[^s2] Salesforce points new integrations toward **external client apps**, its successor to connected apps.[^s4]

## Sources
[^s1]: Salesforce Help, "Prepare for Salesforce Connected App Usage Restrictions Change". https://help.salesforce.com/s/articleView?id=005132365&language=en_US&type=1 (accessed 2026-12-12)
[^s2]: Salesforce Help, "Manage Current OAuth Connected App Sessions". https://help.salesforce.com/s/articleView?id=connected_app_manage_current_sessions.htm&language=en_US&type=5 (accessed 2026-12-12)
[^s3]: Salesforce Help, "Error Accessing App After Uninstall: How to Assign the 'Approve Uninstalled Connected Apps' Permission". https://help.salesforce.com/s/articleView?id=005388257&language=en_US&type=1 (accessed 2026-12-12)
[^s4]: Salesforce Help, "Salesforce Platform: Security Updates to the 'Use Any API Client' Permission". https://help.salesforce.com/s/articleView?id=005228838&language=en_US&type=1 (accessed 2026-12-12)
[^s5]: Salesforce Admins Blog, "Get Ready: Changes to Connected App Usage Restrictions Coming This September". https://admin.salesforce.com/blog/2025/get-ready-for-changes-to-connected-app-usage-restrictions (accessed 2026-12-12)
