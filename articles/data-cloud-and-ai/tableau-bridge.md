---
id: kt:tableau-bridge
type: Tool
title: Tableau Bridge
aliases: [Bridge client, Tableau Bridge client, Bridge for Linux for Containers]
domain: data-cloud-and-ai
summary: >-
  A free client that runs inside a customer's private network (on-premises or a virtual private cloud) and opens an
  outbound, encrypted WebSocket to Tableau Cloud, so Tableau Cloud can run live queries and extract refreshes against
  data it cannot reach directly; clients are grouped into load-balanced pools mapped to private domains by routing rules.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-virtual-connections, kt:row-level-security, kt:tableau-prep-conductor, kt:tableau-prep, kt:transport-layer-security]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: integratesWith, object: kt:tableau-virtual-connections}
  - {predicate: integratesWith, object: kt:tableau-prep-conductor}
  - {predicate: dependsOn, object: kt:transport-layer-security}
sources:
  - id: s1
    title: "Connectivity with Bridge (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/to_sync_local_data.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "About the Bridge Client (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/to_bridge_client.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Configure Pools (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/to_enable_bridge_live_connections.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s4
    title: "Plan Your Bridge Deployment (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/to_bridge_scale.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Bridge Security (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/to_bridge_security.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s6
    title: "Tableau Bridge Deployment (Tableau Blueprint)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/blueprint/en-us/bp_tableau_bridge.htm
    type: official-docs
    accessed: 2026-12-23
created: 2026-12-23
---

# Tableau Bridge

**Tableau Bridge** is client software that connects Tableau Cloud to data on a private network, such as an on-premises database, a file share, or a data warehouse inside a virtual private cloud, that Tableau Cloud cannot reach directly.[^s1] Tableau offers it free of charge as a thin, stand-alone client installed on a machine inside the customer's network.[^s4][^s6] It applies only to Tableau Cloud; Tableau Server sits inside the network already.[^s6]

## How it works

Bridge does two jobs: it runs **live queries** when Tableau Cloud detects that it cannot reach a data source itself, and it runs **scheduled extract refreshes** of published data.[^s1] All traffic starts from behind the firewall, so no inbound firewall rules are needed.[^s5] The client uses port 443 for outbound requests and port 80 for certificate validation, and holds a persistent WebSocket (wss://) for live queries and refresh-schedule extracts.[^s5] Database credentials for those jobs are sent with each request over TLS 1.2 rather than stored on the client.[^s5]

On Windows there is one client per machine, running as a Windows service (the default) or as an application; application mode works only while a user is logged on and Bridge is open.[^s2] On Linux, each client runs in its own container built from a customised Docker image with the Bridge RPM package.[^s2] Supported Windows versions are Windows 10 or later (64-bit) and Windows Server 2016, 2019 and 2022; Windows Server 2025 is not yet supported.[^s2] The Linux build is supported on Red Hat and Amazon Linux.[^s4]

## Pools and routing rules

A **pool** is a named group of clients that load-balances live queries and extract refreshes; Tableau Cloud hands each task to a random client in the pool and reroutes it if that client fails.[^s3] **Routing rules** map private-network domains (exact names, wildcards such as `*.myco.lan`, IPv4 addresses or CIDR ranges) to a pool; IPv6 and port numbers are not accepted.[^s3] Only site administrators create pools and assign clients.[^s3] The legacy default pool remains for backward compatibility, but named pools are recommended.[^s3] Tableau Blueprint recommends a centralised, pooled model for most sites, plus one more client than the load needs for redundancy.[^s6]

## Limits and gotchas (checked December 2026)

- Each client handles 16 concurrent live queries (fixed) and, by default, 10 concurrent published data source extract refreshes, adjustable with `connectionPool`.[^s4]
- Live queries and embedded data source refreshes time out after 15 minutes per request, queue time included; published data source refreshes default to 24 hours.[^s4]
- The combined number of pools and routing rules on a site may not exceed 100.[^s3]
- There is no limit on clients per site, but a client can be registered to only one site at a time.[^s4]
- Tableau suggests 4 vCPU, 16 GB RAM and 150 GB NVMe SSD for up to 5 parallel refreshes per client, and double that for up to 10.[^s4]
- Run no more than 10 clients under a single Windows services account, or clients may be signed out.[^s3][^s4]
- Live connections to file data, Google Cloud SQL, OData, Progress OpenEdge, Google Drive, Box, OneDrive, Dropbox and Azure Data Lake Storage Gen2 are not supported.[^s1]
- Cube-based sources and connectors such as Microsoft Analysis Services and SAP NetWeaver BW are not supported.[^s1]
- Virtual connections work through Bridge, but not with Snowflake or with OAuth.[^s1]
- Tableau Prep flows can use Bridge from 2025.1, through a named pool rather than the default pool.[^s1]
- Bridge does not support pass-through or manual proxy authentication; use forward-proxy domain filtering instead.[^s5]
- Client refresh tokens expire after 14 days without use.[^s2]

## When to use it (and when not)

Use Bridge when Tableau Cloud must reach data that is not exposed to the public internet; for live connections the database must not be publicly reachable at all.[^s2] Public cloud warehouses that Tableau Cloud can reach directly do not need Bridge.[^s6] Size the deployment by concurrency: with pooling, 20 refreshes spread over 5 clients means about 4 jobs each.[^s6] Use a mixed model with named clients only when network segments can't talk to each other or a file exists on just one machine.[^s6] Keep long-running live queries in check: the 15-minute timeout includes time spent queued on the client.[^s4]

## Connections

Bridge is **part of** the **Tableau** platform and serves Tableau Cloud only.[^s6] It **integrates with Tableau Virtual Connections**, which reach private data through Bridge, so data policies for **row-level security** can sit over on-premises tables.[^s1] It also carries private-network connections for **Tableau Prep** flows run by **Tableau Prep Conductor**.[^s1] Its traffic **depends on Transport Layer Security** for credentials in transit.[^s5] Because credentials for live and refresh-schedule jobs are not stored on the client, the Bridge machine holds no database passwords for those jobs.[^s5]

## Sources

[^s1]: Tableau (Salesforce), "Connectivity with Bridge" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/to_sync_local_data.htm (accessed 2026-12-23)
[^s2]: Tableau (Salesforce), "About the Bridge Client" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/to_bridge_client.htm (accessed 2026-12-23)
[^s3]: Tableau (Salesforce), "Configure Pools" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/to_enable_bridge_live_connections.htm (accessed 2026-12-23)
[^s4]: Tableau (Salesforce), "Plan Your Bridge Deployment" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/to_bridge_scale.htm (accessed 2026-12-23)
[^s5]: Tableau (Salesforce), "Bridge Security" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/to_bridge_security.htm (accessed 2026-12-23)
[^s6]: Tableau (Salesforce), "Tableau Bridge Deployment" (Tableau Blueprint). https://help.tableau.com/current/blueprint/en-us/bp_tableau_bridge.htm (accessed 2026-12-23)
