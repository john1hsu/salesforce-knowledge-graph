---
id: kt:b2c-cli
type: Tool
title: B2C CLI
aliases: [B2C Commerce CLI, "@salesforce/b2c-cli", b2c command-line interface, Agentic B2C Developer Toolkit CLI]
domain: devops-and-alm
summary: >-
  Salesforce's open-source command-line interface for B2C Commerce, the `b2c` binary from the `@salesforce/b2c-cli`
  npm package, which scripts code deploys, jobs, WebDAV, On-Demand Sandboxes, Managed Runtime, SLAS, eCDN and Account
  Manager administration, and replaces the deprecated sfcc-ci tool.
release: "Winter '27"
status: current
broader: [kt:b2c-commerce, kt:application-lifecycle-management]
related: [kt:salesforce-cli, kt:salesforce-dx-mcp-server, kt:continuous-integration-for-salesforce, kt:composable-storefront, kt:business-manager, kt:sandbox-cloning]
relations:
  - {predicate: replaces, object: kt:sfcc-ci}
  - {predicate: dependsOn, object: kt:account-manager}
  - {predicate: integratesWith, object: kt:managed-runtime-api}
  - {predicate: integratesWith, object: kt:salesforce-commerce-api}
  - {predicate: integratesWith, object: kt:model-context-protocol}
  - {predicate: contrastsWith, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "Agentic B2C Developer Toolkit"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-api/guide/b2c-developer-tooling.html
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "Introducing the B2C Commerce CLI and On-Demand Sandbox Cloning"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/04/introducing-the-b2c-commerce-cli-and-on-demand-sandbox-cloning
    type: official-blog
    accessed: 2026-12-19
  - id: s3
    title: "CLI Reference (Agentic B2C Developer Toolkit)"
    publisher: Salesforce Commerce Cloud (GitHub)
    url: https://salesforcecommercecloud.github.io/b2c-developer-tooling/cli/
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "Migrating from sfcc-ci (Agentic B2C Developer Toolkit)"
    publisher: Salesforce Commerce Cloud (GitHub)
    url: https://salesforcecommercecloud.github.io/b2c-developer-tooling/guide/sfcc-ci-migration.html
    type: official-docs
    accessed: 2026-12-19
  - id: s5
    title: "Introduction (Agentic B2C Developer Toolkit)"
    publisher: Salesforce Commerce Cloud (GitHub)
    url: https://salesforcecommercecloud.github.io/b2c-developer-tooling/guide/
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# B2C CLI

The B2C CLI is the command-line tool Salesforce provides for B2C Commerce developers and operators. It installs as the `@salesforce/b2c-cli` npm package, runs as the `b2c` command, and is one part of what Salesforce calls the Agentic B2C Developer Toolkit, alongside a TypeScript tooling SDK (`@salesforce/b2c-tooling-sdk`), an MCP server (`@salesforce/b2c-dx-mcp`), agent skills and an IDE extension.[^s1][^s2] Salesforce announced it in April 2026 as an Apache 2.0–licensed, Salesforce-supported tool built on the oclif framework, with more than 200 commands across over 20 topic areas, and it requires Node.js 22 or later.[^s2] It can be installed globally with npm, run without installing through `npx`, or installed with Homebrew.[^s5]

## How it works

**Command topics.** Instance work is grouped under `code` (deploy, download and manage code versions), `job` (run jobs and site-archive imports and exports), `sites` (including cartridge paths), `webdav`, `logs`, `content` (Page Designer export and import) and `bm` (Business Manager roles, users and access keys).[^s3] Platform services have their own topics: `sandbox` for On-Demand Sandboxes, `mrt` for Managed Runtime, `slas` for SLAS API clients, `ecdn` for zones, certificates and firewall settings, plus `custom-apis`, `scapi-schemas`, `replications` and `cap` for Commerce App Packages.[^s3] Developer helpers include `scaffold` for cartridges, controllers and hooks, `debug` for IDE script debugging, `am` for Account Manager users, roles, orgs and API clients, and `docs` for Script API reference lookups.[^s3]

**Authentication.** For most commands no API credentials are needed: the CLI ships a built-in public OAuth client and opens a browser for Account Manager sign-in.[^s2][^s5] Jobs, site management and code activation need an Account Manager API client, passed through `SFCC_CLIENT_ID` and `SFCC_CLIENT_SECRET`; SCAPI admin commands also need the Salesforce Commerce API role, the instances selected and the right task scopes.[^s3][^s5] WebDAV can use a username plus access key, and `mrt` commands read a Managed Runtime API key from `MRT_API_KEY`.[^s3]

**Configuration.** Settings come from flags, then environment variables, then a `dw.json` in the working directory, then instances saved with `b2c setup instance`, then defaults; a `.env` file is also read.[^s4][^s3] The CLI, MCP server and IDE extension share this configuration, so one `dw.json` with a hostname is enough to start.[^s5]

**Sandbox cloning.** The launch also brought On-Demand Sandbox cloning, available from the 26.3 platform release in Control Center and through `b2c sandbox clone create`, with options for the target resource profile and time to live. Salesforce describes the clones as exact replicas of data, site configuration and code version.[^s2]

## Limits and gotchas

- **Source sandbox stops.** While a clone is created the source sandbox is stopped automatically, and site preferences, aliases, hybrid SLAS settings and tenant-ID references need a post-clone data import.[^s2]
- **Safety Mode.** `SFCC_SAFETY_LEVEL` can be set to `NO_DELETE` or `READ_ONLY` to block destructive calls (the default is `NONE`), and `SFCC_SAFETY_CONFIRM=true` asks for approval instead of blocking.[^s3]
- **Agents and prompts.** When the CLI detects an AI agent it turns off interactive prompts, so a command that would prompt fails and names the `--force` or `--yes` flag to use.[^s3]
- **No stored secrets.** Unlike sfcc-ci, it doesn't persist client secrets, so there is no `client:auth:renew`; re-run `b2c auth client` instead. Default auth is stateless, which suits CI.[^s4]
- **Credential hygiene.** Salesforce advises keeping credentials out of source control.[^s1]

## When to use it (and when not)

Use the B2C CLI for scripted B2C Commerce work: deploying cartridges in a CI pipeline, spinning up or cloning sandboxes, tailing logs, and administering Managed Runtime or SLAS without clicking through Business Manager or Account Manager.[^s2][^s3] Teams on **sfcc-ci** should migrate, since Salesforce now calls sfcc-ci deprecated; most old commands map directly, for example `code:deploy` to `b2c code deploy` and `instance:upload` to `b2c webdav put`, and colon-style aliases still work.[^s4] For core-platform orgs (Sales, Service, Experience Cloud) the right tool is the Salesforce CLI (`sf`); the two CLIs target different platforms and auth systems.[^s1][^s3]

## Connections

The B2C CLI belongs to **B2C Commerce** and to the **application lifecycle management** toolchain, where it plays the role the **Salesforce CLI** plays for core orgs; the two are contrasted rather than interchangeable.[^s1][^s3] It **replaces sfcc-ci**.[^s4] It **depends on Account Manager** for sign-in and API clients, and it **integrates with** the **Managed Runtime API** through `b2c mrt` and with the **Salesforce Commerce API** admin endpoints.[^s3] Its companion MCP server brings the same operations to **Model Context Protocol** clients, much as the **Salesforce DX MCP Server** does for core orgs.[^s1] It supports **continuous integration**, **composable storefront** deployments, **Business Manager** administration and B2C **sandbox cloning**.[^s2][^s3]

## Sources

[^s1]: Salesforce Developers, "Agentic B2C Developer Toolkit". https://developer.salesforce.com/docs/commerce/commerce-api/guide/b2c-developer-tooling.html (accessed 2026-12-19)
[^s2]: Salesforce Developers Blog, "Introducing the B2C Commerce CLI and On-Demand Sandbox Cloning" (April 28, 2026). https://developer.salesforce.com/blogs/2026/04/introducing-the-b2c-commerce-cli-and-on-demand-sandbox-cloning (accessed 2026-12-19)
[^s3]: Salesforce Commerce Cloud, "CLI Reference". https://salesforcecommercecloud.github.io/b2c-developer-tooling/cli/ (accessed 2026-12-19)
[^s4]: Salesforce Commerce Cloud, "Migrating from sfcc-ci". https://salesforcecommercecloud.github.io/b2c-developer-tooling/guide/sfcc-ci-migration.html (accessed 2026-12-19)
[^s5]: Salesforce Commerce Cloud, "Introduction". https://salesforcecommercecloud.github.io/b2c-developer-tooling/guide/ (accessed 2026-12-19)
