---
id: kt:tableau-virtual-connections
type: Feature
title: Tableau Virtual Connections
aliases: [virtual connection, Tableau virtual connection, VConn, virtual connections and data policies, Tableau data policies]
domain: data-cloud-and-ai
summary: >-
  A Tableau Data Management content type on Tableau Server and Tableau Cloud that publishes one shared, centrally
  managed access point to database tables, with embedded service-account credentials, per-table live or extract
  mode, one extract refresh schedule, and data policies that enforce row-level security for every workbook, data
  source and flow that uses it.
release: "Winter '27"
status: current
broader: [kt:tableau-data-management]
related: [kt:tableau, kt:tableau-catalog, kt:tableau-metadata-api, kt:data-governance, kt:principle-of-least-privilege]
relations:
  - {predicate: partOf, object: kt:tableau-data-management}
  - {predicate: requiresLicense, object: kt:tableau-data-management}
  - {predicate: queriedWith, object: kt:tableau-rest-api}
  - {predicate: implements, object: kt:row-level-security}
  - {predicate: integratesWith, object: kt:tableau-bridge}
sources:
  - id: s1
    title: "About Virtual Connections and Data Policies (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_vconn_overview.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Create a Virtual Connection (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_vconn_create_conn.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Schedule Extract Refreshes for a Virtual Connection (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_vconn_extract.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Create a Data Policy for Row-Level Security (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/dm_vconn_create_rlspolicy.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "How to secure your data across Tableau with data policies for row-level security"
    publisher: Tableau (Salesforce)
    url: https://tableau.com/blog/how-secure-your-data-across-tableau-data-policies-row-level-security
    type: official-blog
    accessed: 2026-12-23
  - id: s6
    title: "Virtual Connections Methods (Tableau REST API reference)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_ref_virtual_connections.htm
    type: official-docs
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau Virtual Connections

A **virtual connection** is a Tableau content type, alongside data sources, workbooks and flows, that acts as a sharable, central access point to data on Tableau Server or Tableau Cloud.[^s1] It bundles the connection details and credentials, the set of tables people may use, whether each table is queried live or extracted, and optional **data policies** that apply row-level security at the connection level.[^s1] The feature is licensed through Tableau Data Management and is switched on automatically where that licence is present.[^s1] Tableau introduced both virtual connections and data policies in its 2021.4 release.[^s5]

## How it works

A server or site administrator, or a Creator who holds credentials to the database, builds a virtual connection from New > Virtual Connection in the web editor.[^s2] One virtual connection can contain several connections; each connection reaches one database or file, so a single virtual connection can span servers, databases, or the same database under different credentials.[^s2] The author drags tables (or custom SQL) onto the Tables tab and sets each one to **Live**, the default, or **Extract**, which copies the table into Tableau.[^s2] Tables can be hidden from users while still serving as entitlement tables in a policy.[^s2] On Tableau Cloud, connections to data on a private network go through Tableau Bridge.[^s2]

Pending extracts must be run before publishing, and the connection must be published before its refreshes can be scheduled or anyone can use it.[^s2] Publishing makes the connection visible, but only its creator and admins can query its data until the creator grants the **Connect** capability.[^s1] Data policies never override Tableau permissions; they are evaluated after permissions are checked.[^s1]

## Data policies (row-level security)

A data policy has three parts: the **policy tables** it filters, **mapped columns** that tie each table to a named policy column, and a **policy condition** evaluated per row at query time, where TRUE means the row is shown.[^s4] If a policy table lacks a usable column, an **entitlement table**, for example one mapping employee IDs to usernames, supplies it.[^s4] Conditions use a subset of Tableau functions, including user functions such as `USERNAME()`, `FULLNAME()` and `ISMEMBEROF()`.[^s4] Authors can preview results as any user before publishing.[^s5]

The policy is defined once and applies to every workbook, data source and flow that uses the connection, which replaces per-workbook row-level filters.[^s1][^s5] Unlike in-database row-level security, which forces live queries, data policies work on extracts as well as live tables.[^s5]

## Limits and gotchas (checked December 2026)

- Each virtual connection extract refresh has a two-hour time limit, and all of its extracted tables share one extract file.[^s3]
- A refresh schedule is Dependent (no extract updates if one table fails) or Independent (each table succeeds or fails alone).[^s3]
- Incremental extracts (Tableau Cloud June 2024, Tableau Server 2024.2) append only rows whose key column value increased.[^s2]
- Tables with a spatial data type are not supported.[^s2]
- Data policies filter flow inputs but not flow outputs, so anyone who can reach a flow's output sees all of it.[^s1]
- If a policy uses user functions and a workbook builds its own extract from the connection, that extract keeps only the rows the creator could see at the time; use a live connection instead.[^s4]
- A flow's .hyper output can't be used directly as an entitlement table; the flow must write to a database.[^s4]

## When to use it (and when not)

Use a virtual connection when many workbooks hit the same tables and you want one place to manage the service account, table changes, refresh schedules and row-level security.[^s1] A connection without any policy is still useful purely for credential management.[^s1] It also separates duties: data owners own the security rules, so content Creators don't have to.[^s5] Without it, row-level filters live in each workbook or data source, which Tableau notes can mean hundreds or thousands of items to keep in step.[^s5]

## Connections

Virtual connections are **part of** and **require** the **Tableau Data Management** licence within **Tableau**.[^s1] They **implement row-level security** and support **data governance** and **least privilege** by centralising credentials and filters.[^s5] Tableau Cloud users reach private data through **Tableau Bridge**.[^s2] The **Tableau REST API** lists, publishes, updates, permissions and refreshes them; most of its virtual connection methods require Data Management.[^s6] **Tableau Catalog** and the **Tableau Metadata API** index virtual connections and their tables for lineage.[^s1]

## Sources

[^s1]: Tableau (Salesforce), "About Virtual Connections and Data Policies" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/dm_vconn_overview.htm (accessed 2026-12-23)
[^s2]: Tableau (Salesforce), "Create a Virtual Connection" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/dm_vconn_create_conn.htm (accessed 2026-12-23)
[^s3]: Tableau (Salesforce), "Schedule Extract Refreshes for a Virtual Connection" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/dm_vconn_extract.htm (accessed 2026-12-23)
[^s4]: Tableau (Salesforce), "Create a Data Policy for Row-Level Security" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/dm_vconn_create_rlspolicy.htm (accessed 2026-12-23)
[^s5]: Tableau (Salesforce), "How to secure your data across Tableau with data policies for row-level security" (January 12, 2022). https://tableau.com/blog/how-secure-your-data-across-tableau-data-policies-row-level-security (accessed 2026-12-23)
[^s6]: Tableau (Salesforce), "Virtual Connections Methods" (Tableau REST API reference). https://help.tableau.com/current/api/rest_api/en-us/REST/rest_api_ref_virtual_connections.htm (accessed 2026-12-23)
