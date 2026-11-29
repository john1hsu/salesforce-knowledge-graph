---
id: kt:salesforce-dx-mcp-server
type: Tool
title: Salesforce DX MCP Server
aliases: [DX MCP Server, "@salesforce/mcp", Salesforce DX MCP, DX MCP tools, local Salesforce MCP server]
domain: devops-and-alm
summary: >-
  A local, open-source Model Context Protocol server (npm package @salesforce/mcp) from the Salesforce CLI team that
  gives AI coding assistants over 60 tools for working with locally authorized orgs and Salesforce DX projects:
  metadata deploy and retrieve, SOQL, Apex tests, Code Analyzer, DevOps Center, LWC and mobile guidance.
release: "Winter '27"
status: beta
broader: [kt:salesforce-dx]
related: [kt:agentforce-vibes-ide, kt:salesforce-hosted-mcp-servers, kt:lightning-web-components, kt:apexguru, kt:scratch-orgs]
relations:
  - {predicate: implements, object: kt:model-context-protocol}
  - {predicate: dependsOn, object: kt:salesforce-cli}
  - {predicate: integratesWith, object: kt:code-analyzer}
  - {predicate: integratesWith, object: kt:devops-center}
  - {predicate: consumedBy, object: kt:agentforce-vibes}
  - {predicate: contrastsWith, object: kt:salesforce-hosted-mcp-servers}
sources:
  - id: s1
    title: "Salesforce DX MCP Server and Tools (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-mcp.html
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Install and Configure the Salesforce DX MCP Server"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-mcp-server.html
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Use DX MCP Tools for LWC (Beta)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/mcp-intro.html
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "MCP Servers (Agentforce Vibes Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-mcp-servers.html
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "MCP Server for Interacting with Salesforce Orgs (README)"
    publisher: Salesforce CLI team (GitHub, salesforcecli/mcp)
    url: https://raw.githubusercontent.com/salesforcecli/mcp/main/README.md
    type: official-docs
    accessed: 2026-11-29
  - id: s6
    title: "Salesforce DX MCP Server Release Notes"
    publisher: Salesforce CLI team (GitHub, forcedotcom/mcp)
    url: https://raw.githubusercontent.com/forcedotcom/mcp/main/releasenotes/README.md
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# Salesforce DX MCP Server

The Salesforce DX MCP Server is a Model Context Protocol (MCP) server that runs on the developer's own machine and lets an LLM-driven IDE or agent act on Salesforce orgs and Salesforce DX projects. A prompt such as "deploy my metadata" maps to a tool like `deploy_metadata`, and Salesforce says the server offers more than 60 tools across core DX work, code analysis, DevOps, LWC and Aura, mobile and scale products.[^s1] It ships as the npm package `@salesforce/mcp` and is open source under the Apache-2.0 licence.[^s5]

## Lifecycle

The release notes mark version 0.23.3 (September 30, 2025) as the beta launch. The latest entry they list is 0.30.12, dated May 22, 2026, and 0.30.6 made all DevOps tools GA.[^s6] Status is mixed: tools are tagged GA or NON-GA one by one, while the LWC guide still calls the server "Salesforce DX MCP Server (Beta)" and covers it under the Beta Services Terms.[^s2][^s3] The GitHub README now opens with a notice that the local `@salesforce/mcp` server reaches end of life on November 2, 2026, and points to an issue in the forcedotcom/mcp tracker for details.[^s5] The developer guide and Agentforce Vibes pages opened for this article do not yet mention that date or name a successor, so check the repository before you build on it.[^s1][^s4]

## How it works

The server is written against Salesforce's TypeScript libraries and does not shell out to the Salesforce CLI. Salesforce says this keeps the server small and lowers the risk of remote code execution.[^s1] It needs no secrets in its configuration. Instead it reads the encrypted auth files that already exist for orgs authorized locally, and tools pass usernames, never tokens.[^s1] Orgs must first be authorized with `org login web` or the VS Code command "SFDX: Authorize an Org".[^s2]

To install it, you need Node.js (Active LTS is recommended). You register `npx -y @salesforce/mcp@latest` plus flags in the MCP client's JSON configuration. On restart the client picks up new package versions automatically.[^s2] The README gives configuration for Claude Code, Cline, Cursor and VS Code with Copilot, and says Trae, Windsurf and Zed follow the same pattern.[^s5] Agentforce Vibes bundles the server: it is installed and enabled by default in the browser IDE, and local VS Code users switch it on from the Toolkit tab.[^s4]

## Configuration flags

- `--orgs` (required): an allowlist of authorized orgs by username or alias, or `DEFAULT_TARGET_ORG`, `DEFAULT_TARGET_DEV_HUB` or `ALLOW_ALL_ORGS`.[^s2]
- The two `DEFAULT_*` values are resolved on every tool call, not at startup. Use explicit aliases to pin the server to fixed orgs.[^s5]
- `--toolsets`, `--tools` or `--dynamic-tools`: at least one is required. Dynamic tools are experimental and may only work in VS Code and Cline.[^s2]
- `--allow-non-ga-tools` turns on NON-GA tools; `--debug` adds logging; `--no-telemetry` turns off telemetry, which is on by default.[^s2]

The documented toolsets are `all`, `aura-experts`, `code-analysis`, `core` (always on), `data`, `devops`, `enrichment`, `experts-validation`, `lwc-experts`, `metadata`, `mobile`, `mobile-core`, `orgs`, `scale-products`, `testing` and `users`.[^s2] Some representative tools are `run_soql_query`, `deploy_metadata`, `retrieve_metadata`, `run_apex_test`, `run_agent_test`, `assign_permission_set` and `list_all_orgs`. `create_scratch_org` and `delete_org` are NON-GA.[^s5] `run_code_analyzer` drives Code Analyzer, and `scan_apex_class_for_antipatterns` covers ApexGuru-style scale checks.[^s5]

## Gotchas and when to use it

- Keep the org list short. Salesforce advises against `ALLOW_ALL_ORGS` and against `--toolsets all`, because loading every tool can overwhelm the model's context.[^s2]
- Even code-analysis-only setups need `--orgs`. The server doesn't fail at startup when no default org is set, so a missing org shows up only when a tool runs.[^s2]
- A tool the flags enable can still be turned off in the MCP client, and the client's setting wins. GitHub issues are not an SLA support channel.[^s2]
- Tool names change between versions. For example, 0.30.5 renamed `guide_lwc_accessibility`, and users had to update their configuration.[^s6]
- LWC tools use generative AI and can be wrong, so the customer must review the output.[^s3]

Use the DX MCP Server when an AI assistant in your IDE needs to work on a local DX project with your own CLI-authorized orgs. For org data and automation served to external chat clients through per-user OAuth, use the admin-enabled Salesforce Hosted MCP Servers instead. Agentforce Vibes lists hosted servers such as Metadata Experts next to the bundled DX server.[^s4]

## Connections

It sits under `kt:salesforce-dx` and **implements** `kt:model-context-protocol` on the developer's machine.[^s1] It **depends on** `kt:salesforce-cli` org authorizations, though it calls libraries rather than CLI commands.[^s1][^s2] It **integrates with** `kt:code-analyzer` and `kt:devops-center` through its code-analysis and DevOps toolsets, and relates to `kt:apexguru` through scale-products. Its orgs and LWC tools tie it to `kt:scratch-orgs` and `kt:lightning-web-components`.[^s1][^s5] It is **consumed by** `kt:agentforce-vibes`, which bundles it, including in `kt:agentforce-vibes-ide`.[^s4] It **contrasts with** `kt:salesforce-hosted-mcp-servers`, which Salesforce runs and which clients reach through OAuth, while the DX server runs locally against encrypted CLI auth files.[^s1][^s4]

## Sources

[^s1]: Salesforce Developers, "Salesforce DX MCP Server and Tools" (Salesforce DX Developer Guide). https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-mcp.html (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Install and Configure the Salesforce DX MCP Server". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-mcp-server.html (accessed 2026-11-29)
[^s3]: Salesforce Developers, "Use DX MCP Tools for LWC (Beta)" (Lightning Web Components Developer Guide). https://developer.salesforce.com/docs/platform/lwc/guide/mcp-intro.html (accessed 2026-11-29)
[^s4]: Salesforce Developers, "MCP Servers" (Agentforce Vibes Developer Guide). https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-mcp-servers.html (accessed 2026-11-29)
[^s5]: Salesforce CLI team, "MCP Server for Interacting with Salesforce Orgs" (salesforcecli/mcp README). https://raw.githubusercontent.com/salesforcecli/mcp/main/README.md (accessed 2026-11-29)
[^s6]: Salesforce CLI team, "Salesforce DX MCP Server Release Notes" (forcedotcom/mcp). https://raw.githubusercontent.com/forcedotcom/mcp/main/releasenotes/README.md (accessed 2026-11-29)
