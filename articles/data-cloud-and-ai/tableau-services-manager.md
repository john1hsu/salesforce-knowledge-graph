---
id: kt:tableau-services-manager
type: Tool
title: Tableau Services Manager
aliases: [TSM, Tableau TSM, TSM web UI, tsm CLI, TSM API]
domain: data-cloud-and-ai
summary: >-
  The server-management layer of self-hosted Tableau Server, offered as a web UI, a command line (tsm) and a REST API,
  that administrators use to install, configure, scale, back up, restore, license and monitor the server's processes;
  it replaced the older Configuration utility, tabadmin and Server Monitor.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-server-administrator-certification, kt:tableau-cloud-manager, kt:tableau-rest-api, kt:tableau-blueprint]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: contrastsWith, object: kt:tableau-cloud-manager}
  - {predicate: contrastsWith, object: kt:tableau-rest-api}
sources:
  - id: s1
    title: "Tableau Services Manager Overview (Tableau Server on Windows Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/tsm_overview.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "tsm pending-changes (Tableau Server on Windows Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/cli_pending-changes.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "tsm Command Line Reference (Tableau Server on Linux Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server-linux/en-us/tsm.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "Sign in to Tableau Services Manager Web UI (Tableau Server on Linux Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server-linux/en-us/sign_in_tsm.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "TSM API reference"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/v0.0/api/tsm_api/en-us/docs/tsm-reference.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s6
    title: "Discover Server Admin Responsibilities (Tableau Server for Admins and End Users)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/tableau-server-for-admins-and-end-users/discover-server-admin-responsibilities
    type: official-learning
    accessed: 2026-12-26
created: 2026-12-26
---

# Tableau Services Manager

Tableau Services Manager (TSM) is the administration layer for self-hosted Tableau Server. It gives administrators command-line and web-based ways to configure and maintain the server: initial setup after installation, ongoing configuration changes, and maintenance jobs such as backup, restore and log collection (ziplogs).[^s1] TSM took over from three older tools: the Tableau Server Configuration utility, the tabadmin command line and Tableau Server Monitor.[^s1] Trailhead lists it as a core server-admin tool for installing and configuring the server, editing settings, backing up and restoring, managing licenses, upgrading and watching processes.[^s6]

## How it works

TSM is built from a set of services, which Tableau calls processes, plus clients that talk to them. Several processes keep running even when Tableau Server itself is stopped, so the server can still be managed: the Administration Agent, Administration Controller, Client File Service, Coordination Service (based on Apache ZooKeeper), Service Manager and Licensing Service.[^s1] There are three clients: the `tsm` command line, the TSM web UI and a REST API.[^s1]

The web UI and the CLI both reach the Administration Controller over HTTPS on port 8850 by default.[^s1][^s4] The web UI address takes the form `https://<host>:8850/`, and Tableau asks you to use the node's own host name or IP address rather than a load balancer or proxy.[^s4] On first contact the CLI asks you to trust the installer's CA certificate unless you pass `--trust-admin-controller-cert`.[^s1] On Linux, a member of the `tsmadmin` group can run `tsm` locally without a password, and a remote session starts with `tsm login -s <server> -u <account>`.[^s3]

Most changes are staged rather than applied at once. Configuration and topology edits become **pending changes**, which `tsm pending-changes list` shows and `tsm pending-changes apply` puts into effect.[^s2] If any pending change needs a restart, applying the list restarts the server, and the CLI asks for confirmation first. The `--ignore-prompt` flag hides that prompt but does not stop the restart.[^s2] Changes can be dropped with `discard`, which can be scoped to only configuration or only topology changes. The apply request times out after 1800 seconds by default.[^s2]

The REST API covers the same management tasks (configurations, nodes, repository, status, async jobs and more). A session starts with `POST /login` and is carried by the returned authentication cookie, and only `GET /serverInfo` works without signing in.[^s5] Tableau's CLI documentation calls it a prerelease (Alpha) API, so automation built on it should expect change.[^s3]

## Limits and gotchas

- **Separate identities.** A TSM administrator is an operating-system account on the server computer, not a Tableau Server user. TSM accounts are distinct from server and site administrators.[^s1][^s4]
- **Who can sign in.** On Windows the default is the local Administrators group, and you can name another Windows group after installation. On Linux it is the `tsmadmin` authorization group.[^s1][^s4]
- **Keep port 8850 private.** Tableau advises against exposing the TSM port to the internet. All TSM traffic uses HTTPS.[^s1]
- **Restarts are all-or-nothing.** If even one pending change needs a restart, applying the batch restarts the whole server, so plan the apply for a maintenance window.[^s2]
- **Two admin consoles.** Signing in to TSM is not signing in to Tableau Server. Sites, users and content are still managed in the server's own admin pages.[^s4][^s6]

## When to use it (and when not)

Use TSM for anything that touches the server as infrastructure: topology and processes, server-wide configuration, licensing, upgrades, backups and restores.[^s1][^s6] Use the Tableau Server admin pages, or the Tableau REST API, for content-side work such as sites, users, groups and permissions, which server and site administrators handle.[^s4][^s6]

## Connections

TSM is **part of** `kt:tableau`, the management plane of its self-managed Server deployment.[^s1] It **contrasts with** `kt:tableau-cloud-manager`, the console for administering Tableau Cloud sites, and with `kt:tableau-rest-api`, which automates content and users rather than server topology. The two consoles are often confused because both are called administration.[^s4][^s5] It is **related** to `kt:tableau-server-administrator-certification`, whose candidates run single-machine Tableau Server and so use TSM day to day.[^s6] It is also related to `kt:tableau-blueprint`, Tableau's deployment and governance method; TSM is the tool through which a server admin applies settings, backups and upgrades.[^s1][^s6]

## Sources

[^s1]: Tableau (Salesforce), "Tableau Services Manager Overview". https://help.tableau.com/current/server/en-us/tsm_overview.htm (accessed 2026-12-26)
[^s2]: Tableau (Salesforce), "tsm pending-changes". https://help.tableau.com/current/server/en-us/cli_pending-changes.htm (accessed 2026-12-26)
[^s3]: Tableau (Salesforce), "tsm Command Line Reference". https://help.tableau.com/current/server-linux/en-us/tsm.htm (accessed 2026-12-26)
[^s4]: Tableau (Salesforce), "Sign in to Tableau Services Manager Web UI". https://help.tableau.com/current/server-linux/en-us/sign_in_tsm.htm (accessed 2026-12-26)
[^s5]: Tableau (Salesforce), "TSM API reference". https://help.tableau.com/v0.0/api/tsm_api/en-us/docs/tsm-reference.htm (accessed 2026-12-26)
[^s6]: Trailhead, "Discover Server Admin Responsibilities". https://trailhead.salesforce.com/content/learn/modules/tableau-server-for-admins-and-end-users/discover-server-admin-responsibilities (accessed 2026-12-26)
