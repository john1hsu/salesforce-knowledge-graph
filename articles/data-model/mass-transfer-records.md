---
id: kt:mass-transfer-records
type: Tool
title: Mass Transfer Records
aliases: [Mass Transfer Records tool, mass transfer tool, Transfer Accounts wizard, Transfer Leads wizard]
domain: data-model
summary: >-
  The Setup tool that reassigns ownership of many accounts, leads, service contracts or custom object records from
  one user (or, for leads, a queue) to another in one pass, optionally carrying related records with them; the
  point-and-click counterpart to list-view Change Owner, Data Import Wizard updates and Data Loader owner changes.
release: "Winter '27"
status: current
broader: [kt:data-management, kt:record-ownership]
related: [kt:mass-delete-records, kt:queues, kt:account-teams, kt:opportunity-teams, kt:divisions, kt:soap-api]
relations:
  - {predicate: alternativeTo, object: kt:data-loader}
  - {predicate: alternativeTo, object: kt:data-import-wizard}
  - {predicate: dependsOn, object: kt:sharing-rules}
sources:
  - id: s1
    title: "Mass Transfer Records"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.admin_transfer.htm&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "Transfer Records"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.data_about_transfer.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "Change the Owner or Status of Multiple Leads at Once (Knowledge Article 000385346)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385346&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "OwnerChangeOptions Header (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-header-ownerchangeoptions.html
    type: official-docs
    accessed: 2026-12-06
  - id: s5
    title: "Mass Transfer Ownership of Opportunities, Cases, and Activities Using Data Loader (Knowledge Article 000385678)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385678&type=1&language=en_US
    type: official-docs
    accessed: 2026-12-06
  - id: s6
    title: "Mass Update Salesforce Account Owner with Data Import Wizard (Knowledge Article 000387231)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000387231&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-06
  - id: s7
    title: "Transferring Multiple Records Between Divisions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.admin_divisionchange.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-06
created: 2026-12-06
---
# Mass Transfer Records

**Mass Transfer Records** is a Setup tool that moves ownership of many records from one user to another in a single
operation. It covers accounts, leads, service contracts and custom objects, and leads can also be handed to a
queue.[^s1] It is the usual answer when a sales rep leaves or territories are redrawn and an admin needs to reassign a
book of business without exporting a spreadsheet. In Lightning Experience it lives under Setup, Data, Mass Transfer
Records; in Salesforce Classic it sits under Data Management.[^s3]

## How it works

The admin picks the record type to transfer, names the current owner ("Transfer from") and the new owner
("Transfer to"), narrows the set with field criteria, clicks Find, ticks the matching records and clicks
Transfer.[^s1] If the org uses divisions, the tool can also move transferred records into the new owner's default
division.[^s1] Re-parenting records between divisions without changing owners is a separate tool, Mass Division
Transfer, which needs Modify All Data and queues any request of 5,000 or more records for background
processing.[^s7]

Transferring accounts is where the tool earns its keep, because an account owner change can drag related work along.
When transferring accounts the tool offers options for the account's opportunities, cases and teams, so an admin
decides whether open and closed opportunities, open and closed cases, the account team and opportunity teams move or
stay.[^s1] The same choices exist for integrations in the SOAP API's `OwnerChangeOptions` header, which spells out
what each one means:[^s4]

- `TransferOwnedOpenOpportunities` and `TransferOthersOpenOpportunities` move open opportunities owned by the account owner and, optionally, by other users.[^s4]
- `TransferOwnedClosedOpportunities`, `TransferOwnedOpenCases` and `TransferAllOwnedCases` move closed opportunities and the owner's cases.[^s4]
- `KeepAccountTeam` and `KeepSalesTeam` default to `false`, so account and opportunity teams are dropped unless kept.[^s4]
- `TransferContacts`, `TransferContracts`, `TransferOrders`, `TransferOpenActivities` and `TransferNotesAndAttachments` move related records.[^s4]
- `SendEmail` notifies the new owner, and `EnforceNewOwnerHasReadAccess` requires the new owner to be able to read the record.[^s4]

In the API, every account in one request must share the same old owner and the same new owner.[^s4]

## Permissions

Mass ownership changes are gated per object. Accounts need Transfer Record plus Edit on accounts; leads need Transfer
Leads, or Transfer Record plus Edit on leads; custom objects need Transfer Record plus Edit on the object.[^s2]
Accounts with external-user contacts also need Manage Roles or Manage External Users, and partner accounts need
Manage Users or Manage External Users.[^s2] Transfer Record alone does not let a user change the owner of a single
record they cannot otherwise edit.[^s2] The new-owner-must-have-Read rule that applies to the list-view Change Owner
action does not apply to Mass Transfer.[^s2]

## Limits and gotchas

- Not every object is in scope: opportunities, cases and activities cannot be bulk-transferred with the Mass Transfer tool, so Salesforce points admins to Data Loader for those.[^s5]
- Inactive users complicate things: moving records to or from an inactive owner needs Update Records with Inactive Owners, and parts of that path are API-only or Classic-only.[^s2]
- Keeping the account team is not absolute: team members added by users with group-based access are removed even when the team is kept.[^s4]
- Duplicate selections in one pass cause errors, and large reassignments are better done with Data Loader.[^s1][^s5]

## When to use it vs. alternatives

For a handful of leads, cases or custom object records already in a list view, the **Change Owner** list-view action
is quicker; lead list views display at most 2,000 records.[^s3] When ownership must change for several old owners at
once, the **Data Import Wizard** can update the owner column for many users from one CSV, matched by Salesforce
ID.[^s6] **Data Loader** handles the objects Mass Transfer does not and very large volumes.[^s5] Integrations use the
SOAP API with `OwnerChangeOptions` to reproduce the tool's related-record choices.[^s4] Mass Transfer stays the best
fit when one user's accounts must move together with their opportunities, cases and teams.[^s1][^s4]

## Connections

Mass Transfer Records is a **data management** tool and a bulk operation on **record ownership**, its two broader
nodes.[^s1][^s2] It is a sibling of **Mass Delete Records**, another Setup data tool, and an **alternative to Data
Loader** and the **Data Import Wizard** for owner changes.[^s5][^s6] Leads can move to **queues**; account transfers
can keep or drop **account teams** and **opportunity teams**; and the separate division option ties it to
**divisions**.[^s1][^s7] Because sharing-rule access is based on who owns a record it **depends on sharing rules**, and its
related-record behaviour is mirrored by the **SOAP API** `OwnerChangeOptions` header.[^s2][^s4]

## Sources

[^s1]: Salesforce Help, "Mass Transfer Records". https://help.salesforce.com/s/articleView?language=en_US&id=platform.admin_transfer.htm&type=5 (accessed 2026-12-06)
[^s2]: Salesforce Help, "Transfer Records". https://help.salesforce.com/s/articleView?id=xcloud.data_about_transfer.htm&amp=&type=5 (accessed 2026-12-06)
[^s3]: Salesforce Help, "Change the Owner or Status of Multiple Leads at Once". https://help.salesforce.com/s/articleView?id=000385346&language=en_US&type=1 (accessed 2026-12-06)
[^s4]: Salesforce Developers, "OwnerChangeOptions Header". https://developer.salesforce.com/docs/platform/api/guide/sforce-api-header-ownerchangeoptions.html (accessed 2026-12-06)
[^s5]: Salesforce Help, "Mass Transfer Ownership of Opportunities, Cases, and Activities Using Data Loader". https://help.salesforce.com/s/articleView?id=000385678&type=1&language=en_US (accessed 2026-12-06)
[^s6]: Salesforce Help, "Mass Update Salesforce Account Owner with Data Import Wizard". https://help.salesforce.com/s/articleView?id=000387231&language=en_US&type=1 (accessed 2026-12-06)
[^s7]: Salesforce Help, "Transferring Multiple Records Between Divisions". https://help.salesforce.com/s/articleView?id=sf.admin_divisionchange.htm&language=en_US&type=5 (accessed 2026-12-06)
