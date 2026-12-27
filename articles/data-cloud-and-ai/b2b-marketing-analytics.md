---
id: kt:b2b-marketing-analytics
type: Product
title: B2B Marketing Analytics
aliases: [B2BMA, Pardot B2B Marketing Analytics, B2B Marketing Analytics Plus, B2BMA Plus]
domain: data-cloud-and-ai
summary: >-
  A CRM Analytics app for Marketing Cloud Account Engagement (formerly Pardot) customers that syncs Account Engagement
  and Salesforce data into datasets and ships prebuilt engagement, pipeline, attribution and ABM dashboards.
release: "Winter '27"
status: current
broader: [kt:crm-analytics, kt:marketing-cloud-account-engagement]
related: [kt:einstein-behavior-scoring, kt:campaigns-and-campaign-members, kt:reporting-and-analytics-strategy]
relations:
  - {predicate: requiresLicense, object: kt:marketing-cloud-account-engagement}
  - {predicate: dependsOn, object: kt:connected-campaigns}
  - {predicate: dependsOn, object: kt:campaign-influence}
  - {predicate: integratesWith, object: kt:einstein-discovery}
  - {predicate: consumedBy, object: kt:account-based-marketing}
sources:
  - id: s1
    title: "Get Started with B2B Marketing Analytics for Lightning App"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2b-marketing-analytics-for-lightning-app/get-started-with-b2b-marketing-analytics-for-lightning-app
    type: official-learning
    accessed: 2026-12-27
  - id: s2
    title: "B2B Marketing Analytics Implementation Guide"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/244/latest/en-us/sfdc/pdf/pardot_b2bma_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "Learn About Datasets"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/datasets-and-dashboards-in-b2b-marketing-analytics/learn-about-datasets
    type: official-learning
    accessed: 2026-12-27
  - id: s4
    title: "Explore the Standard Dashboards"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/content/learn/modules/datasets-and-dashboards-in-b2b-marketing-analytics/explore-the-standard-dashboards
    type: official-learning
    accessed: 2026-12-27
  - id: s5
    title: "Get Started with B2B Marketing Analytics Plus"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2b-marketing-analytics-plus-quick-look/get-started-with-b2b-marketing-analytics-plus
    type: official-learning
    accessed: 2026-12-27
created: 2026-12-27
---

# B2B Marketing Analytics

B2B Marketing Analytics (B2BMA) is a CRM Analytics app built for B2B marketers who use Marketing Cloud Account Engagement (formerly Pardot).[^s1] It pulls Account Engagement and Salesforce data through the connector into datasets, then presents them in lenses and prebuilt dashboards that segment and visualize marketing and sales results side by side.[^s1][^s2] It runs on the platform once called Tableau CRM (and Einstein Analytics), now named CRM Analytics.[^s1][^s2]

## How it works

The implementation guide describes setup from Marketing Setup under B2B Marketing Analytics, Getting Started.[^s2] Admins share marketing data by assigning permission sets, enable CRM Analytics, turn on Data Sync and Connections, schedule replication, and then create the apps in Analytics Studio.[^s2] The connector user (v1) or integration user (v2) needs the Pardot Connector User or Pardot Integration User permission set plus the B2B Marketing Analytics App permission set, which carries the B2B Marketing Analytics permission set license.[^s2] That integration user must keep Editor access to the app.[^s1]

Datasets that originate in Account Engagement cover campaigns, emails, email templates, forms and form handlers, landing pages, opportunities, prospects, tags and visitors.[^s2][^s3] The guide says these external datasets refresh every 24 hours and can't be synced manually, while other datasets follow the replication schedule you set once Data Sync is on.[^s2] Teams can add their own datasets from CSV files or from standard and custom Salesforce objects, and combine datasets with the recipe builder.[^s3] Sync uses Bulk API calls, and the guide states this usage does not count against Salesforce or Account Engagement API request limits.[^s2]

## Dashboards

The three core dashboards are Engagement, Pipeline and Marketing Manager.[^s2] Optional dashboards add Multi-Touch Attribution, Account-Based Marketing and Einstein Behavior Scoring.[^s1][^s2]

- Engagement focuses on list emails, forms and landing pages, filtered by year, quarter, campaign and tag.[^s4]
- Pipeline shows a funnel from visitors to prospects, MQLs, SQLs and closed-won deals, plus velocity figures.[^s4]
- Marketing Manager shows pipeline, cost, revenue, closed-won rates and campaign ROI by year and quarter.[^s4]
- Multi-Touch Attribution needs Connected Campaigns and Campaign Influence; it offers first-touch, last-touch and even-distribution models, plus custom ones.[^s1][^s4]
- The Einstein Behavior Scoring dashboard needs Connected Campaigns and Einstein Behavior Scoring turned on.[^s1]
- The Account-Based Marketing dashboard has no prerequisites and can hold up to 10,000 accounts.[^s1][^s2]

## Limits and gotchas

- Each B2B Marketing Analytics subscription provides five users, according to the implementation guide.[^s2]
- Without embedded Engagement History, the guide caps sync at 25 million rows of data.[^s2]
- With the Prospect and Activity dataset, Plus, Advanced and Premium editions sync up to 3 years or 35 million rows in total.[^s2]
- The app is not supported in sandboxes; test changes in a private app in Analytics Studio instead.[^s1]
- With several business units, you create one app per business unit, but the attribution and ABM dashboards show data from all units.[^s2]
- Using it with Account Engagement business units requires an Einstein Analytics Platform license, per Trailhead.[^s1]

The guide lists support for the Plus, Advanced and Premium editions of Account Engagement with Salesforce Enterprise Edition or higher; it is an extra cost for legacy Pro and Ultimate.[^s2] The guide is dated 2023, so confirm licensing with your account team before you design around it.[^s2]

## B2B Marketing Analytics Plus

B2B Marketing Analytics Plus is a set of apps built on Analytics templates: Marketing Campaign Intelligence and Account-Based Marketing.[^s5] Its main difference from the base app is that it includes Einstein Discovery, and the ABM app depends on an Einstein Discovery story called "Improve My Pipeline."[^s5] Setup also needs Customizable Campaign Influence and the B2B Marketing Analytics Plus Admin permission set.[^s5]

## When to use it

Use B2BMA when marketing needs to tie Account Engagement activity to Salesforce pipeline and revenue in one view, beyond what Account Engagement's own reports show.[^s1][^s4] Choose Plus when you also want predictive insight from Einstein Discovery.[^s5]

## Connections

B2BMA is an app on `kt:crm-analytics` and an add-on to `kt:marketing-cloud-account-engagement`, whose license it **requires**.[^s1][^s2] Its attribution dashboard **depends on** `kt:connected-campaigns` and `kt:campaign-influence`, which link Account Engagement campaigns to `kt:campaigns-and-campaign-members` in Salesforce.[^s1][^s2] It shows `kt:einstein-behavior-scoring` results in a dedicated dashboard, and the Plus edition **integrates with** `kt:einstein-discovery`.[^s1][^s5] Its ABM dashboard and app serve `kt:account-based-marketing` programs.[^s2][^s5] Because it can also load any standard or custom Salesforce object, it belongs in a wider `kt:reporting-and-analytics-strategy`.[^s3]

## Sources
[^s1]: Trailhead, "Get Started with B2B Marketing Analytics for Lightning App". https://trailhead.salesforce.com/content/learn/modules/b2b-marketing-analytics-for-lightning-app/get-started-with-b2b-marketing-analytics-for-lightning-app (accessed 2026-12-27)
[^s2]: Salesforce, "B2B Marketing Analytics Implementation Guide". https://resources.docs.salesforce.com/244/latest/en-us/sfdc/pdf/pardot_b2bma_implementation_guide.pdf (accessed 2026-12-27)
[^s3]: Trailhead, "Learn About Datasets". https://trailhead.salesforce.com/content/learn/modules/datasets-and-dashboards-in-b2b-marketing-analytics/learn-about-datasets (accessed 2026-12-27)
[^s4]: Trailhead, "Explore the Standard Dashboards". https://trailhead.salesforce.com/en/content/learn/modules/datasets-and-dashboards-in-b2b-marketing-analytics/explore-the-standard-dashboards (accessed 2026-12-27)
[^s5]: Trailhead, "Get Started with B2B Marketing Analytics Plus". https://trailhead.salesforce.com/content/learn/modules/b2b-marketing-analytics-plus-quick-look/get-started-with-b2b-marketing-analytics-plus (accessed 2026-12-27)
