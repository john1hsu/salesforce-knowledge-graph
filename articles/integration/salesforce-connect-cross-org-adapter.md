---
id: kt:salesforce-connect-cross-org-adapter
type: Feature
title: Salesforce Connect Cross-Org Adapter
aliases: [Cross-Org adapter, Salesforce Connect Cross-Org, Salesforce Connect cross-org adapter]
domain: integration
summary: >-
  The Salesforce Connect adapter that reaches records in another Salesforce org (the provider org) through its REST
  API and surfaces them as external objects in the subscriber org, read and optionally written in real time, with
  API calls counted against the provider org and sync, compatibility and writability rules of its own.
release: "Winter '27"
status: current
broader: [kt:salesforce-connect]
related: [kt:external-objects, kt:data-virtualization, kt:external-lookup-and-indirect-lookup-relationships, kt:salesforce-connect-odata-adapter, kt:org-strategy]
relations:
  - {predicate: requiresLicense, object: kt:salesforce-connect}
  - {predicate: dependsOn, object: kt:rest-api}
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: governedBy, object: kt:salesforce-connect-limits}
  - {predicate: alternativeTo, object: kt:data-cloud-one}
  - {predicate: alternativeTo, object: kt:salesforce-to-salesforce}
sources:
  - id: s1
    title: "Cross-Org Adapter for Salesforce Connect"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.xorg_adapter_about.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "API Usage Considerations for Salesforce Connect—Cross-Org Adapter"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xorg_considerations_api_usage.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Writable External Objects Considerations for Salesforce Connect—Cross-Org Adapter"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xorg_considerations_writable_external_objects.htm&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Salesforce Compatibility Considerations for Salesforce Connect—Cross-Org Adapter"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.xorg_considerations_compatibility.htm&type=5
    type: official-docs
    accessed: 2026-12-22
  - id: s5
    title: "Sync Considerations for Salesforce Connect—Cross-Org Adapter"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=sf.xorg_considerations_sync.htm&language=en_US
    type: official-docs
    accessed: 2026-12-22
  - id: s6
    title: "Why Cross-Org? — Salesforce Connect Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sf-connect-dev-guide/guide/sf-connect-xorg-why-xorg.html
    type: official-docs
    accessed: 2026-12-22
created: 2026-12-22
---

# Salesforce Connect Cross-Org Adapter

The Cross-Org adapter is the Salesforce Connect adapter for data that lives in **another Salesforce org**. The org that owns the records is the *provider* org; the org that displays them as external objects is the *subscriber* org. The adapter reaches the provider org through Lightning Platform REST API calls, and each interaction with an external object becomes one such call.[^s1] Setup uses only point-and-click tools, and the adapter is included in Developer Edition and sold at extra cost for Enterprise, Performance and Unlimited Editions.[^s1] It isn't available for high-data-volume external objects.[^s1]

## How it works

Because nothing is copied, a callout is made each time the remote data is needed:[^s1]

- **User actions:** opening an external object list view or record, viewing a related list of external children, or running a global search.[^s1]
- **Reports and writes:** running a report or the report builder preview, and creating, editing or deleting an external record.[^s1]
- **Programmatic access:** flows, processes, APIs, Apex, SOQL and SOSL, plus validating or syncing the external data source.[^s1]

**Syncing** the data source reads the provider org's schema and creates one external object per selected object. What syncs depends on the object and field permissions of the provider-org user whose credentials the data source uses.[^s5] Lookup, master-detail and hierarchical fields arrive as text fields holding record IDs, which an admin can convert to external lookup relationships; global picklists become local, and restricted picklists become unrestricted.[^s5] Encrypted text and rich text area fields aren't synced.[^s5]

## API consumption

Where the call is charged depends on how the external object is reached. Access from the subscriber org's UI, search, reports, flows, Visualforce and Apex counts only against the **provider org's** API limits.[^s2] When the external object itself is reached through the subscriber org's SOAP, Bulk or REST API, the call counts against **both** orgs.[^s2] Salesforce points to the org-wide API request allocations for the actual numbers, so heavy subscriber usage must be planned against the provider org's 24-hour allocation.[^s2]

## Writes

External objects from this adapter can be made writable, but some fields stay read-only regardless. These include auto-number, formula and roll-up summary fields, created-by and last-modified fields, and compound address fields such as Billing Address.[^s3] Picklist values can drift from the provider org over time; Salesforce's fix is to resync, or to delete and recreate the picklist fields in the subscriber org.[^s3]

## Limits and gotchas

- **Queryable objects only:** the adapter can reach only objects that are queryable in the provider org, so non-queryable tables are out.[^s4]
- **No big objects:** external objects can't be used to reach big objects in another org.[^s4]
- **Name lengths:** an object whose API name has 38 or more characters can't be synced, and the external object name, including its `__x` suffix, can't exceed 40 characters.[^s5]
- **Resync overwrites:** syncing an object that is already marked Synced overwrites its external object, and custom fields whose API names match provider fields are overwritten too.[^s5]
- **Sandbox to production:** an OAuth 2.0 data source deployed from sandbox needs its authentication provider updated, because production can't point at a sandbox provider or the reverse.[^s4]

## When to use it (and when not)

Salesforce positions the adapter for real-time reads and writes of another org's records without duplicating data, running sync jobs or building ETL, with remote records appearing in list views, reports and flows like local objects.[^s6] Its guidance points elsewhere for other jobs: Data Cloud One for sharing data across many orgs at scale, MuleSoft for complex integrations with transformation logic, and MuleSoft for Flow for simple automation between orgs.[^s6] Because every view is a live call against the provider org's API allocation, it suits moderate interactive access more than bulk analytics.[^s2]

## Connections

The Cross-Org adapter is **part of Salesforce Connect** and **requires its license**.[^s1] It **depends on the REST API** of the provider org, which it calls for every interaction, and it is **governed by API request limits** and Salesforce Connect limits.[^s1][^s2] It produces **external objects**, whose ID fields can become **external lookup relationships**, and it delivers **data virtualization** across orgs, which makes it a tool of **org strategy** in multi-org landscapes.[^s5][^s6] It is a sibling of the **OData adapter**, which reaches OData services instead of Salesforce orgs, and an **alternative to Data Cloud One** and **Salesforce to Salesforce** for sharing records between orgs.[^s6]

## Sources
[^s1]: Salesforce Help, "Cross-Org Adapter for Salesforce Connect". https://help.salesforce.com/s/articleView?id=platform.xorg_adapter_about.htm&language=en_US&type=5 (accessed 2026-12-22)
[^s2]: Salesforce Help, "API Usage Considerations for Salesforce Connect—Cross-Org Adapter". https://help.salesforce.com/s/articleView?id=xorg_considerations_api_usage.htm&language=en_US&type=5 (accessed 2026-12-22)
[^s3]: Salesforce Help, "Writable External Objects Considerations for Salesforce Connect—Cross-Org Adapter". https://help.salesforce.com/s/articleView?language=en_US&id=xorg_considerations_writable_external_objects.htm&type=5 (accessed 2026-12-22)
[^s4]: Salesforce Help, "Salesforce Compatibility Considerations for Salesforce Connect—Cross-Org Adapter". https://help.salesforce.com/s/articleView?id=platform.xorg_considerations_compatibility.htm&type=5 (accessed 2026-12-22)
[^s5]: Salesforce Help, "Sync Considerations for Salesforce Connect—Cross-Org Adapter". https://help.salesforce.com/apex/HTViewHelpDoc?id=sf.xorg_considerations_sync.htm&language=en_US (accessed 2026-12-22)
[^s6]: Salesforce Developers, "Why Cross-Org? — Salesforce Connect Developer Guide". https://developer.salesforce.com/docs/platform/sf-connect-dev-guide/guide/sf-connect-xorg-why-xorg.html (accessed 2026-12-22)
