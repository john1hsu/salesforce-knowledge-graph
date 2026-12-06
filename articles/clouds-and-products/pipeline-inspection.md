---
id: kt:pipeline-inspection
type: Feature
title: Pipeline Inspection
aliases: [Sales Cloud Pipeline Inspection, Pipeline Inspection view]
domain: clouds-and-products
summary: >-
  Sales Cloud workspace, opened from the Opportunities list view, that adds pipeline metrics, change highlighting,
  waterfall and flow charts and deal insights so reps and managers can review pipeline health in one place.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:collaborative-forecasts, kt:revenue-intelligence, kt:einstein-opportunity-scoring, kt:einstein-conversation-insights]
relations:
  - {predicate: partOf, object: kt:sales-cloud}
  - {predicate: dependsOn, object: kt:historical-trending}
  - {predicate: integratesWith, object: kt:collaborative-forecasts}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: integratesWith, object: kt:einstein-activity-capture}
sources:
  - id: s1
    title: "Set Up Pipeline Inspection (Revenue Intelligence Setup)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/revenue-intelligence-setup/set-up-pipeline-inspection
    type: official-learning
    accessed: 2026-12-06
  - id: s2
    title: "Discover Pipeline Inspection (Sell Smarter with Pipeline Inspection)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sell-smarter-with-pipeline-inspection/discover-pipeline-inspection
    type: official-learning
    accessed: 2026-12-06
  - id: s3
    title: "Help Sellers Succeed with Sales Cloud Pipeline Inspection"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2024/help-sellers-succeed-with-sales-cloud-pipeline-inspection
    type: official-blog
    accessed: 2026-12-06
  - id: s4
    title: "Get to Know Pipeline Inspection (Pipeline Inspection Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/pipeline-inspection-quick-look/get-to-know-pipeline-inspection
    type: official-learning
    accessed: 2026-12-06
  - id: s5
    title: "Enable and Configure Revenue Intelligence"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/revenue-intelligence-setup/enable-and-configure-revenue-intelligence
    type: official-learning
    accessed: 2026-12-06
created: 2026-12-06
---

# Pipeline Inspection

Pipeline Inspection is a Sales Cloud workspace for reviewing the health of the open pipeline. It gathers key pipeline metrics, recent changes and insights about deals into one view.[^s2] Trailhead calls it the Opportunities list view "with superpowers": a list view that adds metrics, insights and charts on top.[^s1] Users open it with the **Pipeline Inspection** button on the Opportunities tab.[^s2] A Salesforce Admins blog post says it is included for all customers on Enterprise Edition and above, and that admins can turn it on with one click.[^s3]

## How it works

**Views and filters.** Users can switch between their own pipeline, their team's pipeline, important opportunities or a custom view. They can filter the list and drag columns into a different order.[^s4] Standard filters include Closing Date and Owner, and a filter button on the right adds more.[^s1] Reps can edit fields inline, such as stage and next steps, without opening each record.[^s2]

**Metrics.** The top of the page shows two groups of metrics. One group is based on forecast categories and the other on pipeline changes. Clicking a metric filters the list to the opportunities behind it.[^s2] By default metrics sum the standard Amount field. Admins can switch to Quantity, Expected Revenue or a custom number or currency field.[^s1] Metrics roll up **cumulatively** by default, so Best Case includes Commit and Closed Won. A **single-category** rollup counts each category on its own.[^s1]

**Change highlighting.** Colors and icons mark recent changes to Amount, Close Date, Forecast Category and Stage. Hovering shows the detail, such as a deal that moved in or out, a pushed close date or a stage change. The data comes from historical trending on the Opportunity object.[^s1] The admin blog also lists changes to opportunity score and next steps as highlighted signals.[^s3]

**Charts.** The Chart tab offers two real-time charts. A **waterfall** chart shows how the pipeline changed, and a **flow chart** shows movement between forecast categories.[^s1] The Quick Look unit says the waterfall covers changes for the current quarter.[^s4]

**Side panel and insights.** Clicking an opportunity opens a side panel. Its Insights tab shows AI-based insights and signals from call recordings, emails and service cases. Its Activity tab shows recent activities, the internal and external people involved and historical data.[^s2] Einstein Deal Insights can flag risks such as close-date slippage, activity patterns and open service cases. Some of these insights need Einstein Activity Capture or Einstein Opportunity Scoring first.[^s1] Opportunity Scoring gives each deal a score out of 100 with the reasons behind it.[^s1] Which insights appear depends on the features the admin has enabled.[^s2]

**Important deals.** Managers and reps can bookmark deals as important. Bookmarked deals appear in each user's My Important Opportunities view.[^s3] Up to 200 opportunities can be marked as important.[^s2]

## Setup

The Trailhead setup unit says orgs created after Summer '23 may already have Pipeline Inspection on.[^s1] Otherwise an admin follows these steps:

- In Setup, open **Pipeline Inspection Setup** and click **Turn on Pipeline Inspection**.[^s1]
- Check that Opportunity is in the Historical Trending list. Add extra trended fields, such as a custom amount, if you use them.[^s1]
- Click **Add Button** so the Pipeline Inspection button appears on the Opportunities list view, then save.[^s1]
- Optionally turn on the Pipeline Inspection Flow Chart and choose how metrics are summarized and grouped.[^s1]

To grant access, assign the **Revenue Intelligence Admin** or **Revenue Intelligence User** permission set. Either one lets the user work in Pipeline Inspection.[^s1][^s5] The full Revenue Intelligence package adds Revenue Insights dashboards, which need CRM Analytics set up and an accurate role hierarchy.[^s5]

## Limits and gotchas

- Change highlighting is only as good as historical trending. A field that is not trended will not show change cues.[^s1]
- The 200-deal cap on important opportunities applies per the Trailhead unit, so treat bookmarks as a short list.[^s2]
- AI insights are not automatic. Scoring and activity-based insights need their own features enabled and licensed.[^s1][^s2]
- Changing the rollup from cumulative to single-category changes what each metric means, so tell users before you switch.[^s1]

## When to use it

Use Pipeline Inspection for weekly pipeline reviews and deal coaching, when managers need to see what moved and which deals are at risk.[^s2][^s4] It complements Collaborative Forecasts rather than replacing it. Inspection is where teams find pipeline changes and deals that could close sooner. Companies that use Forecasts can see the same opportunity details and insights without leaving the Forecasts page.[^s4] For commit numbers, quotas and adjustments, use Forecasts. For historical trend dashboards, use Revenue Insights in CRM Analytics.[^s5]

## Connections

Pipeline Inspection is **part of** `kt:sales-cloud` and builds on the Opportunities list view.[^s1] It **depends on** `kt:historical-trending` for its change cues and on `kt:permission-sets` for access.[^s1][^s5] It **integrates with** `kt:collaborative-forecasts`, sharing opportunity insights inside the Forecasts page.[^s4] It also **integrates with** `kt:einstein-activity-capture`, which supplies activity data for deal insights.[^s1] It is related to `kt:revenue-intelligence`, the package that bundles it with analytics apps,[^s5] and to `kt:einstein-opportunity-scoring`, which supplies deal scores.[^s1] `kt:einstein-conversation-insights` is related because call recordings feed the Insights tab.[^s2]

## Sources

[^s1]: Trailhead, "Set Up Pipeline Inspection (Revenue Intelligence Setup)". https://trailhead.salesforce.com/content/learn/modules/revenue-intelligence-setup/set-up-pipeline-inspection (accessed 2026-12-06)
[^s2]: Trailhead, "Discover Pipeline Inspection (Sell Smarter with Pipeline Inspection)". https://trailhead.salesforce.com/content/learn/modules/sell-smarter-with-pipeline-inspection/discover-pipeline-inspection (accessed 2026-12-06)
[^s3]: Salesforce Admins, "Help Sellers Succeed with Sales Cloud Pipeline Inspection". https://admin.salesforce.com/blog/2024/help-sellers-succeed-with-sales-cloud-pipeline-inspection (accessed 2026-12-06)
[^s4]: Trailhead, "Get to Know Pipeline Inspection (Pipeline Inspection Quick Look)". https://trailhead.salesforce.com/content/learn/modules/pipeline-inspection-quick-look/get-to-know-pipeline-inspection (accessed 2026-12-06)
[^s5]: Trailhead, "Enable and Configure Revenue Intelligence". https://trailhead.salesforce.com/content/learn/modules/revenue-intelligence-setup/enable-and-configure-revenue-intelligence (accessed 2026-12-06)
