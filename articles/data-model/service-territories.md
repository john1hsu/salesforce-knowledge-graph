---
id: kt:service-territories
type: StandardObject
title: Service Territories
aliases: [ServiceTerritory, ServiceTerritory object, service territory, ServiceTerritoryMember, service territory members]
domain: data-model
summary: >-
  Service territories (the ServiceTerritory standard object) are the regions where Field Service, Salesforce Scheduler
  and Workforce Engagement work can be done. They form a parent-child hierarchy, carry operating hours and an address,
  and link service resources through ServiceTerritoryMember and locations through ServiceTerritoryLocation.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:field-service]
related: [kt:location-object, kt:service-appointments, kt:work-orders, kt:enterprise-territory-management, kt:service-resources]
relations:
  - {predicate: consumedBy, object: kt:field-service}
  - {predicate: consumedBy, object: kt:salesforce-scheduler}
  - {predicate: dependsOn, object: kt:operating-hours}
  - {predicate: dependsOn, object: kt:hierarchical-relationships}
sources:
  - id: s1
    title: "ServiceTerritory (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-serviceterritory.html
    type: official-docs
    accessed: 2027-01-02
  - id: s2
    title: "ServiceTerritoryMember (Salesforce Scheduler Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/salesforce-scheduler-dev-guide/guide/sforce-api-objects-serviceterritorymember.html
    type: official-docs
    accessed: 2027-01-02
  - id: s3
    title: "ServiceTerritoryLocation (Field Service Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/sforce_api_objects_serviceterritorylocation.htm
    type: official-docs
    accessed: 2027-01-02
  - id: s4
    title: "Create Service Territories (Salesforce Scheduler Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/salesforce-scheduler-dev-guide/guide/uc11-create-service-territories.html
    type: official-docs
    accessed: 2027-01-02
  - id: s5
    title: "Configure Field Service Users, Resources, and Dispatchers"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/field_service_basics/field_service_basics_set
    type: official-learning
    accessed: 2027-01-02
created: 2027-01-02
---

# Service Territories

A service territory is a region where work can be performed, stored in the `ServiceTerritory` standard object. It is
available from API version 38.0 and is shared by Field Service, Salesforce Scheduler and Workforce Engagement; Field
Service must be enabled for the object to appear.[^s1] Territories are usually modeled on the way a business is
organized for service, such as branches, metro areas or counties, so that resources are sent to appointments near
their home base.[^s4][^s5]

## How it works

The territory record holds the settings that scheduling reads.[^s1]

- **Operating hours.** The linked operating hours record says when appointments in the territory can occur; members inherit it unless their own record sets different hours.[^s1]
- **Hierarchy.** `ParentTerritoryId` points to a parent territory, and the read-only top-level territory field names the root of the tree.[^s1]
- **Active flag.** `IsActive` defaults to false; an inactive territory can't take members or be linked to work orders, work order line items or service appointments.[^s1]
- **Address.** A compound address plus API-only latitude, longitude and geocode accuracy fields locate the territory.[^s1]
- **Travel settings.** Fields for typical in-territory travel time, travel mode and a travel buffer that overrides the org-wide Field Service setting feed the scheduler.[^s1]
- **Price book and sharing.** Later API versions added a price book lookup (63.0) and a territory share group (68.0, Winter '27).[^s1]

Three related objects connect the territory to the rest of the model. `ServiceTerritoryMember`, also from API 38.0,
assigns a service resource to a territory.[^s2] Its `TerritoryType` picklist is Primary, Secondary or Relocation:
the primary territory is where the resource works most often, secondary territories are where it can be booked when
needed, and relocation covers a temporary move.[^s2] Effective start and end dates bound the membership, and a blank
end date means it lasts indefinitely.[^s2] A member can carry its own operating hours; if left blank it uses the
territory's.[^s2] `ServiceTerritoryLocation` links a territory to a `Location` record, such as a depot or
warehouse.[^s3] The object also has a change event (from API 48.0), feed, history, share and owner sharing rule
objects.[^s1]

Setting up a territory in the UI takes three steps: create it from the Service Territories tab, give it a name and
description, and activate it so members and appointments can be linked.[^s4]

## Limits and gotchas

- **Hierarchy size.** A territory hierarchy can hold up to 10,000 territories.[^s1]
- **Build top-down.** Salesforce advises creating the highest-level territories first, then their children.[^s1]
- **One primary.** A service resource can have only one primary territory; secondary territories may be many.[^s2]
- **Activate before use.** Members and appointments can't be related to a territory until it is active.[^s1][^s4]
- **Deleting strands members.** Deleting a territory that has members leaves those resources with no link to it.[^s2]
- **Hours fall back.** A member with no operating hours of its own follows the territory's hours, so a wrong territory calendar affects everyone in it.[^s1][^s2]

## When to use it (and when not)

Use service territories to divide mobile or appointment-based work by geography or branch, and use member types to
reflect how far each resource will travel: primary for home base, secondary for overflow, relocation for a set
period.[^s2][^s4] Don't confuse them with Enterprise Territory Management, a separate sales-side model: a service
territory describes a region where work can be performed and who may be scheduled there.[^s1][^s2]
For places that store stock or act as start points, use `Location` records and join them through
`ServiceTerritoryLocation`.[^s3]

## Connections

Service territories are a **standard object** at the core of **Field Service**, which consumes them for scheduling
and dispatch, and of **Salesforce Scheduler**, which uses them to place appointments near a branch.[^s1][^s4] They
depend on **operating hours** for availability and form a **hierarchical relationship** through the parent
territory field.[^s1] **Service resources** join them through `ServiceTerritoryMember`, and **locations** join them
through `ServiceTerritoryLocation`.[^s2][^s3] **Work orders** and **service appointments** reference an active
territory, and **Enterprise Territory Management** is a separate, sales-side territory model.[^s1]

## Sources

[^s1]: Salesforce Developers, "ServiceTerritory (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-serviceterritory.html (accessed 2027-01-02)
[^s2]: Salesforce Developers, "ServiceTerritoryMember (Salesforce Scheduler Developer Guide)". https://developer.salesforce.com/docs/service/salesforce-scheduler-dev-guide/guide/sforce-api-objects-serviceterritorymember.html (accessed 2027-01-02)
[^s3]: Salesforce Developers, "ServiceTerritoryLocation (Field Service Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/sforce_api_objects_serviceterritorylocation.htm (accessed 2027-01-02)
[^s4]: Salesforce Developers, "Create Service Territories (Salesforce Scheduler Developer Guide)". https://developer.salesforce.com/docs/service/salesforce-scheduler-dev-guide/guide/uc11-create-service-territories.html (accessed 2027-01-02)
[^s5]: Trailhead, "Configure Field Service Users, Resources, and Dispatchers". https://trailhead.salesforce.com/content/learn/modules/field_service_basics/field_service_basics_set (accessed 2027-01-02)
