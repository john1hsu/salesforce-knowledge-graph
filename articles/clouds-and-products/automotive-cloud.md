---
id: kt:automotive-cloud
type: Product
title: Automotive Cloud
aliases: [Salesforce Automotive Cloud, Agentforce Automotive, Driver 360]
domain: clouds-and-products
summary: >-
  Salesforce's industry CRM for automakers (OEMs), dealers, captive finance companies and fleet operators, which adds a
  vehicle-centric data model, Vehicle and Driver consoles, dealer performance tools, warranty and claims, lending and
  repossession, and telematics-driven actionable events to the Salesforce platform.
release: "Winter '27"
status: current
broader: [kt:salesforce-industries]
related: [kt:manufacturing-cloud, kt:financial-services-cloud, kt:sales-cloud, kt:service-cloud, kt:data-cloud]
relations:
  - {predicate: dependsOn, object: kt:omnistudio}
  - {predicate: dependsOn, object: kt:salesforce-scheduler}
  - {predicate: hasPart, object: kt:action-plans}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: integratesWith, object: kt:actionable-relationship-center}
sources:
  - id: s1
    title: "Automotive Cloud Standard Objects (Automotive Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/industries/automotive-cloud/guide/automotive-objects.html
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Get to Know Automotive Cloud (Automotive Cloud: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/automotive-cloud-quick-look/get-to-know-automotive-cloud
    type: official-learning
    accessed: 2026-12-14
  - id: s3
    title: "Connect Customer and Vehicle Data (Automotive Cloud Foundations)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/automotive-cloud-foundations/connect-customer-and-vehicle-data
    type: official-learning
    accessed: 2026-12-14
  - id: s4
    title: "Review Asset and Vehicle Records (Vehicle and Asset Management in Automotive Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/vehicle-and-asset-management-in-automotive-cloud/review-asset-and-vehicle-records
    type: official-learning
    accessed: 2026-12-14
  - id: s5
    title: "Salesforce Automotive Cloud — product page and release highlights"
    publisher: Salesforce
    url: https://www.salesforce.com/automotive/cloud/
    type: news
    accessed: 2026-12-14
  - id: s6
    title: "New Salesforce Automotive Cloud Helps the Industry Deliver on the Promise of Connected Vehicles"
    publisher: Salesforce
    url: https://www.salesforce.com/it/news/stories/salesforce-announces-automotive-cloud-driver360/
    type: news
    accessed: 2026-12-14
created: 2026-12-14
---

# Automotive Cloud

**Automotive Cloud** is Salesforce's industry cloud for the automotive value chain. Trailhead calls it a purpose-built AI CRM for the industry that brings sales, service, finance and fleet operations onto one platform, for OEMs, dealers, captive finance companies and fleet operators.[^s2] Salesforce announced it on October 13, 2022 and made it generally available on October 17, 2022, with **Driver 360** (a Driver Console with household management, a Vehicle Console, an automotive data foundation built on the STAR standard, lead management and dealer performance management) as its backbone.[^s6]

## How it works

The product extends the platform with an automotive data model. **VehicleDefinition** describes a typical vehicle model, and **Vehicle** describes an individual physical vehicle.[^s1] A Vehicle Definition extends standard Product records with model specifications such as dimensions, battery, fuel and transmission.[^s3] Every vehicle is also tracked as an **Asset**, so a vehicle has both an Asset and a Vehicle record, while a part or accessory (a battery, for example) has only an Asset record whose parent asset is the vehicle.[^s4] Stakeholders such as customers, dealers, financial institutions, households and drivers attach to a vehicle through Asset Account Participant and Asset Contact Participant records, with roles and effective dates.[^s3][^s4]

Around this model, Trailhead groups the product into four solution areas:[^s2]

- **Sales**: leads and opportunities, dealer and vehicle search, inventory, trade-in valuations, test drives, and dealer sales programs and performance.[^s2]
- **Finance**: loan and lease origination, applicant screening and verification, disbursement, and debt recovery including repossession.[^s2]
- **Service**: a 360-degree customer view, warranty lifecycle management, service appointments, prework estimates and product service campaigns such as recalls.[^s2]
- **Fleet**: bulk fleet management, maintenance planning with action plans, and automated telematics orchestration.[^s2]

Supporting objects include Fleet, Visit (field-rep visits to dealers), Claim (warranty and supplier recovery claims), RebateClaim and TransactionJournal (dealer proof of sale), FinancialAccount (loans and leases), Repossession, the ActionableEvent orchestration objects, and TelemetryDefinition for vehicle telemetry.[^s1] The Vehicle Console surfaces odometer, market price, residual value, registration, recalls, warranties, claims and appointments, and can be extended with telematics and ADAS data, timelines and relationship graphs.[^s3]

## Limits and gotchas

- The standard objects are available in Enterprise, Unlimited and Developer Editions, in Lightning Experience; many objects need a recent API version (for example, Repossession objects need API 68.0 or later).[^s1]
- There is no standalone Driver or Dealer object: dealers are modeled with Accounts and service territories, and drivers as participants on the vehicle.[^s1][^s4]
- Test-drive and service booking runs on Salesforce Scheduler with OmniStudio flows; OEMs and dealers can book both, but customers can book only service appointments.[^s3]
- Salesforce has repositioned the product around AI agents. Its Winter '27 highlights list an AI Sales Concierge, a Claims Adjudication Agent and the full repossession lifecycle.[^s5]

## When to use it (and when not)

Use Automotive Cloud when the vehicle itself, not just the customer, is the center of the data model: OEM–dealer networks, warranty and recall operations, captive lending, or connected-vehicle telematics.[^s2][^s3] A manufacturer of non-vehicle goods that mainly needs run-rate forecasting and sales agreements fits Manufacturing Cloud better, and a lender without vehicle assets fits Financial Services Cloud. Salesforce sells the product in Sales and Service bundles that include the automotive data model.[^s5]

## Connections

Automotive Cloud is one of the **Salesforce Industries** clouds and shares dealer-performance ideas such as sales agreements and visits with **Manufacturing Cloud**; its WarrantyTerm object is shared with Manufacturing Cloud, and its FinancialAccount-based lending model is the neighbour of **Financial Services Cloud**.[^s6][^s1] It builds on **Sales Cloud** and **Service Cloud** processes, depends on **OmniStudio** and **Salesforce Scheduler** for guided booking, and uses **Action Plans** for fleet maintenance.[^s2][^s3] Vehicle and customer data can be unified in **Data Cloud** (Data 360), the product's AI features run on **Agentforce**, and vehicle stakeholders are visualized with the **Actionable Relationship Center**.[^s5][^s3]

## Sources
[^s1]: Salesforce, "Automotive Cloud Standard Objects". https://developer.salesforce.com/docs/industries/automotive-cloud/guide/automotive-objects.html (accessed 2026-12-14)
[^s2]: Trailhead, "Get to Know Automotive Cloud". https://trailhead.salesforce.com/content/learn/modules/automotive-cloud-quick-look/get-to-know-automotive-cloud (accessed 2026-12-14)
[^s3]: Trailhead, "Connect Customer and Vehicle Data". https://trailhead.salesforce.com/content/learn/modules/automotive-cloud-foundations/connect-customer-and-vehicle-data (accessed 2026-12-14)
[^s4]: Trailhead, "Review Asset and Vehicle Records". https://trailhead.salesforce.com/content/learn/modules/vehicle-and-asset-management-in-automotive-cloud/review-asset-and-vehicle-records (accessed 2026-12-14)
[^s5]: Salesforce, "Salesforce Automotive Cloud". https://www.salesforce.com/automotive/cloud/ (accessed 2026-12-14)
[^s6]: Salesforce, "New Salesforce Automotive Cloud Helps the Industry Deliver on the Promise of Connected Vehicles". https://www.salesforce.com/it/news/stories/salesforce-announces-automotive-cloud-driver360/ (accessed 2026-12-14)
