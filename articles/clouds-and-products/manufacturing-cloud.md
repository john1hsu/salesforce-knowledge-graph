---
id: kt:manufacturing-cloud
type: Product
title: Manufacturing Cloud
aliases: [Salesforce Manufacturing Cloud, Agentforce Manufacturing, Manufacturing Cloud for Sales, Manufacturing Cloud for Service]
domain: clouds-and-products
summary: >-
  Salesforce's industry cloud for manufacturers, which adds sales agreements, account-based and advanced account
  forecasting, partner visit management, rebate management and warranty-centric service to Sales Cloud and Service
  Cloud, giving commercial teams one view of run-rate business, demand and channel partners.
release: "Winter '27"
status: current
broader: [kt:salesforce-industries]
related: [kt:sales-cloud, kt:service-cloud, kt:experience-cloud, kt:consumer-goods-cloud, kt:automotive-cloud]
relations:
  - {predicate: hasPart, object: kt:sales-agreements}
  - {predicate: hasPart, object: kt:rebate-management}
  - {predicate: dependsOn, object: kt:data-processing-engine}
  - {predicate: integratesWith, object: kt:crm-analytics}
  - {predicate: integratesWith, object: kt:business-rules-engine}
sources:
  - id: s1
    title: "Manufacturing Cloud — Product Overview, Pricing and FAQ"
    publisher: Salesforce
    url: https://salesforce.com/products/manufacturing-cloud/faq/
    type: news
    accessed: 2026-12-14
  - id: s2
    title: "Track Sales with Agreement Terms (Manufacturing Cloud Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/manufacturing-cloud-basics/track-sales-with-agreement-terms
    type: official-learning
    accessed: 2026-12-14
  - id: s3
    title: "Strengthen Partner Relationships with Visit and Rebate Tools (Manufacturing Cloud Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/manufacturing-cloud-basics/get-insights-and-plan-better-with-account-forecasts
    type: official-learning
    accessed: 2026-12-14
  - id: s4
    title: "Set Up Sales Agreements (Manufacturing Cloud Admin Essentials)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/manufacturing-cloud-admin-essentials/configure-sales-agreements-to-negotiate-better
    type: official-learning
    accessed: 2026-12-14
  - id: s5
    title: "Manage the Lifecycle of an Agreement (Sales Agreements and Forecasting in Manufacturing Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sales-agreements-forecasting-manufacturing-cloud/manage-lifecycle-agreement
    type: official-learning
    accessed: 2026-12-14
  - id: s6
    title: "Manufacturing Apex Reference (Manufacturing Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.242.0.mfg_api_devguide.meta/mfg_api_devguide/apex_reference.htm
    type: official-docs
    accessed: 2026-12-14
created: 2026-12-14
---

# Manufacturing Cloud

Manufacturing Cloud is Salesforce's industry solution for manufacturers. It is built on the Salesforce Platform, Sales Cloud and Service Cloud, and adds a manufacturer-specific data model, applications, logic and UI components, plus agentic AI features; Salesforce positions it inside a broader "Salesforce for Manufacturing" suite.[^s1] It is sold in two halves: **Manufacturing Cloud for Sales**, for commercial operations such as agreements and demand forecasts, and **Manufacturing Cloud for Service**, for asset-centric service and warranty claims.[^s1][^s2] Recent marketing pages and demo links use the name "Agentforce Manufacturing", recorded here as an alias.[^s1]

## How it works

**Sales agreements** are the core object for run-rate business. An agreement records planned and actual quantities, revenue, prices and discounts for each product, metric and period, giving visibility into whether a customer is meeting its commitments.[^s2] A rep creates the agreement in Draft with an account, price book, product level (product or category), start date, schedule frequency (monthly, quarterly or yearly) and schedule count; the end date is derived on save, and each product's initial quantity is spread evenly across the schedules.[^s5]

Admins choose how actuals are filled: automatically from direct orders, automatically from orders through contracts, or manually through an API upload. They can also map custom numeric fields on Sales Agreement Product and Sales Agreement Product Schedule as extra metrics, and set a renewal window in days.[^s4]

The lifecycle is enforced by status. Approved agreements activate on their start date and expire on their end date; editing an active agreement moves it to UnderRevision until the change is approved or rejected. Expired and Canceled agreements only accept custom-metric updates, and renewal is allowed only from Activated, UnderRevision or Expired.[^s5]

**Forecasting** comes in two forms. Account Forecasting is the lighter option. Advanced Account Forecasting lets each business unit, team or region keep its own forecast set, sliced by dimensions such as product, region or channel, using measures like opportunity quantity or sales agreement revenue.[^s2] Both rely on the Data Processing Engine, which ships with preconfigured definitions (for example "Generate Account Forecast") to extract, transform and write back forecast data; CRM Analytics dashboards present the results.[^s2]

**Partner and channel features** include Partner Visit Management, where managers plan visits, tasks and KPI targets that field reps complete in the Salesforce mobile app, and an Experience Cloud partner site template.[^s3] **Rebate Management** is an add-on that runs rebate programs from setup to payout, supporting growth-, revenue- or volume-based and multitier structures; Data Processing Engine pulls transaction data, and flows and batch jobs aggregate it and calculate payouts that are sent through the ERP.[^s3] **Program-based business** lets an OEM share forecasts with suppliers and turn an approved supplier proposal into a sales agreement.[^s2]

## Limits and gotchas

- The approval toggle on the Sales Agreements setup page matters: when it is off, agreements can only use predefined approval processes.[^s4]
- Storing metric values with up to five decimal places needs Salesforce Support to enable "More Decimals on Price".[^s4]
- Orgs created before Spring '23 must click "Enable Metric Groups" to get grouped revenue and quantity metrics.[^s4]
- Forecast and rebate calculations run as Data Processing Engine jobs, so plan job schedules and data volumes rather than expecting real-time numbers.[^s2][^s3]
- Programmatic access is documented in the Manufacturing Cloud Developer Guide, whose Apex reference currently lists one namespace, for managing product requirement specifications.[^s6]

As of Winter '27 the overview page lists Sales Core and Service Core tiers at $275 per user per month (Enterprise Edition, billed annually) and Max tiers requiring an annual contract; check current pricing before quoting it.[^s1]

## When to use it (and when not)

Choose Manufacturing Cloud when revenue depends on long-running volume commitments, demand forecasts by account, or a dealer and distributor channel. A plain Sales Cloud org with opportunities and standard forecasting fits project-based or one-off sales better.[^s1][^s2] Consumer-goods brands focused on retail store execution and automakers focused on dealers and vehicles have their own industry clouds.

## Connections

Manufacturing Cloud sits under `kt:salesforce-industries` and extends `kt:sales-cloud` and `kt:service-cloud`.[^s1] Its sales agreements (`kt:sales-agreements`) and rebate add-on (`kt:rebate-management`) are parts of the product, while both forecasting and rebate payout depend on `kt:data-processing-engine` and report through `kt:crm-analytics`.[^s2][^s3] Partner collaboration uses an `kt:experience-cloud` site, and the product page lists the `kt:business-rules-engine` among its capabilities.[^s1][^s3]

## Sources
[^s1]: Salesforce, "Manufacturing Cloud — Product Overview, Pricing and FAQ". https://salesforce.com/products/manufacturing-cloud/faq/ (accessed 2026-12-14)
[^s2]: Trailhead, "Track Sales with Agreement Terms (Manufacturing Cloud Basics)". https://trailhead.salesforce.com/content/learn/modules/manufacturing-cloud-basics/track-sales-with-agreement-terms (accessed 2026-12-14)
[^s3]: Trailhead, "Strengthen Partner Relationships with Visit and Rebate Tools (Manufacturing Cloud Basics)". https://trailhead.salesforce.com/content/learn/modules/manufacturing-cloud-basics/get-insights-and-plan-better-with-account-forecasts (accessed 2026-12-14)
[^s4]: Trailhead, "Set Up Sales Agreements (Manufacturing Cloud Admin Essentials)". https://trailhead.salesforce.com/content/learn/modules/manufacturing-cloud-admin-essentials/configure-sales-agreements-to-negotiate-better (accessed 2026-12-14)
[^s5]: Trailhead, "Manage the Lifecycle of an Agreement". https://trailhead.salesforce.com/content/learn/modules/sales-agreements-forecasting-manufacturing-cloud/manage-lifecycle-agreement (accessed 2026-12-14)
[^s6]: Salesforce, "Manufacturing Apex Reference (Manufacturing Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.242.0.mfg_api_devguide.meta/mfg_api_devguide/apex_reference.htm (accessed 2026-12-14)
