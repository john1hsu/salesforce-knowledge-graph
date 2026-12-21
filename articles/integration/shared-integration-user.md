---
id: kt:shared-integration-user
type: AntiPattern
title: Shared Integration User
aliases: [shared API user, one integration user for all integrations, shared service account anti-pattern, reusing an admin user for integrations]
domain: integration
summary: >-
  The anti-pattern of letting several external systems, or a vendor tool and a human, sign in to Salesforce as the
  same user. It forces that user to hold the union of every integration's access, blurs the audit trail, and lets one
  password change or compromise break or expose every connected system; Salesforce recommends one dedicated,
  least-privilege integration user per integration.
release: "Winter '27"
status: current
broader: [kt:integration-security]
related: [kt:salesforce-integration-user-license, kt:principle-of-least-privilege, kt:client-credentials-flow, kt:login-ip-ranges-and-trusted-ip-ranges, kt:permission-set-groups, kt:view-all-and-modify-all-permissions]
relations:
  - {predicate: contrastsWith, object: kt:salesforce-integration-user-license}
  - {predicate: dependsOn, object: kt:connected-apps}
sources:
  - id: s1
    title: "Best Practices for Configuring Your Integration User"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2023/best-practices-for-configuring-your-integration-user
    type: official-blog
    accessed: 2026-12-21
  - id: s2
    title: "Invoke REST APIs with the Salesforce Integration User and OAuth Client Credentials"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/02/invoke-rest-apis-with-the-salesforce-integration-user-and-oauth-client-credentials
    type: official-blog
    accessed: 2026-12-21
  - id: s3
    title: "3 Reasons Why Every Company Needs a Dedicated Salesforce Integration User"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2020/3-reasons-why-every-company-needs-a-dedicated-salesforce-integration-user
    type: official-blog
    accessed: 2026-12-21
  - id: s4
    title: "Make Solutions Trusted (Salesforce Well-Architected Overview)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-well-architected/make-solutions-secure
    type: official-learning
    accessed: 2026-12-21
created: 2026-12-21
---

# Shared Integration User

A shared integration user is a single Salesforce user account that several integrations sign in as: an ETL tool, a marketing sync and a middleware flow all using the same username, or a vendor product connected under an administrator's own login. Salesforce's admin guidance is blunt about the fix, telling teams to allocate one user per integration, each on the Salesforce Integration user license.[^s1] The developer guidance says the same from the API side: each integration user should map to a single integrating system.[^s2] The pattern persists because it is quick to set up and saves seats, but it trades that convenience for security, stability and auditability.

## Why it is an anti-pattern

**Access grows to the union of every consumer.** When one account serves many integrations, it must hold every object and field any of them needs, so each integration ends up with more access than it requires. The Salesforce Admins blog names this as the main danger, and adds that a dedicated user limits the damage if that user or integration is compromised.[^s1] The worst case is wiring a vendor tool to a System Administrator login: such a tool could then create or delete users, delete records, reset passwords and log in as other users.[^s3]

**The audit trail stops meaning anything.** Record history, login history and reports show only which user acted. If several systems share that user, you cannot tell which one made a change. Salesforce recommends a dedicated user for each sync precisely for auditing, and so that automated changes can be filtered out of reports.[^s3] Distinct users give each application its own traceable record of requests.[^s2]

**One change breaks everything.** An integration tied to a person's login stops when that person changes their password or is deactivated.[^s3] With a shared account, rotating one credential, or revoking it after a leak, interrupts every integration at once. Pairing each integration with its own user and its own connected app lets you rotate a client secret and affect only that one integration.[^s2]

**Per-integration controls become impossible.** Settings such as login IP ranges belong to a profile, so they can only match one vendor's published addresses when that vendor has its own user and profile copy.[^s1]

## The recommended pattern

The well-architected design gives each integration:

- A dedicated user on the **Salesforce Integration** license, which provisions the *Minimum Access – API Only Integrations* profile and the *Salesforce API Integration* permission set license.[^s1]
- Data access granted only through permission sets or permission set groups; the profile holds just defaults, page layouts, login hours and IP ranges.[^s1]
- Its own connected app, ideally using the OAuth client credentials flow with that user as the run-as user, instead of a stored password.[^s2]

Enterprise, Unlimited and Performance Edition orgs receive five Salesforce Integration licenses at no extra cost, and Developer Edition orgs receive one; more can be bought through the account team.[^s1] The permission set license only entitles the user to permissions; nothing is granted until a permission set assigns it.[^s2] The admin blog also warns that not every vendor product works with this license, so check with the provider.[^s1]

This fits the Well-Architected "Trusted" guidance, where every user and system with access to the org maps to a persona in a documented security matrix, and API access control blocks sign-in through unapproved connected apps.[^s4] A shared account cannot map cleanly to one persona, because it stands for several systems at once.

## How to spot and fix it

Warning signs include one username appearing as the last modifier on records written by unrelated systems, a vendor connected under an administrator's login, and an API user whose permissions nobody can explain. Salesforce's guidance is to start each integration on a new user with the Integration license and move permissions off the profile into permission sets, which makes the access each system needs explicit.[^s1] A connected app per integration, with the client credentials flow, then removes the shared password altogether.[^s2] The mapping to protect is one integrating system per user; a human login should never double as an integration account.[^s2][^s3]

## Connections

This anti-pattern is a failure of `kt:integration-security` and of the `kt:principle-of-least-privilege`, since the shared user must carry the combined access of all its consumers.[^s1] The `kt:salesforce-integration-user-license` is the remedy Salesforce provides, with access layered on through [[kt:permission-set-groups, kt:view-all-and-modify-all-permissions]].[^s1] Each dedicated user is usually paired with its own connected app and the `kt:client-credentials-flow`, which makes credential rotation local to one integration.[^s2] Over-broad grants such as `kt:view-all-and-modify-all-permissions` are what a shared user tends to accumulate.[^s1][^s3] `kt:login-ip-ranges-and-trusted-ip-ranges` can only be tightened per vendor once each vendor has its own user and profile.[^s1]

## Sources
[^s1]: Salesforce Admins, "Best Practices for Configuring Your Integration User". https://admin.salesforce.com/blog/2023/best-practices-for-configuring-your-integration-user (accessed 2026-12-21)
[^s2]: Salesforce Developers Blog, "Invoke REST APIs with the Salesforce Integration User and OAuth Client Credentials". https://developer.salesforce.com/blogs/2024/02/invoke-rest-apis-with-the-salesforce-integration-user-and-oauth-client-credentials (accessed 2026-12-21)
[^s3]: Salesforce Admins, "3 Reasons Why Every Company Needs a Dedicated Salesforce Integration User". https://admin.salesforce.com/blog/2020/3-reasons-why-every-company-needs-a-dedicated-salesforce-integration-user (accessed 2026-12-21)
[^s4]: Trailhead, "Make Solutions Trusted (Salesforce Well-Architected Overview)". https://trailhead.salesforce.com/content/learn/modules/salesforce-well-architected/make-solutions-secure (accessed 2026-12-21)
