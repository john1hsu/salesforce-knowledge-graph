---
id: kt:agentforce-vibes
type: Tool
title: Agentforce Vibes
aliases: [Agentforce Vibes extension, Agentforce Vibes VS Code extension, Salesforce AI coding agent, salesforcedx-einstein-gpt]
domain: devops-and-alm
summary: >-
  Salesforce's agentic AI coding assistant for Apex, Lightning Web Components and metadata, shipped as a VS Code
  and Open VSX extension in the Salesforce Extension Pack and built into Agentforce Vibes IDE. It plans, edits local
  Salesforce DX project files and calls MCP tools, guided by skills and rules, under a paid per-org token budget.
release: "Winter '27"
status: current
broader: [kt:salesforce-dx, kt:agentforce]
related: [kt:agentforce-vibes-ide, kt:salesforce-dx-mcp-server, kt:agentforce-dx, kt:code-analyzer, kt:scratch-orgs]
relations:
  - {predicate: partOf, object: kt:salesforce-extensions-for-vs-code}
  - {predicate: dependsOn, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
  - {predicate: integratesWith, object: kt:model-context-protocol}
  - {predicate: integratesWith, object: kt:salesforce-dx-mcp-server}
sources:
  - id: s1
    title: "Agentforce Vibes Overview (Agentforce Vibes Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-overview.html
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Install Agentforce Vibes Extension"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-extension-setup.html
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Set Up Agentforce Vibes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-user-setup.html
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Agentforce Vibes (Developer Center)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/developer-centers/agentforce-vibes
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Navigate the Agentforce Vibes Landscape (Agentforce Vibes Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/es/content/learn/modules/agentforce-vibes-basics/navigate-the-agentforce-vibes-landscape
    type: official-learning
    accessed: 2026-11-30
  - id: s6
    title: "The Salesforce Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-11-30
created: 2026-11-30
---

# Agentforce Vibes

Agentforce Vibes is Salesforce's AI coding agent for platform developers. It reasons through a task, calls MCP tools and takes multi-step actions to build and troubleshoot Apex, Lightning Web Components and metadata.[^s4] Salesforce describes the current version as rebuilt from the ground up on its Coding Agent Platform, running on Claude and Mastra orchestration engines.[^s1] It ships two ways: as an extension for desktop VS Code and Open VSX editors, and preinstalled in the browser-hosted Agentforce Vibes IDE.[^s1][^s5] The extension's marketplace id is still `salesforcedx-einstein-gpt`, and parts of its docs live under `einstein-for-devs` URLs, which are leftovers from the Einstein-era developer assistant.[^s4] Agentforce Vibes 2.0 reached general availability in June 2026, and release 4.3.0 that month let Plan mode ground its plans with read-only tools.[^s4]

## How it works

- **Agentic chat.** The agent acts directly in the local project, and chat supports several tabs, pausing and resuming a task, and screenshots or diagrams as input.[^s1]
- **Plan mode.** The agent reviews metadata and maps dependencies first, and no file changes until the developer approves the plan.[^s1]
- **Sub-agents.** A lead agent can coordinate specialised sub-agents for Apex, LWC, Jest tests and SOQL, each working in its own Git worktree.[^s1]
- **Skills.** Reusable, prebuilt instruction sets are matched to a request and activated for it, for example for Apex testing or LWC naming.[^s5]
- **Rules.** Persistent, project-scoped coding standards apply to every session, and Salesforce publishes starter skills and rules in a public library.[^s5][^s4]
- **MCP tools.** More than 50 MCP tools let the agent run tests, deploy, check quality and validate work. *Abilities* switch on the tools a task needs.[^s5][^s4]
- **Model choice.** A harness supports several AI providers, so developers can switch models.[^s5]

## Setup and requirements

The extension comes in the Salesforce Extension Pack and the Expanded pack, and it is enabled by default.[^s2] It needs a current Salesforce CLI (or Node.js 22 or later), an open Salesforce DX project and a connected org. Git is optional, but Checkpoints need it.[^s2] On first open, a **Getting Setup for Success** checklist checks the CLI, the Extension Pack, a valid `sfdx-project.json` and an org connection. The CLI and the pack must be on their latest versions before setup can go on.[^s3]

Supported editions are Developer, Enterprise, Partner Developer, Performance and Unlimited. It does not work in Group, Professional or Essentials, and is not offered in the EU Operating Zone or Government Cloud.[^s2] An admin can turn it off in Setup under **Agentforce Vibes**. That stops the extension for that default org.[^s2] It is on by default in scratch orgs created from a Dev Hub that has it enabled, and a scratch definition can opt out through `AgentforceForDevelopersSettings`.[^s2]

## Limits and gotchas

- **It costs tokens.** Agentforce Vibes is a paid product. Each org has a token budget that all AI requests draw from.[^s5]
- **Trust layer.** Model requests pass through the Agentforce Trust Layer, and Salesforce says customer data and code are not used to train models.[^s5]
- **Telemetry.** In the hosted IDE (formerly Code Builder), telemetry must be on for the extension to run.[^s2]
- **Windows.** The extension needs the Microsoft Visual C++ Redistributable and won't activate without it.[^s2]
- **Other AI extensions.** Salesforce recommends turning off other AI-enabled extensions to avoid conflicts.[^s2]
- **Geo-aware routing (Winter '27).** Requests can go to the model endpoint nearest the org instead of the US by default. This needs Data 360, scratch orgs don't inherit the setting, and the in-region-only option did not yet cover Anthropic or Gemini models.[^s6]

## When to use it (and when not)

Use Agentforce Vibes for Salesforce-aware code generation, refactoring and test writing inside a DX project, where org metadata, DX MCP tools and team rules give it better context than a generic assistant.[^s1][^s5] Plan mode and human approval suit regulated or shared codebases. Salesforce's guardrails also favour sandbox-first work.[^s5] Look elsewhere if the org is on an unsupported edition, in Government Cloud or the EU Operating Zone, or cannot fund the token budget.[^s2][^s5]

## Connections

Agentforce Vibes sits under **Salesforce DX** and the wider **Agentforce** family (broader).[^s1] It is **part of** the **Salesforce Extensions for VS Code** packs, and comes preinstalled in **Agentforce Vibes IDE**.[^s2][^s1] It **depends on** the **Salesforce CLI** and a DX project, and on the **Einstein Trust Layer** for model calls.[^s2][^s5] It **integrates with** the **Model Context Protocol** through its MCP tools, including the **Salesforce DX MCP Server** published in Salesforce's open-source repositories.[^s4][^s5] Its quality checks relate it to **Code Analyzer**. It works with **scratch orgs** created from an enabled Dev Hub.[^s2] It is a different tool from **Agentforce DX**: Vibes is an agent that writes platform code.[^s4]

## Sources
[^s1]: Salesforce Developers, "Agentforce Vibes Overview". https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-overview.html (accessed 2026-11-30)
[^s2]: Salesforce Developers, "Install Agentforce Vibes Extension". https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-extension-setup.html (accessed 2026-11-30)
[^s3]: Salesforce Developers, "Set Up Agentforce Vibes". https://developer.salesforce.com/docs/platform/agentforcevibes/guide/afv-user-setup.html (accessed 2026-11-30)
[^s4]: Salesforce Developers, "Agentforce Vibes (Developer Center)". https://developer.salesforce.com/developer-centers/agentforce-vibes (accessed 2026-11-30)
[^s5]: Trailhead, "Navigate the Agentforce Vibes Landscape". https://trailhead.salesforce.com/es/content/learn/modules/agentforce-vibes-basics/navigate-the-agentforce-vibes-landscape (accessed 2026-11-30)
[^s6]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Winter '27 Release". https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-11-30)
