---
id: kt:revenue-intelligence
type: Product
title: Revenue Intelligence
aliases: [Salesforce Revenue Intelligence, Sales Cloud Revenue Intelligence, Revenue Intelligence for Sales Cloud]
domain: clouds-and-products
summary: >-
  Sales Cloud add-on that bundles Revenue Insights dashboards, Pipeline Inspection, forecasting and Einstein deal
  predictions on top of CRM Analytics, so sales teams can forecast revenue, keep the pipeline healthy and see which
  deals need attention.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:pipeline-inspection, kt:collaborative-forecasts, kt:einstein-opportunity-scoring, kt:einstein-activity-capture, kt:tableau, kt:einstein-discovery]
relations:
  - {predicate: partOf, object: kt:sales-cloud}
  - {predicate: hasPart, object: kt:pipeline-inspection}
  - {predicate: integratesWith, object: kt:collaborative-forecasts}
  - {predicate: requiresLicense, object: kt:crm-analytics}
  - {predicate: dependsOn, object: kt:role-hierarchy}
sources:
  - id: s1
    title: "Get Started with Revenue Intelligence (Introduction to Revenue Intelligence for Sales Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/introduction-to-revenue-intelligence-for-sales-cloud/get-started-with-revenue-intelligence
    type: official-learning
    accessed: 2026-12-09
  - id: s2
    title: "Enable and Configure Revenue Intelligence"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/revenue-intelligence-setup/enable-and-configure-revenue-intelligence
    type: official-learning
    accessed: 2026-12-09
  - id: s3
    title: "Revenue Intelligence Pricing"
    publisher: Salesforce
    url: https://www.salesforce.com/sales/revenue-intelligence/pricing/
    type: news
    accessed: 2026-12-09
  - id: s4
    title: "Revenue Intelligence Platform by Sales Cloud"
    publisher: Salesforce
    url: https://www.salesforce.com/sales/revenue-intelligence/
    type: news
    accessed: 2026-12-09
  - id: s5
    title: "What Is Revenue Intelligence? A Complete Guide"
    publisher: Salesforce Blog
    url: https://salesforce.com/blog/revenue-intelligence
    type: official-blog
    accessed: 2026-12-09
  - id: s6
    title: "Help Sellers Succeed with Sales Cloud Pipeline Inspection"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2024/help-sellers-succeed-with-sales-cloud-pipeline-inspection
    type: official-blog
    accessed: 2026-12-09
created: 2026-12-09
---

# Revenue Intelligence

Revenue Intelligence is a Sales Cloud package of analytics and predictive features for forecasting revenue, keeping the pipeline healthy and getting performance insights, so sales teams can see which deals need attention.[^s1] As a general term, revenue intelligence means using data and AI to find risks and opportunities in deals, then showing them inside the CRM as dashboards, alerts, recommended actions and leaderboards.[^s5] Salesforce's product applies that idea to Sales Cloud data, with Revenue Insights dashboards produced by `kt:crm-analytics`.[^s1]

## What it includes

Trailhead groups the package into three main parts and several supporting features.[^s1]

- **Revenue Insights**: dashboards on performance, pipeline and forecast accuracy for sales teams.[^s1]
- **Pipeline Inspection**: a consolidated opportunity view with pipeline metrics that tracks changes over time.[^s1]
- **Salesforce Forecasting**: forecasts, adjustments and quota tracking that managers and reps work on together.[^s1]
- **Supporting AI**: Einstein Activity Capture, Deal Insights, Discovery, Forecasting and Opportunity Scoring.[^s1]

Einstein Opportunity Scoring gives a score from 1 to 99 on opportunity records and list views, and Pipeline Inspection shows it as ranges.[^s1] The product page lists further capabilities: forecast insights that compare the current forecast with a prior period, a commit calculator for what-if scenarios, a sales rep command center, AI account management with upsell and cross-sell suggestions, and product-level heat maps.[^s4] Salesforce's blog describes the commit calculator as a what-if tool and gives example recommended actions such as logging an activity or identifying an executive sponsor.[^s5]

## How it works and setup

Setup starts with CRM Analytics: it must be set up first, because CRM Analytics recipes build the datasets that Revenue Insights reads.[^s1][^s2] An accurate role hierarchy must also exist.[^s2] The Trailhead setup unit follows this order: grant permissions, enable Pipeline Inspection, turn on Pipeline Forecasts and load quota data, then create two analytics apps, Revenue Insights and Einstein Account Management.[^s2] Forecasting permissions and Pipeline Forecasts must be in place before Revenue Insights, or the dashboards have no forecast data.[^s2]

Orgs with Revenue Intelligence get two permission sets automatically. **Revenue Intelligence Admin** is for the admin and covers Pipeline Inspection, Revenue Insights and CRM Analytics permissions. **Revenue Intelligence User** is for sales users.[^s2] Trailhead puts the split simply: admins "can build, create, and manage new analytics assets."[^s2] Each user who takes part in forecasting also needs **Allow Forecasting** checked on their user record. That setting lets them see the Forecasts tab, enter adjustments and see quota data in Revenue Insights.[^s2]

## Licensing and gotchas

Revenue Intelligence is an add-on license, not part of every Sales Cloud edition. The pricing page lists Revenue Intelligence at USD 220 per user per month and Revenue Intelligence with Tableau at USD 250, both billed annually. It says the product is included in Max Edition and that no trial licenses are offered.[^s3] The Tableau variant adds a Tableau Explorer license and needs an annual contract.[^s3] Industry variants for manufacturing, financial services and other sectors are priced at the same two levels.[^s3] Treat these list prices as subject to change; the page itself says so.[^s3]

A common point of confusion is Pipeline Inspection. It appears inside the Revenue Intelligence package, but it is also included for all customers on Enterprise Edition and above, so it does not on its own require the add-on.[^s3][^s6] What the add-on mainly adds is the CRM Analytics–based dashboards, account management app and predictive features.[^s1][^s3]

## When to use it (and when not)

Use Revenue Intelligence when sales leaders want packaged, prebuilt dashboards on quota attainment, rep metrics such as win rate, and trends such as days to close, without building them from scratch.[^s4] If the org only needs a better pipeline review and forecasting, standard Pipeline Inspection and Collaborative Forecasts may be enough.[^s1] Teams that need fully custom analytics across many sources may prefer licensing CRM Analytics or Tableau directly.[^s4]

## Connections

Revenue Intelligence is **part of** `kt:sales-cloud` and **has part** `kt:pipeline-inspection`, one of its three main parts.[^s1] It **integrates with** `kt:collaborative-forecasts`, whose forecast and quota data feed Revenue Insights.[^s2] It **requires the license** of `kt:crm-analytics`, which builds its datasets and dashboards.[^s1][^s3] Setup **depends on** `kt:role-hierarchy`.[^s2] It is related to `kt:einstein-discovery`, which supplies clicks-not-code custom predictions.[^s1] It is related to `kt:einstein-opportunity-scoring` and `kt:einstein-activity-capture`, which supply deal scores and activity data,[^s1] and to `kt:tableau`, offered in a combined edition.[^s3]

## Sources

[^s1]: Trailhead, "Get Started with Revenue Intelligence". https://trailhead.salesforce.com/content/learn/modules/introduction-to-revenue-intelligence-for-sales-cloud/get-started-with-revenue-intelligence (accessed 2026-12-09)
[^s2]: Trailhead, "Enable and Configure Revenue Intelligence". https://trailhead.salesforce.com/content/learn/modules/revenue-intelligence-setup/enable-and-configure-revenue-intelligence (accessed 2026-12-09)
[^s3]: Salesforce, "Revenue Intelligence Pricing". https://www.salesforce.com/sales/revenue-intelligence/pricing/ (accessed 2026-12-09)
[^s4]: Salesforce, "Revenue Intelligence Platform by Sales Cloud". https://www.salesforce.com/sales/revenue-intelligence/ (accessed 2026-12-09)
[^s5]: Salesforce Blog, "What Is Revenue Intelligence? A Complete Guide". https://salesforce.com/blog/revenue-intelligence (accessed 2026-12-09)
[^s6]: Salesforce Admins, "Help Sellers Succeed with Sales Cloud Pipeline Inspection". https://admin.salesforce.com/blog/2024/help-sellers-succeed-with-sales-cloud-pipeline-inspection (accessed 2026-12-09)
