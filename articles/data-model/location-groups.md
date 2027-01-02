---
id: kt:location-groups
type: StandardObject
title: Location Groups
aliases: [LocationGroup, LocationGroup object, location group, LocationGroupAssignment, OCI location groups]
domain: data-model
summary: >-
  Location groups are Omnichannel Inventory records (the LocationGroup standard object, joined to Location through
  LocationGroupAssignment) that bundle related stock locations so availability can be read, and reservations made,
  across the whole set rather than one warehouse or store at a time.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:omnichannel-inventory]
related: [kt:location-object, kt:junction-object, kt:change-data-capture]
relations:
  - {predicate: consumedBy, object: kt:omnichannel-inventory}
  - {predicate: consumedBy, object: kt:b2c-commerce}
  - {predicate: queriedWith, object: kt:connect-api}
  - {predicate: queriedWith, object: kt:salesforce-commerce-api}
sources:
  - id: s1
    title: "LocationGroup (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-locationgroup.html
    type: official-docs
    accessed: 2027-01-02
  - id: s2
    title: "LocationGroupAssignment (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-locationgroupassignment.html
    type: official-docs
    accessed: 2027-01-02
  - id: s3
    title: "Use the Omnichannel Inventory App"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/use-the-omnichannel-inventory-app
    type: official-learning
    accessed: 2027-01-02
  - id: s4
    title: "Explore Omnichannel Inventory APIs"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/explore-omnichannel-inventory-apis
    type: official-learning
    accessed: 2027-01-02
  - id: s5
    title: "Salesforce Omnichannel Inventory Resources (Connect REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.chatterapi.meta/chatterapi/connect_resources_omnichannel_inventory_resources.htm
    type: official-docs
    accessed: 2027-01-02
created: 2027-01-02
---

# Location Groups

A location group is a set of related inventory locations in Omnichannel Inventory (OCI), such as all the warehouses
in one region or every store that serves one web storefront.[^s1][^s3] It is stored in the `LocationGroup` standard
object, added in API version 51.0, which gives an aggregate view of availability across its member locations.[^s1]
OCI can place a reservation against the group as a whole and later assign it to one or more of the locations in
it.[^s1] The object exists only in orgs with Omnichannel Inventory.[^s1]

## How it works

The data model has three parts. `Location` records are the physical places (distribution centers, warehouses,
stores).[^s3] `LocationGroup` records are the sets.[^s1] `LocationGroupAssignment`, also from API 51.0, links one
location to one group; both of its parent lookups are master-detail.[^s2] A location may belong to several groups,
and each membership is its own assignment record.[^s2] The assignment also carries read-only copies of the names and
external references of its location and group.[^s2]

Key points on `LocationGroup`, per the object reference:[^s1]

- A name and an optional description identify the group.[^s1]
- A text field ties the group to an inventory list in B2C Commerce; its value must match that list's ID.[^s1]
- `IsEnabled`: when false, inventory functions ignore the group and its data is not synced with OCI.[^s1]
- `ShouldSyncWithOci`: controls whether the group's inventory data is synchronized with the OCI service.[^s1]
- The object supports create, update, upsert, delete, undelete, query and search, with feed, history, share and owner sharing rule objects.[^s1]
- A change event object, `LocationGroupChangeEvent`, is available from API 62.0.[^s1]

Admins build the structure in the Omnichannel Inventory app: add locations, add groups, assign each location to one
or more groups, tie each group to one or more storefronts, and then commit the entries to the OCI service.[^s3] The
app's inventory lookup searches by SKU and location group and shows available-to-fulfill, available-to-order,
on-hand, future stock, reservations and safety stock for the group and for each member location.[^s3]

Behind the app, the set of groups and their locations is the **location graph**.[^s4] The Connect REST
`location-graph/uploads` resource publishes it asynchronously and returns a job ID to track; only records with both
`IsEnabled` and `ShouldSyncWithOci` set to true are included.[^s5] Trailhead notes that the location graph import is
offered only in the Connect REST collection.[^s4]

Once published, groups are a first-class scope in the inventory APIs. Availability can be read for one or more
locations or location groups.[^s4][^s5] Reservations can be created at a location or a group, and the transfer
resource moves reserved quantity between a group and its locations, or between locations, without changing physical
stock.[^s4][^s5]

## Limits and gotchas

- **Order of setup.** Locations and location groups must exist before any inventory data is uploaded to OCI.[^s3]
- **Saving is not publishing.** Changes to groups reach OCI only after a commit in the app or a location graph upload.[^s3][^s5]
- **Two switches.** A group missing either `IsEnabled` or `ShouldSyncWithOci` is left out of the location graph upload.[^s5]
- **Many memberships.** A location in several groups has one assignment per group, so loads must create one record per pair.[^s2]
- **No published counts.** None of the pages checked this run state a maximum number of groups or of locations per group.[^s1][^s5]

## When to use it (and when not)

Create a group for each pool of stock a channel sells from: a storefront that ships from three warehouses should
read availability and reserve against one group, then let fulfillment pick the location.[^s1][^s4] Reserve at a
single location instead when the buyer has chosen it, such as buy online, pick up in store.[^s4] For places
managed outside OCI, such as Field Service depots, rely on `Location` records alone, since `LocationGroup` exists
only in OCI orgs.[^s1]

## Connections

Location groups sit under **standard objects** and under **Omnichannel Inventory**, which consumes them to scope
availability and reservations.[^s1][^s4] They aggregate **Location** records through `LocationGroupAssignment`, a
**junction object** with two master-detail parents.[^s2] Their B2C inventory list field links them to **B2C
Commerce**.[^s1] They are read and published through the **Connect API** and the **Salesforce Commerce API**.[^s4][^s5]
Their change event object makes them a **Change Data Capture** source.[^s1]

## Sources

[^s1]: Salesforce Developers, "LocationGroup (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-locationgroup.html (accessed 2027-01-02)
[^s2]: Salesforce Developers, "LocationGroupAssignment (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-locationgroupassignment.html (accessed 2027-01-02)
[^s3]: Trailhead, "Use the Omnichannel Inventory App". https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/use-the-omnichannel-inventory-app (accessed 2027-01-02)
[^s4]: Trailhead, "Explore Omnichannel Inventory APIs". https://trailhead.salesforce.com/content/learn/modules/omnichannel-inventory/explore-omnichannel-inventory-apis (accessed 2027-01-02)
[^s5]: Salesforce Developers, "Salesforce Omnichannel Inventory Resources (Connect REST API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.chatterapi.meta/chatterapi/connect_resources_omnichannel_inventory_resources.htm (accessed 2027-01-02)
