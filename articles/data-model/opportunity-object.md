---
id: kt:opportunity-object
type: StandardObject
title: Opportunity Object
aliases: [Opportunity, Opportunities, Salesforce opportunity, Opportunity standard object, OpportunityStage, OpportunityHistory]
domain: data-model
summary: >-
  The standard object that stores a sale or pending deal, tracked through a Stage picklist whose values carry a
  default probability, a forecast category and closed and won flags, with stage history kept in OpportunityHistory.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:opportunity-products, kt:contact-roles, kt:opportunity-teams, kt:opportunity-splits, kt:path, kt:lead-object]
relations:
  - {predicate: consumedBy, object: kt:sales-cloud}
  - {predicate: dependsOn, object: kt:business-processes}
  - {predicate: dependsOn, object: kt:role-hierarchy}
  - {predicate: integratesWith, object: kt:collaborative-forecasts}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: coveredBy, object: kt:platform-administrator-certification}
sources:
  - id: s1
    title: "Object Reference for the Salesforce Platform: Opportunity"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_opportunity.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Object Reference for the Salesforce Platform: OpportunityStage"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_opportunitystage.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Object Reference for the Salesforce Platform: OpportunityHistory"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-opportunityhistory.html
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Salesforce Field Reference: Opportunity"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-opportunity.html
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Opportunity Fields"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.opp_fields.htm&type=5
    type: official-docs
    accessed: 2026-12-23
  - id: s6
    title: "Edit or Delete Opportunity Stage Names in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000384827&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-23
  - id: s7
    title: "Calculate Salesforce Opportunity Amount and Quote Total Price"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385918&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-23
  - id: s8
    title: "Deal Tracking with Salesforce Opportunities: Quick Look"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/deal-tracking-with-salesforce-opportunities-quick-look/close-more-sales-deals-with-opportunities
    type: official-learning
    accessed: 2026-12-23
  - id: s9
    title: "Salesforce Certified Platform Administrator Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298966&type=1
    type: official-learning
    accessed: 2026-12-23
created: 2026-12-23
---

# Opportunity Object

The **Opportunity** object represents a sale or a pending deal.[^s1] Trailhead calls opportunities deals in progress: records that track a deal from first qualification to a won or lost close.[^s8] This article covers the record itself; line items, teams, splits and contact roles have their own nodes.

## Key fields

- **Name** (up to 120 characters), **CloseDate**, **StageName** and the account are required in the user interface.[^s4][^s5]
- **StageName** is a picklist that can hold up to 100 values. Admins map each stage to a forecast category.[^s5]
- **Amount** is the estimated sale amount, and **Probability** is a whole-number percentage.[^s4][^s5] **Expected Revenue** is calculated from those two fields.[^s5]
- **IsClosed**, **IsWon** and **HasOpportunityLineItem** are booleans. **ForecastCategory** and **ForecastCategoryName** hold the forecast bucket.[^s4]
- **PushCount**, **LastStageChangeDate** and **LastStageChangeInDays** (Days In Stage) show how a deal has slipped or stalled.[^s4]
- **FiscalQuarter**, **FiscalYear** and **Fiscal** (Fiscal Period) derive from the close date, and **SyncedQuoteId** points at the one quote that syncs.[^s4][^s5]
- **Type** and **LeadSource** are picklists whose values can be up to 40 characters, and **NextStep** holds up to 255.[^s5]

## Stages, probability and forecast category

Each stage value is stored as an **OpportunityStage** row with a default probability, a forecast category and the IsClosed and IsWon flags.[^s2] Several stages can be closed and several can be won. So code should query OpportunityStage and check those flags, rather than compare StageName with a fixed word.[^s2] The object is read-only through the API, and inactive stages stay for history.[^s2]

Changing the stage always updates Probability, even when the field is read-only on the layout. Users with edit access can still override it.[^s5] In a before trigger, setting only the stage makes the forecast category default to that stage's category. Setting both keeps both values as given.[^s1] When an open deal moves to a Closed/Won stage and its close date is in the future, the date is reset to the current UTC date.[^s5]

A stage name can't be edited in place. Admins can edit its type, probability or forecast category. To rename a stage, they replace it with a new value, which updates all existing opportunity records.[^s6] Deleting a stage moves its opportunities to a chosen replacement. If no replacement is chosen, the stage becomes inactive. Historical stage values stay as they were.[^s6] With several sales processes, each new stage must also be added to a sales process, or it won't show in the picklist.[^s6]

## History

**OpportunityHistory** records stage history. A new row is written whenever Amount, Probability, StageName or CloseDate changes, and each row stores the current values of all four.[^s3] Changes to other fields go to OpportunityFieldHistory.[^s3] OpportunityHistory is read-only, respects field-level security on the parent and is deleted with the opportunity.[^s3] Since API 50.0 it also keeps the Amount and Close Date values from before the change.[^s3]

## Ownership and access

The **Private** checkbox limits an opportunity to its owner, users above the owner in the role hierarchy, and admins.[^s5] Making an opportunity private removes its teams, splits and sharing. It also stops Big Deal alerts, workflow rules and after-save record-triggered flows from firing for it.[^s5] Private opportunities aren't available in Group or Personal Edition.[^s5] Sharing rows live in OpportunityShare, and change events in OpportunityChangeEvent, available since API 44.0.[^s1]

## Limits and gotchas

- **Products take over Amount.** Once an opportunity has products, Amount is the sum of their totals. You change it by editing the products' price or quantity.[^s5]
- **Rounding happens once.** Line totals are summed unrounded and then rounded, so Amount can differ by a cent from adding the displayed totals.[^s7]
- **Changing the price book deletes products.** Amount doesn't change until the products are removed.[^s5]
- **Changing the account removes partners.** All entries in the Partners related list are deleted.[^s5]
- **Currency changes need empty line items.** With multiple currencies, delete the products before editing the opportunity currency.[^s5]
- **Child changes fire parent automation.** When updating a product or schedule changes the parent, its validation rules, workflow rules and triggers run.[^s1]

## When to use it (and when not)

Use opportunities for qualified deals with a value, a close date and a sales stage. Reps move them along the path at the top of the record and close them as won or lost.[^s8] Unqualified prospects belong on leads, and conversion can create the opportunity when they qualify.[^s1] Keep the Stage picklist in step with how the team really decides a deal has moved on. Rename values with Replace rather than creating near-duplicates, because history keeps the old names.[^s6]

## Connections

- **broader** [[kt:standard-objects]]: Opportunity is part of the standard object reference.[^s1]
- **related** [[kt:opportunity-products]], which drive Amount and Quantity, and [[kt:lead-object]], whose conversion can create an opportunity.[^s1][^s5]
- **related** [[kt:opportunity-teams]], [[kt:opportunity-splits]] and [[kt:contact-roles]]: the first two are removed when a deal is made private.[^s5][^s8]
- **related** [[kt:path]]: the stage bar that reps use to move a deal forward.[^s8]
- **consumedBy** [[kt:sales-cloud]], where opportunities are the core deal record.[^s8]
- **dependsOn** [[kt:business-processes]]: sales processes decide which stages each record type can use.[^s6]
- **dependsOn** [[kt:role-hierarchy]]: it decides who above the owner sees private deals.[^s5]
- **integratesWith** [[kt:collaborative-forecasts]] through forecast categories, and [[kt:change-data-capture]] through OpportunityChangeEvent.[^s1][^s5]
- **coveredBy** [[kt:platform-administrator-certification]], whose guide names opportunities in the sales process objective.[^s9]

## Sources

[^s1]: Salesforce Developers, "Object Reference for the Salesforce Platform: Opportunity". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_opportunity.htm (accessed 2026-12-23)
[^s2]: Salesforce Developers, "Object Reference for the Salesforce Platform: OpportunityStage". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_opportunitystage.htm (accessed 2026-12-23)
[^s3]: Salesforce Developers, "Object Reference for the Salesforce Platform: OpportunityHistory". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-opportunityhistory.html (accessed 2026-12-23)
[^s4]: Salesforce Developers, "Salesforce Field Reference: Opportunity". https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-opportunity.html (accessed 2026-12-23)
[^s5]: Salesforce Help, "Opportunity Fields". https://help.salesforce.com/s/articleView?language=en_US&id=sales.opp_fields.htm&type=5 (accessed 2026-12-23)
[^s6]: Salesforce Help, "Edit or Delete Opportunity Stage Names in Salesforce". https://help.salesforce.com/s/articleView?id=000384827&language=en_US&type=1 (accessed 2026-12-23)
[^s7]: Salesforce Help, "Calculate Salesforce Opportunity Amount and Quote Total Price". https://help.salesforce.com/s/articleView?id=000385918&language=en_US&type=1 (accessed 2026-12-23)
[^s8]: Trailhead, "Deal Tracking with Salesforce Opportunities: Quick Look". https://trailhead.salesforce.com/content/learn/modules/deal-tracking-with-salesforce-opportunities-quick-look/close-more-sales-deals-with-opportunities (accessed 2026-12-23)
[^s9]: Salesforce Help, "Salesforce Certified Platform Administrator Exam Guide". https://help.salesforce.com/s/articleView?id=005298966&type=1 (accessed 2026-12-23)
