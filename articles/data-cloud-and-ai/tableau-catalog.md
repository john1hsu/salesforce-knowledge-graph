---
id: kt:tableau-catalog
type: Feature
title: Tableau Catalog
aliases: [Catalog for Tableau, Tableau data catalog]
domain: data-cloud-and-ai
summary: >-
  The Tableau Data Management feature that indexes a Tableau Server or Tableau Cloud site's content and the databases,
  tables and columns it connects to, giving lineage and impact analysis, a data dictionary, data labels and search,
  with metadata access controlled by derived or explicit permissions on external assets.
release: "Winter '27"
status: current
broader: [kt:tableau-data-management]
related: [kt:data-governance, kt:data-quality, kt:data-classification, kt:tableau-pulse, kt:tableau-prep, kt:data-cloud]
relations:
  - {predicate: partOf, object: kt:tableau-data-management}
  - {predicate: requiresLicense, object: kt:tableau-data-management}
  - {predicate: dependsOn, object: kt:tableau-metadata-api}
sources:
  - id: s1
    title: "About Tableau Catalog (Tableau Server Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/dm_catalog_overview.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Use Lineage for Impact Analysis (Tableau Cloud Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_lineage.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Manage Permissions for External Assets (Tableau Cloud Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_perms_assets.htm
    type: official-docs
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau Catalog

Tableau Catalog builds a catalog out of the content on a Tableau Server or Tableau Cloud site and bundles lineage,
impact analysis, a data dictionary, data quality warnings and search in one place.[^s1] It arrived in version 2019.3
as part of Data Management, which is also how it is licensed.[^s1] Catalog stores metadata only, such as lineage and
schema; it never tracks the underlying data itself.[^s1]

## What it indexes

Catalog indexes Tableau content (workbooks, data sources, sheets, virtual connections and flows) and the **external
assets** that content uses: databases, including data files, and tables, including table-like objects.[^s1] Local
.json or .csv files are grouped under Databases.[^s3] Since the Data Cloud rename to Data 360, Catalog still shows
Data 360 data lake objects, data model objects and calculated insights as distinct asset types in search, the Connect
pane and lineage.[^s1] Publishing, deleting, certifying or adding a quality warning updates the catalog automatically.[^s1]

## Enabling it

On Tableau Cloud, Catalog is on by default with derived permissions, except on a site upgraded from Standard, where a
site admin must switch it on.[^s1] On Tableau Server, an administrator first enables the Metadata API with
`tsm maintenance metadata-services`; Catalog then turns on with derived permissions.[^s1] Developers query the same
metadata through the GraphQL-based Metadata API (with an in-browser GraphiQL explorer) and update some of it through
REST API metadata methods.[^s1] On Tableau Cloud, Metadata API access now needs Data Management, a rule Tableau Server
does not share.[^s1]

## Lineage and impact analysis

The Lineage tab starts from an **anchor** asset: a database, table, workbook, published data source, virtual
connection, virtual connection table, Pulse metric definition or flow.[^s2] Downstream shows what depends on the anchor,
directly or indirectly, and upstream shows what the anchor depends on; picking a field or column narrows the view to
that item's dependents or inputs.[^s2] From the lineage view, a user with the Overwrite capability on the anchor can
email the owners and contacts of downstream content before making a breaking change.[^s2] Without a Data Management
licence, the tab shows a promotion instead of lineage.[^s2]

Lineage has known gaps that architects should plan around:[^s2]

- Custom SQL can leave lineage incomplete, and columns of tables known only through custom SQL are not supported.[^s2]
- Cube (multidimensional) data sources show no metadata or lineage, and flows that use parameters show no lineage.[^s2]
- Lineage counts can differ from tab counts, because lineage counts only workbooks that use at least one field.[^s2]

## Permissions on metadata

By default Catalog uses **derived permissions**: content owners see the database and table metadata their workbooks,
data sources or flows use directly, and project owners and leaders see metadata for all content in their project.[^s3]
Flow owners also get Overwrite and Set Permissions on flow outputs, but only after the flow has run successfully under
the current owner.[^s3] Admins can turn derived permissions off in site settings and rely on **explicit permissions**,
where View, Overwrite (edit descriptions and quality warnings), Move and Set Permissions are granted through the View,
Publish and Administer templates.[^s3] External assets can live in projects and inherit permissions like content;
assets found before the External Assets Default Project existed stay outside projects until moved.[^s3]

For users who lack View on related assets, the default **obfuscation** setting keeps the full lineage visible but shows
"Permissions Required" in place of names and details; the alternative, **filtering**, removes those parts and so breaks
complete impact analysis.[^s3] The Metadata API and REST API follow the same permission rules.[^s3]

## Curation features

Catalog adds curation on top of discovery: certification, data quality warnings, sensitivity labels, custom labels,
AI labels (Cloud only), tags, the Data Details pane, and descriptions on databases, tables and columns.[^s1] Tags on
external assets are always visible, even when lineage hides other details.[^s3]

## When to use it

Use Catalog when many teams share data sources and need to know which dashboards break when a table or column changes,
or which content holds sensitive data.[^s2][^s3] It is less useful where sources rely heavily on custom SQL or cubes,
since lineage there is partial or absent.[^s2]

## Connections

Catalog is **part of** and **requires** `kt:tableau-data-management`, the licence that also covers Prep Conductor and
virtual connections.[^s1] It **depends on** `kt:tableau-metadata-api`, which a Server admin must enable first.[^s1] Its
labels and lineage support `kt:data-governance`, `kt:data-quality` and `kt:data-classification`.[^s1][^s3] It surfaces
`kt:data-cloud` (Data 360) objects such as data model objects, traces `kt:tableau-pulse` metric definitions in
lineage, and shows `kt:tableau-prep` flows and their outputs.[^s1][^s2][^s3]

## Sources

[^s1]: Tableau, "About Tableau Catalog" (Tableau Server Help). https://help.tableau.com/current/server/en-us/dm_catalog_overview.htm (accessed 2026-12-23)
[^s2]: Tableau, "Use Lineage for Impact Analysis" (Tableau Cloud Help). https://help.tableau.com/current/online/en-us/dm_lineage.htm (accessed 2026-12-23)
[^s3]: Tableau, "Manage Permissions for External Assets" (Tableau Cloud Help). https://help.tableau.com/current/online/en-us/dm_perms_assets.htm (accessed 2026-12-23)
