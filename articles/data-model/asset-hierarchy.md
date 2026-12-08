---
id: kt:asset-hierarchy
type: Feature
title: Asset Hierarchy
aliases: [asset hierarchies, parent asset, child assets, view asset hierarchy, root asset]
domain: data-model
summary: >-
  The parent-child structure Salesforce builds among Asset records through the Parent Asset field, with a read-only root
  asset and calculated asset level, so that a machine and its components can be tracked and serviced as one unit.
release: "Winter '27"
status: current
broader: [kt:self-relationships, kt:standard-objects]
related: [kt:account-hierarchy, kt:hierarchical-relationships, kt:field-service, kt:work-orders, kt:entitlement-management]
relations:
  - {predicate: consumedBy, object: kt:field-service}
  - {predicate: consumedBy, object: kt:maintenance-plans}
sources:
  - id: s1
    title: "Field Service Maintenance: Track Customer Assets (unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/field_service_maint/field_service_maint_assets
    type: official-learning
    accessed: 2026-12-08
  - id: s2
    title: "Consumer Goods Cloud Developer Guide: Asset"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.retail_api.meta/retail_api/sforce_api_objects_asset.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Salesforce Field Reference Guide: Asset"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.226.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_Asset.htm
    type: official-docs
    accessed: 2026-12-08
created: 2026-12-08
---

# Asset Hierarchy

An asset hierarchy is a tree of Asset records in which each child points at its parent, so that related equipment, such as the components of a machine, can be tracked as a single unit.[^s1] The standard Asset object represents something of commercial value that a customer has bought, whether it was sold by your company or by a competitor.[^s3] Hierarchies are most visible in Field Service, where technicians need to know which component of an installed system they are working on, but the fields that build them sit on the core Asset object.[^s1][^s2]

## How it works

Three standard fields carry the structure.[^s2][^s3]

- **Parent Asset (`ParentId`)**: a writable lookup from an asset to another asset; setting it places the record under its parent.[^s2]
- **Root Asset (`RootAssetId`)**: read-only; it points at the top-level asset, which for a second-level asset is the same record as the parent.[^s2]
- **Asset Level (`AssetLevel`)**: a read-only integer that Salesforce recalculates when the asset is updated. The root is level 1, its children level 2, their children level 3, and so on.[^s2]

Assets created before the level field existed show a level of -1 until the record is next updated and the value is calculated.[^s2] Because `RootAssetId` and `AssetLevel` are system-maintained, integrations and data loads should set only `ParentId` and let the platform derive the rest.[^s2]

In the Lightning UI, an admin defines hierarchies with the Parent Asset field and the Child Assets related list on the asset page layout.[^s1] Users then open **View Asset Hierarchy** from the action menu on any asset record, which shows the whole tree as a collapsible tree grid; Trailhead's example is a solar panel system with 14 child assets.[^s1]

## Data model details and gotchas

- **Ownership of the asset**: Trailhead states every asset must be linked to an account, a contact, or both.[^s1]
- **Product link is optional**: an asset can, but does not have to, reference a Product2 record, so a hierarchy can mix catalog products and one-off components.[^s1][^s2]
- **Who supplied and services it**: `AssetProvidedById` and `AssetServicedById` are account lookups for the manufacturer and the servicing account, separate from the owning account.[^s2]
- **Competitor and internal assets**: the `IsCompetitorProduct` and `IsInternal` checkboxes flag assets sold by a competitor or used internally.[^s2]
- **Replacement is not the hierarchy**: swapping one asset for another is tracked through the Primary Assets and Related Assets related lists (for example, an Upgrade relationship), not by changing the parent.[^s1]

None of the pages consulted for this article state a maximum depth or a maximum number of assets per hierarchy, so test large trees (and reports or SOQL that walk them) in a full sandbox before relying on them.[^s1][^s2]

## When to use it (and when not)

Use a hierarchy when the parts of an installed product are serviced, warrantied or replaced individually but belong to one system: a technician can see the parent system while working on a component.[^s1] Assets can also be tied to cases, locations, maintenance plans, work orders and work order line items, entitlements, and service contracts or contract line items, so a hierarchy lets service history be read at component or system level.[^s1] If you only need to say that two assets are related without nesting them, the asset relationship lists are the lighter fit.[^s1]

## Connections

Asset hierarchy is a specialised **self-relationship** on a **standard object**: `ParentId` is an Asset-to-Asset lookup, with the root and level fields added by the platform.[^s2] It is the asset-side counterpart of **account hierarchy**, and differs from **hierarchical relationships**, the special field type reserved for User, because its parent lookup is an ordinary Asset field.[^s2][^s3] It is consumed by **Field Service**, where **work orders** and **maintenance plans** reference assets, and it supports **entitlement management**, since entitlements and service contracts can be associated with assets.[^s1]

## Sources

[^s1]: Trailhead, "Field Service Maintenance: Track Customer Assets". https://trailhead.salesforce.com/content/learn/modules/field_service_maint/field_service_maint_assets (accessed 2026-12-08)
[^s2]: Salesforce Developers, "Consumer Goods Cloud Developer Guide: Asset". https://developer.salesforce.com/docs/atlas.en-us.264.0.retail_api.meta/retail_api/sforce_api_objects_asset.htm (accessed 2026-12-08)
[^s3]: Salesforce Developers, "Salesforce Field Reference Guide: Asset". https://developer.salesforce.com/docs/atlas.en-us.226.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_Asset.htm (accessed 2026-12-08)
