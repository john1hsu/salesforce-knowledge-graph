---
id: kt:location-object
type: StandardObject
title: Location Object
aliases: [Location standard object, Schema.Location, Location sObject, inventory location, mobile location]
domain: data-model
summary: >-
  The Location standard object represents a warehouse, service vehicle, work site, store or other physical place
  where a team works or keeps stock; it forms a self-referencing hierarchy, anchors Field Service inventory and
  Omnichannel Inventory, and is turned on by location-based features rather than available in every org.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:address-object, kt:geolocation-fields, kt:hierarchical-relationships, kt:service-territories, kt:location-groups, kt:picklist-fields]
relations:
  - {predicate: consumedBy, object: kt:field-service}
  - {predicate: consumedBy, object: kt:omnichannel-inventory}
  - {predicate: consumedBy, object: kt:public-sector-solutions}
  - {predicate: hasPart, object: kt:address-object}
sources:
  - id: s1
    title: "Location (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-location.html
    type: official-docs
    accessed: 2027-01-02
  - id: s2
    title: "Field Service Inventory Management Data Model"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/fsl_dev_soap_inventory.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s3
    title: "Get Started with Field Service and Operations (Field Service Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/field_service_basics/field_service_basics_intro
    type: official-learning
    accessed: 2027-01-02
  - id: s4
    title: "Use the Omnichannel Inventory App"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/use-the-omnichannel-inventory-app
    type: official-learning
    accessed: 2027-01-02
  - id: s5
    title: "LocationGroup (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-locationgroup.html
    type: official-docs
    accessed: 2027-01-02
  - id: s6
    title: "Location (Public Sector Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.psc_api.meta/psc_api/sforce_psc_api_objects_location.htm
    type: official-docs
    accessed: 2027-01-02
created: 2027-01-02
---

# Location Object

The Location object is a standard object whose records stand for a physical place: a warehouse, a service vehicle,
a work site, or another part of the region where a field team works.[^s1] Since API version 51.0 it also represents
the distribution centers, warehouses and stores where Omnichannel Inventory holds stock for orders.[^s1][^s4] The
object was introduced in API version 39.0 and supports the usual calls, including create, query, update, upsert,
delete, undelete and search.[^s1]

Location is not on in every org. At least one location-based feature must be enabled, such as Field Service,
Omnichannel Inventory, Fulfillment Orders, Commerce Store, Health Cloud, Industries Insurance, Industries Visit,
Public Sector, Retail Execution or Work.com.[^s1] The Public Sector developer guide documents the same object with the
same core fields.[^s6]

## How it works

Key fields, as the object reference lists them:[^s1]

- `LocationType`: a required picklist that ships with no values, so an admin must add values before any record can be saved.[^s1]
- `ParentLocationId`: a lookup to another Location, for example a warehouse that is the parent of the vans parked there.[^s1]
- `RootLocationId` (read-only) and `LocationLevel`: the top of the hierarchy, and the depth, where 1 is a root and 2 its child.[^s1]
- `IsInventoryLocation`: marks a place that stores parts; only such locations can hold product items.[^s1][^s2]
- `IsMobile`: marks a location that moves, such as a truck or a tool box.[^s1]
- `VisitorAddressId`: a lookup to an Address record for an account's or client's address.[^s1]
- `Latitude`, `Longitude` and a `Location` geolocation compound field, plus a restricted `TimeZone` picklist.[^s1]
- Lifecycle dates such as `OpenDate`, `CloseDate`, `PossessionDate` and construction and remodel start and end dates.[^s1]
- Order Management fields from API 55.0, such as `FoCapacity` (null means no limit) and `AssignedFoCount`.[^s1]

From API 49.0 locations can carry tasks and events.[^s1] A location can be tied to several accounts and service
territories, hold several addresses, and act as a customer site through associated-location records.[^s1] The object
has the standard feed, history, share and owner sharing rule objects, and a change event object from API 48.0.[^s1]

In Field Service inventory, each product item records the stock of one product at one location, and its quantity
updates when parts are transferred or consumed.[^s2] Product transfers and shipments move stock between locations,
product requests reorder it, and product item transactions log each change.[^s2] Trailhead describes product
transfers as moves of inventory between locations.[^s3]

In Omnichannel Inventory, admins add locations, group them into location groups, tie each group to one or more
storefronts, and then commit the entries to the Omnichannel Inventory service.[^s4] A location group, added in API
51.0, gives an aggregate view of availability across its locations, such as the warehouses in one region.[^s5]

## Limits and gotchas

- **Empty type picklist.** Record creation fails until `LocationType` has values, so add them before any data load.[^s1]
- **Name clash in Apex.** Use `Schema.Location` for the object and `System.Location` for the geolocation compound field.[^s1]
- **Inventory flag first.** A product item can only reference a location with `IsInventoryLocation` selected.[^s1][^s2]
- **Set up before stock.** Locations and location groups must exist before inventory data is uploaded to Omnichannel Inventory.[^s4]
- **No stated depth limit.** The reference documents `LocationLevel` but gives no maximum hierarchy depth.[^s1]

## When to use it (and when not)

Use Location when a place has its own lifecycle, stock, hierarchy or routing role: a depot with vans, a store that
fulfills orders, or a site a crew visits.[^s1][^s2] For a plain mailing or billing address on a record, the compound
address fields on Account, Contact and other objects are enough; Location adds setup and depends on a feature that
turns it on.[^s1]

## Connections

Location sits under **standard objects**. Its `ParentLocationId` lookup makes it a **hierarchical relationship** on
itself, and its coordinates tie it to **geolocation fields**.[^s1] It has Address records as parts and points to
one through `VisitorAddressId`.[^s1] It is consumed by **Field Service**, which uses it for inventory and
links it to **service territories**, by **Omnichannel Inventory**, which groups it into **location groups**, and by
**Public Sector Solutions**.[^s1][^s2][^s5][^s6] Its required type field is a **picklist field** with no preset
values.[^s1]

## Sources

[^s1]: Salesforce Developers, "Location (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-location.html (accessed 2027-01-02)
[^s2]: Salesforce Developers, "Field Service Inventory Management Data Model". https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/fsl_dev_soap_inventory.htm (accessed 2027-01-02)
[^s3]: Trailhead, "Get Started with Field Service and Operations (Field Service Basics)". https://trailhead.salesforce.com/content/learn/modules/field_service_basics/field_service_basics_intro (accessed 2027-01-02)
[^s4]: Trailhead, "Use the Omnichannel Inventory App". https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/use-the-omnichannel-inventory-app (accessed 2027-01-02)
[^s5]: Salesforce Developers, "LocationGroup (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-locationgroup.html (accessed 2027-01-02)
[^s6]: Salesforce Developers, "Location (Public Sector Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.psc_api.meta/psc_api/sforce_psc_api_objects_location.htm (accessed 2027-01-02)
