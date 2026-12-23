---
id: kt:row-level-security
type: SecurityControl
title: Row-Level Security in Tableau
aliases: [Tableau row-level security, Tableau RLS, RLS, user filters, Tableau entitlement tables, dynamic user filter]
domain: data-cloud-and-ai
summary: >-
  The set of Tableau techniques that limit which rows of a data source each signed-in user can see: manual and
  dynamic user filters, entitlement tables, data policies on virtual connections, user attributes passed in a
  connected-app JWT, and security enforced by the database itself through impersonation, Kerberos or initial SQL.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-virtual-connections, kt:tableau-data-management, kt:data-governance, kt:principle-of-least-privilege, kt:tableau-bridge]
relations:
  - {predicate: contrastsWith, object: kt:salesforce-sharing-model}
  - {predicate: integratesWith, object: kt:tableau-connected-apps}
sources:
  - id: s1
    title: "Overview of Row-Level Security Options in Tableau (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/rls_options_overview.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Restrict Access at the Data Row Level (Tableau Desktop help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/pro/desktop/en-us/publish_userfilters.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "RLS Best Practices for Data Sources and Workbooks (Tableau Server help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/rls_bestpractices.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Row-Level Security in the Database (Tableau Server help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/rls_datasource.htm
    type: official-docs
    accessed: 2026-12-23
created: 2026-12-23
---

# Row-Level Security in Tableau

**Row-level security (RLS)** in Tableau is any technique that filters the rows of a data source so that each
signed-in user sees only the data they are entitled to. Without it, everyone who can open a published workbook
sees all of its data; RLS narrows that per user while the content itself stays shared.[^s2] Tableau documents
several ways to do it, and they differ in who maintains the rules, where the filter runs and which licenses or
connection types they need.[^s1]

## The options

- **Manual user filter.** Each user is mapped to the values they may see, workbook by workbook. Tableau calls it convenient but costly to maintain, and it has to be repeated in every workbook.[^s1]
- **Dynamic user filter.** A calculated field compares `USERNAME()` with a security column in the data (for example a Manager field). It is less error prone than manual mapping and is the choice when no Data Management license is available.[^s1]
- **Entitlement table.** A separate table maps users (or roles) to the values they may see and is joined to the data. Tableau recommends it for new setups and notes it works with live connections and with extracts from 2018.3.[^s4]
- **Data policy.** Since Tableau 2021.4, a policy on a virtual connection filters rows on the server for every query. It is central and low-maintenance, needs Data Management, and is recommended wherever available.[^s1]
- **User attributes.** For embedded content, a Tableau connected app passes user attributes in its JWT; this needs a site setting on Tableau Cloud and content written with user attribute functions.[^s1]
- **RLS in the database.** The database enforces its own policies, which also protect non-Tableau clients, but this requires live queries and rules out extracts.[^s1]

## How entitlement-based RLS works

The recommended flow is that a user signs in with a distinct username, their entitlements are looked up, a user
function filters the data, and everyone uses a **published** rather than an embedded data source.[^s3] The
filter is typically a data source filter such as `[Username] = USERNAME()` kept to TRUE, and group-based rules
can use `ISMEMBEROF()`; usernames in the entitlement data must match the Tableau site username or full name.[^s3]

Tableau describes two shapes of entitlement table. A **full mapping** lists every entitlement at the deepest level
of granularity, which keeps joins simple. A **sparse** table uses NULL to mean "all" at a level of the hierarchy,
which cuts rows for senior users but makes the joins and filters more complex.[^s3] Tableau suggests denormalizing
all entitlement tables into one view for performance.[^s3]

## Live, extract and database-level enforcement

Extract-based RLS is generally faster to build and performs better than live RLS.[^s2] Use a multiple-table
extract with exactly two tables, the data and the entitlements, to avoid a join explosion; extract filters are
off for multiple-table extracts, so filter with custom SQL or a database view instead.[^s2] Single-table extracts
that test a delimited user list with `CONTAINS()` are only advised for versions before 2018.3 because string
matching is slow.[^s3]

Database-level RLS on Tableau Server comes in several forms: SQL Server impersonation (each Tableau user must exist
in the database), Kerberos constrained delegation, SAML delegation for SAP HANA, and initial SQL that sets a
session identity, such as Oracle VPD.[^s4] These need live connections, and Tableau says they are likely not
available on Tableau Cloud because usernames there are email addresses.[^s4] Tableau Bridge does not support SQL
Server impersonation through initial SQL.[^s4] For OLAP cubes, which lack data source filters and `USERNAME()`,
Kerberos is the recommended route.[^s4]

## Gotchas

- Lock down permissions: a user who can save, download or web edit a workbook can remove a workbook-level filter.[^s2]
- If the data source is embedded in a workbook and users can web edit or download it, the RLS is effectively gone.[^s4]
- Filter entitlements down to the current user before joining; joining first can multiply rows by the number of entitled users.[^s3]
- Initial SQL is not supported by every database and restricts cache sharing between users.[^s4]

## Connections

RLS is a security control **within** `kt:tableau`. Its most centralized form is the data policy of
`kt:tableau-virtual-connections`, licensed through `kt:tableau-data-management`.[^s1] User-attribute RLS
**integrates with** `kt:tableau-connected-apps`, which carry the attributes in their JWT.[^s1] The limits on
database RLS through `kt:tableau-bridge` make it relevant there too.[^s4] It applies `kt:principle-of-least-privilege`
and is a tool of `kt:data-governance`. It **contrasts with** `kt:salesforce-sharing-model`: Salesforce grants record
access from ownership and sharing rules inside the platform, while Tableau RLS is a filter that the workbook,
the published data source, the virtual connection or the database applies at query time.[^s1][^s3]

## Sources

[^s1]: Tableau (Salesforce), "Overview of Row-Level Security Options in Tableau" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/rls_options_overview.htm (accessed 2026-12-23)
[^s2]: Tableau (Salesforce), "Restrict Access at the Data Row Level" (Tableau Desktop help). https://help.tableau.com/current/pro/desktop/en-us/publish_userfilters.htm (accessed 2026-12-23)
[^s3]: Tableau (Salesforce), "RLS Best Practices for Data Sources and Workbooks" (Tableau Server help). https://help.tableau.com/current/server/en-us/rls_bestpractices.htm (accessed 2026-12-23)
[^s4]: Tableau (Salesforce), "Row-Level Security in the Database" (Tableau Server help). https://help.tableau.com/current/server/en-us/rls_datasource.htm (accessed 2026-12-23)
