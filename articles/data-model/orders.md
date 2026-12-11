---
id: kt:orders
type: StandardObject
title: Orders
aliases: [Order object, Salesforce Order, order products, OrderItem, reduction orders, Order Status Category]
domain: data-model
summary: >-
  The standard Order object records a customer's request for products or services against an account (and optionally
  a contract) with a required price book; its OrderItem children are the order products, a status picklist rolls up to
  Draft or Activated, and activated orders are locked against deletion and changed through reduction orders.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:sales-cloud]
related: [kt:contracts, kt:quotes-and-quote-line-items, kt:opportunity-products, kt:salesforce-order-management, kt:asset-hierarchy]
relations:
  - {predicate: dependsOn, object: kt:price-books}
  - {predicate: consumedBy, object: kt:salesforce-cpq}
  - {predicate: consumedBy, object: kt:b2b-commerce}
  - {predicate: queriedWith, object: kt:soql}
sources:
  - id: s1
    title: "Order | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_order.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "OrderItem | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_orderitem.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "Manage Products, Prices, Quotes, and Orders: Create Orders with Products"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-order-with-products
    type: official-learning
    accessed: 2026-12-11
  - id: s4
    title: "Create Orders, Contracts, and Assets with Salesforce CPQ"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/simplify-home-security-subscription-renewals/generate-orders-assets-contracts-subscriptions
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Orders

An **Order** is the standard object that captures what a customer has agreed to buy: it belongs to an account, can point to a contract, and carries a price book from which its line items are priced.[^s1] The line items are **order products**, stored in the `OrderItem` object, each representing a product your organization sells along with its quantity and price.[^s2] Orders sit downstream of opportunities and quotes in the quote-to-cash chain; the object exposes `OpportunityId` and `QuoteId` lookups, so an order can trace back to the deal that produced it.[^s1]

## How it works

The header record needs an account and a price book (`Pricebook2Id`); `ContractId` is an optional lookup in the object reference, and `EffectiveDate` and `EndDate` hold the order start and end dates.[^s1] The Trailhead project that teaches the object takes a stricter path: it creates a contract first, then a new order with account, start date and contract number, and only then adds products from a price book with quantities.[^s3] `TotalAmount` sums the net value of the order products, and the tax total adds `TotalTaxAmount` on top.[^s1]

Status works like the Contract object's. `Status` is an admin-defined picklist, and each value maps to a **Status Category** (`StatusCode`) of Draft or Activated; several labels such as "Ready for Review" can all map to Draft.[^s1] A third category, Superseded, exists only for Revenue Cloud Advanced (API 64.0 and later) and is used by supplemental orders.[^s1] A new order must be created in a status that maps to Draft, and activation is an update that changes `Status` to an activated value; the reference says Status is the only field you can change in that update.[^s1]

Each `OrderItem` requires its parent `OrderId` and a `PricebookEntryId` that is set on create and cannot be changed later; `ListPrice` is copied from that price book entry, while `UnitPrice` and `Quantity` hold the negotiated values.[^s2] An order can have products only if it has a price book, and every product must be listed in it.[^s2] Creating, editing or deleting order products requires Edit permission on the parent order.[^s2]

**Reduction orders** reverse all or part of an activated order. The read-only `IsReductionOrder` flag marks them, `OriginalOrderId` names the order being reduced (left blank when one reduction spans several orders), and each reducing line must set `OriginalOrderItemId`.[^s1][^s2] `AvailableQuantity` on the original line shows how much can still be reduced, and a line is reducible only while that value is above zero.[^s2]

## Limits and gotchas

- **Deletion.** Orders can be deleted only while in Draft; an activated order cannot be deleted.[^s1]
- **Back to Draft.** An activated order can return to Draft only if no reduction order products point at it.[^s1]
- **Draft-only header edits.** `AccountId` and `ContractId` can be updated only while the Status Category is Draft.[^s1]
- **No recycle bin for lines.** Order products deleted directly are not sent to the Recycle Bin and cannot be undeleted, though `getDeleted()` still reports them until purge.[^s2]
- **Optional price book is licence-bound.** Leaving `Pricebook2Id` null is possible only with the Optional Price Book order setting, which needs a B2B Commerce licence, and such orders do not support reduction or change orders.[^s1][^s2]
- **Licence-gated fields.** Several address, tax and sales-channel fields need Order Management, Revenue Cloud or B2B Commerce, and Salesforce Order Management itself requires price books.[^s1]
- **Locked lines.** From API 63.0 an order item can be flagged as locked, after which it and its children cannot be modified, added or deleted.[^s2]

## When to use it (and when not)

Use Orders when the business needs a fulfilment record separate from the sales forecast: the opportunity and its opportunity products describe a deal in progress, while the order records what was actually bought and drives provisioning or invoicing.[^s1][^s3] In a Salesforce CPQ org, orders are usually generated rather than keyed in. Checking **Ordered** on a quote creates the orders in the background, and grouping by quote line group can split one quote into several orders.[^s4] Checking **Contracted** on an activated order then generates the contract, subscriptions and assets in one step.[^s4] For B2C and B2B commerce fulfilment with order summaries, routing and returns, Salesforce Order Management builds on the same object rather than replacing it.[^s1]

## Connections

Orders are one of the **standard objects** and a core **Sales Cloud** record.[^s1] They **depend on price books**, because every order product references a price book entry.[^s2] Their natural relatives are **contracts**, which an order can belong to and which Trailhead creates first, **quotes**, which CPQ turns into orders, and **opportunity products**, the pre-sale line items whose role order products take over after the sale.[^s3][^s4] **Salesforce CPQ** and **B2B Commerce** consume the object, and CPQ order activation feeds the **asset** records that make up an account's installed base.[^s4][^s1] **Salesforce Order Management** extends orders for commerce fulfilment, and orders are read with **SOQL** like any other object.[^s1]

## Sources

[^s1]: Salesforce Developers, "Order" (Object Reference). https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_order.htm (accessed 2026-12-11)
[^s2]: Salesforce Developers, "OrderItem" (Object Reference). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_orderitem.htm (accessed 2026-12-11)
[^s3]: Trailhead, "Create Orders with Products". https://trailhead.salesforce.com/content/learn/projects/manage-products-prices-quotes-orders/create-order-with-products (accessed 2026-12-11)
[^s4]: Trailhead, "Create Orders, Contracts, and Assets with Salesforce CPQ". https://trailhead.salesforce.com/content/learn/projects/simplify-home-security-subscription-renewals/generate-orders-assets-contracts-subscriptions (accessed 2026-12-11)
