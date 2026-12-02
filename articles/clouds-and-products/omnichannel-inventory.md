---
id: kt:omnichannel-inventory
type: Product
title: Omnichannel Inventory
aliases: [OCI, Salesforce Omnichannel Inventory, Omnichannel Inventory service]
domain: clouds-and-products
summary: >-
  Salesforce's multitenant, headless inventory service that keeps near real-time, location-level availability and
  reservations for B2C Commerce and Salesforce Order Management, organised into locations and location groups.
release: "Winter '27"
status: current
broader: [kt:commerce-cloud]
related: [kt:b2b-commerce, kt:composable-storefront]
relations:
  - {predicate: integratesWith, object: kt:b2c-commerce}
  - {predicate: integratesWith, object: kt:salesforce-order-management}
  - {predicate: queriedWith, object: kt:salesforce-commerce-api}
  - {predicate: queriedWith, object: kt:connect-api}
  - {predicate: configuredVia, object: kt:location-groups}
sources:
  - id: s1
    title: "Get Started with Omnichannel Inventory (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/get-started-with-omnichannel-inventory
    type: official-learning
    accessed: 2026-12-02
  - id: s2
    title: "Explore Omnichannel Inventory APIs (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/explore-omnichannel-inventory-apis
    type: official-learning
    accessed: 2026-12-02
  - id: s3
    title: "Load Shedding and Rate Limiting (B2C Commerce API guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/throttle-rates.html
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "LocationGroup (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/sfdx_cli_reference/sforce_api_objects_locationgroup.htm
    type: official-docs
    accessed: 2026-12-02
created: 2026-12-02
---

# Omnichannel Inventory

Omnichannel Inventory (OCI) is Salesforce's inventory availability service for commerce. It aggregates stock counts from warehouses, distribution centres and stores and exposes near real-time, location-level availability across every selling channel, so storefronts, order management and service agents work from one view of what can be sold.[^s1] It is built from three pieces: the OCI service itself (a multitenant set of headless Commerce APIs for availability and reservations), the Omnichannel Inventory console app for managing locations and looking up stock, and prebuilt integrations with B2C Commerce and Salesforce Order Management, plus Connect REST APIs for other platform apps such as B2B Commerce.[^s1]

OCI is not sold on its own: the org needs B2C Commerce, Salesforce Order Management, or both, although third-party systems can still feed it.[^s1] It is also deliberately narrow. It does not replace an ERP, warehouse or supply-chain system of record, a product information system, or intelligent order allocation, and it does not estimate delivery dates.[^s1]

## How it works

The data model starts with **locations** (any physical site holding stock) and **location groups**, which bundle related locations by region, brand or storefront to give an aggregate view. A location can sit in several groups, and a group can be tied to a storefront, which is how merchants control which stores count toward the online available-to-sell figure.[^s1] On the platform, the LocationGroup object represents such a group and has been available since API version 51.0.[^s4] The mapping of locations to groups is called the location graph, and locations and groups must exist before any inventory data is imported.[^s2]

For each SKU and location OCI tracks quantity on hand, quantity reserved, safety stock and future (preorder or backorder) inventory with an expected date. It derives two figures from them: **available to fulfill** is on hand minus reserved minus safety stock, and **available to order** adds future inventory to that calculation.[^s2]

**Reservations** are the core transactional object. One is created when a shopper adds to cart or places an order, reduces both availability figures, and cannot be created when availability is zero.[^s2] A reservation can be placed against a whole location group and later transferred to a specific location once routing logic picks where to ship from, which supports ship-from-store and buy online, pick up in store.[^s1][^s4] Reservations are released for abandoned carts or cancellations and fulfilled when goods ship, which also decrements on-hand counts.[^s2]

## APIs and data loading

OCI exposes two API collections. The Salesforce Commerce API families (Inventory Availability, Inventory Impex and Inventory Reservation) are what the native B2C Commerce and Order Management integrations use; the Connect REST APIs serve Salesforce Platform apps, and only they can upload the location graph.[^s2] Salesforce recommends the Commerce import API for bulk loads because it handles far higher record volumes, while availability updates from a WMS, ERP or point of sale arrive through batch-update calls and consumers poll a delta endpoint with a token to pick up changes.[^s2]

## Limits and gotchas

- OCI APIs are protected by rate limiting only, not load shedding, and the limits roll per time window; an org that stays over quota too long is blocked until usage falls.[^s3]
- As verified for Winter '27, get-availability and the reservation endpoints allow 10,000 requests per 10 seconds, availability batch-update 100 per 10 seconds, and inventory imports 2 per 10 seconds.[^s3]
- Exceeding a rate limit returns HTTP 429, so integrations should back off and retry rather than hammer the service.[^s3]
- Because imports are throttled so tightly, push frequent stock changes as batch updates and reserve file imports for full loads.[^s2][^s3]

## Connections

OCI sits under **Commerce Cloud** as part of its inventory layer. It **integrates with** B2C Commerce for cart and checkout availability and with Salesforce Order Management, which uses its Connect REST APIs to route and fulfil orders across locations.[^s1][^s2] It is **queried with** the Salesforce Commerce API and the Connect API, and it is **configured via** location groups, the Platform objects that define which stock is sellable where.[^s2][^s4] B2B Commerce on Lightning can consume the same availability through the Connect REST integration.[^s1]

## Sources
[^s1]: Trailhead, "Get Started with Omnichannel Inventory". https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/get-started-with-omnichannel-inventory (accessed 2026-12-02)
[^s2]: Trailhead, "Explore Omnichannel Inventory APIs". https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/explore-omnichannel-inventory-apis (accessed 2026-12-02)
[^s3]: Salesforce Developers, "Load Shedding and Rate Limiting". https://developer.salesforce.com/docs/commerce/commerce-api/guide/throttle-rates.html (accessed 2026-12-02)
[^s4]: Salesforce Developers, "LocationGroup | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/sfdx_cli_reference/sforce_api_objects_locationgroup.htm (accessed 2026-12-02)
