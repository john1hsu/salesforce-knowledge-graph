---
id: kt:opportunity-products
type: StandardObject
title: Opportunity Products
aliases: [opportunity product, OpportunityLineItem, opportunity line item, opportunity line items, product schedules, OpportunityLineItemSchedule]
domain: data-model
summary: >-
  The Sales Cloud standard object (OpportunityLineItem) that records which products, in what quantity and at what
  sales price, make up an opportunity; each line points to a price book entry and rolls its total price up into the
  opportunity Amount, optionally spread over time with quantity or revenue schedules.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:sales-cloud]
related: [kt:price-books, kt:quotes-and-quote-line-items, kt:opportunity-splits, kt:collaborative-forecasts]
relations:
  - {predicate: dependsOn, object: kt:price-books}
  - {predicate: dependsOn, object: kt:multiple-currencies}
  - {predicate: consumedBy, object: kt:quotes-and-quote-line-items}
  - {predicate: consumedBy, object: kt:salesforce-cpq}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: queriedWith, object: kt:soql}
sources:
  - id: s1
    title: "OpportunityLineItem | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_opportunitylineitem.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s2
    title: "OpportunityLineItemSchedule | SOAP API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_opportunitylineitemschedule.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "Create an Opportunity and Add Products to It"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-opportunity-add-products
    type: official-learning
    accessed: 2026-12-09
  - id: s4
    title: "Product Schedules | REST API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_res/resources_opportunitylineitemschedules.htm
    type: official-docs
    accessed: 2026-12-09
created: 2026-12-09
---

# Opportunity Products

Opportunity products are the line items of a deal. In the UI they appear in the Products related list on an opportunity; in the API they are records of the `OpportunityLineItem` object, each tying one opportunity to one price book entry with a quantity and a sales price.[^s1] Adding them turns an opportunity's Amount from a rep's estimate into a figure calculated from what is actually being sold.[^s3]

## How it works

A line item needs two references on create: `OpportunityId` and `PricebookEntryId`. The `Product2Id` field is read-only, so integrations pick the product indirectly by choosing its price book entry.[^s1] The opportunity itself must carry a price book (`Pricebook2Id`), and every entry added has to belong to that price book. If the opportunity has none yet, the API assigns one only when the entry sits in an active price book whose currency matches the opportunity; otherwise the insert fails.[^s1]

In the UI the flow is the same: from the Products related list a user chooses Add Products, selects a price book, ticks the products, and enters quantities. In the Trailhead project an opportunity first saved with a typed Amount of 20,000 is recalculated to 18,000 once 20 units at 900 are added.[^s3]

Pricing fields interact in fixed ways. `ListPrice` mirrors the price book entry's price, while `UnitPrice` (labelled Sales Price) is what this deal charges. A create or update may set `UnitPrice` or `TotalPrice`, never both; changing `Quantity` alone adjusts the unit price and holds the total, and changing the percentage `Discount` alone adjusts the total and holds the unit price.[^s1]

Each line feeds its parent. Inserting a line increases the opportunity's Amount by the line's total price and its Expected Revenue by that total times the probability, and sets `HasOpportunityLineItem` to true. From then on Amount is read-only, and the API rejects changes to the opportunity's price book or currency.[^s1]

## Product schedules

When the products and schedules features are enabled, a line can be broken into installments stored as `OpportunityLineItemSchedule` records. Each schedule row has a type of Quantity, Revenue or Both, and the type must match what the product allows through its schedule flags.[^s2] A quantity row needs a quantity and no revenue, a revenue row the reverse, and a Both row needs each value.[^s2] Inserting rows raises the line's totals and the opportunity Amount; deleting the last row resets the line's schedule flags.[^s2] The REST API, from version 43.0, exposes a Product Schedules resource that can read, establish or re-establish, and delete all of a line's installments in one call.[^s4]

## Limits and gotchas

- Once a revenue schedule exists, updates to the line's Quantity and TotalPrice are ignored; a quantity schedule likewise locks Quantity.[^s1]
- Deleting a line item through the API bypasses the Recycle Bin, so it cannot be undeleted.[^s1]
- In Lightning Experience, ListPrice, Name and ProductCode are not populated before insert, so automation that needs them should run after insert.[^s1]
- With multiple currencies, a line's currency always follows the parent opportunity and cannot be changed on the line.[^s1]
- Creating or editing line items requires Edit access on the parent opportunity.[^s1]
- `ServiceDate` is honoured or ignored depending on the org's schedule date setting, so check that setting before relying on it in reports.[^s1]

## When to use it (and when not)

Use opportunity products whenever the forecast or reporting needs to know what was sold rather than just how much: product-level pipeline, quantity forecasting, or revenue recognised over months via schedules.[^s2] A typed Amount is simpler for deals with no catalogue, but it cannot be broken down by product and is overwritten as soon as products are added.[^s3]

## Connections

Opportunity products depend on **price books**, since every line points to a price book entry and the opportunity must be bound to one price book.[^s1] They also depend on **multiple currencies** where enabled, because line currency is inherited from the opportunity.[^s1] **Quotes and quote line items** and **Salesforce CPQ** build on the same line structure. Line amounts drive **collaborative forecasts**, and **opportunity splits** divide the resulting Amount among team members. Line items are queryable with **SOQL** and publish change events through **Change Data Capture**, which has had an OpportunityLineItem change event since API 60.0.[^s1]

## Sources
[^s1]: Salesforce Developers, "OpportunityLineItem | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_opportunitylineitem.htm (accessed 2026-12-09)
[^s2]: Salesforce Developers, "OpportunityLineItemSchedule | SOAP API Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_opportunitylineitemschedule.htm (accessed 2026-12-09)
[^s3]: Trailhead, "Create an Opportunity and Add Products to It". https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-opportunity-add-products (accessed 2026-12-09)
[^s4]: Salesforce Developers, "Product Schedules | REST API Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_res/resources_opportunitylineitemschedules.htm (accessed 2026-12-09)
