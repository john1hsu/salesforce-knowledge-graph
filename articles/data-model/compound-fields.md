---
id: kt:compound-fields
type: Concept
title: Compound Fields
aliases: [compound field, address compound field, Address type field, Location compound type, structured address field]
domain: data-model
summary: >-
  Read-only structured fields, such as standard and custom Address fields and Geolocation fields, that group several
  primitive component fields into one value readable through the SOAP API, REST API and Apex, while every write goes
  to the individual components.
release: "Winter '27"
status: current
broader: [kt:standard-fields, kt:custom-fields]
related: [kt:geolocation-fields, kt:custom-address-fields, kt:state-and-country-territory-picklists, kt:formula-fields, kt:lookup-filters, kt:data-loader]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:apex}
sources:
  - id: s1
    title: "Compound Fields — Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/compound_fields.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "Compound Field Considerations and Limitations — Object Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/compound_fields_limitations.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Address Compound Fields — Object Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/guide/compound-fields-address.html
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Address Class — Apex Reference Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_system_Address.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "Custom Address Fields Requirements and Limitations — Custom Address Fields Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.caf_dev_guide.meta/caf_dev_guide/caf_dev_limitations.htm
    type: official-docs
    accessed: 2026-12-30
created: 2026-12-30
---

# Compound Fields

A compound field bundles several primitive values into one structured field, so that an address or a map
location can be handled as a single unit. Salesforce exposes two families: **Address** compound fields (such as
`BillingAddress` on Account) and **Geolocation** compound fields (custom fields of type Location).[^s1] The same
stored data can be read either as the compound field or as its component fields, and both views always hold the
same values, so code written against the components keeps working.[^s1]

## How it works

The Address type extends the Location type that geolocation fields also use. An address is made of Street, City,
State, PostalCode, Country, StateCode, CountryCode, Latitude, Longitude and a geocode accuracy subfield (named
`MailingGeocodeAccuracy` on Contact, for example).[^s3] Standard objects with address fields include Account,
Contact, Quote and User; Account carries prefixed addresses such as `BillingAddress` and `ShippingAddress`.[^s3]
Address compound fields need API version 30.0 or later, and geolocation fields need 26.0 or later.[^s1]

Compound fields are read-only. To change a value you write the components, such as `BillingCity`; Salesforce
explains that accepting both `BillingAddress` and `BillingCity` in one call would make the saved result
ambiguous.[^s1] A query like `SELECT Name, BillingAddress FROM Account` returns an Address structure whose parts
your code then reads.[^s3]

In Apex, the `System.Address` and `Location` classes read compound values.[^s2] Address offers getters such as
`getCity()`, `getStateCode()` and `getGeocodeAccuracy()`, each also available as a read-only property, plus
`getDistance(toLocation, unit)` with `mi` or `km` as the unit.[^s4] Assign the parent field to an Address variable
before reading its parts, and use `Schema.Address` when you mean the Address object rather than the field.[^s4]

## Limits and gotchas

- **API-only.** Compound fields are reachable only through SOAP API, REST API and Apex, not in the UI or Visualforce.[^s2]
- **Data Loader exports.** Selecting a compound field for export causes errors; export the component fields instead.[^s2]
- **Formulas.** Only `ISBLANK`, `ISCHANGED` and `ISNULL` work; `CASE`, `PRIORVALUE` and comparison operators do not.[^s2]
- **SOQL filtering.** The limitations page says address fields can't be used in `WHERE`, and that `isFilterable()` wrongly returns true for them.[^s2]
- **Geolocation queries.** `DISTANCE` and `GEOLOCATION` work in `WHERE` and `ORDER BY` but not `GROUP BY`, and `DISTANCE` supports only `<` and `>`.[^s2]
- **Picklist codes.** `StateCode` and `CountryCode` on standard addresses depend on state and country picklists being enabled.[^s3][^s4]
- **Geocodes.** Automatic geocoding covers Account billing and shipping, Contact mailing and Lead addresses, and needs active geo data integration rules.[^s2][^s4]

Custom address fields add their own costs. Each one counts as nine custom fields against the object's allocation.
It can't be required, can't be used with `DISTANCE`, isn't exported by Bulk API, and isn't supported in reports
as a compound field, so report on the components.[^s5] Custom address fields also don't support lead
conversion, Field Sets, Visualforce, Lightning Web Components or workflow.[^s5]

## When to use it (and when not)

Read the compound field when you want a whole address or location in one structure, such as passing a
`BillingAddress` into `getDistance` in Apex.[^s4] Use component fields for every write, for filtering and
reporting, and for Data Loader jobs, because those paths either reject or ignore the compound form.[^s1][^s2]
Before adding a custom address field, weigh its nine-field cost and its gaps against using separate text and
picklist fields.[^s5]

## Connections

Compound fields sit under `kt:standard-fields` (standard addresses) and `kt:custom-fields` (geolocation and custom
address fields).[^s2][^s5] `kt:geolocation-fields` and `kt:custom-address-fields` are the two custom field types
that behave as compound fields, and `kt:state-and-country-territory-picklists` drives their code
subfields.[^s3][^s5] They are queried with `kt:soql`, read through `kt:soap-api`, `kt:rest-api` and `kt:apex`, and
are restricted in `kt:formula-fields`, `kt:lookup-filters` and `kt:data-loader` exports.[^s1][^s2]

## Sources
[^s1]: Salesforce Developers, "Compound Fields — Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/compound_fields.htm (accessed 2026-12-30)
[^s2]: Salesforce Developers, "Compound Field Considerations and Limitations — Object Reference". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/compound_fields_limitations.htm (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Address Compound Fields — Object Reference". https://developer.salesforce.com/docs/platform/object-reference/guide/compound-fields-address.html (accessed 2026-12-30)
[^s4]: Salesforce Developers, "Address Class — Apex Reference Guide". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_system_Address.htm (accessed 2026-12-30)
[^s5]: Salesforce Developers, "Custom Address Fields Requirements and Limitations — Custom Address Fields Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.caf_dev_guide.meta/caf_dev_guide/caf_dev_limitations.htm (accessed 2026-12-30)
