---
id: kt:lwc-local-development-server
type: Tool
title: LWC Local Development Server
aliases: [lwc-dev-server, "@salesforce/lwc-dev-server", LWC Local Development, LWC Local Development (Beta), force:lightning:lwc:start]
domain: devops-and-alm
summary: >-
  Retired beta Salesforce CLI plugin (@salesforce/lwc-dev-server) that ran Lightning web components on a
  localhost server and proxied Lightning Data Service and Apex calls to a scratch org; scheduled for retirement
  on September 5, 2025, with developers pointed to the newer Local Dev experience (Live Preview).
release: "Winter '27"
status: retired
broader: [kt:salesforce-dx, kt:lightning-web-components]
related: [kt:salesforce-extensions-for-vs-code, kt:scratch-orgs, kt:dev-hub, kt:lwc-jest-testing, kt:static-resources, kt:custom-labels]
relations:
  - {predicate: replacedBy, object: kt:live-preview}
  - {predicate: dependsOn, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:lightning-data-service}
sources:
  - id: s1
    title: "Set Up LWC Local Development (Salesforce Extensions for Visual Studio Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/set-up-lwc-local-dev.html
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Announcing LWC Local Development Beta"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2019/10/announcing-lwc-local-development-beta
    type: official-blog
    accessed: 2026-12-05
  - id: s3
    title: "@salesforce/lwc-dev-server (npm package README)"
    publisher: npm
    url: https://www.npmjs.com/package/@salesforce/lwc-dev-server
    type: community
    accessed: 2026-12-05
  - id: s4
    title: "Supported and Unsupported Modules, Components, and Features (LWC Local Development)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/lwc-localdev-supported-modules.html
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "LWC Local Development (Beta) (Salesforce Extensions for VS Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/tools/vscode/en/localdev/lwclocaldev
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# LWC Local Development Server

The **LWC Local Development Server** was a Salesforce CLI plugin, published as `@salesforce/lwc-dev-server`, that set up and ran a Lightning Web Components-enabled web server on a developer's own machine. Developers could render and iterate on components in a browser without deploying them to an org.[^s3] Salesforce announced it as a beta in October 2019, and it stayed labeled beta for its whole life.[^s2][^s5] Salesforce scheduled the server for retirement on September 5, 2025, and told developers to move to the new Local Dev experience.[^s1] That successor is covered in this graph as Live Preview.

## How it worked

The plugin was installed with `sfdx plugins:install @salesforce/lwc-dev-server` and started with `sfdx force:lightning:lwc:start`. The server listened on `http://localhost:3333/` by default.[^s2][^s3] It needed a Salesforce DX project, a Dev Hub-enabled org and an active scratch org. Lightning Data Service and Apex requests from the local components were proxied to that scratch org, so `@wire` adapters, record create and update calls and Apex controller methods worked against real org data.[^s1][^s2][^s3] The README listed Salesforce CLI and Java 8 as prerequisites, along with a modern desktop browser.[^s3] A common error, "can't find an active scratch org", meant the Dev Hub had to be authorized and a scratch org created first.[^s3]

Salesforce Extensions for VS Code wrapped the server in commands. **SFDX: Open Local Development Home** started the server if needed and opened port 3333, and separate commands started and stopped it. **SFDX: Preview Component Locally** opened a component from its HTML, CSS or JavaScript file in a desktop browser, an Android emulator or an iOS simulator.[^s5][^s1] When the server would not start, the usual cause was that port 3333 was already in use by another process.[^s5]

## What was supported

- Fully supported modules were `@salesforce/apex`, `@salesforce/schema`, custom labels read from the project's labels file, and static resources served from the project's `staticresources` folder.[^s4]
- `@salesforce/i18n` was hard-coded to en-US, `@salesforce/user` returned an undefined user ID, and `isGuest` was always true.[^s4][^s3]
- `lightning/messageService` and `@salesforce/apexContinuation` threw errors. Navigation and `lightning-file-upload` rendered but could not be used, and toast events did nothing.[^s4]
- Lightning pages, Lightning Locker, and standard or custom design tokens in CSS were not supported at all.[^s4]

Components always rendered with default attribute values. The SLDS version bundled in the plugin could differ from the org's, so styling could drift from what users saw.[^s4][^s3] The VS Code page also lists newer platform features the server never caught up with, including `lwc:if`/`lwc:elseif`/`lwc:else`, `LightningModal` and CSS custom properties. Projects with several package directories were not supported either.[^s5] The server handled LWC only, not Aura, and Salesforce warned against connecting it to a production org.[^s3]

## Why it was retired, and what to use instead

Because the server rendered components outside Lightning Experience, it could only approximate the platform. Lightning pages, Locker and design tokens were missing, several modules were stubbed, and newer template directives were unsupported.[^s4][^s5] Salesforce's setup page now opens with the retirement notice and directs developers to the new Local Dev experience instead.[^s1] Developers still running the old plugin should migrate to that tool, covered here as Live Preview, for interactive UI work. Automated component tests belong in LWC Jest, which neither tool replaces.

## Connections

The server was a **Salesforce DX** tool for building **Lightning web components**. It **depended on Salesforce CLI**, which ran it as a plugin, and on **Lightning Data Service**, whose wire and record calls it proxied to a **scratch org** created from a **Dev Hub**.[^s2][^s3] It was driven from **Salesforce Extensions for VS Code**, and it served **static resources** and **custom labels** from the local project.[^s5][^s4] It was **replaced by** the new Local Dev experience, the node **Live Preview**.[^s1] **LWC Jest testing** remains the separate tool for automated tests.

## Sources

[^s1]: Salesforce Developers, "Set Up LWC Local Development" (Salesforce Extensions for Visual Studio Code). https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/set-up-lwc-local-dev.html (accessed 2026-12-05)
[^s2]: Salesforce Developers Blog, "Announcing LWC Local Development Beta" (3 Oct 2019). https://developer.salesforce.com/blogs/2019/10/announcing-lwc-local-development-beta (accessed 2026-12-05)
[^s3]: npm, "@salesforce/lwc-dev-server" package README. https://www.npmjs.com/package/@salesforce/lwc-dev-server (accessed 2026-12-05)
[^s4]: Salesforce Developers, "Supported and Unsupported Modules, Components, and Features". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/lwc-localdev-supported-modules.html (accessed 2026-12-05)
[^s5]: Salesforce Developers, "LWC Local Development (Beta)". https://developer.salesforce.com/tools/vscode/en/localdev/lwclocaldev (accessed 2026-12-05)
