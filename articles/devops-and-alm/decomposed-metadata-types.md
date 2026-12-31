---
id: kt:decomposed-metadata-types
type: Feature
title: Decomposed Metadata Types
aliases: [metadata decomposition, sourceBehaviorOptions, project convert source-behavior, decomposed source format, decomposePermissionSetBeta2]
domain: devops-and-alm
summary: >-
  The way a Salesforce DX project splits large metadata XML files into smaller files by subtype: always for custom objects
  and their translations, and by beta opt-in for permission sets, custom labels, sharing rules, workflows and external services.
release: "Winter '27"
status: current
exam_checked: 2026-12-31
broader: [kt:salesforce-dx]
related: [kt:source-tracking, kt:version-control-for-salesforce, kt:custom-objects, kt:permission-sets]
relations:
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:metadata-api}
sources:
  - id: s1
    title: "Decomposed Metadata Types (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-decomposed-md-types.html
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Salesforce DX Project Structure and Source Format (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-file-format.html
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "Salesforce DX Project Configuration (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-config.html
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "project convert source-behavior (Beta) (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_convert_source-behavior.html
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "Multiple Package Directories (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-mpd.html
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Salesforce source format vs metadata format: what they are and why they matter"
    publisher: Gearset
    url: https://gearset.com/blog/salesforce-source-format-vs-metadata-format/
    type: partner
    accessed: 2026-12-17
created: 2026-12-17
---

# Decomposed Metadata Types

Decomposition means splitting one metadata XML file, often a very large one, into smaller XML files based on the subtypes inside it; the result is what Salesforce calls source format.[^s1] A Salesforce DX project always does this for custom objects and custom object translations. For five more types, including permission sets and custom labels, a team can opt in through a beta setting.[^s1][^s3]

The motive is teamwork in version control. Salesforce points out that big metadata files are hard to search and force teammates who edit the same file to merge their changes, whereas small files make it easier to find the right place and harder to overwrite a colleague's work.[^s2]

## How it works

Decomposition affects only the local project. `project retrieve start` stores metadata in source format, and deploying converts it back to the format the Metadata API expects.[^s2] After a type has been decomposed, you deploy and retrieve as usual.[^s1]

For custom objects, each object gets a folder under `main/default/objects` in its package directory. Subfolders hold the extracted parts, such as `fields`, `fieldSets`, `listViews`, `recordTypes`, `validationRules`, `compactLayouts` and `webLinks`, and whatever is left stays in the object's `.object-meta.xml` file.[^s1] Because fields are separate files, an extension package directory can hold a new field for an object without repeating the object's other files.[^s5]

## Optional types (beta)

Each optional type has its own behavior value, recorded in the `sourceBehaviorOptions` array of `sfdx-project.json`.[^s3]

| Metadata type | Behavior value | Result when decomposed |
|---|---|---|
| PermissionSet | `decomposePermissionSetBeta2` | A folder per permission set, with one object-settings file per object and one file per other category[^s1] |
| CustomLabels | `decomposeCustomLabelsBeta2` | One `.label-meta.xml` file per label[^s1] |
| SharingRules | `decomposeSharingRulesBeta` | A folder per object, with criteria, guest, owner and territory rules in subfolders[^s1] |
| Workflow | `decomposeWorkflowBeta` | A folder per object, with alerts, field updates, rules, tasks and similar parts in subfolders[^s1] |
| ExternalServiceRegistration | `decomposeExternalServiceRegistrationBeta` | A YAML file for the API schema and an XML file for the rest[^s1] |

The values and layouts above come from the developer guide.[^s1] The command reference still accepts the earlier `decomposePermissionSetBeta` and `decomposeCustomLabelsBeta` values too, so check which one a project uses.[^s4]

## Turning it on

1. Commit all project source first, so the change can be reviewed and undone.[^s1]
2. Preview with `sf project convert source-behavior --behavior <value> --dry-run`, which reports what would happen without changing anything.[^s4]
3. Run the command without `--dry-run`. It updates `sfdx-project.json` and converts the existing local files in the package directories.[^s1]
4. Commit the result. The command is needed only once per behavior change.[^s4]

## Limits and gotchas

- **Source tracking blocks the command.** If the default org tracks source, the command returns an expected error, because converting local files puts tracking out of sync. Follow the message's directions, try again, and redeploy local source if you had to recreate the org.[^s1]
- **Don't hand-edit the setting.** Changing `sourceBehaviorOptions` directly skips the file conversion; Salesforce says to use the CLI command.[^s1][^s3]
- **Undoing it has a cost.** There is no reverse command in the guide: you revert the file changes and recreate your source-tracking orgs.[^s1]
- **Labels need the right folder.** Every `.label-meta.xml` file must sit under a directory named `labels`, though subfolders are allowed and each package directory can have its own.[^s1]
- **Optional types are beta.** They fall under Salesforce's beta terms, and using them is at the customer's own discretion.[^s1]
- **Large conversions can confuse Git.** Gearset warns that Git often misses renames when a big repository moves to source format, and suggests smaller batches and a higher rename limit.[^s6]

## When to use it (and when not)

Opt in when several people regularly change the same permission sets or labels file and merge conflicts are slowing releases. Gearset notes that types left whole, profiles and permission sets among them, remain a common source of conflicts even in source format.[^s6] Profiles are not among the types the guide lists as decomposable, so this feature does not help with them.[^s1]

Hold off if your pipeline or third-party deployment tool expects the original layout, since Gearset cautions that automation and commands may assume the old file structure.[^s6] A small team with few conflicts may gain little from adopting a beta feature. Teams on the default settings already get the benefit for custom objects.[^s1]

## Connections

Decomposition is **part of** the **Salesforce DX** project model and is **configured via** the **Salesforce CLI**.[^s4] It **depends on** the **Metadata API**, whose single-file format the CLI rebuilds at deploy time.[^s2] It supports **version control for Salesforce** by producing smaller files to compare and merge, and it interacts with **source tracking**, which falls out of sync when the local layout changes.[^s1][^s2] **Custom objects** are always decomposed, while **permission sets** and **custom labels** are opt-in.[^s1]

## Sources
[^s1]: Salesforce Developers, "Decomposed Metadata Types (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-decomposed-md-types.html (accessed 2026-12-17)
[^s2]: Salesforce Developers, "Salesforce DX Project Structure and Source Format (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-file-format.html (accessed 2026-12-17)
[^s3]: Salesforce Developers, "Salesforce DX Project Configuration (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-config.html (accessed 2026-12-17)
[^s4]: Salesforce Developers, "project convert source-behavior (Beta) (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_convert_source-behavior.html (accessed 2026-12-17)
[^s5]: Salesforce Developers, "Multiple Package Directories (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-ws-mpd.html (accessed 2026-12-17)
[^s6]: Gearset, "Salesforce source format vs metadata format: what they are and why they matter". https://gearset.com/blog/salesforce-source-format-vs-metadata-format/ (accessed 2026-12-17)
