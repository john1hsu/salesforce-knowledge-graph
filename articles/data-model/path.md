---
id: kt:path
type: Feature
title: Path
aliases: [Sales Path, Salesforce Path, PathAssistant, path assistant, Guidance for Success, path celebrations]
domain: data-model
summary: >-
  A Lightning Experience component that shows a record's progress through the values of a picklist such as
  Opportunity Stage or Lead Status as a chevron bar, with per-step key fields, guidance and optional celebrations,
  configured as one path per object, record type and picklist combination.
release: "Winter '27"
status: current
broader: [kt:business-processes]
related: [kt:record-types, kt:picklist-fields, kt:lightning-app-builder, kt:sales-cloud, kt:salesforce-mobile-app, kt:in-app-guidance]
relations:
  - {predicate: configuredVia, object: kt:tooling-api}
  - {predicate: dependsOn, object: kt:record-types}
sources:
  - id: s1
    title: "Guide Users with Path"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=path_overview.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Leads and Opportunities for Lightning Experience: Visualize Success with Path and Kanban"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/visualize-success-with-path-and-kanban
    type: official-learning
    accessed: 2026-11-29
  - id: s3
    title: "Optimize Salesforce for Selling: Optimize Sales Processes with Path in Salesforce"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sales_admin_optimize_salesforce_for_selling/sales_admin_optimize_for_selling_unit_1
    type: official-learning
    accessed: 2026-11-29
  - id: s4
    title: "Customize a Sales Path for Your Team: Customize Opportunity Stages"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team/customize-opportunity-stages
    type: official-learning
    accessed: 2026-11-29
  - id: s5
    title: "Tooling API Developer Guide: PathAssistant"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_pathassistant.htm
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# Path

Path is the chevron-shaped progress bar that sits near the top of a Lightning record page and walks users through the values of a picklist, such as the stages of an opportunity or the statuses of a lead.[^s1][^s2] Each step can show a few key fields and some coaching text (labelled Guidance for Success), so reps see what to capture and how to move a deal or lead forward without leaving the record.[^s2][^s4] Path is available in Lightning Experience in Essentials, Group, Professional, Enterprise, Performance, Unlimited and Developer editions, and it also appears on Lightning record pages in the Salesforce mobile app.[^s1]

## How it works

**Supported objects.** Salesforce Help lists accounts (business and person accounts), assets, campaigns, cases, contacts, contracts, fulfillment orders, leads, opportunities, orders, product service campaigns and their items, quotes, service appointments, service contracts, work orders, work order line items and custom objects.[^s1] Setting it up requires the Customize Application or Modify All Data permission.[^s1]

**Setup.** An admin turns on Path from Path Settings in Setup, then creates a path by naming it, picking the object and record type, and choosing the picklist that defines the steps.[^s1][^s3] Salesforce models one path for each combination of object, picklist and record type, so a team with two opportunity record types needs two paths.[^s1] On the next screen each step gets its key fields and guidance; the path is then activated now or later.[^s2][^s3] Finally the admin places the path on the relevant Lightning record pages.[^s1]

**Worked example.** Trailhead's sales-path project builds a North American sales path on the opportunity Stage picklist for a B2B opportunity record type, then adds key fields per stage: Account Name, Expected Revenue, Lead Source and Next Step on Prospecting, and Close Date and Amount on Qualification.[^s4] Because the path is tied to a record type, the stages it shows follow that record type's sales process, which is how business processes and Path fit together.[^s1][^s4]

**Using it.** Users advance with Mark Status as Complete, or click another step and choose Mark Current Status to jump to it.[^s2] Admins can switch on celebrations, an on-screen confetti animation, for chosen picklist values such as Closed Won, and set how often it plays.[^s2][^s4]

**As metadata.** In the Tooling API a path is the `PathAssistant` object, introduced in API version 36.0.[^s5] Its fields include `SobjectType`, `SobjectProcessField` (for example `OpportunityStage` or `LeadStatus`), `IsActive`, `IsMasterRecordType` and a `Metadata` complex value holding the step definitions.[^s5] It supports create, update, upsert, delete, query and retrieve over SOAP, and the matching REST methods, so paths can be scripted rather than clicked.[^s5]

## Limits and gotchas

- **Key fields and guidance.** Each step takes up to five key fields and up to 1,000 characters of guidance.[^s2]
- **One path per combination.** A new record type or a new picklist on the same object means another path to build and maintain.[^s1]
- **Stale API reference values.** The Tooling API page still describes `SobjectType` as accepting Opportunity, Lead, Quote or a custom object, a shorter list than Help's supported objects.[^s1][^s5]
- **Single-record queries.** The Tooling API returns `FullName` and `Metadata` only when the query result has no more than one record.[^s5]
- **Placement is separate.** Activating a path doesn't show it; the Path component must be on the Lightning record page.[^s1]

## When to use it (and when not)

Use Path when a record moves through ordered stages and users need stage-specific prompts: it puts the next required fields and team best practice at the point of work.[^s2][^s3] Its key fields and guidance prompt users but don't block a stage change, so required data still needs validation rules or automation. Kanban views of the same picklist, covered in the same Trailhead unit, give a list-level view of the pipeline while Path works on a single record.[^s2]

## Connections

Path is the visible face of **business processes**, its broader node: a sales or lead process filters the picklist values a path shows.[^s4] It **depends on record types**, since every path is created per record type, and its steps are the values of a **picklist field**.[^s1] Admins place it with **Lightning App Builder** on record pages, and it renders in the **Salesforce mobile app**.[^s1] It is most associated with **Sales Cloud** leads and opportunities.[^s3] Programmatically it is **configured via** the **Tooling API** as the `PathAssistant` object.[^s5] **In-app guidance** is a related coaching tool: Path gives permanent per-stage guidance on the record, while in-app guidance delivers prompts and walkthroughs.

## Sources

[^s1]: Salesforce Help, "Guide Users with Path". https://help.salesforce.com/apex/HTViewHelpDoc?id=path_overview.htm (accessed 2026-11-29)
[^s2]: Trailhead, "Leads and Opportunities for Lightning Experience: Visualize Success with Path and Kanban". https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/visualize-success-with-path-and-kanban (accessed 2026-11-29)
[^s3]: Trailhead, "Optimize Salesforce for Selling: Optimize Sales Processes with Path in Salesforce". https://trailhead.salesforce.com/content/learn/modules/sales_admin_optimize_salesforce_for_selling/sales_admin_optimize_for_selling_unit_1 (accessed 2026-11-29)
[^s4]: Trailhead, "Customize a Sales Path for Your Team: Customize Opportunity Stages". https://trailhead.salesforce.com/content/learn/projects/customize-a-sales-path-for-your-team/customize-opportunity-stages (accessed 2026-11-29)
[^s5]: Salesforce Developers, "Tooling API Developer Guide: PathAssistant". https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_pathassistant.htm (accessed 2026-11-29)
