---
id: kt:account-hierarchy
type: Feature
title: Account Hierarchy
aliases: [account hierarchies, parent account hierarchy, view account hierarchy, parent account, Account.ParentId]
domain: data-model
summary: >-
  The standard way to model corporate family trees in Salesforce: each Account's Parent Account (ParentId) lookup points
  to another account, and the View Account Hierarchy action renders the resulting tree with admin-configurable columns.
release: "Winter '27"
status: current
broader: [kt:self-relationships, kt:sales-cloud]
related: [kt:account-teams, kt:contacts-to-multiple-accounts, kt:divisions, kt:contact-hierarchy, kt:external-account-hierarchies]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: configuredVia, object: kt:object-manager}
  - {predicate: configuredVia, object: kt:page-layouts}
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
  - {predicate: contrastsWith, object: kt:role-hierarchy}
  - {predicate: contrastsWith, object: kt:person-accounts}
sources:
  - id: s1
    title: "Considerations for Using Account Hierarchy"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.account_parent.htm&type=5
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Set Up Account Hierarchy in Lightning Experience"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.account_hierarchy_setup_lex.htm&type=5
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Set Up Account Hierarchy in Salesforce Classic"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=sf.account_hierarchy_setup_aloha.htm&language=en_US
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Accounts and Contacts: Establish Contact and Account Relationships (unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/understand-account-and-contact-relationships-lightning
    type: official-learning
    accessed: 2026-12-02
  - id: s5
    title: "Salesforce Field Reference Guide: Account"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-account.html
    type: official-docs
    accessed: 2026-12-02
  - id: s6
    title: "Understanding Relationship Query Limitations (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-relationships-query-limits.html
    type: official-docs
    accessed: 2026-12-02
created: 2026-12-02
---

# Account Hierarchy

An account hierarchy is the tree of parent and subsidiary companies that Salesforce builds from the **Parent Account**
field on the Account object. When each subsidiary, branch or regional office records its parent, Salesforce can draw the
whole corporate family and let users move up and down it from any account.[^s4][^s1] In the API the field is `ParentId`,
labelled Parent Account ID, an 18-character reference to another Account record, which makes the hierarchy a standard
self-relationship rather than a separate object.[^s5]

## How it works

Every account except the top of the tree should carry a Parent Account value; the hierarchy view simply follows those
links.[^s3][^s1] Trailhead recommends creating one account per location instead of a single global account, because
separate records can each have their own owner, place in the hierarchy and sharing settings.[^s4]

In Lightning Experience, users open the tree from the **View Account Hierarchy** action on an account record. They can
expand and collapse branches and hover over a name to see more detail.[^s2] Admins expose the action by adding it to the
Salesforce Mobile and Lightning Experience Actions section of the account page layout; it is already in the Actions menu
unless the layout was customized before Spring '17.[^s2] In Salesforce Classic the equivalent is a View Hierarchy link,
switched on with a checkbox in Account Settings, that appears on accounts that have a parent.[^s3]

The columns in the Lightning view are managed in Setup under Object Manager > Account > Hierarchy Columns, with up to 15
columns. By default they mirror the Recently Viewed Accounts list view, but customizing them leaves that list view
unchanged. Customization creates an Org_Account_Hierarchy item in the Accounts list view menu, and deleting it resets the
columns to the defaults.[^s2]

Viewing a hierarchy needs Read on accounts, building one needs Edit on accounts, and changing hierarchy columns needs
Modify All Data.[^s2][^s3] The Lightning feature is listed for Essentials, Group, Professional, Enterprise, Performance,
Unlimited and Developer Editions.[^s2]

## Limits and gotchas

- **Display cap.** Lightning shows up to 2,000 accounts from each entry point, sorted by name; Classic shows up to 500 child accounts.[^s1]
- **Mid-tree entry.** Opening a child in the middle of a large family may not show its parent on first load; the user has to scroll up to reach it.[^s1]
- **Sharing still applies.** The view leaves out accounts the user has no permission to see, so two users can see differently shaped trees.[^s1]
- **No person accounts.** Person accounts can't use Parent Account or the View Account Hierarchy action.[^s1]
- **No mobile view.** Salesforce says account hierarchies can't be viewed in the Salesforce mobile app, despite where the action sits on the layout.[^s1][^s2]
- **Divisions and sites.** Parent Account can link accounts in different divisions, and the Account Site field helps tell locations of one company apart.[^s1]
- **Query depth.** SOQL child-to-parent dot notation allows at most five levels per relationship, so `Parent.Parent...` walks stop there; deeper trees need iterative queries or a stored ultimate-parent field.[^s6]

## When to use it (and when not)

Use the native hierarchy when the business needs to see legal or organizational structure (headquarters, subsidiaries,
branches) and roll activity up the family by hand or in reports.[^s4][^s1] It does not, by itself, grant anyone access
to child accounts: visibility still comes from the sharing model, so a sales director owning the parent sees subsidiaries
only through ownership, teams or sharing rules.[^s1] When one person must be linked to several companies, Contacts to
Multiple Accounts is the better tool, because the hierarchy relates accounts to accounts, not people to accounts.[^s4]
Very large or deep families stress both the 2,000-account display cap and the five-level SOQL traversal limit, so plan
reporting fields (such as a top-parent lookup maintained by automation) up front.[^s1][^s6]

## Connections

Account hierarchy is the best-known **self-relationship** in the standard data model and a core **Sales Cloud** account
feature.[^s5][^s4] It is **configured via** **Object Manager** (hierarchy columns) and **page layouts** (the action), and
**queried with** **SOQL** relationship paths.[^s2][^s6] It **depends on** the **sharing model** for what each viewer sees
and **contrasts with** the **role hierarchy**, which structures users and opens record access, whereas the account tree
structures customer companies and opens none.[^s1] It also contrasts with **person accounts**, which can't join the
hierarchy.[^s1] Related nodes include **account teams**, **Contacts to Multiple Accounts**, **divisions**, the parallel
**contact hierarchy**, and **external account hierarchies** used to share partner data in Experience Cloud sites.[^s4][^s1]

## Sources

[^s1]: Salesforce Help, "Considerations for Using Account Hierarchy". https://help.salesforce.com/s/articleView?language=en_US&id=sales.account_parent.htm&type=5 (accessed 2026-12-02)
[^s2]: Salesforce Help, "Set Up Account Hierarchy in Lightning Experience". https://help.salesforce.com/s/articleView?language=en_US&id=sales.account_hierarchy_setup_lex.htm&type=5 (accessed 2026-12-02)
[^s3]: Salesforce Help, "Set Up Account Hierarchy in Salesforce Classic". https://help.salesforce.com/apex/HTViewHelpDoc?id=sf.account_hierarchy_setup_aloha.htm&language=en_US (accessed 2026-12-02)
[^s4]: Trailhead, "Establish Contact and Account Relationships", Accounts and Contacts. https://trailhead.salesforce.com/content/learn/modules/accounts_contacts_lightning_experience/understand-account-and-contact-relationships-lightning (accessed 2026-12-02)
[^s5]: Salesforce Developers, "Account", Salesforce Field Reference Guide. https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-account.html (accessed 2026-12-02)
[^s6]: Salesforce Developers, "Understanding Relationship Query Limitations", SOQL and SOSL Reference. https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-relationships-query-limits.html (accessed 2026-12-02)
