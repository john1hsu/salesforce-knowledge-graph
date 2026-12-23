---
id: kt:tableau-data-management
type: Product
title: Tableau Data Management
aliases: [Data Management add-on, Tableau Data Management add-on, Data Management for Tableau]
domain: data-cloud-and-ai
summary: >-
  The bundle of premium Tableau data capabilities (Tableau Prep Conductor, Tableau Catalog, and virtual connections
  with data policies) that adds scheduled data prep, lineage and data labels, and connection-level row-level security
  to Tableau Server and Tableau Cloud; since September 2024 it comes only with certain editions, not as a separate add-on.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:data-governance, kt:data-quality, kt:data-classification, kt:data-cloud, kt:tableau-prep]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: hasPart, object: kt:tableau-prep-conductor}
  - {predicate: hasPart, object: kt:tableau-catalog}
  - {predicate: hasPart, object: kt:tableau-virtual-connections}
  - {predicate: enables, object: kt:tableau-metadata-api}
sources:
  - id: s1
    title: "About Data Management (Tableau Server help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/dm_overview.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "License Data Management (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_license.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "About Tableau Catalog (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_catalog_overview.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "About Virtual Connections and Data Policies (Tableau Server help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/dm_vconn_overview.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Data Labels (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_labels.htm
    type: official-docs
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau Data Management

Tableau Data Management is the set of governance and data-preparation capabilities that sits on top of a Tableau
Server or Tableau Cloud deployment. It groups three features: **Tableau Prep Conductor** for scheduling and monitoring
Prep flows, **Tableau Catalog** for lineage, metadata and data labels, and **virtual connections with data policies**
for shared, centrally secured connections.[^s1] Each arrived at a different time: Prep Conductor in Tableau Server
2019.1 (Tableau Cloud 2019.3), Catalog in 2019.3, and virtual connections in 2021.4.[^s1]

## Licensing and editions

Data Management was long sold as a separate add-on, but from September 16, 2024 it is no longer offered on its own;
it is available only with certain editions, or to customers who already bought it.[^s1] The editions that include it
are Enterprise and Server+ for Tableau Server, and Enterprise, Cloud+ and the Tableau+ bundle for Tableau Cloud.[^s2]
On a Cloud site with one of those editions, Prep Conductor, Catalog and virtual connections are switched on
automatically, except that a site upgraded from Standard needs a site admin to turn Catalog on once.[^s2] Running Prep
Conductor on Tableau Cloud also needs at least one resource block.[^s2]

If the licence is removed or expires, flow scheduling stops, Catalog-specific information is deleted and Metadata API
access is lost, while virtual connection information is kept but becomes inaccessible until the licence returns.[^s2]

## What each part does

- **Prep Conductor:** runs published flows on schedules, emails owners on failure, and adds administrative views for flows.[^s1]
- **Catalog:** indexes content and external assets for lineage and impact analysis, certification, data quality warnings and column-level search.[^s1]
- **Virtual connections:** publish one shared connection, with embedded credentials and extract refresh schedules, that many workbooks reuse.[^s4]
- **Data policies:** apply row-level security at the connection, filtering rows at query time for both live queries and extracts.[^s4]

On Tableau Server, Catalog depends on the Metadata API, which a server administrator enables with
`tsm maintenance metadata-services`; on Tableau Cloud, Catalog is on by default with derived permissions.[^s3] Catalog
also surfaces Data 360 objects (data lake objects, data model objects and calculated insights) as distinct asset types
in search and lineage.[^s3]

Catalog's **data labels** cover certification, data quality warnings (such as Deprecated, Stale data or Extract refresh
failed) and sensitivity labels. All labels need Data Management except certification of published data sources, while
plain tags have no licensing requirement.[^s5] AI labels and workbook labels are Cloud-only.[^s5]

## Limits and gotchas

- Tableau Cloud now requires Data Management to use the Metadata API, a change that Tableau Server does not share.[^s1]
- Data policies never override content permissions, which are applied first, and they don't apply to flow output data.[^s4]
- A virtual connection must be published before its extract refreshes can be scheduled or anyone can use it.[^s4]
- After publishing, only the creator and admins can query a virtual connection's data until access is granted.[^s4]
- Certifying a label needs an admin or project leader role; other labels need write permission on the asset.[^s5]

## When to use it (and when not)

It pays off when many teams reuse the same sources: lineage shows which dashboards break if a table changes, quality
warnings flag stale data to viewers, and a data policy enforces row-level security once instead of in every
workbook.[^s1][^s4] Teams that only run Prep flows by hand, rely on certification alone, or label content with plain
tags can work without it.[^s5]

## Connections

Data Management is **part of** `kt:tableau` and **has parts** `kt:tableau-prep-conductor`, `kt:tableau-catalog` and
`kt:tableau-virtual-connections`.[^s1] On Tableau Cloud it **enables** `kt:tableau-metadata-api` access, which Catalog
is built on.[^s1][^s3] Its lineage, labels and data policies are Tableau's tools for `kt:data-governance`,
`kt:data-quality` and `kt:data-classification`.[^s1][^s5] Catalog's lineage reaches into `kt:data-cloud` (Data 360)
objects, and Prep Conductor schedules flows built in `kt:tableau-prep`.[^s1][^s3]

## Sources

[^s1]: Tableau (Salesforce), "About Data Management" (Tableau Server help). https://help.tableau.com/current/server/en-us/dm_overview.htm (accessed 2026-12-23)
[^s2]: Tableau (Salesforce), "License Data Management" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/dm_license.htm (accessed 2026-12-23)
[^s3]: Tableau (Salesforce), "About Tableau Catalog" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/dm_catalog_overview.htm (accessed 2026-12-23)
[^s4]: Tableau (Salesforce), "About Virtual Connections and Data Policies" (Tableau Server help). https://help.tableau.com/current/server/en-us/dm_vconn_overview.htm (accessed 2026-12-23)
[^s5]: Tableau (Salesforce), "Data Labels" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/dm_labels.htm (accessed 2026-12-23)
