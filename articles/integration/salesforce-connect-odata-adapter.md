---
id: kt:salesforce-connect-odata-adapter
type: Feature
title: Salesforce Connect OData Adapter
aliases: [OData 2.0 adapter, OData 4.0 adapter, OData 4.01 adapter, Salesforce Connect OData adapters]
domain: integration
summary: >-
  The packaged Salesforce Connect adapters that reach an external OData 2.0, 4.0 or 4.01 service and surface its
  entity sets as external objects, translating list views, record pages, searches, SOQL and writes into OData
  requests at runtime, with its own paging, row-count, write-method and size limits.
release: "Winter '27"
status: current
broader: [kt:salesforce-connect]
related: [kt:external-objects, kt:data-virtualization, kt:external-lookup-and-indirect-lookup-relationships, kt:salesforce-connect-cross-org-adapter]
relations:
  - {predicate: requiresLicense, object: kt:salesforce-connect}
  - {predicate: governedBy, object: kt:salesforce-connect-limits}
  - {predicate: alternativeTo, object: kt:apex-connector-framework}
sources:
  - id: s1
    title: "OData Adapters for Salesforce Connect"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.odata_adapter_about.htm&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "Client-Driven and Server-Driven Paging for Salesforce Connect OData Adapters"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.odata_paging.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Considerations for Salesforce Connect OData Adapters"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.odata_considerations.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Writable External Objects Considerations for Salesforce Connect OData Adapters"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=odata_considerations_writable_external_objects.htm&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s5
    title: "General Limits for Salesforce Connect OData Adapters"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.odata_general_limits.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s6
    title: "Set Up Salesforce Connect to Access External Data with OData Adapters"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.platform_connect_setup.htm&type=5
    type: official-docs
    accessed: 2026-12-22
created: 2026-12-22
---

# Salesforce Connect OData Adapter

The OData adapters are the packaged Salesforce Connect adapters for systems that publish an **Open Data Protocol** service. Salesforce Connect can use OData version 2.0, 4.0 or 4.01 to reach data stored outside Salesforce, and users work with that data through external objects.[^s1] Each version is a separate external data source type, and an org creates one external data source per OData service endpoint, pointing at the service root URL.[^s6] The adapters are available in Developer Edition and, for an extra cost, in Enterprise, Performance and Unlimited Editions.[^s3]

## How it works

Salesforce turns each interaction with an external object into an OData query with the matching filter parameters.[^s1] The value of each record's External ID field comes from the entity key declared in the service's metadata document.[^s1]

A callout is made whenever the external data is actually needed, so there is no stored copy to go stale:[^s1]

- **User actions:** opening an external object tab or record page, viewing a related list of external child records, or running a global search.[^s1]
- **Reports and writes:** running a report (including the preview in the report builder) and creating, editing or deleting an external record.[^s1]
- **Programmatic access:** flows, APIs, Apex, SOQL and SOSL, plus validating or syncing the external data source itself.[^s1]

Setup follows a fixed sequence: define the data source, sync or create the external objects, add custom fields and relationships, check sorting and filtering, grant object and field permissions, and have users authenticate if the source uses per-user credentials.[^s6] Salesforce suggests running the validator on each external object to test ID uniqueness, sorting and filtering.[^s6]

## Paging

By default the adapter pages on the client side, sending the `$top` and `$skip` system query options.[^s2] Selecting **Server Driven Pagination** on the data source hands page boundaries to the external system instead, which can speed loading and copes better with data that changes while a user pages.[^s2] With server-driven paging, Salesforce ignores requested page sizes, including the default `queryMore()` batch of 500 rows, and each page the service returns can't exceed 2,000 rows.[^s2]

## Writes

External objects can be made writable, and the adapter then maps each operation to an HTTP method the producer must support.[^s4] Create uses POST and delete uses DELETE on every version. Edits use PATCH on OData 4.01, POST with an `X-HTTP-METHOD` header of PATCH on 4.0, and POST with MERGE on 2.0.[^s4]

- **Complex types:** a custom field mapped to an OData complex type stays read-only even when the object is writable.[^s4]
- **Keys on write:** send either the External ID or the entity key values in a write, never both, and keep them consistent.[^s4]
- **UI vs API edits:** a save from the UI sends every field, including unchanged ones; an API update sends only the fields named.[^s4]
- **High data volume:** writable external objects aren't available on high-data-volume data sources.[^s4]

## Limits and gotchas

The OData adapters cap HTTP requests and responses at 8 MB each, a query's result set at 16 MB, and a subquery at 1,000 rows.[^s5] For OData 2.0 and 4.0, an org can map at most 100k new external record IDs per hour for long-term mapping and 100k per hour for short-term mapping, which serves search results only.[^s5] Salesforce removed these ID limits for OData 4.01 from Spring '25, rolling out on Hyperforce.[^s5] If an org hits rate limits, the **High Data Volume** option bypasses most of them, at the cost of some special behaviors.[^s3][^s5] Endpoints built on Socrata need the Special Compatibility field set to Socrata.[^s3]

## When to use it (and when not)

Pick the OData adapter when the back-office system, or a middleware layer in front of it, already exposes a standards-compliant OData service; Salesforce names systems such as SAP NetWeaver Gateway, Microsoft Dynamics NAV and IBM WebSphere.[^s6] Where the service supports OData 4.01, that adapter type isn't subject to the hourly ID-mapping caps that apply to 2.0 and 4.0.[^s5] Salesforce Connect reaches systems without an OData service through other adapter types, such as a custom adapter built with the Apex Connector Framework.[^s1]

## Connections

The OData adapter is **part of Salesforce Connect** and **requires its license**.[^s3] It produces **external objects**, whose External IDs feed **external and indirect lookup relationships**, and it delivers **data virtualization** by reading data live.[^s1] It is **governed by Salesforce Connect limits**, including the OData-specific size and ID-mapping caps.[^s5] It is an **alternative to the Apex Connector Framework** for systems that speak OData, and a sibling of the **Cross-Org adapter**, which reaches another Salesforce org rather than an OData service.[^s1][^s6]

## Sources
[^s1]: Salesforce Help, "OData Adapters for Salesforce Connect". https://help.salesforce.com/s/articleView?language=en_US&id=platform.odata_adapter_about.htm&type=5 (accessed 2026-12-22)
[^s2]: Salesforce Help, "Client-Driven and Server-Driven Paging for Salesforce Connect OData Adapters". https://help.salesforce.com/s/articleView?id=sf.odata_paging.htm&language=en_US&type=5 (accessed 2026-12-22)
[^s3]: Salesforce Help, "Considerations for Salesforce Connect OData Adapters". https://help.salesforce.com/s/articleView?id=sf.odata_considerations.htm&language=en_US&type=5 (accessed 2026-12-22)
[^s4]: Salesforce Help, "Writable External Objects Considerations for Salesforce Connect OData Adapters". https://help.salesforce.com/s/articleView?language=en_US&id=odata_considerations_writable_external_objects.htm&type=5 (accessed 2026-12-22)
[^s5]: Salesforce Help, "General Limits for Salesforce Connect OData Adapters". https://help.salesforce.com/s/articleView?id=platform.odata_general_limits.htm&language=en_US&type=5 (accessed 2026-12-22)
[^s6]: Salesforce Help, "Set Up Salesforce Connect to Access External Data with OData Adapters". https://help.salesforce.com/s/articleView?language=en_US&id=platform.platform_connect_setup.htm&type=5 (accessed 2026-12-22)
