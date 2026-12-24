---
id: kt:cross-cloud-integration
type: Concept
title: Cross-Cloud Integration
aliases: [multi-cloud integration, multicloud Salesforce implementation, cross-cloud solution, connecting Salesforce clouds]
domain: integration
summary: >-
  The architecture work of connecting Salesforce's own clouds that run on separate stacks, such as the core platform
  (Sales and Service Cloud, Experience Cloud), B2C Commerce, Marketing Cloud Engagement and Data 360, so they share
  customers, orders and engagement data through connectors and APIs, with a clear system of record for each kind of data.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:customer-360]
related: [kt:salesforce-solution-kits, kt:marketing-cloud-connect, kt:salesforce-order-management, kt:person-accounts, kt:data-cloud]
relations:
  - {predicate: integratesWith, object: kt:b2c-commerce}
  - {predicate: integratesWith, object: kt:marketing-cloud-engagement}
  - {predicate: dependsOn, object: kt:experience-cloud-identity}
  - {predicate: queriedWith, object: kt:open-commerce-api}
sources:
  - id: s1
    title: "Deliver Connected Customer Experiences with Solution Kits (Salesforce Solution Kits: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-solution-kits-quick-look/c360-sk1
    type: official-learning
    accessed: 2026-12-24
  - id: s2
    title: "Customer 360 Marketing System Landscape (Reference Diagrams)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/reference-diagrams/guide/data-360-marketing.html
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Keep Shoppers Informed and Engaged with Transactional Emails"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/customer-engagement-solutions-for-b2c-commerce/keep-shoppers-informed-and-engaged-with-transactional-emails
    type: official-learning
    accessed: 2026-12-24
  - id: s4
    title: "Enable Unified Customer Identity (Cross-Cloud Customer Identity and Data Management for Salesforce B2C Commerce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/customer-identity-and-data-management-for-b2c-commerce/enable-unified-customer-identity
    type: official-learning
    accessed: 2026-12-24
  - id: s5
    title: "Stand-Up an Order Cancellation Capability With Commerce and Service Clouds"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/commerce-and-service-clouds-order-cancel-solution-kit/
    type: official-blog
    accessed: 2026-12-24
  - id: s6
    title: "Connect B2C Commerce, Commerce Cloud, and Service Cloud (Salesforce Order Management)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/om-salesforce-order-management/om-connect-b2c-commerce-service-cloud
    type: official-learning
    accessed: 2026-12-24
created: 2026-12-24
---

# Cross-Cloud Integration

**Cross-cloud integration** is the design of data and process flows between Salesforce products that do not share one database. The core platform (Sales Cloud, Service Cloud, Experience Cloud), B2C Commerce and Marketing Cloud Engagement each have their own data model, users and APIs, so a "Customer 360" experience only exists if architects connect them deliberately.[^s2][^s4] Salesforce's own reference landscape for marketing shows sales, service, commerce, Tableau and Data 360 talking to each other through a mix of native and custom connectors.[^s2]

## How it works

Most cross-cloud links are **connectors**: Salesforce-built frameworks that implementers install and extend, rather than switches in Setup. The Marketing Cloud Engagement connector for B2C Commerce and the Service Cloud connector for B2C Commerce are both distributed through GitHub and need development skills in both clouds.[^s3][^s5] Salesforce Solution Kits package these choices per use case, listing the required products, the workflow, the connecting technology (connectors or APIs), configuration steps and design considerations such as limits.[^s1]

Three recurring flows show the patterns in practice:

- **Commerce to marketing.** Shopper, catalog and order data is exported from B2C Commerce, sent to Marketing Cloud Engagement over SFTP and imported into data extensions; order placement fires a triggered send for the confirmation email.[^s3]
- **Commerce to service.** The Service Cloud connector copies header, line, shipment and payment details of each B2C order into Service Cloud, and agents cancel orders by calling the Commerce order-cancel REST API (OCAPI).[^s5]
- **Order management.** Salesforce Order Management connects to B2C Commerce from Business Manager and natively surfaces order summaries in the Service Console, where flow-driven actions handle cancels, returns and reships.[^s6]

Data 360 adds a hub-style option: the reference landscape places data ingestion, identity resolution, segmentation and activation in Data 360 between the other clouds.[^s2]

## Identity and system of record

The hardest design question is which cloud owns each kind of data. In Salesforce's unified customer identity pattern, Experience Cloud with Salesforce Identity owns the customer's profile and credentials, while B2C Commerce keeps shopping data such as address books and wish lists and links back to that profile through cross-cloud identifiers.[^s4] The storefront uses Salesforce Identity as an OAuth 2.0 provider, so one login works for both the community and the shop.[^s4] For orders, the solution-kit guidance warns that a commerce storefront is often the system of transaction but not a reliable record of order status, so an order management system should be the system of record that Service Cloud reads from.[^s5]

## Limits and gotchas

- The Service Cloud connector needs person accounts, and enabling person accounts can't be rolled back, so try it in a sandbox first.[^s5]
- Each service agent needs a matching Business Manager user mapped through named credentials, or cancel and refresh calls fail.[^s5]
- Order cancellation from Service Cloud works only while the Commerce order status is New, Open or Completed, so teams set a short grace period before export.[^s5]
- Salesforce estimates the Service Cloud side of that kit at roughly four times the Commerce-side effort, and it needs Apex and REST API skills.[^s5]
- Commerce-to-marketing feeds should be sized for volume and scheduled for low-traffic periods, and transactional email authoring moves out of storefront templates.[^s3]

## When to use it (and when not)

Use a Salesforce-provided connector or solution kit when the use case matches one, because it starts from a vetted pattern instead of a blank design.[^s1] Keep each flow one-directional where possible, as the Commerce-to-Marketing pattern does, and name the system of record for profiles, orders and engagement before building any sync.[^s3][^s4][^s5] Where several clouds need the same unified profile for segmentation and activation, route data through Data 360 instead of wiring every cloud to every other cloud.[^s2]

## Connections

Cross-cloud integration is a specialization of **integration patterns** applied to the clouds that make up **Customer 360**.[^s2] **Salesforce Solution Kits** are the packaged guidance for it.[^s1] It **integrates with** **B2C Commerce** and **Marketing Cloud Engagement** through their connectors, and is **queried with** the **Open Commerce API** for order actions.[^s3][^s5] It **depends on** **Experience Cloud identity** for a single customer login and profile, and on **person accounts** in Service Cloud.[^s4][^s5] **Salesforce Order Management** serves as the order system of record, and **Data 360** acts as the shared profile hub; **Marketing Cloud Connect** is the related link between the core platform and Marketing Cloud.[^s6][^s2]

## Sources

[^s1]: Trailhead, "Deliver Connected Customer Experiences with Solution Kits". https://trailhead.salesforce.com/content/learn/modules/salesforce-solution-kits-quick-look/c360-sk1 (accessed 2026-12-24)
[^s2]: Salesforce Architects, "Customer 360 Marketing System Landscape". https://architect.salesforce.com/docs/architect/reference-diagrams/guide/data-360-marketing.html (accessed 2026-12-24)
[^s3]: Trailhead, "Keep Shoppers Informed and Engaged with Transactional Emails". https://trailhead.salesforce.com/content/learn/modules/customer-engagement-solutions-for-b2c-commerce/keep-shoppers-informed-and-engaged-with-transactional-emails (accessed 2026-12-24)
[^s4]: Trailhead, "Enable Unified Customer Identity". https://trailhead.salesforce.com/content/learn/modules/customer-identity-and-data-management-for-b2c-commerce/enable-unified-customer-identity (accessed 2026-12-24)
[^s5]: Salesforce Blog, "Stand-Up an Order Cancellation Capability With Commerce and Service Clouds". https://www.salesforce.com/blog/commerce-and-service-clouds-order-cancel-solution-kit/ (accessed 2026-12-24)
[^s6]: Trailhead, "Connect B2C Commerce, Commerce Cloud, and Service Cloud". https://trailhead.salesforce.com/content/learn/modules/om-salesforce-order-management/om-connect-b2c-commerce-service-cloud (accessed 2026-12-24)
