---
id: kt:external-account-hierarchies
type: Feature
title: External Account Hierarchies
aliases: [external account hierarchy, ExternalAccountHierarchy, EAH, Enable External Account Hierarchy]
domain: security-and-sharing
summary: >-
  An Experience Cloud sharing feature that links partner or customer accounts into a role-like tree of up to five
  levels, so records owned by external users in child accounts become visible to external users in parent accounts
  without sharing rules.
release: "Winter '27"
status: current
broader: [kt:salesforce-sharing-model, kt:experience-cloud]
related: [kt:sharing-sets, kt:merge-records, kt:organization-wide-defaults]
relations:
  - {predicate: contrastsWith, object: kt:account-hierarchy}
  - {predicate: alternativeTo, object: kt:sharing-rules}
  - {predicate: dependsOn, object: kt:role-hierarchy}
  - {predicate: contrastsWith, object: kt:person-accounts}
  - {predicate: requiresLicense, object: kt:partner-community-licenses}
  - {predicate: requiresLicense, object: kt:customer-community-licenses}
sources:
  - id: s1
    title: "External Account Hierarchies Considerations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.exp_cloud_setup_ext_acc_hierarchy_settings.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Configure an External Account Hierarchy"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.networks_external_account_hierarchies.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "ExternalAccountHierarchy (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_externalaccounthierarchy.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Configure Digital Experiences Settings"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.networks_default_roles.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "External Account Hierarchy List Card"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=experience.rss_external_account_hierarchy.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Step-By-Step Guide To External Account Hierarchy in Salesforce"
    publisher: Asagarwal Academy
    url: https://academy.asagarwal.com/c/blog-posts/step-by-step-guide-to-external-account-hierarchy-in-salesforce
    type: community
    accessed: 2026-12-15
created: 2026-12-15
---

# External Account Hierarchies

An **external account hierarchy** lets external users at one company see records owned by external users at its subsidiaries or sub-partners. It behaves like a role hierarchy that spans accounts: records owned by users with roles in a child account are shared up to the parent account, with no sharing rules needed.[^s2] A typical case is a regional headquarters whose site users need to see the work of several country subsidiaries, each set up as its own account.[^s6]

## How it works

Each partner or customer account already has its own small set of external roles. Partner accounts use up to three (Partner User, Partner Manager and Partner Executive), created when the first external user is enabled, and that branch rolls up to the internal account owner.[^s4] On their own, these branches do not give one external account access to another's records. The external account hierarchy adds that link between accounts.[^s2]

The links are records of the `ExternalAccountHierarchy` object, available since API version 48.0.[^s3] Each record identifies one account and, below the top level, the parent hierarchy record. It also carries a type (Partner by default, or Customer), a switch that shares data with the parent account, and an active flag that is off by default.[^s3] The object supports the usual create, update, query, upsert and delete calls, so a large partner tree can be loaded through the API instead of by hand.[^s3]

## Setting it up

1. Turn on external account hierarchies in the Digital Experiences settings, which needs the Customize Application permission. **This can't be undone in that org.**[^s1][^s4]
2. Open External Account Hierarchies from the App Launcher, create a record for the top account, pick the type and mark it active.[^s2]
3. Create a record for each child account, with the record above it as its parent, and repeat for each further level.[^s2]

Salesforce also provides an External Account Hierarchy List Card component, which shows the parent and child nodes as nested rows on a page.[^s5]

## Limits and gotchas

These come from Salesforce Help, checked during Winter '27.

- **Editions and licenses:** Enterprise, Performance, Unlimited and Developer editions, with Partner or Customer Community Plus licenses.[^s1]
- **Depth:** up to five levels; going deeper means contacting a Salesforce account executive.[^s1]
- **Volume:** up to 100,000 external account hierarchy records per org.[^s1]
- **Who gains access:** child data goes to the highest role at each level, not to every user in the parent account.[^s1]
- **One type, one tree:** a hierarchy holds partner accounts or customer accounts, never both, and an account can be in only one active hierarchy.[^s1]
- **Business accounts only:** person accounts can't be included, and accounts in a hierarchy can't be merged.[^s1]
- **Roles:** a hierarchy must keep at least one role, so deleting the last one fails, and the feature is incompatible with account role optimization.[^s1]
- **Custom objects:** if Grant Access Using Hierarchies is off for a custom object, its records don't roll up to the roles above.[^s1]
- **Internal owners:** internal users who own child accounts can't manage the external users in those accounts and lose access to records those users own.[^s1]

Plan for that last point before activating anything. Channel managers often own partner accounts and see partner records because the partner roles roll up to them, so check their access in a sandbox first.[^s1][^s4]

## When to use it (and when not)

Use it when access should follow a stable company structure, such as distributor over reseller, and parent users should see what child users own. Sharing rules can run alongside it, and remain the tool for sideways or criteria-based access.[^s2] It doesn't extend sharing sets: data shared through a sharing set doesn't roll up.[^s2] Because enabling it is permanent and it rules out account role optimization, a few one-off needs are better met with sharing rules.[^s1][^s4]

## Connections

This feature extends the **Salesforce sharing model** for **Experience Cloud** sites. It **depends on** the **role hierarchy** idea, reusing each account's external roles.[^s2] It **contrasts with** the standard **account hierarchy**: here the parent link is kept on separate hierarchy records and exists to grant access.[^s3] It is an **alternative to** **sharing rules** for upward access, and it doesn't carry **sharing set** access.[^s2] It **requires** **Partner Community** or **Customer Community Plus** licenses, and it excludes **person accounts** and blocks **merging** of member accounts.[^s1]

## Sources

[^s1]: Salesforce Help, "External Account Hierarchies Considerations". https://help.salesforce.com/s/articleView?id=sf.exp_cloud_setup_ext_acc_hierarchy_settings.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s2]: Salesforce Help, "Configure an External Account Hierarchy". https://help.salesforce.com/s/articleView?language=en_US&id=sf.networks_external_account_hierarchies.htm&amp=&type=5 (accessed 2026-12-15)
[^s3]: Salesforce Developers, "ExternalAccountHierarchy" (Object Reference). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_externalaccounthierarchy.htm (accessed 2026-12-15)
[^s4]: Salesforce Help, "Configure Digital Experiences Settings". https://help.salesforce.com/s/articleView?id=sf.networks_default_roles.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s5]: Salesforce Help, "External Account Hierarchy List Card". https://help.salesforce.com/s/articleView?id=experience.rss_external_account_hierarchy.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s6]: Asagarwal Academy, "Step-By-Step Guide To External Account Hierarchy in Salesforce". https://academy.asagarwal.com/c/blog-posts/step-by-step-guide-to-external-account-hierarchy-in-salesforce (accessed 2026-12-15)
