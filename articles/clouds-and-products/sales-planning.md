---
id: kt:sales-planning
type: Product
title: Sales Planning
aliases: [Salesforce Sales Planning, Sales Planning version 1, Legacy Sales Planning, Quota Planning, Territory Planning]
domain: clouds-and-products
summary: >-
  A paid Sales Cloud add-on in Salesforce's Sales Performance Management portfolio that builds sales plans from
  CRM and external data, organizes them into hierarchies and segments, and allocates territories, quotas and
  targets before publishing them back into Sales Cloud.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:salesforce-spiff, kt:enterprise-territory-management, kt:collaborative-forecasts, kt:crm-analytics, kt:sales-programs]
relations:
  - {predicate: partOf, object: kt:sales-cloud}
  - {predicate: dependsOn, object: kt:crm-analytics}
  - {predicate: integratesWith, object: kt:data-cloud}
  - {predicate: integratesWith, object: kt:enterprise-territory-management}
  - {predicate: dependsOn, object: kt:permission-sets}
sources:
  - id: s1
    title: "Sales Planning Basics"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.sales_planning_basics.htm&type=5
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Create a Quota Plan"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sales.quota_planning_create.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Set Up Product Hierarchy and Product Seasonality in Sales Planning"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sales.sales_planning_products.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "Establish a Hierarchy for Your Sales Plan (Legacy Sales Planning)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.legacy_sales_planning_plans_hierarchies.htm&type=5
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Take the Pain Out of Planning for Sales (Sales Planning: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sales-planning-quick-look/take-the-pain-out-of-planning-for-sales
    type: official-learning
    accessed: 2026-12-13
  - id: s6
    title: "Salesforce Unveils Sales Planning Within CRM to Help Companies Build Data-Driven Sales Plans"
    publisher: Salesforce News
    url: https://www.salesforce.com/uk/news/stories/sales-planning-news/
    type: news
    accessed: 2026-12-13
created: 2026-12-13
---

# Sales Planning

Sales Planning is Salesforce's tool for building annual and in-year sales plans inside the CRM instead of in spreadsheets. Salesforce announced its general availability in July 2023 as a Sales Cloud solution for distributing capacity, territories, quota and compensation from CRM data.[^s6] The help documentation files it under Sales Performance Management and describes a plan as a data source, a product hierarchy, goals, targets and milestones.[^s1]

## How it works

A plan starts from data. Sales Planning reads Salesforce records or third-party and proprietary data, and supports Data Cloud data model objects and data lake objects alongside CRM Analytics Data Pipeline datasets.[^s1] Trailhead frames this as using customer data already in Salesforce as the single source of truth, so accounts, contacts and leads can be assigned to reps through the plan hierarchy.[^s5]

The main building blocks are:

- **Hierarchy and segments.** Plan templates can reuse Enterprise Territory Management hierarchies, rules and assignments, the role hierarchy, account assignments, or manager fields on accounts.[^s5]
- **Product hierarchy and seasonality.** Admins add parent and child products to a plan; seasonality values for a node must total 100%, and children inherit the parent's seasonality by default.[^s3]
- **Goals, targets and milestones.** Revenue goals display as currency and count goals as plain numbers; milestones show burndown charts for segments.[^s1]
- **Quota plans.** Created from scratch, sample data, a stamped territory alignment or a CSV, then edited in Quota Plan Builder.[^s2]
- **Territory Planning and Quota Attainment Planning.** Trailhead says both come standard with a Sales Planning license; territory planning is map-based.[^s5]

In Quota Plan Builder, a planner allocates an amount to all descendants or only the last-level descendants, using an equal, fixed or proportional allocation type, as a raw number or a percent of the parent.[^s2] An optional per-product buffer adds a percentage on top of quota targets, and formula columns such as revenue divided by units can be added.[^s2] The help navigation also lists topics for publishing alignments to sales territories and publishing quota plans to pipeline forecasting, which is how a finished plan flows back into day-to-day selling.[^s1]

## Licensing and access

Sales Planning costs extra and is available in Enterprise, Performance, Unlimited and Developer Editions, in English only, and only when the Web Services API is enabled.[^s1] Users need one of the Sales Planning Admin, Ops Manager or Ops Analyst permission sets plus one of the Query for Datapipelines User for Sales Planning, CRM Analytics Plus User or CRM Analytics Growth User permission sets.[^s2] Trailhead directs customers to their account executive to get it.[^s5]

## Limits and gotchas

- **Two generations.** Help separates current Sales Planning from Legacy Sales Planning, and the legacy hierarchy feature is marked for retirement as of Summer '26.[^s1][^s4]
- **Legacy hierarchy limits.** Legacy plans accept up to 1,000 hierarchy nodes by CSV or UI, with no more than 100 under one parent recommended for performance.[^s4]
- **Order of setup matters.** Product hierarchy, goals and targets must exist before a quota plan can be created.[^s2]
- **Analytics dependency.** Because the permission model requires Data Pipelines or CRM Analytics permission sets, plan access also depends on CRM Analytics licensing.[^s2]

## When to use it (and when not)

Use Sales Planning when territory design, headcount and quota setting are done by sales operations each year and the inputs already live in Salesforce. Salesforce's launch release highlighted top-down and bottom-up collaboration in one interface and balanced allocation of quota, headcount and budget.[^s6] For simple orgs, Enterprise Territory Management plus forecast quotas may be enough; Sales Planning adds modeling, allocation and plan publishing on top of them.[^s5]

## Connections

Sales Planning is part of `kt:sales-cloud`, built in Sales Cloud per the launch announcement.[^s6] It depends on `kt:crm-analytics` data pipelines and permission sets (`kt:permission-sets`), and integrates with `kt:data-cloud` as a data source.[^s1][^s2] It reuses and publishes to `kt:enterprise-territory-management`, and its quota plans feed forecasting (`kt:collaborative-forecasts`).[^s1][^s5] Incentive pay for the resulting quotas is handled by `kt:salesforce-spiff`, a sibling in the same sales performance portfolio, and `kt:sales-programs` is a neighbouring Sales Cloud topic not yet written.

## Sources

[^s1]: Salesforce Help, "Sales Planning Basics". https://help.salesforce.com/s/articleView?language=en_US&id=sales.sales_planning_basics.htm&type=5 (accessed 2026-12-13)
[^s2]: Salesforce Help, "Create a Quota Plan". https://help.salesforce.com/s/articleView?id=sales.quota_planning_create.htm&language=en_US&type=5 (accessed 2026-12-13)
[^s3]: Salesforce Help, "Set Up Product Hierarchy and Product Seasonality in Sales Planning". https://help.salesforce.com/s/articleView?id=sales.sales_planning_products.htm&language=en_US&type=5 (accessed 2026-12-13)
[^s4]: Salesforce Help, "Establish a Hierarchy for Your Sales Plan". https://help.salesforce.com/s/articleView?language=en_US&id=sf.legacy_sales_planning_plans_hierarchies.htm&type=5 (accessed 2026-12-13)
[^s5]: Trailhead, "Take the Pain Out of Planning for Sales". https://trailhead.salesforce.com/content/learn/modules/sales-planning-quick-look/take-the-pain-out-of-planning-for-sales (accessed 2026-12-13)
[^s6]: Salesforce News, "Salesforce Unveils Sales Planning Within CRM to Help Companies Build Data-Driven Sales Plans". https://www.salesforce.com/uk/news/stories/sales-planning-news/ (accessed 2026-12-13)
