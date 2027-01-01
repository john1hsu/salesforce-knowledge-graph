---
id: kt:partner-accounts
type: Feature
title: Partner Account Enablement
aliases: [Partner Accounts, partner account, Enable as Partner, Enable As Partner, Disable Partner Account, IsPartner, partner account roles]
domain: data-model
summary: >-
  Business accounts that have been enabled as partners so that their contacts can become partner users of an
  Experience Cloud site; enabling one adds account-specific partner roles under the account owner's role, and
  disabling it permanently deletes those roles and groups.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:experience-cloud]
related: [kt:role-hierarchy, kt:external-account-hierarchies, kt:merge-records, kt:high-volume-experience-cloud-users]
relations:
  - {predicate: contrastsWith, object: kt:account-partners}
  - {predicate: dependsOn, object: kt:role-hierarchy}
  - {predicate: consumedBy, object: kt:partner-community-licenses}
  - {predicate: consumedBy, object: kt:partner-relationship-management}
  - {predicate: contrastsWith, object: kt:person-accounts}
sources:
  - id: s1
    title: "Object Reference for the Salesforce Platform: Account"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_account.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "Designate a Partner Account and User"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/create-a-partner-community/designate-a-partner-account-and-user
    type: official-learning
    accessed: 2027-01-01
  - id: s3
    title: "Set Up Account Roles and Role Hierarchy"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data/account_roles_hierarchy
    type: official-learning
    accessed: 2027-01-01
  - id: s4
    title: "Create a Portal and Users"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data/create_portal_and_users
    type: official-learning
    accessed: 2027-01-01
  - id: s5
    title: "Salesforce Partner Portal Guide (Spring '18)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/212/latest/en-us/sfdc/pdf/salesforce_partner_portal_guide.pdf
    type: official-docs
    accessed: 2027-01-01
created: 2027-01-01
---

# Partner Account Enablement

A **partner account** is an ordinary business account that an admin has enabled as a partner, so that the contacts under it can be turned into partner users of an Experience Cloud site. It is the anchor record of a channel program: each reseller, distributor or agency is one partner account, and its people log in as partner users tied to that account.[^s2][^s5] The switch is recorded on the Account object in the `IsPartner` field, which is available when partner relationship management is on, or when digital experiences are enabled and the org has partner licenses.[^s1]

## How it works

An admin opens a business account and runs the **Enable As Partner** action, then confirms it in the dialog.[^s2] If the action is missing in Lightning Experience, add **Enable as Partner** and **Disable Partner Account** to the account page layout's Mobile & Lightning Actions.[^s4] Next, on a contact of that account, **Enable Partner User** creates a user with the Partner Community license and a partner profile.[^s2][^s4] Only business accounts can be enabled; person accounts can't become partner accounts.[^s5]

Enabling creates a small set of **account roles** for that partner. The roles take the account's name, such as "Edge Communications Partner Manager" and "Edge Communications Partner User", and partner users are placed under the partner manager.[^s3] The roles sit beneath the role of the internal user who owns the account, so the owner, usually a channel account manager, and the owner's managers see what partner users own.[^s3][^s5] For that reason Trailhead says you must make a channel account manager the owner of partner accounts to tie them into the org role hierarchy, and the owner needs a role before partner users are created.[^s3][^s4]

The number of roles per account is set in Setup under Digital Experiences settings (Role and User Settings). The default is one, the maximum is three, and a change doesn't affect partner accounts that already exist.[^s3][^s4]

## Limits and gotchas

- **Role volume adds up fast.** Roles are generated per partner account with site users, so two roles across 100 accounts means 200 roles.[^s3]
- **Org-wide account-role caps.** New orgs get 50,000 account roles for site users; support can raise this to 100,000, and the hard ceiling is 500,000.[^s3]
- **Keep the default.** Trailhead recommends one role per account, since each extra role multiplies the count and sharing work.[^s3]
- **Who can hold account roles.** Only users with a Customer Community Plus or Partner Community license can be assigned account roles.[^s3]
- **Disabling is destructive.** Changing `IsPartner` from true to false can disable up to 15 partner users and permanently deletes the account's partner roles and groups; they can't be restored.[^s1]
- **Too many users blocks disabling.** An account with more than 15 active or inactive external users can't be disabled until those users are disabled first.[^s5]
- **No delete, no undo.** Partner accounts can't be deleted, only disabled; re-enabling a contact later creates a new user and role with no link to the old ones.[^s5]
- **Merges.** The object reference says to exclude `IsPartner` when merging accounts, so plan merges of partner accounts with care.[^s1]
- **The flag isn't a user switch.** Disabling one partner user doesn't change `IsPartner`, and a contact can still be enabled through the API when the flag is false.[^s1]

The partner portal guide, written for the legacy portal, recommends disabling a partner account only if it was enabled by accident.[^s5]

## When to use it vs. alternatives

Use partner accounts when outside companies need to log in and work shared records, with access that flows through account roles and the internal role hierarchy; that is why only Customer Community Plus and Partner Community users can hold account roles.[^s3] If you only need to note that another company helps on a customer or deal, with no logins, the Partners related list (account partners) is the lighter choice and doesn't enable anything.[^s1][^s3]

## Connections

Partner accounts are a behavior of the standard Account object and the entry point to `kt:experience-cloud` for channel partners.[^s2] They **depend on** `kt:role-hierarchy`, because their generated roles roll up to the owner's internal role, and they can be grouped with `kt:external-account-hierarchies`.[^s3] Partner users on them **consume** `kt:partner-community-licenses`, and the pattern underpins `kt:partner-relationship-management`.[^s2][^s4] They **contrast with** `kt:account-partners`, which only records company-to-company relationships, and with `kt:person-accounts`, which can't be enabled as partners.[^s5] `kt:merge-records` is related because of the merge caution on `IsPartner`, and `kt:high-volume-experience-cloud-users` is the role-free alternative for large customer audiences.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "Object Reference for the Salesforce Platform: Account". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_account.htm (accessed 2027-01-01)
[^s2]: Trailhead, "Designate a Partner Account and User". https://trailhead.salesforce.com/content/learn/projects/create-a-partner-community/designate-a-partner-account-and-user (accessed 2027-01-01)
[^s3]: Trailhead, "Set Up Account Roles and Role Hierarchy". https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data/account_roles_hierarchy (accessed 2027-01-01)
[^s4]: Trailhead, "Create a Portal and Users". https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data/create_portal_and_users (accessed 2027-01-01)
[^s5]: Salesforce, "Salesforce Partner Portal Guide (Spring '18)". https://resources.docs.salesforce.com/212/latest/en-us/sfdc/pdf/salesforce_partner_portal_guide.pdf (accessed 2027-01-01)
