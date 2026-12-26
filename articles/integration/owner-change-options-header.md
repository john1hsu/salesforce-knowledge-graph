---
id: kt:owner-change-options-header
type: Feature
title: OwnerChangeOptions
aliases: [OwnerChangeOptions header, OwnerChangeOptions SOAP header, OwnerChangeOption, OwnerChangeOptionType, setOwnerChangeOptions]
domain: integration
summary: >-
  The SOAP API header for update() and upsert() that says what happens to related records, teams and
  access when an API call changes a record's owner: transfer open activities, notes and attachments,
  opportunities, cases, contracts, orders or Knowledge article versions, keep or drop account and
  opportunity teams, and email the new owner. The Tooling API object OwnerChangeOptionInfo lists the
  options each object supports.
release: "Winter '27"
status: current
broader: [kt:soap-api, kt:salesforce-apis]
related: [kt:record-ownership, kt:mass-transfer-records, kt:email-header, kt:allornone-header, kt:sforce-auto-assign-header]
relations:
  - {predicate: dependsOn, object: kt:account-teams}
  - {predicate: dependsOn, object: kt:opportunity-teams}
  - {predicate: queriedWith, object: kt:tooling-api}
sources:
  - id: s1
    title: "OwnerChangeOptions (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_ownerchangeoptions.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "OwnerChangeOptionInfo (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_ownerchangeoptioninfo.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "The Development Benefits of Classic Features Coming to Lightning"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2019/03/the-development-benefits-of-classic-features-coming-to-lightning
    type: official-blog
    accessed: 2026-12-26
created: 2026-12-26
---

# OwnerChangeOptions

`OwnerChangeOptions` is a SOAP API header that controls the side effects of changing a record's owner through the API. When a user changes an account's owner in the UI, checkboxes decide whether open opportunities, cases, activities and attachments move with it; this header gives an `update()` or `upsert()` call the same choices. It has been available with options since API version 35.0.[^s1]

## How it works

The header carries one field, `options`, an array of `OwnerChangeOption` entries. Each entry has a `type` (a value of the `OwnerChangeOptionType` enum) and an `execute` Boolean: `true` performs that action, `false` skips it.[^s1] In the Java sample from the SOAP guide, the caller sets three options to true (transfer owned open opportunities, open activities, and notes and attachments), calls `setOwnerChangeOptions`, and then updates the account's `OwnerId`.[^s1] The same sample notes that, by default, an account owner change does not move its activities, notes or attachments.[^s1]

## Main option groups

The enum has 18 values. Most apply to accounts, and several have their own minimum API version.[^s1]

- Access and notice: `EnforceNewOwnerHasReadAccess` (API 36.0+) requires the new owner to have at least read access, and `SendEmail` emails the new owner; `SendEmail` defaults to false.[^s1]
- Account-related records: options transfer the account's contacts, contracts, draft orders, owned open and closed opportunities, other users' open opportunities, and owned open or all cases.[^s1]
- Dependencies between options: `TransferAllOwnedCases` needs `TransferOwnedOpenCases`, and `TransferOthersOpenOpportunities` needs `TransferOwnedOpenOpportunities`.[^s1]
- Teams: `KeepAccountTeam` (accounts) and `KeepSalesTeam` (opportunities) keep the team on owner change, and both default to false, so the team is deleted.[^s1]
- Previous owner's access: `KeepSalesTeamGrantCurrentOwnerReadWriteAccess` gives the previous opportunity owner read/write access, and only works when `KeepSalesTeam` is true.[^s1]
- Content: `TransferNotesAndAttachments` moves notes, attachments and Google Docs (if false, the original owner keeps them), and `TransferOpenActivities` moves open activities.[^s1]
- Knowledge: three options move a draft article's published version, archived versions, or all versions in the draft's language along with the draft.[^s1]

Account team members added through a group are removed even when `KeepAccountTeam` is true; the keep applies to members added by an admin, the account owner, or someone above them in the role hierarchy.[^s1]

## Limits and gotchas

When one call changes the owner of several accounts, every account must share the same old owner and the same new owner; different owners need separate requests.[^s1] Many options default to false, so an integration that only sets `OwnerId` can silently drop account and opportunity teams and leave related records with the old owner. Set each option you care about explicitly.[^s1] Option availability differs by object, which is why the Tooling API exposes the list (see below).[^s2]

## Discovering options per object

The Tooling API object `OwnerChangeOptionInfo` (API 35.0+) describes the default and optional actions for an owner change. It supports `describeSObjects()` and `query()`, and users need the View Setup and Configuration permission to read it.[^s2] Its fields include `Name`, `Label`, `DefaultValue` (the UI checkbox default), `IsEditable` (whether the option can be changed through the OwnerChangeOptions header), `EntityDefinitionId` and, from API 44.0, `ParentId` for nested options.[^s2] Query it filtered by `EntityDefinition` to see which options an object such as Contact or Opportunity offers. Retrieve `DurableId` each time, because it can change between releases.[^s2]

## History

The two opportunity-team options arrived in Winter '19 to support the Lightning Experience opportunity Change Owner experience. Before then, an integration had to transfer ownership and then remove team members, or re-add the previous owner, in separate calls.[^s3] The same post notes that Spring '19 brought similar API options for account owner changes.[^s3]

## Connections

OwnerChangeOptions is one of the **SOAP API** headers within the **Salesforce APIs**, alongside **EmailHeader**, **AllOrNoneHeader** and the **Sforce-Auto-Assign Header**, each of which changes how one call behaves.[^s1] It is the API-side control for **record ownership** changes made through `update()` or `upsert()`,[^s1] and a programmatic relative of the admin tool for **mass transfer of records**. Its keep options depend on **account teams** and **opportunity teams**.[^s1][^s3] The option catalog for each object is queried with the **Tooling API** through `OwnerChangeOptionInfo`.[^s2]

## Sources

[^s1]: Salesforce Developers, "OwnerChangeOptions" (SOAP Headers, SOAP API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_ownerchangeoptions.htm (accessed 2026-12-26)
[^s2]: Salesforce Developers, "OwnerChangeOptionInfo" (Tooling API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_ownerchangeoptioninfo.htm (accessed 2026-12-26)
[^s3]: Salesforce Developers Blog, "The Development Benefits of Classic Features Coming to Lightning" (March 25, 2019). https://developer.salesforce.com/blogs/2019/03/the-development-benefits-of-classic-features-coming-to-lightning (accessed 2026-12-26)
