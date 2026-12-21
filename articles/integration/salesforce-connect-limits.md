---
id: kt:salesforce-connect-limits
type: Limit
title: Salesforce Connect Limits
aliases: [Salesforce Connect general limits, external object limits, OData adapter limits]
domain: integration
summary: >-
  The platform limits that apply when Salesforce Connect surfaces outside data as external objects: the cap on
  external objects per org, the hourly cap on new rows retrieved, OData request, response and result-set sizes,
  external record ID mapping quotas, paging sizes and how each adapter's callouts are (or aren't) metered.
release: "Winter '27"
status: current
broader: [kt:salesforce-connect, kt:governor-limits]
related: [kt:external-objects, kt:hyperforce, kt:apex-callouts, kt:salesforce-connect-odata-adapter, kt:salesforce-connect-cross-org-adapter]
relations:
  - {predicate: contrastsWith, object: kt:object-limits-and-allocations}
  - {predicate: dependsOn, object: kt:api-request-limits}
  - {predicate: consumedBy, object: kt:apex-connector-framework}
sources:
  - id: s1
    title: "General Limits for Salesforce Connect"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.platform_connect_general_limits.htm&type=5
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "General Limits for Salesforce Connect OData Adapters"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.odata_general_limits.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Considerations for Salesforce Connect—Cross-Org Adapter"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xorg_considerations.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "Considerations for the Apex Connector Framework — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_connector_considerations.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "External Objects — SOAP API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/object_ref/sforce_api_guidelines_platform_connect.htm
    type: official-docs
    accessed: 2026-12-21
created: 2026-12-21
---

# Salesforce Connect Limits

Salesforce Connect reads external data live through web service callouts, so its limits look different from those of ordinary custom objects. Salesforce publishes a general limits table that applies to all adapters, a second table for the OData adapters, and adapter-specific considerations for Cross-Org and custom Apex adapters.[^s1][^s2] Salesforce Connect is included in Developer Edition and is an extra-cost add-on in Enterprise, Performance and Unlimited Editions.[^s1]

## Org-wide limits

- **External objects per org:** the default is 100, and a support case can raise it to 200.[^s1]
- **Separate from custom objects:** external objects don't count toward custom object usage; the two have their own allocations.[^s1]
- **New rows per hour:** at most 100,000 new rows retrieved or created per hour, but this cap doesn't apply to high-data-volume data sources or to orgs on Hyperforce (rolled out from Spring '25).[^s1]
- **Server-driven paging:** a page can hold at most 2,000 rows, and Salesforce ignores the requested page size when this paging is on.[^s1][^s5]
- **OAuth tokens:** a token issued by the external system can be at most 4,000 characters.[^s1]

The general table also caps joins per query across external objects and other objects, and Salesforce notes that the join cap can affect reports and dashboards.[^s1]

## OData adapter limits

For OData 2.0, 4.0 and 4.01, HTTP requests and responses are each capped at 8 MB, a single OData query can return at most 16 MB, and an OData subquery returns at most 1,000 rows.[^s2] OData 2.0 and 4.0 also limit each org to 100k new external record IDs per hour for long-term ID mapping and another 100k per hour for short-term mapping.[^s2] Short-term mappings serve search results; long-term mappings back list views and other Lightning components, and IDs not viewed for 365 days can be deleted unless customer data is attached.[^s2] Starting in Spring '25 the ID-mapping limits are removed for OData 4.01 on Hyperforce, rolled out gradually.[^s2]

When an org hits these rate limits, Salesforce suggests turning on High Data Volume, which bypasses most of them, caching data in Apex, or asking Salesforce for a higher limit.[^s2]

## Callouts by adapter

Salesforce itself places no callout limit on the OData, Amazon DynamoDB, GraphQL or SQL (Athena and Snowflake) adapters, though the external system or its host may throttle or charge for traffic.[^s1] The exceptions matter in design:

- **Cross-Org adapter:** each call uses the Lightning Platform REST API and counts against API usage limits of the provider org, or of both orgs, depending on access path.[^s1][^s3]
- **Custom adapters:** all Apex governor limits apply, DML isn't allowed inside the adapter, and callouts are limited in Developer Edition orgs.[^s1][^s4]

Paging also multiplies callouts. In SOAP API each `queryMore()` call on an external object triggers a separate callout, with a default batch of 500 rows, so Salesforce recommends filtering queries to fewer rows than one batch.[^s5]

## Gotchas

Custom adapter tests can't make real callouts and must use mocks, and static SOQL on external objects in tests fails, so tests use dynamic SOQL.[^s4] Some external systems accept only small page sizes, which the adapter must respect when building requests.[^s4] For the Cross-Org adapter, every remote read or write is a REST API call, so heavy use draws down the provider org's API allocation.[^s3]

## Connections

These limits sit under **Salesforce Connect** and the wider family of **governor limits**.[^s1][^s4] They apply to every **external object**, and they **contrast with object limits and allocations** because external objects have their own count.[^s1] The Cross-Org adapter **depends on API request limits** in the provider org.[^s3] **Hyperforce** lifts the hourly row and OData 4.01 ID-mapping caps.[^s1][^s2] The **Apex Connector Framework** consumes these rules, adding **Apex callout** governor limits.[^s4] The **OData** and **Cross-Org adapters** each have their own limit tables and considerations.[^s2][^s3]

## Sources
[^s1]: Salesforce Help, "General Limits for Salesforce Connect". https://help.salesforce.com/s/articleView?language=en_US&id=platform.platform_connect_general_limits.htm&type=5 (accessed 2026-12-21)
[^s2]: Salesforce Help, "General Limits for Salesforce Connect OData Adapters". https://help.salesforce.com/s/articleView?id=platform.odata_general_limits.htm&language=en_US&type=5 (accessed 2026-12-21)
[^s3]: Salesforce Help, "Considerations for Salesforce Connect—Cross-Org Adapter". https://help.salesforce.com/s/articleView?id=xorg_considerations.htm&language=en_US&type=5 (accessed 2026-12-21)
[^s4]: Salesforce Developers, "Considerations for the Apex Connector Framework — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_connector_considerations.htm (accessed 2026-12-21)
[^s5]: Salesforce Developers, "External Objects — SOAP API Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.api.meta/object_ref/sforce_api_guidelines_platform_connect.htm (accessed 2026-12-21)
