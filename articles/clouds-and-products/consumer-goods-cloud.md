---
id: kt:consumer-goods-cloud
type: Product
title: Consumer Goods Cloud
aliases: [Salesforce Consumer Goods Cloud, Consumer Goods Cloud Retail Execution, CG Cloud]
domain: clouds-and-products
summary: >-
  Salesforce's industry cloud for consumer goods brands, combining retail execution (store visits, assessment tasks
  and KPIs on an offline mobile app), trade promotion management, sales planning, distributor management and
  asset service on one data model built on Sales Cloud and Service Cloud.
release: "Winter '27"
status: current
broader: [kt:salesforce-industries]
related: [kt:sales-cloud, kt:service-cloud, kt:manufacturing-cloud]
relations:
  - {predicate: hasPart, object: kt:trade-promotion-management}
  - {predicate: dependsOn, object: kt:action-plans}
  - {predicate: integratesWith, object: kt:salesforce-maps}
sources:
  - id: s1
    title: "Consumer Goods Cloud CRM & Technology"
    publisher: Salesforce
    url: https://www.salesforce.com/products/consumer-goods-cloud/features/
    type: news
    accessed: 2026-12-15
  - id: s2
    title: "Plan and Manage Store Visits (Retail Execution in Consumer Goods Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/retail-execution-in-consumer-goods-cloud/plan-and-manage-store-visits
    type: official-learning
    accessed: 2026-12-15
  - id: s3
    title: "Set Up Store Visits: Capture Visit and KPI Data (Consumer Goods Cloud Data Model)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/consumer-goods-cloud-data-model/set-up-store-visits-and-capture-data
    type: official-learning
    accessed: 2026-12-15
  - id: s4
    title: "Standard Objects for Retail Execution (Consumer Goods Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.retail_api.meta/retail_api/sforce_api_objects_retail_overview.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Get Started with Retail Execution Visit Assistant in Consumer Goods Cloud"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/retail-execution-visit-assistant-in-consumer-goods-cloud-base-model/get-started-with-retail-execution-visit-assistant-in-consumer-goods-cloud
    type: official-learning
    accessed: 2026-12-15
created: 2026-12-15
---

# Consumer Goods Cloud

Consumer Goods Cloud is Salesforce's industry solution for brands that sell through retailers and distributors. Salesforce describes it as one connected platform covering sales planning, trade management, distributor operations, field execution and customer service, aimed at key account managers, sales operations, field teams and service teams.[^s1] The product FAQ says it is made up of five solutions and brings in the best of Sales Cloud and/or Service Cloud, so it does not require buying those clouds separately.[^s1]

## What it includes

The features page groups the product into several areas:[^s1]

- **Retail execution**: visit execution with configurable activity lists, an offline mobile app for iOS and Android, and the Visit Assistant agent.[^s1]
- **Trade promotion management (TPM)**: a TPM agent, accruals management, a trade planning calendar and promotion-effectiveness analytics built on Tableau Next.[^s1]
- **Planning**: a sales planning agent, advanced forecasting, sales agreements and customer business planning.[^s1]
- **Distributor management and service**: purchase orders, goods receipts and stock audits for distributors, plus asset service management and Omni-Channel case routing.[^s1]

## How retail execution works

Retail execution is the best-documented part. Field reps use the Retail Execution (RE) mobile app, and Salesforce Maps builds each day's route with drive times.[^s2] A **Visit** record must point to a Retail Store record as its place; the visitor is currently a user (guest users aren't supported), and status moves through Planned, In Progress, Abandoned and Completed.[^s3] Work in the store comes from an **action plan template** applied to the visit; only published templates can create action plans, and one template can be reused across many visits.[^s3]

Each action plan item becomes an **Assessment Task**, typed as a planogram check, inventory check, promotion check, order capture, in-store survey or other task. Whether a task is required is set on the action plan template item.[^s3] Six assessment task definitions ship predefined, and the in-store survey uses Salesforce Surveys.[^s2] In the app, reps can start ad-hoc visits, abandon a visit with a note, scan barcodes, see the last 10 visits to a store, take photos and notes for the next rep, and place orders from favorites or past orders.[^s2]

**KPIs** close the loop: values captured during a visit are stored as Retail Visit KPI records linked to the visit, its tasks and a Retail Store KPI record, whose targets are compared with the actuals.[^s3] Metrics such as share of shelf and facings feed this comparison.[^s2]

The **Retail Execution Visit Assistant** is an AI agent grounded in Salesforce data, available on desktop and mobile. It highlights critical tasks and compliance issues, answers product questions, summarizes account performance and visit history, and suggests which stores to prioritize; managers use it for coaching and visit audits.[^s5] The RE app also works without connectivity and syncs later.[^s5]

## Data model

The developer guide documents a dedicated consumer goods data model for retail execution.[^s4] Core objects include Visit, Visitor and VisitedParty; AssessmentTask, AssessmentTaskDefinition and AssessmentIndicatorDefinition; RetailStore, RetailStoreKpi, RetailVisitKpi, RetailLocationGroup and InStoreLocation; StoreActionPlanTemplate, StoreProduct, Assortment and AssortmentProduct; Promotion and PromotionProduct; and delivery-related objects such as DeliveryTask and SignatureTask. Most arrived between API versions 47.0 and 52.0, and from 55.0 standard objects such as Account, Product2 and Task carry consumer goods extensions.[^s4]

## Limits and gotchas

- Visits require a Retail Store as the place and only users as visitors, so model stores as Retail Store records rather than plain accounts.[^s3]
- Draft action plan templates can't generate tasks; publish them first, and version them deliberately because many visits share them.[^s3]
- Licensing is split by persona: the features page lists a Retail Execution merchandiser tier at $100 per user per month and Sales Core and Service Core tiers at $275, with TPM sold by quote; check current pricing before quoting.[^s1]

## When to use it

Choose Consumer Goods Cloud when revenue depends on what happens on retail shelves: store visits, planogram and promotion compliance, and trade spend. Manufacturers driven by volume agreements with business customers fit Manufacturing Cloud better, and generic field technicians doing repair work fit Field Service.[^s1][^s2]

## Connections

Consumer Goods Cloud sits under `kt:salesforce-industries` and builds on `kt:sales-cloud` and `kt:service-cloud`.[^s1] Its store work is driven by `kt:action-plans`, and reps' routes come from `kt:salesforce-maps`.[^s2][^s3] Trade promotion management (`kt:trade-promotion-management`) is one of its solution areas.[^s1] `kt:manufacturing-cloud` is the sibling industry cloud for manufacturers that sell on agreements rather than through retail stores.[^s1]

## Sources
[^s1]: Salesforce, "Consumer Goods Cloud CRM & Technology". https://www.salesforce.com/products/consumer-goods-cloud/features/ (accessed 2026-12-15)
[^s2]: Trailhead, "Plan and Manage Store Visits (Retail Execution in Consumer Goods Cloud)". https://trailhead.salesforce.com/content/learn/modules/retail-execution-in-consumer-goods-cloud/plan-and-manage-store-visits (accessed 2026-12-15)
[^s3]: Trailhead, "Set Up Store Visits: Capture Visit and KPI Data (Consumer Goods Cloud Data Model)". https://trailhead.salesforce.com/content/learn/modules/consumer-goods-cloud-data-model/set-up-store-visits-and-capture-data (accessed 2026-12-15)
[^s4]: Salesforce Developers, "Standard Objects for Retail Execution (Consumer Goods Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.retail_api.meta/retail_api/sforce_api_objects_retail_overview.htm (accessed 2026-12-15)
[^s5]: Trailhead, "Get Started with Retail Execution Visit Assistant in Consumer Goods Cloud". https://trailhead.salesforce.com/content/learn/modules/retail-execution-visit-assistant-in-consumer-goods-cloud-base-model/get-started-with-retail-execution-visit-assistant-in-consumer-goods-cloud (accessed 2026-12-15)
