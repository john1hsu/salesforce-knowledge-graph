---
id: kt:salesforce-order-management
type: Product
title: Salesforce Order Management
aliases: [Order Management, SOM, Salesforce OMS]
domain: clouds-and-products
summary: >-
  Salesforce's licensed order management system on the core platform, which consolidates orders from every channel into
  an Order Summary record and drives fulfillment, payment capture, invoicing, cancellations and returns with flows and
  ConnectApi order actions.
release: "Winter '27"
status: current
broader: [kt:commerce-cloud]
related: [kt:service-cloud, kt:omnichannel-inventory]
relations:
  - {predicate: integratesWith, object: kt:b2c-commerce}
  - {predicate: configuredVia, object: kt:flow-builder}
  - {predicate: queriedWith, object: kt:connect-api}
  - {predicate: dependsOn, object: kt:permission-set-licenses}
sources:
  - id: s1
    title: "Use Order Summaries to Manage Orders (Salesforce Order Management, Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/om-salesforce-order-management/om-use-order-summaries
    type: official-learning
    accessed: 2026-11-29
  - id: s2
    title: "Streamline Order Fulfillment and Payment Processing (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/om-salesforce-order-management/om-streamline-order-fulfillment-payment
    type: official-learning
    accessed: 2026-11-29
  - id: s3
    title: "Configure Access and Permissions, and Payments (Salesforce Order Management for Salesforce Commerce, Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scom-order-management/scom-som-configure-access-and-permissions
    type: official-learning
    accessed: 2026-11-29
  - id: s4
    title: "OrderSummary Class (ConnectApi), Apex Reference Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexcode/apex_ConnectAPI_OrderSummary_static_methods.htm
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# Salesforce Order Management

Salesforce Order Management (SOM) is the order management system of the Commerce family that runs on the core
Salesforce platform. It pulls order processing and order activity from every sales channel into one record, the
**Order Summary**, which then tracks the order from capture through fulfillment, payment, shipping, delivery and
after-sale service.[^s1] Because it lives in the same org as CRM data, service agents and operations staff work orders
in a Lightning console app (Order Management, `standard__OMConsole`) rather than in a separate warehouse system.[^s3]

## Data model: original order, summary and change orders

The design separates what the customer asked for from what is currently true about the order.[^s1]

- **Order** is the original transaction. Once it is activated, a Create Order Summary flow builds the Order Summary and the Order is locked; it records customer intent and feeds bookings reporting.[^s1]
- **Order Summary** is the current state of the order, reflecting fulfillment, discounts, cancellations, returns, refunds and reshipments. It cannot exist without its original Order, and its financial fields are read-only.[^s1]
- **Change Order** records a substantive change such as a cancellation or return. Routine fulfillment status updates do not create one. The summary always equals the original order plus all of its change orders.[^s1]

Order Summary, Fulfillment Order and Fulfillment Order Product require an Order Management license, while Order,
Invoice and Credit Memo are standard objects. The product also uses Order Payment Summary, Payment, Payment
Authorization, Refund, Return Order and Process Exception, and custom report types exist for these objects.[^s1]

## How fulfillment and payment work

Fulfillment is orchestrated with Flow Builder. The product ships sample flows, supports custom approval steps such as
fraud review, and can also be driven from APIs and Apex.[^s2] An order whose products can all ship together gets one
fulfillment order; otherwise one is created per shipping group, each linked to the summary and carrying location,
status, carrier, shipping method and recipient. Rejected fulfillment orders can be rerouted with Distributed Order
Management flows, and stores get a Store Fulfillment App and pick tickets.[^s2]

Payments run in three merchant-controlled stages: authorize, capture, then invoice and reconcile. Each order has one
Order Payment Summary that groups payments by method and shows amounts authorized, captured and refunded and the
balance due.[^s2] Invoices record captured funds and credit memos record refunds from returns; both are generated
automatically, but reconciliation with the accounting system still needs an integration.[^s2] Payments can come from
the Salesforce Payments package or from a custom gateway built on the Apex payment connector framework, with a named
credential holding the gateway's authentication.[^s3]

Developers act on orders through the `ConnectApi.OrderSummary` Apex class (and matching Connect REST resources). Its
static methods follow a preview-then-submit pattern for cancels, returns and price adjustments, create credit memos and
invoices, and apply funds or send refunds as asynchronous background jobs.[^s4]

## Licensing, access and gotchas

- Users need the System Administrator profile or a Standard Platform User profile plus the Order Management permission set license, and access to the Order Management console app.[^s3]
- Shipped persona permission sets (Operations Manager, Agent, Shopper) cannot be edited, so teams clone them or create custom sets; clones count against org limits.[^s3]
- Assigning a user more than one permission set that carries the Order Management license consumes more than one license, so the recommended layout is one persona set per user plus a custom set for console and customizations.[^s3]
- Many personal-data fields on order objects are read-only during normal processing; only administrators or users with the Edit Activated Orders permission can change them.[^s3]
- The Shopper persona gives an external system such as a B2C Commerce storefront read-only, self-service access to fulfillment data, which is how storefront order-status and self-service requests are served.[^s3]
- Payment capture and refunds require Salesforce Payments and Order Management licenses in the same org, or a Connected Commerce license.[^s2]

## When to use it

SOM fits when orders arrive from several channels (B2C storefronts, B2B stores, agents placing orders on behalf of
customers) and the business wants one service-facing view with automated fulfillment and payment handling.[^s1][^s2]
Order on Behalf Of lets service reps place orders for registered or guest customers.[^s1] It is not an ERP or general
ledger: accounting reconciliation stays in the financial system, so plan that integration early.[^s2]

## Connections

- **broader → `kt:commerce-cloud`**: SOM is the order layer of the Commerce family and receives orders created by its storefronts.[^s1]
- **integratesWith → `kt:b2c-commerce`**: storefronts call into SOM through the Shopper persona for self-service order requests.[^s3]
- **configuredVia → `kt:flow-builder`**: order summary creation, fulfillment routing and returns run as flows and flow core actions.[^s1][^s2]
- **queriedWith → `kt:connect-api`**: order actions are exposed as ConnectApi Apex classes and Connect REST resources.[^s4]
- **dependsOn → `kt:permission-set-licenses`**: access to the licensed order objects is granted through the Order Management permission set license.[^s3]
- **related → `kt:omnichannel-inventory`, `kt:service-cloud`**: flow actions use Omnichannel Inventory availability to find routes with the fewest splits, and service agents work orders in a console.[^s1][^s3]

## Sources
[^s1]: Trailhead, "Use Order Summaries to Manage Orders". https://trailhead.salesforce.com/content/learn/modules/om-salesforce-order-management/om-use-order-summaries (accessed 2026-11-29)
[^s2]: Trailhead, "Streamline Order Fulfillment and Payment Processing". https://trailhead.salesforce.com/content/learn/modules/om-salesforce-order-management/om-streamline-order-fulfillment-payment (accessed 2026-11-29)
[^s3]: Trailhead, "Configure Access and Permissions, and Payments". https://trailhead.salesforce.com/content/learn/modules/scom-order-management/scom-som-configure-access-and-permissions (accessed 2026-11-29)
[^s4]: Salesforce Developers, "OrderSummary Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexcode/apex_ConnectAPI_OrderSummary_static_methods.htm (accessed 2026-11-29)
