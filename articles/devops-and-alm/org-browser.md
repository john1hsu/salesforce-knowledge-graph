---
id: kt:org-browser
type: Feature
title: Org Browser
aliases: [Salesforce Org Browser, VS Code Org Browser, SFDX Org Browser]
domain: devops-and-alm
summary: >-
  A panel in Salesforce Extensions for VS Code, Agentforce Vibes IDE and Web Console that lists the default org's
  metadata types and components and retrieves them into the project with a click, without writing a package.xml
  manifest.
release: "Winter '27"
status: current
broader: [kt:salesforce-extensions-for-vs-code]
related: [kt:metadata-api, kt:source-tracking, kt:package-xml-manifest, kt:web-console, kt:agentforce-vibes-ide]
relations:
  - {predicate: partOf, object: kt:salesforce-extensions-for-vs-code}
  - {predicate: alternativeTo, object: kt:package-xml-manifest}
  - {predicate: dependsOn, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "Org Browser (Salesforce Extensions for Visual Studio Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/org-browser.html
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "Org Browser (Web Console)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/webconsole/guide/org-browser.html
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "Org Browser (Agentforce Vibes IDE)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/code-builder/guide/codebuilder-org-browser.html
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Retrieve Source (Salesforce Extensions for Visual Studio Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/retrieve-source.html
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "Get to Know Agentforce Vibes IDE"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/code-builder-quick-look/get-to-know-code-builder
    type: official-learning
    accessed: 2026-12-10
created: 2026-12-10
---

# Org Browser

The Org Browser is a side panel in Salesforce's developer tooling that lists every metadata type in the project's default org, lets you expand each type to see its components, and retrieves source into the local project with a click. Its main selling point is that it retrieves metadata without you having to write a `package.xml` manifest first.[^s1] The same panel ships in Salesforce Extensions for VS Code, in Agentforce Vibes IDE (formerly Code Builder), and in the in-browser Web Console.[^s1][^s3][^s2] Trailhead describes it as a way to retrieve metadata source with clicks rather than commands.[^s5]

## How it works

In VS Code and Agentforce Vibes IDE you open it from the cloud icon in the Activity Bar; Web Console has the same icon on its own activity bar.[^s1][^s2] The panel shows the metadata types of the default org. Expanding a type lists its components, and folder-based types (Reports, Dashboards, Documents and Email Templates) show their folders first, with the components one level down.[^s1] Expanding a custom object lists its fields with their data type and size, for example a text field as string with its length or a lookup with the object it references.[^s1]

To keep calls to the org down, the extension caches the default org's metadata list locally (in the project's `.sfdx` directory in the desktop extensions) the first time the panel opens.[^s1][^s2] Because of that cache, newly created components do not appear until you refresh. Refresh works at several levels: all types for the org, the components of one type, the folders of a folder-based type, or the components inside one folder; the **SFDX: Refresh Types** and **SFDX: Refresh Components** commands do the same from the Command Palette.[^s1]

Retrieval is per row. The icon beside a component retrieves just that component; the icon beside a type retrieves every component of that type, after first refreshing that type's list automatically.[^s1][^s2] Retrieved files land in the default package directory named in `sfdx-project.json`.[^s1] If a retrieve would overwrite a file already in the project, the tool prompts you to choose how to proceed instead of silently replacing it.[^s1][^s2]

Web Console's version adds a few list controls: expand or collapse all, hide types that exist only locally, show only types you have already retrieved, and filter by a pattern such as `Apex*`.[^s2]

## Limits and gotchas

- **Folder retrieval is shallow.** Retrieving a folder of a folder-based type brings back only the folder's own metadata file; the reports or templates inside must be retrieved one by one.[^s1]
- **Don't retrieve during a deploy.** Salesforce warns that running a deploy and a retrieve at the same time can cause a race condition, so leave the Org Browser alone while a deployment is in flight.[^s1]
- **Stale lists.** The cached list only reflects the org as of the last refresh, so refresh before concluding that a component is missing.[^s1]
- **Retrieves overwrite local source.** Retrieving replaces local versions of the files; in orgs without source tracking, VS Code does not record what changed in the org, so commit retrieved changes to version control yourself.[^s4]

## When to use it

The Org Browser suits exploratory and ad-hoc work: pulling a few components from a sandbox into a new project, checking which fields an object has, or grabbing everything of one type. It is one of several retrieve paths in the VS Code extensions; the others are **SFDX: Retrieve Source from Org** on a file or directory and **SFDX: Retrieve Source in Manifest from Org** on a `package.xml`.[^s4] Directory retrieval only refreshes files already present, so it never pulls in new Apex classes; for that you list them in a manifest or pick them in the Org Browser.[^s4] For repeatable, scripted or CI retrieves, a manifest or explicit CLI metadata flags remain the better choice, because the selection is recorded in a file rather than made by clicking.[^s4]

## Connections

- **Part of** Salesforce Extensions for VS Code, which supplies the panel and runs its retrieves through Salesforce CLI; the same feature appears in Agentforce Vibes IDE and Web Console, which are built on that extension set.[^s1][^s3][^s2]
- **Alternative to** the package.xml manifest for choosing what to retrieve: the browser picks components interactively, the manifest declares them in a file.[^s1][^s4]
- **Related to** the Metadata API, whose metadata types and components the panel lists, and to source tracking, which records org-side changes only in source-tracked orgs; elsewhere retrieved changes must be tracked in version control.[^s4]

## Sources

[^s1]: Salesforce Developers, "Org Browser (Salesforce Extensions for Visual Studio Code)". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/org-browser.html (accessed 2026-12-10)
[^s2]: Salesforce Developers, "Org Browser (Web Console)". https://developer.salesforce.com/docs/platform/webconsole/guide/org-browser.html (accessed 2026-12-10)
[^s3]: Salesforce Developers, "Org Browser (Agentforce Vibes IDE)". https://developer.salesforce.com/docs/platform/code-builder/guide/codebuilder-org-browser.html (accessed 2026-12-10)
[^s4]: Salesforce Developers, "Retrieve Source (Salesforce Extensions for Visual Studio Code)". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/retrieve-source.html (accessed 2026-12-10)
[^s5]: Trailhead, "Get to Know Agentforce Vibes IDE". https://trailhead.salesforce.com/content/learn/modules/code-builder-quick-look/get-to-know-code-builder (accessed 2026-12-10)
