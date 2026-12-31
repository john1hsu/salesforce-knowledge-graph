---
id: kt:opportunity-competitors
type: Feature
title: Opportunity Competitors
aliases: [OpportunityCompetitor, Competitors related list, competitor tracking, track competitors, Define Competitors]
domain: data-model
summary: >-
  The standard Competitors related list on opportunities, backed by the OpportunityCompetitor object, which records
  each rival company on a deal along with its strengths and weaknesses, using names from an admin-defined
  competitor list or typed in by the rep.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:opportunity-object]
related: [kt:account-partners, kt:contact-roles, kt:reports-and-dashboards, kt:picklist-fields, kt:validation-rules]
relations:
  - {predicate: consumedBy, object: kt:sales-cloud}
  - {predicate: alternativeTo, object: kt:custom-fields}
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
sources:
  - id: s1
    title: "Track Your Competitors"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.competitors.htm&type=5
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Define Competitors"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.competitors_add.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "OpportunityCompetitor (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-opportunitycompetitor.html
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "Competitor Tracking in Salesforce: Configure System Custom Fields"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/competitor-tracking-in-salesforce/configure-the-system
    type: official-learning
    accessed: 2026-12-31
  - id: s5
    title: "Opportunities with Competitors Report"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.reports_opps_with_competitors.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-31
created: 2026-12-31
---

# Opportunity Competitors

**Opportunity competitors** let sales reps record which rival companies are chasing the same deal. Each opportunity
has a **Competitors** related list where a rep adds one row per rival, either picking a name from a list the admin
has defined or typing a new one.[^s1] Each row can also hold notes on that competitor's strengths and weaknesses, so
the team knows what it is up against before it prices or positions the deal.[^s3]

Salesforce Help lists the feature in all editions for orgs activated before Summer '09, and in Group, Professional,
Enterprise, Performance, Unlimited and Developer Editions for newer orgs.[^s1] The Help pages describe it under
Salesforce Classic, so confirm how the related list appears on your Lightning record pages before you rely on it.[^s1]

## How it works

Admins build the shared list of competitor names in Setup: search Quick Find for **Competitors**, click **New**, enter
the name and save. One value can be marked as the default, which is filled in on new records when nothing else is
chosen. This step needs the Customize Application permission.[^s2] Reps then add, edit or remove competitors from an
opportunity's Competitors related list, which requires Edit access on that opportunity.[^s1]

Each row is an **OpportunityCompetitor** record. The object exists so that one opportunity can carry several
competitors, each with its own strengths and weaknesses.[^s3] Its main fields are:

- **Competitor name**, a combobox field, so a rep can pick a defined value or type free text.[^s3][^s1]
- **Opportunity**, a required lookup to the parent opportunity that can be set on create.[^s3]
- **Strengths** and **Weaknesses**, text fields of up to 1,000 characters each, which can be updated.[^s3]

Unlike the Partner object behind account partners, OpportunityCompetitor supports `update()` and `upsert()` as well as
`create()`, `delete()`, `query()`, `retrieve()`, `getUpdated()` and `getDeleted()`. That means integrations can edit
a row in place and replicate changes by polling for updated and deleted records.[^s3]

## Reporting

The standard **Opportunities with Competitors** report shows competitor details for your deals, including strengths
and weaknesses, and uses a summary format by default.[^s5] This is the main reason to use the standard object rather
than notes in a text field: the data can be grouped by competitor across the pipeline.[^s5]

## Limits and gotchas

- **Free-text names:** because the name field is a combobox, reps can type values outside the admin list, so the same rival may appear under several spellings unless you train reps or clean the data.[^s3][^s1]
- **Text length:** Strengths and Weaknesses each stop at 1,000 characters; longer battle-card content belongs in a knowledge article or file.[^s3]
- **Access:** what a rep can change follows their access to the opportunity, since edits need Edit on the parent record.[^s1]

## When to use it vs. alternatives

Use the standard related list when a deal can have several rivals and you want per-rival notes and the standard
report.[^s3][^s5] If you mainly need one main competitor per deal that reps must fill in, Trailhead's competitor
tracking module takes a different route: a restricted **Competitor** picklist on Opportunity, plus validation rules
that require it from the Proposal/Price Quote stage onward and require a **Lost Reason** when a deal is Closed
Lost.[^s4] The same unit advises hiding the old standard **Main Competitor(s)** text field from page layouts, so reps
don't record the same thing in two places.[^s4]

## Connections

Opportunity competitors are a **standard object** that hangs off the **Opportunity object**, one child row per rival.[^s3]
They are a sibling of **account partners**, which record the companies working with you on a deal, and of **contact
roles**, which record the people involved. The feature is **consumed by** **Sales Cloud** selling and surfaces in
**reports and dashboards** through the Opportunities with Competitors report.[^s5] A restricted **picklist field**
enforced by **validation rules** is the main **alternative**, built from **custom fields** on Opportunity.[^s4] Who
can edit competitor rows **depends on** the **Salesforce sharing model**, because edits follow access to the parent
opportunity.[^s1]

## Sources

[^s1]: Salesforce Help, "Track Your Competitors". https://help.salesforce.com/s/articleView?language=en_US&id=sales.competitors.htm&type=5 (accessed 2026-12-31)
[^s2]: Salesforce Help, "Define Competitors". https://help.salesforce.com/s/articleView?id=sf.competitors_add.htm&language=en_US&type=5 (accessed 2026-12-31)
[^s3]: Salesforce Developers, "OpportunityCompetitor" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-opportunitycompetitor.html (accessed 2026-12-31)
[^s4]: Trailhead, "Competitor Tracking in Salesforce: Configure System Custom Fields". https://trailhead.salesforce.com/content/learn/modules/competitor-tracking-in-salesforce/configure-the-system (accessed 2026-12-31)
[^s5]: Salesforce Help, "Opportunities with Competitors Report". https://help.salesforce.com/s/articleView?id=sf.reports_opps_with_competitors.htm&language=en_US&type=5 (accessed 2026-12-31)
