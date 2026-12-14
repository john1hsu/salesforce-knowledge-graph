---
id: kt:anypoint-code-builder
type: Tool
title: Anypoint Code Builder
aliases: [ACB, Anypoint Extension Pack, MuleSoft IDE for VS Code]
domain: integration
summary: >-
  MuleSoft's integrated development environment, delivered as the Anypoint Extension Pack for Visual Studio Code
  (and compatible editors), used to design API specifications, implement and test Mule integrations, publish to
  Anypoint Exchange, deploy to CloudHub, and build agent networks for MuleSoft Agent Fabric.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:anypoint-exchange, kt:mulesoft-agent-fabric, kt:agentforce-vibes-ide]
relations:
  - {predicate: dependsOn, object: kt:mule-runtime-engine}
  - {predicate: integratesWith, object: kt:cloudhub-2}
  - {predicate: alternativeTo, object: kt:anypoint-studio}
sources:
  - id: s1
    title: "Anypoint Code Builder Overview"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/anypoint-code-builder/
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Getting Started with Anypoint Code Builder"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/anypoint-code-builder/get-started
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "Anypoint Code Builder Release Notes"
    publisher: MuleSoft Documentation (Salesforce)
    url: https://docs.mulesoft.com/anypoint-code-builder/whats-new
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "Get Started with Anypoint Code Builder (MuleSoft Anypoint Code Builder Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/mulesoft-anypoint-code-builder-quick-look/get-started-with-anypoint-code-builder
    type: official-learning
    accessed: 2026-12-14
  - id: s5
    title: "Work with Anypoint Code Builder (Anypoint Platform Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-basics/work-with-anypoint-code-builder
    type: official-learning
    accessed: 2026-12-14
created: 2026-12-14
---

# Anypoint Code Builder

Anypoint Code Builder (ACB) is MuleSoft's integrated development environment for API design, API implementation and integration development on MuleSoft Anypoint Platform.[^s1] Trailhead describes it as MuleSoft's IDE built on Visual Studio Code, used to design, build, test and deploy APIs and integrations from the developer's desktop.[^s4][^s5] It is a different product from the Salesforce-side browser IDE that was formerly called Code Builder and is now Agentforce Vibes IDE.

## How it works

ACB ships as the **Anypoint Extension Pack** for VS Code. The getting-started guide says the IDE is built from that pack, and warns against installing its member extensions (API, APIkit, DataWeave, Dependencies, Integration, MUnit and Platform) one by one.[^s2] The pack also runs in VS Code–based editors: the docs give steps for Cursor, Trae and Devin, which default to the OpenVSX registry and must be pointed at the Visual Studio Marketplace gallery first, and they note the pack is compatible with Windsurf.[^s2] Since May 2025 the release notes list sign-in support for Cursor, Trae and Windsurf.[^s3]

The tool covers the whole integration lifecycle:[^s1][^s3]

- **Design**: write API specifications (AsyncAPI, gRPC, OAS and RAML) and test them against a built-in mocking service.[^s1][^s3]
- **Implement**: scaffold a Mule project from a specification with APIkit; OAS 3.1 scaffolding arrived in the October 21, 2026 release.[^s1][^s3]
- **Develop and test**: build flows on a canvas, write DataWeave with live preview, generate MUnit tests from a flow, lint, and step through the debugger.[^s4]
- **Publish and deploy**: publish specifications to Anypoint Exchange, import connectors and templates from it, and deploy to CloudHub and CloudHub 2.0.[^s1]
- **Agents**: create agent networks that build and orchestrate AI agents for MuleSoft Agent Fabric.[^s1][^s3]

Trailhead stresses a design-first flow: write the OAS spec in the editor, simulate it, publish it to Exchange and share a preview URL so stakeholders can try it and comment before code is written.[^s5]

## AI assistance

Trailhead presents **MuleSoft Vibes** as an AI agentic assistant inside ACB: a developer states a goal in plain language and it plans and then builds specifications, flows, DataWeave and MUnit tests, with the developer approving each step.[^s4] The release notes trace earlier pieces: AI-assisted API spec design and DataWeave mapping in July 2025, then the MuleSoft Dev Agent and an embedded MuleSoft MCP Server in the second half of 2025, which let natural-language prompts create and edit flows and let any agent call MuleSoft MCP tools.[^s3]

## Limits and gotchas

- **The browser option is gone.** The release notes scheduled Cloud IDE (Beta) for retirement on August 31, 2026, and told users to download their projects and move to the desktop IDE.[^s3] Trailhead copy that still mentions a browser-based version predates this.[^s5]
- **It is resource-hungry.** The docs list minimums of 8 cores, 32 GB of RAM and 50 GB of free disk (100 GB recommended) on an NVMe SSD.[^s2]
- **Other Java extensions compete.** The docs advise disabling other Java-based VS Code extensions, such as Java language servers and debuggers, because they compete for JVM resources; antivirus real-time scanning and network-mapped drives on Windows also slow builds.[^s2]
- **Runtime versions move fast.** Support for Mule 4.13.0 and Mule Maven Plugin 4.10.3 came with extension pack 1.28.0 on October 21, 2026; the latest release at the time of writing is 1.29.1 (December 4, 2026).[^s3]
- **Self-managed runtimes are unchecked.** A Mule runtime copied into the user-installed runtimes folder, or used with Private Cloud Edition, is not validated for compatibility by ACB.[^s3]

## When to use it (and when not)

Use ACB for new MuleSoft API and integration work, especially when the team wants design-first specs, AI help and agent-network projects in one editor.[^s1][^s4] Anypoint Studio remains available as a separate download, and the release notes cover importing Studio projects, so teams with large Studio codebases can migrate gradually.[^s3] For Salesforce org development (Apex, Lightning Web Components, metadata) the right tool is Salesforce Extensions for VS Code or Agentforce Vibes IDE, not ACB.

## Connections

ACB is part of **MuleSoft Anypoint Platform** and is its main authoring surface.[^s1] It **integrates with** **Anypoint Exchange**, publishing specs there and pulling connectors and templates back, and with **CloudHub 2.0** as a deployment target.[^s1] Applications it builds **depend on** the **Mule runtime engine**, whose versions the extension pack tracks release by release.[^s3] It is the tool used to create agent networks for **MuleSoft Agent Fabric**.[^s1][^s3] It is an **alternative to** the older **Anypoint Studio** IDE, which is still downloadable alongside it.[^s3] Despite the shared name history, it is unrelated to **Agentforce Vibes IDE**, Salesforce's browser IDE for org development.

## Sources

[^s1]: MuleSoft Documentation, "Anypoint Code Builder Overview". https://docs.mulesoft.com/anypoint-code-builder/ (accessed 2026-12-14)
[^s2]: MuleSoft Documentation, "Getting Started with Anypoint Code Builder". https://docs.mulesoft.com/anypoint-code-builder/get-started (accessed 2026-12-14)
[^s3]: MuleSoft Documentation, "Anypoint Code Builder Release Notes". https://docs.mulesoft.com/anypoint-code-builder/whats-new (accessed 2026-12-14)
[^s4]: Trailhead, "Get Started with Anypoint Code Builder". https://trailhead.salesforce.com/content/learn/modules/mulesoft-anypoint-code-builder-quick-look/get-started-with-anypoint-code-builder (accessed 2026-12-14)
[^s5]: Trailhead, "Work with Anypoint Code Builder". https://trailhead.salesforce.com/content/learn/modules/anypoint-platform-basics/work-with-anypoint-code-builder (accessed 2026-12-14)
