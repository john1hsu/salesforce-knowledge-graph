---
id: kt:campaigns-and-campaign-members
type: StandardObject
title: Campaigns and Campaign Members
aliases: [Campaign object, CampaignMember, CampaignMemberStatus, campaign member statuses, campaign hierarchy]
domain: data-model
summary: >-
  The standard Campaign object, which represents a marketing initiative and can be nested in a hierarchy of up to
  five levels, and the CampaignMember object, which links a campaign to a lead, a contact or (optionally) an account
  and records that person's status and response.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:junction-object]
related: [kt:lead-conversion, kt:marketing-cloud-account-engagement, kt:data-import-wizard, kt:campaign-influence]
relations:
  - {predicate: consumedBy, object: kt:sales-cloud}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: dependsOn, object: kt:polymorphic-relationships}
sources:
  - id: s1
    title: "Object Reference for the Salesforce Platform: CampaignMember"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-campaignmember.html
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "Get to Know Salesforce Campaigns"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewHelpDoc?id=campaigns_def.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Campaign Basics: Get Started with Campaigns"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_1
    type: official-learning
    accessed: 2026-12-12
  - id: s4
    title: "Campaign Basics: Add Campaign Members and Track Responses"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_3
    type: official-learning
    accessed: 2026-12-12
created: 2026-12-12
---

# Campaigns and Campaign Members

A **campaign** is the Salesforce record for a marketing initiative such as an email send, a webinar, a conference or an advertisement. It is where marketers plan the effort, classify it by type, organise its assets, add the people it targets and track how it performs.[^s2] A **campaign member** is the row that ties one person to one campaign and records what happened to them there, for example invited, attended or responded.[^s1][^s4] Together the two objects give the core CRM a closed loop from marketing spend to the leads, contacts and revenue it produced.[^s2]

Campaigns are available in Professional, Enterprise, Performance, Unlimited and Developer editions, in both Salesforce Classic and Lightning Experience.[^s2] To create or manage them, a user needs the **Marketing User** checkbox on their user record as well as permission to create campaigns.[^s3]

## How it works

A campaign record carries a name, a type (advertisement, email, webinar, conference and so on), a status, and planning figures such as Budgeted Cost and Expected Revenue.[^s3] Campaigns can be arranged into a **campaign hierarchy** of up to five levels, with metrics from child campaigns rolling up to their parents, so a programme can be reported as a whole and by each tactic.[^s2]

**CampaignMember** is a standard object that relates a campaign to a lead or a contact; when the *Accounts as Campaign Members* setting is on, it can also relate a campaign to an account.[^s1] In practice it behaves like a junction between Campaign and those person or company records. Its key fields are `CampaignId` (required), `LeadId` and `ContactId`, a polymorphic `LeadOrContactId`, a `Type` that says which kind of record the member is, a `Status` picklist, and read-only `HasResponded` and first-responded date fields.[^s1] The object supports create, update, upsert, delete, query and retrieve, plus `getUpdated` and `getDeleted` for replication, and has had an associated change event since API version 46.0.[^s1]

Each campaign defines its own **campaign member statuses**. An admin marks the statuses that count as a response with the Responded checkbox in the Campaign Member Statuses related list, and Salesforce then tracks responses automatically.[^s4] Typical sets are Sent, Responded, Purchased and Did Not Purchase for email, or Invited, Accepted, Declined and Attended for a demo.[^s4] Setting `Status` is the only way to change `HasResponded`, because that flag is derived from whether the chosen status is a responded one.[^s1]

Leads, contacts, accounts and person accounts can be added as members.[^s4] Users can add them one at a time from a record page, in bulk from the Campaign Members related list, from list views or lead and contact report results, or by importing existing or new records with the Data Import Wizard.[^s4]

## Limits and gotchas

Checked this run (Winter '27) against current Salesforce documentation:

- A campaign hierarchy supports at most five levels.[^s2]
- A CampaignMember must carry either a `ContactId` or a `LeadId`; if both are sent, only the contact is inserted.[^s1]
- To keep history for a converted lead, the reference says to supply both the lead and the contact IDs.[^s1]
- Creating a member for a campaign-and-person pair that already exists returns an error rather than updating it; update by the member's own ID instead.[^s1]
- `Status` is set by its text value, not by a CampaignMemberStatus ID, and is limited to 40 characters.[^s1]
- An invalid status is silently replaced by the campaign's default status; with no default, the value is stored and `HasResponded` stays false.[^s1]
- CampaignMember is present only in orgs with the marketing feature and valid marketing licenses, and Customer Portal users cannot access it.[^s1]
- Creating a member requires only read access to the campaign, so campaign sharing does not by itself stop users from adding people.[^s1]

## When to use it (and when not)

Use campaigns whenever marketing results need to be measured in the CRM: every outbound or event effort gets a campaign, and every person it touches becomes a member with a status.[^s2][^s4] Salesforce's guidance is to keep one consistent set of member statuses per campaign type, so reports can compare like with like across campaigns.[^s4] Use the hierarchy to group tactics under a programme rather than overloading one campaign with many statuses.[^s2] For attribution across several touches, layer Campaign Influence or Einstein Attribution on top of the member data instead of inventing custom tracking objects.[^s2]

## Connections

Campaign and CampaignMember are **standard objects**, and CampaignMember acts as a fixed-schema **junction object** between a campaign and a lead, contact or account.[^s1] Its `LeadOrContactId` field **depends on** **polymorphic relationships**, since one lookup can point at several object types.[^s1] Member changes **integrate with** **Change Data Capture** through the CampaignMember change event.[^s1] Campaigns are **consumed by** **Sales Cloud**, where marketing and sales share the same lead and contact records.[^s2] **Lead conversion** matters because a converted lead's campaign history should carry over to the new contact.[^s1] The **Data Import Wizard** is one of the standard ways to load members in bulk.[^s4] Marketing automation such as **Marketing Cloud Account Engagement** and attribution through **Campaign Influence** build on these objects.[^s2]

## Sources

[^s1]: Salesforce Developers, "Object Reference for the Salesforce Platform: CampaignMember". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-campaignmember.html (accessed 2026-12-12)
[^s2]: Salesforce Help, "Get to Know Salesforce Campaigns". https://help.salesforce.com/HTViewHelpDoc?id=campaigns_def.htm (accessed 2026-12-12)
[^s3]: Trailhead, "Campaign Basics: Get Started with Campaigns". https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_1 (accessed 2026-12-12)
[^s4]: Trailhead, "Campaign Basics: Add Campaign Members and Track Responses". https://trailhead.salesforce.com/content/learn/modules/campaign_basics/campaigns_basics_unit_3 (accessed 2026-12-12)
