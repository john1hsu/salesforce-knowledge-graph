---
id: kt:sandbox-cloning
type: Feature
title: Sandbox Cloning
aliases: [clone a sandbox, sandbox clone, cloned sandbox, sandbox-to-sandbox copy, Create From sandbox, Quick Clone]
domain: devops-and-alm
summary: >-
  Creating a new sandbox by copying the data and metadata of an existing sandbox instead of production; the clone
  uses a licence of its source's type and later refreshes from that source sandbox.
release: "Winter '27"
status: current
broader: [kt:sandbox-types, kt:environment-strategy]
related: [kt:sandboxpostcopy-interface, kt:sandbox-templates, kt:data-mask-and-seed, kt:sandbox-preview, kt:hyperforce]
relations:
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: configuredVia, object: kt:tooling-api}
  - {predicate: dependsOn, object: kt:sandbox-types}
sources:
  - id: s1
    title: "Create, Clone, or Refresh a Sandbox (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-create-clone-sandboxes.html
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "org create sandbox (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_org_create_sandbox.html
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "SandboxInfo (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-sandboxinfo.html
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Sandboxes: Staging Environments for Customizing and Testing (Summer '23 PDF)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/deploy_sandboxes.pdf
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# Sandbox Cloning

Sandbox cloning creates a new sandbox whose data and metadata are copied from an existing sandbox rather than from the production org.[^s4] The point is to stamp out copies of an environment that already has the configuration, test data or in-flight work a team needs, so that development, test and staging teams can each work from their own copy without rebuilding it from production.[^s1] A clone is still a normal sandbox tied to the same production org, which holds the sandbox licences.[^s1]

## How it works

In Setup, an admin opens **Sandboxes** and either clicks **New Sandbox** and picks an existing sandbox in **Create From**, or clicks **Clone** next to a completed sandbox; the new sandbox needs a name of 10 characters or fewer.[^s4] Data and metadata come across; field (entity) history and Chatter data are copied only for Full sandboxes, and only when the source included them, while login history is not copied.[^s4] On Hyperforce, clones use Salesforce's Quick Clone technology.[^s4] Salesforce advises against changing the source sandbox while the copy is running.[^s4]

From the command line, `sf org create sandbox` clones when given either `--source-sandbox-name` or `--source-id` (the source's SandboxInfo ID) together with `--name` and `--target-org`, the production org that owns the licence; only one of the two source flags may be used, and the source must be an existing sandbox of that production org.[^s2] The command waits 30 minutes by default; `--async` returns a job ID immediately, and `sf org resume sandbox` picks up a clone that outlasts the wait.[^s2] Because clones are queued, the DX guide recommends a generous wait and authenticates to the new sandbox automatically if the copy finishes in time.[^s1]

Programmatically, a clone is a SandboxInfo record created through the Tooling API with its `SourceId` field pointing at the SandboxInfo of the source sandbox; `SourceId` has existed since API 37.0.[^s3] Each create or refresh spawns a SandboxProcess record whose `Status` reaches `Completed` when the copy is done, and refreshes wait in `Pending Activation` until `RefreshAction` is set to activate or discard.[^s3]

## Licences and refresh

- **Licence type is inherited.** A clone uses the same licence type as its source, so cloning a Full sandbox requires a free Full sandbox licence.[^s4]
- **Refresh source.** Refreshing a clone updates both metadata and data from its source, and the Create From value decides that source, which can be changed to another sandbox or to production.[^s4] The DX guide likewise notes that refreshing a cloned sandbox updates data, not only metadata.[^s1]
- **Deleted source.** If the source sandbox has been deleted, the clone refreshes from production instead.[^s4]
- **Fixed type.** A clone keeps its source's licence type across refreshes, and a refresh can move the sandbox to a different instance.[^s4]
- **Refresh intervals still apply by type:** 1 day for Developer and Developer Pro, 5 days for Partial Copy and 29 days for Full.[^s4]

## Gotchas

- **Post-copy Apex must live in the source.** A SandboxPostCopy class named for the clone has to exist in the source org, not only in production.[^s4]
- **Editions.** The clone feature is documented for Professional, Enterprise, Performance, Unlimited and Database.com editions, though Professional cannot have Partial Copy or Full sandboxes.[^s4]
- **Preview cycles.** Sandboxes on preview instances are upgraded about six weeks before production, so check which instance a source and its clone sit on before relying on release-specific behaviour.[^s4]
- **Source tracking.** The CLI turns on source tracking by default for Developer and Developer Pro sandboxes; `--no-track-source` disables it.[^s2]
- **Sanitisation.** A clone copies the source sandbox's data as it stands, so any production records or test data in the source arrive in the clone too.[^s4]

## When to use it

Clone when the environment you want already exists as a sandbox, such as a seeded QA org or a UAT org with integration settings, and recreating it from production plus a template and post-copy script would be slower.[^s1] Create from production when you want a clean, current copy of live metadata, and use a sandbox template when you only need a subset of production records in a Partial Copy or Full sandbox.[^s4]

## Connections

- **broader → Sandbox Types, Environment Strategy:** cloning is one way to create one of the four sandbox types, and it is a tool for building out an environment strategy of parallel orgs.[^s1][^s4]
- **dependsOn → Sandbox Types:** the clone's type, storage and refresh interval come from its source's licence type.[^s4]
- **configuredVia → Salesforce CLI, Tooling API:** clones are created with `sf org create sandbox` source flags or a SandboxInfo record with `SourceId`.[^s2][^s3]
- **related → SandboxPostCopy Interface, Sandbox Templates, Data Mask & Seed:** post-copy setup, record selection and data masking are the companions to any sandbox copy.[^s3][^s4]
- **related → Sandbox Preview, Hyperforce:** preview instances and Hyperforce Quick Clone affect how and when a clone is upgraded and copied.[^s4]

## Sources

[^s1]: Salesforce Developers, "Create, Clone, or Refresh a Sandbox" (Salesforce DX Developer Guide). https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-create-clone-sandboxes.html (accessed 2026-12-05)
[^s2]: Salesforce Developers, "org create sandbox" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_org_create_sandbox.html (accessed 2026-12-05)
[^s3]: Salesforce Developers, "SandboxInfo" (Tooling API Developer Guide, Winter '27). https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-sandboxinfo.html (accessed 2026-12-05)
[^s4]: Salesforce, "Sandboxes: Staging Environments for Customizing and Testing" (Summer '23 PDF). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/deploy_sandboxes.pdf (accessed 2026-12-05)
