---
id: kt:delta-deployments
type: Pattern
title: Delta Deployments
aliases: [incremental deployments, delta deployment, git delta deployment, sfdx-git-delta, SGD, sf sgd source delta]
domain: devops-and-alm
summary: >-
  A CI/CD pattern for unpackaged Salesforce metadata that deploys only what changed between two Git commits, using a
  generated package.xml for additions and changes and a destructiveChanges manifest for deletions.
release: "Winter '27"
status: current
broader: [kt:continuous-integration-for-salesforce, kt:metadata-api]
related: [kt:deployment-validation-and-quick-deploy, kt:version-control-for-salesforce, kt:branching-strategy, kt:github-actions]
relations:
  - {predicate: dependsOn, object: kt:package-xml-manifest}
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: alternativeTo, object: kt:source-tracking}
  - {predicate: dependsOn, object: kt:deployment-test-levels}
  - {predicate: alternativeTo, object: kt:unlocked-packages}
sources:
  - id: s1
    title: "Optimizing Unpackaged Deployments Using a Delta Generation Tool"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2021/01/optimizing-unpackaged-deployments-using-a-delta-generation-tool
    type: official-blog
    accessed: 2026-12-27
  - id: s2
    title: "project deploy start"
    publisher: Salesforce Developers (Salesforce CLI Command Reference)
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "Track Changes Between Your Project and Org"
    publisher: Salesforce Developers (Salesforce DX Developer Guide)
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking.html
    type: official-docs
    accessed: 2026-12-27
  - id: s4
    title: "sfdx-git-delta (SGD) README"
    publisher: Sébastien Colladon (GitHub)
    url: https://github.com/scolladon/sfdx-git-delta?ref=pkgstats.com
    type: community
    accessed: 2026-12-27
created: 2026-12-27
---

# Delta Deployments

A delta deployment sends a Salesforce org only the metadata that changed between two points in a Git history, instead
of the whole repository. It is a pattern for **unpackaged** (org-based) development: a CI job compares two commits,
builds a `package.xml` listing the added and changed components, builds a `destructiveChanges.xml` listing the removed
ones, and deploys both with the Salesforce CLI.[^s1][^s4]

## Why teams use it

Deploying the full repository on every change has two problems. As the repository grows, full deployments get slow.
And a full deployment never deletes anything: a component removed from Git stays in the org, because the Metadata API
only removes metadata that a destructive changes manifest names explicitly.[^s1] A delta keeps each deployment small and
turns deletions in Git into explicit deletions in the org.[^s1][^s4]

## How it works

The best-known tool is **sfdx-git-delta (SGD)**, a Salesforce CLI plugin that Salesforce's developer blog introduced in
2021. The blog and the project README both state that SGD is unofficial and not supported by Salesforce.[^s1][^s4] The
current command is `sf sgd source delta`, installed with `sf plugins install sfdx-git-delta`; because the plugin is
unsigned, the CLI asks for confirmation on install.[^s4]

- `--from` (required) and `--to` (default `HEAD`) set the two commits or branches to compare.[^s4]
- The output is `package/package.xml` for additions and changes, and `destructiveChanges/destructiveChanges.xml` (with an empty `package.xml`) for removals.[^s1][^s4]
- `--generate-delta` also copies the changed source files to the output folder, and ignore and include files fine-tune what goes in.[^s4]

The CI job then deploys with `sf project deploy start`, passing the generated manifest with `--manifest` and the
deletions with `--post-destructive-changes` (deleted after the deploy) or `--pre-destructive-changes` (deleted
before it).[^s2][^s4] The `--manifest` flag can't be combined with `--source-dir` or `--metadata`.[^s2]

## Tests and validation

A delta changes which Apex tests make sense to run. `project deploy start` accepts `NoTestRun`, `RunSpecifiedTests`,
`RunLocalTests`, `RunAllTestsInOrg` and the beta `RunRelevantTests`. `RunLocalTests` is the default for production
deployments that include Apex, and `RunSpecifiedTests` needs 75% coverage for each class and trigger in the
deployment.[^s2] Teams often pair a small delta with `RunSpecifiedTests` or `RunRelevantTests`, and use `--dry-run` to
validate the deployment and run tests without saving to the org.[^s2]

## Limits and gotchas

- The repository must be deployable at both commits; otherwise SGD says the resulting delta is unspecified.[^s4]
- The README notes that CI clones need enough history for a merge base, and that some deletions (for example Flows) cannot go through destructive changes.[^s4]
- A delta is computed from Git alone, comparing two commits, so changes made directly in the target org never appear in it.[^s4]
- SGD needs Node.js 22 or later but not a separate `git` binary, since it reads the Git object store itself.[^s4]

## When to use it (and when not)

Delta deployments suit teams promoting org-based metadata through a pipeline of sandboxes and production, where
deployment time and clean deletions matter.[^s1] **Source tracking** is the built-in alternative for development
orgs: when an org supports it, `project deploy start` deploys only the source that changed between the project and the
org, and checks for conflicts. Production orgs don't support source tracking, so it doesn't help for release
deployments, while a Git-based delta works against any target org.[^s2][^s3] The blog frames the technique for
unpackaged deployments; teams on unlocked or managed packages install versioned packages instead.[^s1]

## Connections

Delta deployments are a technique within `kt:continuous-integration-for-salesforce`, built on the `kt:metadata-api`
deploy call and the `kt:package-xml-manifest` and destructive manifests it accepts.[^s1][^s2] They run through the
`kt:salesforce-cli` (`kt:github-actions` is a common runner) and rely on `kt:version-control-for-salesforce` and a
`kt:branching-strategy` to define the commits being compared.[^s4] `kt:source-tracking` and `kt:unlocked-packages` are
alternative ways to deploy only what changed, and `kt:deployment-test-levels` and
`kt:deployment-validation-and-quick-deploy` decide how each delta is tested and released.[^s2][^s3]

## Sources

[^s1]: Salesforce Developers Blog, "Optimizing Unpackaged Deployments Using a Delta Generation Tool". https://developer.salesforce.com/blogs/2021/01/optimizing-unpackaged-deployments-using-a-delta-generation-tool (accessed 2026-12-27)
[^s2]: Salesforce Developers, "project deploy start" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html (accessed 2026-12-27)
[^s3]: Salesforce Developers, "Track Changes Between Your Project and Org" (Salesforce DX Developer Guide). https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking.html (accessed 2026-12-27)
[^s4]: Sébastien Colladon, "sfdx-git-delta (SGD)" README, GitHub. https://github.com/scolladon/sfdx-git-delta?ref=pkgstats.com (accessed 2026-12-27)
