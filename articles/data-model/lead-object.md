---
id: kt:lead-object
type: StandardObject
title: Lead Object
aliases: [Lead, Leads, Salesforce lead, Lead standard object, LeadStatus]
domain: data-model
summary: >-
  The standard object that stores an unqualified prospect as one record holding both person and company details,
  with a Status picklist and conversion fields that link to the account, contact and opportunity it becomes.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:lead-conversion, kt:web-to-lead, kt:queues, kt:merge-records, kt:person-accounts, kt:einstein-lead-scoring]
relations:
  - {predicate: consumedBy, object: kt:sales-cloud}
  - {predicate: dependsOn, object: kt:business-processes}
  - {predicate: integratesWith, object: kt:assignment-rules}
  - {predicate: integratesWith, object: kt:campaigns-and-campaign-members}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: coveredBy, object: kt:platform-administrator-certification}
  - {predicate: coveredBy, object: kt:sales-cloud-consultant-certification}
sources:
  - id: s1
    title: "Object Reference for the Salesforce Platform: Lead"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-lead.html
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Salesforce Field Reference: Lead"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-lead.html
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "Object Reference for the Salesforce Platform: LeadStatus"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_leadstatus.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Change Data Capture Developer Guide: Change Events for Lead Conversion"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-standard-objects-lead-conversion.html
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "Considerations for Converting Leads"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sales.leads_notes.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Guidelines for Mapping Custom Lead Fields for Lead Conversion"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.customize_mapleads_guidelines.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s7
    title: "Planning Your Leads Implementation"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sales.leads_plan_implementation.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s8
    title: "Track Prospects with Salesforce Leads"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/prospect-tracking-with-salesforce-leads-quick-look/track-prospects-with-salesforce-leads
    type: official-learning
    accessed: 2026-12-17
  - id: s9
    title: "Salesforce Certified Platform Administrator Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298966&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-17
  - id: s10
    title: "Salesforce Certified Agentforce Sales Consultant Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298976&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-17
created: 2026-12-17
---

# Lead Object

The **Lead** object represents a prospect.[^s1] It holds people and companies that might buy but haven't been qualified yet. Once a prospect qualifies, the lead is converted into an account, a contact and, optionally, an opportunity.[^s8] This article covers the record itself: its fields, statuses, access and behavior in the API. The conversion process has its own node, [[kt:lead-conversion]].

## Key fields

A lead is deliberately flat. Person details and company details sit on the same record instead of being split between a contact and an account.[^s2]

- **LastName** (up to 80 characters) and **Company** (up to 255) are the core required fields.[^s1][^s2] Company has one exception, covered under person accounts below.
- **Status** is a picklist that tracks progress. Its values are defined by the LeadStatus object.[^s1]
- **LeadSource**, **Rating** and **Industry** are picklists used to classify the prospect.[^s1][^s2]
- **IsConverted** is false by default. **ConvertedAccountId**, **ConvertedContactId**, **ConvertedOpportunityId** and **ConvertedDate** record what the lead became and when.[^s1]
- **IsUnreadByOwner** is true until the owner views or edits the lead, which helps reps find untouched records.[^s1]
- **MasterRecordId** is filled on a lead deleted by a merge and holds the ID of the surviving record.[^s1]
- **HasOptedOutOfEmail** stores the email opt-out. **IndividualId** links to the data privacy record when that feature is enabled.[^s1]

## Status and LeadStatus

Each status value is marked as converted or unconverted, and several values can count as converted.[^s3] Code should look up the matching LeadStatus record and test its converted flag, not compare Status with a fixed word.[^s3]

Changing Status isn't the same as converting. Setting it to a converted value through the API won't convert the lead; that takes a `convertLead()` call.[^s1]

## Ownership and access

Imported and web-generated leads can be assigned automatically to users or queues, and queue members can then take ownership.[^s7] API clients trigger assignment rules with the AssignmentRuleHeader, setting either a rule ID or the use-default-rule flag, but not both.[^s1]

Leads have an org-wide sharing setting with a choice that includes transfer rights: Public Read/Write/Transfer. The others are Public Read/Write, Public Read Only and Private.[^s7] Sharing rows are stored in LeadShare, and tracked field changes in LeadHistory.[^s2]

## Limits and gotchas

- **Converted leads are read-only.** Updating one needs the View and Edit Converted Leads permission. They can still be queried through the API.[^s1]
- **Converted leads still count in reports.** Users who can't open them will see them in lead reports, so filter on the converted flag when counting open leads.[^s5]
- **A blank Company changes the outcome.** With person accounts enabled, a lead with no Company converts to a person account.[^s1]
- **Title can block that conversion.** The field allows 128 characters, but converting to a person account fails when it holds more than 80.[^s1]
- **Custom fields need a mapping.** Each target field accepts one source field, and it must be of equal or greater length.[^s6]
- **Mapped fields are locked.** You can't delete a mapped field or change its type until you remove the mapping.[^s6]
- **Pending automation blocks conversion.** A lead with an active approval process or pending workflow actions can't be converted.[^s5]
- **Heavy activity can hit limits.** Converting a lead that has many tasks or events, or that fires triggers, can exceed Apex governor limits.[^s5]

## Integration

LeadChangeEvent has been available since API version 44.0.[^s1] When a conversion creates all three records, Change Data Capture sends four events in one transaction: account create, contact create, opportunity create, then lead update.[^s4] The lead update carries the new status, the converted flag and date, and the three converted IDs, so a subscriber can link the old and new records without another query.[^s4]

## When to use it (and when not)

Use leads when unqualified prospects need to stay apart from real customers. This suits companies where one team generates leads and another works accounts, contacts and opportunities.[^s8] Agree on what "qualified" means first, because the criteria are specific to each company.[^s8]

Leads fit less well when people already belong to known accounts. On conversion, mapped lead values fill only the empty fields of an existing account or contact and never overwrite what is there, so newer details captured on the lead can be left behind.[^s5] In that case, adding a contact and an opportunity directly avoids the duplicate record.

## Connections

- **broader** [[kt:standard-objects]]: Lead is part of the standard object reference.[^s1]
- **related** [[kt:lead-conversion]]: the process that fills the converted fields. [[kt:person-accounts]] changes its result when Company is blank.[^s1]
- **consumedBy** [[kt:sales-cloud]], where a lead is the first stage before accounts and opportunities.[^s8]
- **dependsOn** [[kt:business-processes]]: lead processes work on the Status picklist, whose values come from LeadStatus.[^s3]
- **integratesWith** [[kt:assignment-rules]], and **related** [[kt:queues]] and [[kt:web-to-lead]]: how leads arrive and reach an owner.[^s7]
- **integratesWith** [[kt:campaigns-and-campaign-members]]: campaign membership moves to the new contact on conversion.[^s5]
- **integratesWith** [[kt:change-data-capture]] through LeadChangeEvent.[^s4]
- **related** [[kt:merge-records]] through MasterRecordId, and [[kt:einstein-lead-scoring]]: the lead references a record that holds its score.[^s1]
- **coveredBy** [[kt:platform-administrator-certification]], whose guide lists leads, lead convert and lead assignment rules.[^s9]
- **coveredBy** [[kt:sales-cloud-consultant-certification]], whose guide covers the process from lead to close.[^s10]

## Sources

[^s1]: Salesforce Developers, "Object Reference for the Salesforce Platform: Lead". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-lead.html (accessed 2026-12-17)
[^s2]: Salesforce Developers, "Salesforce Field Reference: Lead". https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-lead.html (accessed 2026-12-17)
[^s3]: Salesforce Developers, "Object Reference for the Salesforce Platform: LeadStatus". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_leadstatus.htm (accessed 2026-12-17)
[^s4]: Salesforce Developers, "Change Data Capture Developer Guide: Change Events for Lead Conversion". https://developer.salesforce.com/docs/platform/change-data-capture/guide/cdc-standard-objects-lead-conversion.html (accessed 2026-12-17)
[^s5]: Salesforce Help, "Considerations for Converting Leads". https://help.salesforce.com/s/articleView?id=sales.leads_notes.htm&type=5 (accessed 2026-12-17)
[^s6]: Salesforce Help, "Guidelines for Mapping Custom Lead Fields for Lead Conversion". https://help.salesforce.com/s/articleView?language=en_US&id=sales.customize_mapleads_guidelines.htm&type=5 (accessed 2026-12-17)
[^s7]: Salesforce Help, "Planning Your Leads Implementation". https://help.salesforce.com/s/articleView?id=sales.leads_plan_implementation.htm&language=en_US&type=5 (accessed 2026-12-17)
[^s8]: Trailhead, "Track Prospects with Salesforce Leads". https://trailhead.salesforce.com/content/learn/modules/prospect-tracking-with-salesforce-leads-quick-look/track-prospects-with-salesforce-leads (accessed 2026-12-17)
[^s9]: Salesforce Help, "Salesforce Certified Platform Administrator Exam Guide". https://help.salesforce.com/s/articleView?id=005298966&language=en_US&type=1 (accessed 2026-12-17)
[^s10]: Salesforce Help, "Salesforce Certified Agentforce Sales Consultant Exam Guide". https://help.salesforce.com/s/articleView?id=005298976&language=en_US&type=1 (accessed 2026-12-17)
