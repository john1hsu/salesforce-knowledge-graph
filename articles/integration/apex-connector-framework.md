---
id: kt:apex-connector-framework
type: Feature
title: Apex Connector Framework
aliases: [Salesforce Connect custom adapter, custom Apex adapter for Salesforce Connect, DataSource namespace]
domain: integration
summary: >-
  The set of Apex classes in the DataSource namespace used to build a custom Salesforce Connect adapter: a
  DataSource.Provider declares capabilities and a DataSource.Connection syncs schema and answers queries, searches
  and writes, so any external system reachable from Apex can appear in the org as external objects.
release: "Winter '27"
status: current
broader: [kt:salesforce-connect, kt:apex]
related: [kt:external-objects, kt:external-lookup-and-indirect-lookup-relationships, kt:data-virtualization, kt:apex-callouts]
relations:
  - {predicate: requiresLicense, object: kt:salesforce-connect}
  - {predicate: governedBy, object: kt:salesforce-connect-limits}
  - {predicate: alternativeTo, object: kt:salesforce-connect-odata-adapter}
  - {predicate: dependsOn, object: kt:dynamic-soql}
  - {predicate: dependsOn, object: kt:apex-testing}
sources:
  - id: s1
    title: "Get Started with the Apex Connector Framework — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_connector_start.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "Key Concepts About the Apex Connector Framework — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_connector_concepts.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Considerations for the Apex Connector Framework — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_connector_considerations.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Paging with the Apex Connector Framework — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-connector-paging.html
    type: official-docs
    accessed: 2026-12-22
  - id: s5
    title: "Authentication for Salesforce Connect Custom Adapters — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-connector-authentication.html
    type: official-docs
    accessed: 2026-12-22
  - id: s6
    title: "Writable External Objects — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_connector_external_objects_writeable.htm
    type: official-docs
    accessed: 2026-12-22
created: 2026-12-22
---

# Apex Connector Framework

The Apex Connector Framework is how a developer builds a **custom adapter** for Salesforce Connect when no packaged adapter (OData, Cross-Org, GraphQL, Amazon and so on) fits the external system. The framework's classes live in the `DataSource` namespace.[^s2] An adapter needs two Apex classes: one that extends `DataSource.Connection` and one that extends `DataSource.Provider`. Using `DataSource.Connection` requires a Salesforce Connect add-on license.[^s1] Once both classes are saved, the adapter shows up in Setup as a type of external data source, and its tables can be synced as external objects.[^s1]

## How it works

The **Connection** class does the data work. It returns the external schema during sync and handles queries and searches; the Get Started walkthrough builds this class first.[^s1] The **Provider** class overrides a few methods to describe what the adapter can do, such as which credential types it accepts and which paging style it supports.[^s1][^s5][^s4]

- **Queries and filters:** a `DataSource.QueryContext` holds one `DataSource.TableSelection`, while a `DataSource.SearchContext` can hold several; each selection's `filter` property represents the WHERE clause.[^s2]
- **External IDs:** the External ID standard field on each external object is filled from the `DataSource.Column` named `ExternalId`, so the adapter must supply it.[^s2]
- **Aggregation:** for a `COUNT()` query, the selected column's aggregation property is set to `QueryAggregation.COUNT`.[^s2]
- **Authentication:** the Provider returns `DataSource.AuthenticationCapability` values, and the Connection is then built with a `DataSource.ConnectionParams` object holding the credentials.[^s5]

Credentials follow the external data source's Identity Type. With Named Principal they come from the data source definition; with Per User, queries and searches use the running user's own settings, while admin tasks such as schema sync still use the data source definition.[^s5]

## Paging and large results

Custom adapters don't page on their own; the developer must build either server-driven or client-driven paging.[^s4][^s2] For server-driven paging, the Provider declares the `QUERY_PAGINATION_SERVER_DRIVEN` capability and the Connection issues a query token to fetch each next batch.[^s4] For client-driven paging, the code reads the `offset` and `maxResults` properties of the QueryContext, mirroring LIMIT and OFFSET.[^s4] Salesforce advises pushing all filtering to the external system rather than filtering in Apex.[^s4] In SOAP API, `queryMore` isn't automatic either, and the default batch size is 500 records.[^s2]

## Writes

External objects are read-only by default; making them writable lets users and APIs create, change and delete outside data.[^s6] Apex can't run the normal insert or update statements on them and instead uses special asynchronous Database methods such as `Database.insertAsync()`, which returns a `Database.SaveResult`.[^s6] Each Apex write is queued as a background job whose status is exposed by the BackgroundOperation object, while writes made from the UI or API run synchronously.[^s6]

## Limits and gotchas

- **Governor limits:** every Apex governor limit applies to adapter code, and DML isn't allowed inside the adapter.[^s3]
- **Resave both classes:** after editing the Connection class, resave the Provider too, or the adapter drops out of the Type list and its object tabs vanish.[^s3]
- **External API caps:** check the remote system's own limits; some accept only 40 rows per request, which the adapter must respect.[^s3]
- **Data types:** Double loses precision beyond 18 significant digits (use Decimal), and Strings over 255 characters map to long text area fields.[^s3]
- **Testing:** test methods can't make callouts, so tests need mock responses, and external objects must be queried with dynamic SOQL because static SOQL fails in tests.[^s3]

## When to use it (and when not)

Choose a custom adapter when the external system can't be reached through one of Salesforce Connect's packaged adapters, such as when it has no OData service. The cost is that the team owns paging, filtering, authentication and test mocks, and runs inside Apex governor limits.[^s3][^s4][^s5]

## Connections

The framework is **part of Salesforce Connect** and is built in **Apex**; it **requires the Salesforce Connect license** for its Connection class.[^s1] It produces **external objects**, whose External ID values drive **external and indirect lookup relationships**.[^s2] It is **governed by Salesforce Connect limits** and the Apex limits behind them.[^s3] It is an **alternative to the OData adapter** for systems without an OData service. Its tests **depend on dynamic SOQL** and **Apex testing** mocks, and its outbound requests are ordinary **Apex callouts** carrying the adapter's credentials.[^s3][^s5] Like other adapters it delivers **data virtualization**, reading data live rather than copying it.[^s2]

## Sources
[^s1]: Salesforce Developers, "Get Started with the Apex Connector Framework — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_connector_start.htm (accessed 2026-12-22)
[^s2]: Salesforce Developers, "Key Concepts About the Apex Connector Framework — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_connector_concepts.htm (accessed 2026-12-22)
[^s3]: Salesforce Developers, "Considerations for the Apex Connector Framework — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_connector_considerations.htm (accessed 2026-12-22)
[^s4]: Salesforce Developers, "Paging with the Apex Connector Framework — Apex Developer Guide". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-connector-paging.html (accessed 2026-12-22)
[^s5]: Salesforce Developers, "Authentication for Salesforce Connect Custom Adapters — Apex Developer Guide". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-connector-authentication.html (accessed 2026-12-22)
[^s6]: Salesforce Developers, "Writable External Objects — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_connector_external_objects_writeable.htm (accessed 2026-12-22)
