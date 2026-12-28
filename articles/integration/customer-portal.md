---
id: kt:customer-portal
type: Product
title: Customer Portal
aliases: [Salesforce Customer Portal, legacy Customer Portal, Service Cloud Portal, Customer Portal Manager]
domain: integration
summary: >-
  Salesforce's legacy self-service portal for customers, configured under Customer Portal Settings and reached
  through a portal-specific login URL. It hasn't been offered to new orgs since Summer '13; existing portals still
  run beside Experience Cloud sites, which are the migration path, and API logins for its users need a portal ID.
release: "Winter '27"
status: deprecated
broader: [kt:experience-cloud]
related: [kt:login-scope-header, kt:customer-community-licenses, kt:high-volume-experience-cloud-users, kt:role-hierarchy, kt:knowledge-base]
relations:
  - {predicate: replacedBy, object: kt:experience-cloud}
  - {predicate: dependsOn, object: kt:organization-wide-defaults}
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "Customer Portal Implementation Guide (Spring '17)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/206/latest/en-us/sfdc/pdf/salesforce_customer_portal_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Migrating from Portals to Communities (cheatsheet)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_portal_to_community_migration_cheatsheet.pdf
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "LoginScopeHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_loginscopeheader.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "Guide Retired (Getting Started with Communities)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.salesforce_communities_implementation.meta/salesforce_communities_implementation/networks_recs.htm
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# Customer Portal

The **Customer Portal** is Salesforce's original self-service site for customers. It is hosted by Salesforce, branded by the org, and gives external users access to cases, solutions, CRM Content, custom objects and tabs, with multiple profiles and record types.[^s1] Its high-volume variant was sold as the Service Cloud Portal.[^s1] Starting with Summer '13, the Customer Portal isn't available to new orgs; orgs that already had it keep it and may move to Communities, now Experience Cloud.[^s1]

Architects still meet it in long-lived orgs, usually during a migration to sites or when an old integration logs portal users in through the SOAP API.[^s2][^s3]

## How it works

An admin with the Customize Application permission enables the portal in Customer Portal Settings, then turns individual contacts or person accounts into portal users from their records.[^s1] Each portal user's account gets a fixed three-level role hierarchy below the account owner's role, so users on the same account can share records by role.[^s1] Contacts can self-register when the portal allows self-registration and the contact's Allow Customer Portal Self-Registration box is checked; person-account users can't self-register.[^s1]

An org can run more than one portal. Each login URL carries a unique `portalId`, and a URL without one opens the first portal created.[^s1] Portal users must sign in on their portal's own login page, not the standard Salesforce login page.[^s1]

For API access, the SOAP `login()` call takes a **LoginScopeHeader**. Its `organizationId` names the org, and `portalId` is set only when the user is a Customer Portal user. Admins find the ID in the portal's URL under Customer Portal Settings.[^s3]

## Limits and gotchas

- **Can't be turned off.** Once enabled, the Customer Portal can't be disabled; you can only stop users from logging in.[^s1]
- **Sharing must be set first.** The guide tells admins to set org-wide defaults to Private for accounts, contacts, contracts, assets and cases before going live.[^s1]
- **Small branding budget.** Header and footer files share 10 KB, the logo is capped at 20 KB, and the login message at 2 KB with JavaScript and CSS stripped.[^s1]
- **API logins depend on `login()`.** Portal users authenticate through the SOAP `login()` call with LoginScopeHeader; it was built for Self-Service users, a portal also closed to new orgs since Spring '12.[^s3]
- **Documentation has moved on.** Salesforce retired its standalone Communities getting-started guide and points readers to Help instead, so most portal guidance now lives only in older PDFs.[^s4][^s1]

## Migrating to Experience Cloud

Portals and sites can run side by side, so an org can build an Experience Cloud site while the portal keeps serving users; enabling Lightning Experience doesn't affect portals.[^s2] Existing portal licenses work in sites without a new purchase.[^s2] The cheatsheet maps them roughly as follows:[^s2]

- **High Volume Portal User and Authenticated Website** become **Customer Community**, the high-volume license type.[^s2]
- **Customer Portal Manager Standard, Custom and Enterprise Administration** become **Customer Community Plus**.[^s2]
- **Gold Partner** (a partner portal license) becomes **Partner Community**.[^s2]

Some licenses can be upgraded on the user record; where not, the guide says to create new users, migrate and reparent data, and accept that Chatter history is lost.[^s2] Sharing rules, workflow, reports, branding assets and Knowledge articles carry over.[^s2] Several things must be rebuilt: self-registration settings are set per site, the Documents tab and solution hierarchy go away (Knowledge is the suggested replacement), and the "Available for Customer Portal" checkbox on custom objects disappears.[^s2] Hard-coded Visualforce paths break, so use `{!$Site.CurrentSiteUrl}` or `Site.getCurrentSiteUrl()`, and update Chatter triggers to check the network ID.[^s2]

The suggested sequence is to enable digital experiences and choose a URL (which can't change later), set up email templates and profiles, configure the guest user, add members, preview with an internal group, publish, and then point the old portal's home page at the new site.[^s2]

## When to use it (and when not)

Don't plan new work on the Customer Portal: new orgs can't get it, and Experience Cloud is the documented successor.[^s1][^s2] Keep an existing portal only as long as the migration needs, and treat any integration that logs portal users in with `login()` and LoginScopeHeader as technical debt to move to OAuth.[^s3]

## Connections

Customer Portal sits under **Experience Cloud** and is **replaced by** it: sites take over the portal's role and reuse its licenses.[^s2] Its license types map to **Customer Community Licenses** and to **high-volume Experience Cloud users**, which also lack roles.[^s2][^s1] It **depends on** **organization-wide defaults** and the **role hierarchy**, since portal access is built from Private defaults and per-account roles.[^s1] It is **consumed by** the **SOAP API**, whose **LoginScopeHeader** carries the `portalId`.[^s3] Its Knowledge articles carry into sites through **Salesforce Knowledge**.[^s2]

## Sources
[^s1]: Salesforce, "Customer Portal Implementation Guide" (Spring '17). https://resources.docs.salesforce.com/206/latest/en-us/sfdc/pdf/salesforce_customer_portal_implementation_guide.pdf (accessed 2026-12-28)
[^s2]: Salesforce, "Migrating from Portals to Communities" cheatsheet (last updated July 22, 2026). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_portal_to_community_migration_cheatsheet.pdf (accessed 2026-12-28)
[^s3]: Salesforce Developers, "LoginScopeHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_loginscopeheader.htm (accessed 2026-12-28)
[^s4]: Salesforce Developers, "Guide Retired", Getting Started with Communities. https://developer.salesforce.com/docs/atlas.en-us.salesforce_communities_implementation.meta/salesforce_communities_implementation/networks_recs.htm (accessed 2026-12-28)
