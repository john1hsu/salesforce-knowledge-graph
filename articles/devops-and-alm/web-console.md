---
id: kt:web-console
type: Tool
title: Web Console
aliases: [Salesforce Web Console, Web Console IDE, Salesforce in-browser IDE]
domain: devops-and-alm
summary: >-
  Salesforce's lightweight in-org IDE, built on VS Code for the Web with the Salesforce extensions, for quick
  Apex and LWC edits, SOQL queries, Anonymous Apex, tests and debug logs straight from Setup; it succeeds the
  Developer Console and keeps Apex read-only in production.
release: "Winter '27"
status: current
broader: [kt:salesforce-platform]
related: [kt:apex-logging-and-debug-logs, kt:soql, kt:apex-testing, kt:lightning-web-components, kt:sandbox-types]
relations:
  - {predicate: alternativeTo, object: kt:developer-console}
  - {predicate: alternativeTo, object: kt:agentforce-vibes-ide}
  - {predicate: dependsOn, object: kt:salesforce-extensions-for-vs-code}
  - {predicate: dependsOn, object: kt:api-access-control}
sources:
  - id: s1
    title: "Announcing General Availability: Web Console – Your Modern In-Browser IDE"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/09/announcing-general-availability-web-console-your-modern-in-browser-ide
    type: official-blog
    accessed: 2026-12-09
  - id: s2
    title: "Introduction to Web Console"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/webconsole/guide/what-is-web-console.html
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "Agentforce Vibes IDE Vs Web Console"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/webconsole/guide/af-vs-web.html
    type: official-docs
    accessed: 2026-12-09
  - id: s4
    title: "Frequently Asked Questions (Web Console)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/webconsole/guide/faq.html
    type: official-docs
    accessed: 2026-12-09
  - id: s5
    title: "Troubleshooting (Web Console)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/webconsole/guide/troubleshooting.html
    type: official-docs
    accessed: 2026-12-09
  - id: s6
    title: "Introducing Web Console (Beta): Code Where You Build on Salesforce"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/04/introducing-web-console-beta-code-where-you-build-on-salesforce
    type: official-blog
    accessed: 2026-12-09
created: 2026-12-09
---

# Web Console

**Web Console** is a browser-based integrated development environment that opens inside a Salesforce org, so developers and admins can inspect and change code without installing a local toolchain.[^s1] Salesforce describes it as a modern, lightweight IDE meant to replace both the ageing Developer Console and Workbench, which Salesforce has never officially supported.[^s2] It runs on VS Code for the Web, preloaded with the existing Salesforce Extensions for Visual Studio Code, so its commands and panels match what developers already use on the desktop.[^s1]

## History and status

Salesforce opened a beta on April 14, 2026. During the beta the tool was off by default and an admin had to switch it on from the Web Console Setup page.[^s6] The Salesforce Developers Blog announced general availability on September 8, 2026, and from then on it is enabled by default for users with admin permissions.[^s1] Some pages of the developer guide still carried a "Beta" label when this article was checked, so treat the GA announcement as the authoritative status signal.[^s2][^s4]

## How it works

Users launch Web Console from the Setup gear menu. It also has entry points on the Apex class, Apex trigger and Scheduled Jobs pages, which open the selected code inline.[^s1][^s4] The core features are:

- **Apex**: view code and make quick in-context edits to classes and triggers.[^s1]
- **Lightning Web Components**: open component bundles through the Org Browser and Retrieve Metadata. Developer Console never offered this.[^s1]
- **Anonymous Apex**: create a script and run it with the SFDX Execute Anonymous Apex command.[^s1]
- **SOQL**: write queries in SOQL Builder and check them with the Query Plan Inspector.[^s1][^s4]
- **Testing and logs**: run Apex tests from the Testing panel, set trace flags for the current user and pull Apex debug logs into a viewer.[^s1][^s4]

The extensions come prepackaged. Users can't search for extra extensions in the Visual Studio Marketplace or install them.[^s4] While a file is being edited, the browser holds a temporary working copy. Saved files live in the org's own storage and follow its data-residency rules, including regional Hyperforce instances.[^s4]

## Limits and gotchas (Winter '27)

- **Production is read-only for Apex.** Inline editing and saving work only in sandboxes and other non-production orgs. In production you can still query, debug and run tests.[^s1][^s5]
- **Admin-controlled.** Only users with the right admin permissions can turn Web Console on or off, or change the org's default IDE. Individual users can't opt themselves in or out.[^s4]
- **Missing Run Query option.** If this happens, the user probably lacks the *Use Any API Client* permission, which matters in orgs that use API access control.[^s5]
- **No source control.** Web Console edits the org directly and has no Git integration, so changes made there bypass a source-driven pipeline.[^s3]
- **Developer Console is hidden by default.** If you still want it, open Setup > Development > Web Console and set *Enable Developer Console* to Active. When Web Console is inactive, Developer Console stays the default, and when both are active, both appear in the Setup menu.[^s5]
- **Edition coverage varies by page.** The comparison page lists all orgs, including Free and Starter. The FAQ names the Developer, Enterprise, Unlimited, Performance and Professional editions, and says Professional orgs get restricted code access.[^s3][^s4]

## When to use it (and when not)

Web Console suits fast, in-context troubleshooting: running a SOQL query, reading a debug log, executing an Anonymous Apex snippet or making a targeted fix in a sandbox.[^s3] For sustained feature development, Salesforce points to Agentforce Vibes IDE. Agentforce Vibes IDE is a full cloud-hosted VS Code environment backed by a virtual machine. It adds the Salesforce CLI, GitHub integration, AI-assisted coding, scratch-org testing and connections to several orgs.[^s1][^s3] Web Console offers manual coding only. Teams that practise source-driven development should keep their changes flowing through version control rather than editing the org directly.[^s3]

## Connections

Web Console is an **alternative to** the **Developer Console**, its in-browser predecessor. It keeps that tool's core jobs and adds LWC editing and the Org Browser.[^s1] It is also an **alternative to** **Agentforce Vibes IDE**, the heavier VM-backed environment for multi-org, source-controlled work.[^s3] It **depends on** the **Salesforce Extensions for VS Code**, which provide its commands, and on **API access control** permissions for running queries.[^s1][^s5] Its daily uses link it to **SOQL**, **Apex testing**, **Apex logging and debug logs** and **Lightning Web Components**. Its production guardrail makes **sandboxes** the place for code edits.[^s1][^s4]

## Sources

[^s1]: Salesforce Developers Blog, "Announcing General Availability: Web Console – Your Modern In-Browser IDE" (2026-09-08). https://developer.salesforce.com/blogs/2026/09/announcing-general-availability-web-console-your-modern-in-browser-ide (accessed 2026-12-09)
[^s2]: Salesforce Developers, "Introduction to Web Console". https://developer.salesforce.com/docs/platform/webconsole/guide/what-is-web-console.html (accessed 2026-12-09)
[^s3]: Salesforce Developers, "Agentforce Vibes IDE Vs Web Console". https://developer.salesforce.com/docs/platform/webconsole/guide/af-vs-web.html (accessed 2026-12-09)
[^s4]: Salesforce Developers, "Frequently Asked Questions" (Web Console). https://developer.salesforce.com/docs/platform/webconsole/guide/faq.html (accessed 2026-12-09)
[^s5]: Salesforce Developers, "Troubleshooting" (Web Console). https://developer.salesforce.com/docs/platform/webconsole/guide/troubleshooting.html (accessed 2026-12-09)
[^s6]: Salesforce Developers Blog, "Introducing Web Console (Beta): Code Where You Build on Salesforce" (2026-04-09). https://developer.salesforce.com/blogs/2026/04/introducing-web-console-beta-code-where-you-build-on-salesforce (accessed 2026-12-09)
