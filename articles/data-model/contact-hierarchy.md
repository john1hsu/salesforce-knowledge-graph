---
id: kt:contact-hierarchy
type: Feature
title: Contact Hierarchy
aliases: [contact hierarchies, View Contact Hierarchy, contact org chart, View Org Chart, Reports To field, Contact.ReportsToId]
domain: data-model
summary: >-
  The native view of who reports to whom among a customer's people, built from the Reports To (ReportsToId) lookup from
  one Contact to another and shown as an expandable list in Lightning Experience or an org chart in Salesforce Classic.
release: "Winter '27"
status: current
broader: [kt:self-relationships, kt:sales-cloud]
related: [kt:account-hierarchy, kt:contacts-to-multiple-accounts, kt:standard-objects]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: configuredVia, object: kt:object-manager}
  - {predicate: configuredVia, object: kt:page-layouts}
  - {predicate: integratesWith, object: kt:person-accounts}
  - {predicate: contrastsWith, object: kt:contact-roles}
  - {predicate: contrastsWith, object: kt:hierarchical-relationships}
sources:
  - id: s1
    title: "Set Up Contact Hierarchy in Lightning Experience"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=contacts_hierarchy_lex.htm&type=0
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Display Contacts in an Org Chart in Salesforce Classic"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=contacts_hierarchy_classic.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "Salesforce Field Reference Guide: Contact"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-contact.html
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Object Reference: Contact"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-contact.html
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "Setting Up Person Accounts (Winter '27 implementation guide)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/impl_person_accounts.pdf
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Understanding Relationship Query Limitations (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-relationships-query-limits.html
    type: official-docs
    accessed: 2026-12-17
  - id: s7
    title: "Salesforce Contact Hierarchy: Where the Native Field Stops and an Org Chart Starts"
    publisher: ARPEDIO
    url: https://arpedio.com/resources/blog/salesforce-contact-hierarchy-org-chart
    type: partner
    accessed: 2026-12-17
created: 2026-12-17
---

# Contact Hierarchy

A contact hierarchy shows the reporting lines among the people at a customer. It rests on one standard field, **Reports
To**, which holds the contact's manager.[^s1][^s2] In the API the field is `ReportsToId`, an 18-character
reference.[^s3] It points from one Contact to another through the `ReportsTo` relationship, and it can be left empty, so
nothing forces users to fill it in.[^s4]

## How it works

Users record a manager on every contact except the person at the top, and Salesforce derives the tree from those
links.[^s2] The way they open it depends on the interface:

- **Lightning Experience:** the **View Contact Hierarchy** action opens a tree whose branches expand and collapse; hovering over a name shows more detail.[^s1]
- **Salesforce Classic:** the **View Org Chart** link on the contact's detail page opens the equivalent chart.[^s2]

The Lightning action belongs in the Salesforce Mobile and Lightning Experience Actions section of the contact page
layout. It is in the Actions menu already unless that layout was customized before Summer '17, in which case an admin has
to add it.[^s1]

Admins choose the columns in Setup under Object Manager > Contact > Hierarchy Columns. The starting set matches the
Recently Viewed Contacts list view, but later edits don't change that list view. Customizing the columns also adds an
`Org_Contact_Hierarchy` entry to the Contact list view menu; deleting the entry restores the default columns.[^s1]

Read on contacts is enough to view a hierarchy, and Edit on contacts is needed to build one. Changing the columns takes
Modify All Data, a much broader permission.[^s1]

## Limits and gotchas

- **Empty field, lonely chart.** If Reports To is blank, the view shows one person, however many contacts the account has.[^s1][^s2]
- **2,000 contacts per entry point.** To see another part of a larger tree, open the hierarchy from a different contact.[^s1]
- **15 columns at most** can appear in the Lightning view.[^s1]
- **Query depth.** A SOQL child-to-parent path may span no more than five levels, so a single `ReportsTo.ReportsTo...` path can't climb an arbitrarily deep chain.[^s6]
- **One kind of line only.** The field records manager to direct report. It says nothing about who champions, decides or blocks a deal.[^s7]

### Person accounts

Person accounts can join contact hierarchies, but only after an admin turns on the Reports To field for them. People
can then report to either contacts or person accounts.[^s5] The Winter '27 guide attaches several conditions:

- Turning the field on can affect integrations, workflows or validations that already use Reports To on Contact, so test those first.[^s5]
- A person account can't report to itself or to anyone lower in its own hierarchy.[^s5]
- Reports To must be empty before a person account is split into a business account and a contact.[^s5]
- Converting a business account to a person account needs a blank Reports To, and no other contact may report to that contact.[^s5]

## When to use it (and when not)

Use the native hierarchy when reps need a quick answer to "who is this person's boss?" and the account has a clear
reporting structure. ARPEDIO, which sells an org-chart package and so has an interest in the answer, still recommends the
native view for accounts with fewer than ten contacts and one clean reporting line. It argues that the list gets hard to
scan at around 20 or more stakeholders.[^s7]

Choose something else when the question changes. If the need is a person's part in a particular deal, use contact roles,
since Reports To captures only the management line.[^s7] If one person works with several companies, Contacts to Multiple
Accounts models that link, including indirect ties between person accounts, business accounts and contacts.[^s5]

In either case the view is only as good as its data. Because the field is optional,[^s4] a practical first step is a
report on key accounts' contacts with no manager recorded, before promoting the action to users.

## Connections

- **Broader:** Reports To is a [self-relationship](kt:self-relationships), Contact to Contact,[^s4] and the view is meant for sales reps, which places it under [Sales Cloud](kt:sales-cloud).[^s1]
- **Related:** [account hierarchy](kt:account-hierarchy) is the company-level counterpart. Person accounts can join contact hierarchies but never account hierarchies.[^s5]
- **Related:** [Contacts to Multiple Accounts](kt:contacts-to-multiple-accounts) links people to companies rather than to their managers.[^s5] Contact itself is one of the [standard objects](kt:standard-objects).[^s4]
- **configuredVia:** [Object Manager](kt:object-manager) holds the hierarchy columns, and [page layouts](kt:page-layouts) expose the action.[^s1]
- **queriedWith:** [SOQL](kt:soql) reads the chain, up to five parent levels per path.[^s6]
- **integratesWith:** [person accounts](kt:person-accounts) take part once Reports To is turned on for them.[^s5]
- **contrastsWith:** [contact roles](kt:contact-roles) describe influence on a deal, which a reporting line does not capture.[^s7]
- **contrastsWith:** [hierarchical relationships](kt:hierarchical-relationships) link Salesforce users to each other, whereas Reports To links customer contacts.[^s4]

## Sources

[^s1]: Salesforce Help, "Set Up Contact Hierarchy in Lightning Experience". https://help.salesforce.com/s/articleView?language=en_US&id=contacts_hierarchy_lex.htm&type=0 (accessed 2026-12-17)
[^s2]: Salesforce Help, "Display Contacts in an Org Chart in Salesforce Classic". https://help.salesforce.com/s/articleView?language=en_US&id=contacts_hierarchy_classic.htm&type=5 (accessed 2026-12-17)
[^s3]: Salesforce Developers, "Salesforce Field Reference Guide: Contact". https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-contact.html (accessed 2026-12-17)
[^s4]: Salesforce Developers, "Object Reference: Contact". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-contact.html (accessed 2026-12-17)
[^s5]: Salesforce, "Setting Up Person Accounts (Winter '27 implementation guide)". https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/impl_person_accounts.pdf (accessed 2026-12-17)
[^s6]: Salesforce Developers, "Understanding Relationship Query Limitations (SOQL and SOSL Reference)". https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-relationships-query-limits.html (accessed 2026-12-17)
[^s7]: ARPEDIO, "Salesforce Contact Hierarchy: Where the Native Field Stops and an Org Chart Starts". https://arpedio.com/resources/blog/salesforce-contact-hierarchy-org-chart (accessed 2026-12-17)
