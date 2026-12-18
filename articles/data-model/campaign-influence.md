---
id: kt:campaign-influence
type: Feature
title: Customizable Campaign Influence
aliases: [Campaign Influence, CampaignInfluence object, CampaignInfluenceModel, campaign influence models, Campaign Influence 1.0]
domain: data-model
summary: >-
  The Salesforce feature that attributes opportunity revenue to the campaigns that influenced it, storing one
  CampaignInfluence record per campaign, opportunity and model, with a Primary Campaign Source default model plus
  optional first-touch, last-touch, even-distribution and custom models.
release: "Winter '27"
status: current
broader: [kt:campaigns-and-campaign-members]
related: [kt:report-types, kt:salesforce-classic]
relations:
  - {predicate: dependsOn, object: kt:contact-roles}
  - {predicate: dependsOn, object: kt:permission-set-licenses}
  - {predicate: integratesWith, object: kt:marketing-cloud-account-engagement}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: consumedBy, object: kt:sales-cloud}
sources:
  - id: s1
    title: "Campaign Influence (implementation guide, Winter '27)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/campaign_influence_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Object Reference for the Salesforce Platform: CampaignInfluence"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-campaigninfluence.html
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Object Reference for the Salesforce Platform: CampaignInfluenceModel"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-campaigninfluencemodel.html
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "Metadata API Developer Guide: CampaignInfluenceModel"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_campaigninfluencemodel.htm
    type: official-docs
    accessed: 2026-12-18
created: 2026-12-18
---

# Customizable Campaign Influence

**Customizable Campaign Influence** answers a question every marketing team gets asked: which campaigns helped win this deal, and how much revenue should each one get credit for? It links campaigns to opportunities through influence records and spreads the opportunity's revenue across them according to an attribution **model**.[^s1] It is available in Professional, Enterprise, Performance, Unlimited and Developer editions, and Salesforce's guide says it is enabled by default for new users.[^s1] It replaces the older **Campaign Influence 1.0**, which only works in Salesforce Classic; the guide recommends the customizable version because it gives more flexibility and control.[^s1]

## How it works

Each influence record is a row in the **CampaignInfluence** object, introduced in API version 37.0. It ties a campaign to an opportunity under one model, and can also point at the contact, lead, campaign member and opportunity contact role behind the link.[^s2] Its influence percentage says what share of the opportunity's Amount goes to the campaign, and a read-only revenue-share currency field holds the resulting value.[^s2]

Models live in **CampaignInfluenceModel**, a read-only object that also dates from API 37.0. Its `ModelType` values are Primary Campaign Source, Custom, First Touch, Last Touch, Even Distribution and Data-Driven.[^s3] Exactly one model is the default at a time, and only the default model's records appear in the opportunity's Campaign Influence related list, the campaign's Influenced Opportunities list and Campaign Statistics.[^s3]

- **Primary Campaign Source** is the default model: it gives 100% credit to the campaign in the opportunity's Primary Campaign Source field.[^s1]
- **First Touch**, **Last Touch** and **Even Distribution** come with Additional Campaign Influence Models, meant for orgs that use Sales Cloud with Account Engagement.[^s1]
- **Custom models** get their percentages from users, triggers, processes or the API rather than from auto-association.[^s1]

**Auto-association** builds records for the standard models. It scans active campaigns for members who also hold a contact role on an open opportunity, filtered by optional time-frame, campaign-type and field criteria set once for all models.[^s1] Member status does not matter, and no records are created once an opportunity is closed.[^s1] Primary Campaign Source records are recalculated when settings, the close date or campaign membership change.[^s1]

Setup is in **Campaign Influence Settings**: enable the feature, optionally turn on the additional models, set auto-association criteria, then choose the default model.[^s1] Enabling it needs Customize Application plus a Sales Cloud User, Service Cloud User or CRM User permission set license.[^s1] Users who view the records need the Campaign Influence permission, read access to campaigns and opportunities, and the Marketing User checkbox.[^s1]

## Limits and gotchas

Checked this run against Winter '27 documentation:

- Custom model limits depend on edition: 5 in Performance and Unlimited, 3 in Professional and Enterprise, and 1 in Developer.[^s1]
- With Account Engagement, the cap is 5 for Plus, Advanced and Premium, and 3 for Growth.[^s1]
- Users can add influence records by hand only when the default model is a custom, unlocked model.[^s1]
- Records of a **locked** model can be added, changed or deleted only through the API, not in the UI.[^s3]
- Don't create records for the Primary Campaign Source model through the API; recalculation deletes them.[^s2]
- Deactivating a model deletes its influence records; custom models are always active.[^s3]
- `RecordPreference` can limit records to those with more than 0% revenue attribution.[^s3]
- Deleting a campaign does not delete its custom influence records; remove them on the opportunity or via the API.[^s1]
- Reverting to Campaign Influence 1.0 deletes all existing campaign influence records.[^s1]
- Customizable models don't work with Campaign Influence 1.0 reports; use the Customizable Campaign Influence report.[^s1]
- Customer Portal users can't access CampaignInfluence or CampaignInfluenceModel.[^s2][^s3]

## When to use it (and when not)

Use Primary Campaign Source when one campaign per deal is enough. Turn on the multi-touch models when Account Engagement feeds campaign membership and marketing wants first-, last- or even-touch views side by side.[^s1] Use a custom model when attribution rules are your own, and populate it from automation or an integration.[^s1] Because auto-association depends on contact roles, teams that don't add contact roles to opportunities will see little influence data.[^s1]

For reporting, start from the standard report Campaigns with Influenced Opportunities (Customizable Campaign Influence), or build custom report types on campaigns, opportunities, contacts or accounts with campaign influence.[^s1] That standard report lists only primary campaign members in its Contact column and can't cross-filter on opportunity contact roles.[^s1]

## Connections

Campaign influence sits **under** **Campaigns and Campaign Members**: it reads campaign membership and adds an attribution layer on top.[^s1] Auto-association **depends on** **contact roles**, since only members with a contact role on an open opportunity are matched.[^s1] Enabling it **depends on** **permission set licenses** for Sales, Service or CRM users.[^s1] It **integrates with** **Marketing Cloud Account Engagement**, which unlocks the first-touch, last-touch and even-distribution models.[^s1] Models are **configured via** the **Metadata API**: the CampaignInfluenceModel type (API 38.0 and later) can add a model, but can't configure the feature itself.[^s4] It is **consumed by** **Sales Cloud** reporting on opportunity revenue.[^s1] Custom **report types** expose the records, and the legacy Campaign Influence 1.0 runs only in **Salesforce Classic**.[^s1]

## Sources

[^s1]: Salesforce, "Campaign Influence" implementation guide (Winter '27). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/campaign_influence_implementation_guide.pdf (accessed 2026-12-18)
[^s2]: Salesforce Developers, "Object Reference for the Salesforce Platform: CampaignInfluence". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-campaigninfluence.html (accessed 2026-12-18)
[^s3]: Salesforce Developers, "Object Reference for the Salesforce Platform: CampaignInfluenceModel". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-campaigninfluencemodel.html (accessed 2026-12-18)
[^s4]: Salesforce Developers, "Metadata API Developer Guide: CampaignInfluenceModel". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_campaigninfluencemodel.htm (accessed 2026-12-18)
