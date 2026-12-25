---
id: kt:tableau-cloud-manager
type: Tool
title: Tableau Cloud Manager
aliases: [TCM, Tableau Cloud Manager REST API, Tableau Cloud tenant administration, cloud administrator console]
domain: data-cloud-and-ai
summary: >-
  The tenant-level administration console and REST API for Tableau Cloud, where cloud administrators create and delete
  sites, manage users and site roles across sites, cap license use per site and configure tenant-wide authentication
  such as unified access tokens, above the per-site settings that site administrators own.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-connected-apps, kt:tableau-blueprint]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: enables, object: kt:tableau-unified-access-tokens}
  - {predicate: integratesWith, object: kt:tableau-rest-api}
  - {predicate: dependsOn, object: kt:multi-factor-authentication}
sources:
  - id: s1
    title: "Use Tableau Cloud Manager"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/cloud_manager_intro.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "Cloud Administrator Role and Tasks"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-gb/cloud_manager_admin.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "Manage Users With Tableau Cloud Manager"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/cloud_manager_users.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Manage Site Role Limits"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/cloud_manager_site_role_limit.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s5
    title: "Add, Rename, Delete or Activate Sites"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-gb/cloud_manager_sites.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s6
    title: "Tableau Cloud Manager REST API: Authentication"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/cloud-manager/en-us/docs/authentication.html
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Tableau Cloud Manager

Tableau Cloud Manager (TCM) is the central console for running an organization's Tableau Cloud estate. It adds a
layer above sites called the **tenant**: the top-level container for all of an organization's sites, users and
licenses. Each **site** under the tenant stays a separate workspace for a team, department or project, with its own
content, users and permissions, run by site administrators within the bounds the tenant sets.[^s1] Only **cloud
administrators** can open TCM; most of them work in one tenant, though some can reach several.[^s1] Settings changed
in TCM apply at the tenant level and flow to the sites in it.[^s1]

## The cloud administrator role

A cloud administrator works at the tenant level: creating and deleting sites, adding and removing users across sites,
setting site roles and watching license use.[^s2] Cloud admins use only TCM and don't consume a Tableau Cloud
license, but they can give themselves a site role to enter any site in the tenant.[^s2] Site permissions, content and
detailed site settings remain site-administrator work, and one person can hold both roles.[^s2] A tenant can have up
to 100 cloud administrators.[^s3]

## How it works

**Sites.** A new site needs a name (unique, at most 80 characters), a site URI that is unique across all pods, a
location (region or pod) and the email of its first site administrator.[^s5] The number of sites a tenant can hold
depends on its license: 3 by default, up to 10 with an Enterprise license and up to 50 with Tableau+.[^s5] Each site
must get a minimum share of capacity, such as extract and subscription concurrency, so creation fails with a "no
available capacity" error until other sites' limits are lowered.[^s5]

**Users.** Users are added once at the tenant level and then assigned to sites, each with its own site role and
authentication type (Tableau with MFA by default).[^s3] Bulk import takes a UTF-8 CSV without a byte-order mark of up to
40 MB and 200,000 rows, with TCM-only columns for site URI, administrator level and authentication type.[^s3]
Interactive site-membership changes and removals work on up to 50 users at a time.[^s3]

**Licenses.** By default every site can draw on the full purchased count for each role (the "cloud limit"); cloud
admins can set per-site limits for Creator, Explorer and Viewer, no lower than current use.[^s4] A user on several
sites consumes one license, at the highest role they hold anywhere.[^s4]

**API.** The TCM REST API is a separate service from the Tableau REST API. A cloud admin signs in by posting a TCM
personal access token (PAT) to `https://cloudmanager.tableau.com/api/v1/pat/login`, or by presenting a JWT under a
unified access token configuration, and then sends the returned token in the `x-tableau-session-token` header.[^s6]
SSO can't be used for REST sign-in, and TCM endpoints also cover tenant users and OIDC or SAML configuration.[^s6]

## Limits and gotchas

- TCM sessions end after about 4 hours or 30 idle minutes, whichever comes first, and then need a fresh sign-in.[^s6]
- A CSV import overwrites existing users' site roles with the file's values, even more restrictive ones, including for cloud admins.[^s3]
- A user who owns content (projects, workbooks, views or data sources) can't be removed; they become Unlicensed on that site instead.[^s3]
- When a site's limit for a role is full, a new user takes a free license from a higher role, or is added as Unlicensed if none is free.[^s4]
- Renaming a site changes its URI and breaks existing links, bookmarks and embedded views.[^s5]
- Deleting a site deactivates it at once; it can be reactivated within 30 days, after which its content is permanently gone.[^s5]
- Customers in the Multi-Site Pilot can't use TCM to manage multiple sites.[^s5]

## When to use it

Use TCM when Tableau Cloud spans several sites, for example to split business units, regions or dev and production
content, and one team must govern users, licenses and authentication across them.[^s2][^s4] Keep day-to-day content,
project permissions and site-specific settings with site administrators.[^s2] Automate tenant chores (site creation,
bulk user changes, identity setup) through the TCM REST API, and use the Tableau REST API for work inside a site.[^s6]

## Connections

TCM is **part of** `kt:tableau` and is the tenant layer of Tableau Cloud.[^s1] It **enables**
`kt:tableau-unified-access-tokens`, whose configurations are created through its REST API and whose JWTs can sign in to
TCM itself.[^s6] It **integrates with** `kt:tableau-rest-api`, the separate, site-scoped API that handles content
within each site.[^s6] It **depends on** `kt:multi-factor-authentication`, the default sign-in for users
added through TCM, and its REST sign-in relies on PATs or JWTs rather than SSO.[^s3][^s6] It is **related** to `kt:tableau-connected-apps`, the
site-level way to trust external tokens, which TCM's tenant-level UAT setup sits above.[^s1][^s6] It is also
**related** to `kt:tableau-blueprint`, since splitting content and users across sites is a governance decision that
TCM then enforces through per-site role limits.[^s4]

## Sources
[^s1]: Tableau, "Use Tableau Cloud Manager". https://help.tableau.com/current/online/en-us/cloud_manager_intro.htm (accessed 2026-12-25)
[^s2]: Tableau, "Cloud Administrator Role and Tasks". https://help.tableau.com/current/online/en-gb/cloud_manager_admin.htm (accessed 2026-12-25)
[^s3]: Tableau, "Manage Users With Tableau Cloud Manager". https://help.tableau.com/current/online/en-us/cloud_manager_users.htm (accessed 2026-12-25)
[^s4]: Tableau, "Manage Site Role Limits". https://help.tableau.com/current/online/en-us/cloud_manager_site_role_limit.htm (accessed 2026-12-25)
[^s5]: Tableau, "Add, Rename, Delete or Activate Sites". https://help.tableau.com/current/online/en-gb/cloud_manager_sites.htm (accessed 2026-12-25)
[^s6]: Tableau, "Tableau Cloud Manager REST API: Authentication". https://help.tableau.com/current/api/cloud-manager/en-us/docs/authentication.html (accessed 2026-12-25)
