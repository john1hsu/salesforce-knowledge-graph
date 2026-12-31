---
id: kt:deployment-conflict-detection
type: Feature
title: Detect Conflicts on Deploy
aliases: [deployment conflict detection, Detect Conflicts At Sync, VS Code conflict detection, Org Differences view]
domain: devops-and-alm
summary: >-
  A check in Salesforce Extensions for VS Code and Agentforce Vibes IDE that warns when a file in the default org
  is newer than the developer's last sync, so a deploy doesn't silently overwrite someone else's work.
release: "Winter '27"
status: current
exam_checked: 2026-12-31
broader: [kt:salesforce-extensions-for-vs-code]
related: [kt:source-tracking, kt:version-control-for-salesforce, kt:sandbox-types, kt:scratch-orgs, kt:salesforce-dx]
relations:
  - {predicate: partOf, object: kt:salesforce-extensions-for-vs-code}
  - {predicate: consumedBy, object: kt:agentforce-vibes-ide}
  - {predicate: dependsOn, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "Detect Conflicts on Deploy (Salesforce Extensions for VS Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/detect-conflicts.html
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Detect Conflicts on Deploy (Agentforce Vibes IDE)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/code-builder/guide/codebuilder-detect-conflicts.html
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Resolve Conflicts Between Your Local Project and Org (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking-resolve-conflicts.html
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Track Changes Between Your Project and Org (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking.html
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "Deploy On Save (Salesforce Extensions for VS Code)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/deploy-on-save.html
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "project deploy start (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html
    type: official-docs
    accessed: 2026-12-16
created: 2026-12-16
---

# Detect Conflicts on Deploy

Detect Conflicts on Deploy is an editor safeguard for developers who share an org. Before a deploy to the default org goes ahead, the Salesforce extensions check whether someone else has changed the same metadata there, and let the developer stop instead of overwriting it.[^s1] The desktop extensions for VS Code and the browser-based Agentforce Vibes IDE document the same behaviour.[^s1][^s2]

The check matters most in orgs that don't use source tracking, such as many shared sandboxes and Developer Edition orgs. There it is optional and has to be switched on. In scratch orgs and source-tracked sandboxes, conflict detection is always on.[^s1]

## How it works

The test is based on time. A file is in conflict when the org's copy was modified more recently than the last successful deploy or retrieve of that file to the local project.[^s1] Only files present in both places are compared, so a component that exists on one side alone is never reported as a conflict.[^s1]

To enable it, open the VS Code settings and select **Detect Conflicts At Sync** under Salesforce Core Configuration. Searching the settings for "conflict detection" also finds it.[^s1] From then on it covers every deploy command run from VS Code.[^s1][^s5]

If nothing conflicts, the deploy simply completes. If something does, the developer has two choices:[^s1]

- **Override** the conflict and continue, which replaces the org's version with the local one.[^s1]
- **Cancel** and review. The *Org Differences: Conflicts* view lists the affected files, and each opens in a diff editor with the org's version on the left and the local version on the right.[^s1]

The Output panel also names the conflicting files and shows the CLI command that would overwrite them.[^s1]

## Tracked and untracked orgs

| | Source-tracked org | Org without source tracking |
|---|---|---|
| Conflict check in VS Code | Always on[^s1] | Off until the setting is selected[^s1] |
| Conflict check in Salesforce CLI | Deploy and retrieve report conflicts and stop[^s3] | None; commands don't check[^s4] |
| How to override in the CLI | `--ignore-conflicts`[^s6] | The flag doesn't apply[^s6] |

The middle row is the one teams often miss. Without source tracking, the CLI's deploy and retrieve commands run no conflict check at all, and the developer must name what to move with a flag such as `--source-dir` or `--metadata`.[^s4] The editor setting covers deploy commands run from VS Code, so it should not be counted on for commands typed in a terminal or run by a pipeline.[^s1][^s4]

## Limits and gotchas

- **A clean check isn't a merge.** The feature finds newer files; it doesn't combine them. Salesforce's advice is to resolve conflicts before moving on, and to overwrite only when sure which version is wanted.[^s3]
- **Deploy on Save raises the stakes.** It sends each saved file straight to the default org, and Salesforce warns that on large sandboxes this can overwrite other developers' changes. Its guide points to Detect Conflicts At Sync as the matching safeguard.[^s5]
- **Production is never source-tracked.** `--ignore-conflicts` therefore has no effect there, and a CLI deploy to production gives no conflict warning.[^s4][^s6]
- **Component-level overrides are safer.** In a tracked org, pair `--ignore-conflicts` with `--metadata` for the one resolved component, then deploy the rest without the flag.[^s3]

## When to use it (and when not)

Turn the setting on whenever several people deploy from VS Code to the same untracked sandbox, and especially when anyone uses Deploy on Save.[^s1][^s5] Where the org supports it, source tracking goes further: it records changes on both sides, shows what teammates have altered, and lets the CLI deploy or retrieve only what changed.[^s4]

To compare files without deploying, use the extensions' Source Diff commands, which the guide describes as a way to spot conflicts before a retrieve.[^s1] The check fires only when a deploy starts, so treat it as a last warning rather than a way to coordinate a team.[^s1]

## Connections

Conflict detection is **part of Salesforce Extensions for VS Code** and is **used by Agentforce Vibes IDE**, which documents the same setting.[^s1][^s2] It **depends on Salesforce CLI**, whose command appears in the Output panel as the way to overwrite.[^s1] Its closest relative is **source tracking**: tracking brings conflict checks to the CLI, while this setting fills the gap in untracked orgs.[^s1][^s4] Whether the check is automatic depends on the org, which links it to **sandbox types** and **scratch orgs**.[^s1] The **Salesforce DX** guide covers resolving the conflicts it finds, by hand or by overwriting one side; **version control** is the neighbouring practice for keeping a shared history of those edits.[^s3]

## Sources

[^s1]: Salesforce Developers, "Detect Conflicts on Deploy (Salesforce Extensions for VS Code)". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/detect-conflicts.html (accessed 2026-12-16)
[^s2]: Salesforce Developers, "Detect Conflicts on Deploy (Agentforce Vibes IDE)". https://developer.salesforce.com/docs/platform/code-builder/guide/codebuilder-detect-conflicts.html (accessed 2026-12-16)
[^s3]: Salesforce Developers, "Resolve Conflicts Between Your Local Project and Org (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking-resolve-conflicts.html (accessed 2026-12-16)
[^s4]: Salesforce Developers, "Track Changes Between Your Project and Org (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking.html (accessed 2026-12-16)
[^s5]: Salesforce Developers, "Deploy On Save (Salesforce Extensions for VS Code)". https://developer.salesforce.com/docs/platform/sfvscode-extensions/guide/deploy-on-save.html (accessed 2026-12-16)
[^s6]: Salesforce Developers, "project deploy start (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html (accessed 2026-12-16)
