---
id: kt:address-object
type: StandardObject
title: Address Object
aliases: [Address standard object, Schema.Address, Address sObject, location address record]
domain: data-model
summary: >-
  The Address standard object stores a mailing, shipping, billing or home address as its own record, tied by a lookup
  to a parent Location; it is available when Field Service or another location-based feature is on, and is different
  from the address compound fields on Account, Contact, Lead and other objects.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:custom-address-fields, kt:geolocation-fields, kt:state-and-country-territory-picklists, kt:work-orders]
relations:
  - {predicate: dependsOn, object: kt:location-object}
  - {predicate: consumedBy, object: kt:field-service}
  - {predicate: contrastsWith, object: kt:compound-fields}
  - {predicate: contrastsWith, object: kt:contact-point-address}
sources:
  - id: s1
    title: "Address (Field Service Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/sforce_api_objects_address.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "Location (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_location.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s3
    title: "Address Compound Fields"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/guide/compound-fields-address.html
    type: official-docs
    accessed: 2027-01-01
  - id: s4
    title: "Address Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_system_Address.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s5
    title: "ContactPointAddress (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contactpointaddress.htm
    type: official-docs
    accessed: 2027-01-01
created: 2027-01-01
---

# Address Object

The Address object is a standard object whose records each hold one physical address: street, city, state, postal
code, country, latitude and longitude. Its parent is a Location record, which represents a warehouse, service
vehicle, work site or other place where a field team works.[^s1][^s2] The name causes confusion, because "address"
also names the compound fields (such as `BillingAddress` on Account) that most orgs use. This article covers the
object; the fields are covered by **compound fields** and **custom address fields**.

## How it works

The object is not on by default. It needs at least one feature that uses locations, such as Field Service, Order
Management, Public Sector, Retail Execution, Industries Visit or Industries Insurance.[^s1] It supports the usual
calls: create, query, update, upsert, delete, undelete, search and retrieve.[^s1]

Key fields, as the Field Service Developer Guide lists them:[^s1]

- `ParentId`: a **lookup** (not master-detail) to the parent Location, with relationship name `Parent`.[^s1]
- `AddressType`: picklist with the values Mailing, Shipping, Billing and Home.[^s1]
- `LocationType`: picklist with the values Warehouse (the default), Site, Van and Plant.[^s1]
- `Street`, `City`, `State`, `PostalCode`, `Country`, plus an `Address` compound field that bundles them.[^s1]
- `Latitude` and `Longitude` (up to 15 decimal places) and a restricted `GeocodeAccuracy` picklist.[^s1]
- `Description`, `DrivingDirections` and a restricted `TimeZone` picklist; `Name` is an auto-number.[^s1]

Field history is tracked through the associated `AddressHistory` object.[^s1]

On the Location side, the `VisitorAddressId` field is a lookup to Address, described as an account's or client's
address.[^s2] Location itself was added in API version 39.0 and can form a hierarchy through `ParentLocationId` and
a read-only `RootLocationId`.[^s2]

## Limits and gotchas

- **Created with a location.** The developer guide says an address can be created only when a location is created, so plan data loads Location-first and keep the Location Id for each Address row.[^s1]
- **Name clash in Apex.** `Address` is both this object and the type for compound address fields. Use `Schema.Address` for the object and `System.Address` for the compound field when both appear in one class.[^s1][^s4]
- **Not a replacement for compound fields.** Standard address compound fields on objects like Account, Contact, Quote and User are read-only as a whole and are edited through their component fields.[^s3] Moving those addresses into Address records doesn't change how those objects store them.
- **Geocodes differ.** Automatic geocodes are added only to certain standard address fields (for example Account billing and shipping, Contact mailing, Lead address), so Address records may need coordinates loaded or set by your own process.[^s4][^s1]

## When to use it (and when not)

Use Address records when one place needs several addresses or directions, such as a site with a delivery bay and a
separate mailing address, or a van with a home depot. This is the Field Service and inventory pattern, where
Locations drive routing and stock.[^s1][^s2]

For a person's or customer's contact addresses, use `ContactPointAddress` instead. It is a billing or shipping
address whose parent is an Account or Individual in a master-detail relationship, with usage types such as Home and
Work and a primary flag.[^s5] For a single business address on a record, the standard compound fields or custom
address fields are simpler and work with `DISTANCE()` in SOQL `WHERE` and `ORDER BY`.[^s3]

## Connections

Address belongs under **standard objects** and depends on the **Location** object, its only parent and the record
that points back through `VisitorAddressId`.[^s1][^s2] It is used mainly by **Field Service**, one of the features that turn the
object on.[^s1] It contrasts with **compound fields**, the
address data type on other objects, and with **ContactPointAddress**, the contact point model for customer
addresses.[^s3][^s5] Its latitude and longitude tie it to **geolocation fields**, and its state and country values
relate to **state and country territory picklists**.[^s1]

## Sources

[^s1]: Salesforce Developers, "Address (Field Service Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.field_service_dev.meta/field_service_dev/sforce_api_objects_address.htm (accessed 2027-01-01)
[^s2]: Salesforce Developers, "Location (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_location.htm (accessed 2027-01-01)
[^s3]: Salesforce Developers, "Address Compound Fields". https://developer.salesforce.com/docs/platform/object-reference/guide/compound-fields-address.html (accessed 2027-01-01)
[^s4]: Salesforce Developers, "Address Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_system_Address.htm (accessed 2027-01-01)
[^s5]: Salesforce Developers, "ContactPointAddress (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contactpointaddress.htm (accessed 2027-01-01)
