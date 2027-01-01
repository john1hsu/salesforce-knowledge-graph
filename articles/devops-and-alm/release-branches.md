---
id: kt:release-branches
type: Pattern
title: Release Branches
aliases: [release branch, release/ branch, cutting a release branch, branch for release]
domain: devops-and-alm
summary: >-
  A Git branch that collects the changes for one planned release so they can be stabilized, validated and promoted
  through test orgs to production while other work continues elsewhere. It is used in Gitflow, in CumulusCI Flow for
  large package releases and in tools such as Gearset Pipelines, and it is not needed when teams release many times a day.
release: "Winter '27"
status: concept
broader: [kt:branching-strategy, kt:release-management]
related: [kt:hotfix-process, kt:semantic-versioning, kt:back-promotion, kt:metadata-merge-conflicts, kt:deployment-validation-and-quick-deploy]
relations:
  - {predicate: partOf, object: kt:gitflow}
  - {predicate: contrastsWith, object: kt:trunk-based-development}
  - {predicate: dependsOn, object: kt:version-control-for-salesforce}
sources:
  - id: s1
    title: "CumulusCI Flow (CumulusCI documentation)"
    publisher: Salesforce.org
    url: https://cumulusci.readthedocs.io/en/stable/cumulusci-flow.html
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "Capabilities: Trunk-based development"
    publisher: DORA
    url: https://dora.dev/capabilities/trunk-based-development/
    type: academic
    accessed: 2027-01-01
  - id: s3
    title: "Branches in a Gitflow strategy (Choosing a Git branching approach)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/branches-in-a-gitflow-strategy.html
    type: partner
    accessed: 2027-01-01
  - id: s4
    title: "Releases in the Pipelines (expanded branching model)"
    publisher: Gearset
    url: https://docs.gearset.com/en/articles/6963012-releases-in-pipelines
    type: partner
    accessed: 2027-01-01
created: 2027-01-01
---

# Release Branches

A **release branch** is a Git branch that holds the set of changes chosen for one planned release. The team cuts it when it decides which features will ship, then tests, fixes and promotes that branch toward production while new work carries on in other branches.[^s3] DORA describes release branches as snapshots of the code when it is ready to be released.[^s2] On Salesforce the branch is what gets deployed, in turn, to test, staging and production orgs, or what a packaging org builds a package version from.[^s1][^s4]

## How it works

The common shape comes from Gitflow. AWS's prescriptive guidance names release branches `release/v{major}.{minor}` and raises the version number with each new release. The branch is built once and promoted through several environments, with manual approval at each gate. Any change to it goes through a merge request.[^s3] Bugs found during testing are fixed in short `bugfix` branches cut from the release branch, and urgent production fixes come from `main` in a `hotfix` branch that is merged into the open release branch.[^s3] After the production deployment, the release branch is merged into both `develop` and `main`, and in AWS's model it is short-term rather than permanent.[^s3]

Salesforce.org's CumulusCI Flow uses a different model. Its only permanent branch is `main`, but teams that ship large releases a few times a year can keep long-lived release branches cut from `main`. Every feature branch for that release targets the release branch, which is merged into `main` when the release happens.[^s1] CumulusCI treats a release branch as a feature branch named with a number, such as `feature/001`, and child branches use a double underscore, such as `feature/001__feature1`.[^s1] An optional setting, `update_future_releases: True` on the `github_automerge_feature` task, carries commits from one release branch into later ones (for example `feature/002` into `feature/003`), but never backward.[^s1] CumulusCI tags builds as `beta/...` and `release/...`, and because a first-generation managed package version can't be re-cut, it treats Git tags as the reliable record of what shipped.[^s1]

Gearset Pipelines shows how a DevOps tool automates the pattern for org-based teams. A user picks open feature pull requests and creates a release. Gearset cuts the branch from the pipeline's base branch, usually `main`, merges the features in, and opens one pull request against the final environment.[^s4] Promotion merges the release branch into `main`, which triggers the delta deployment to production. That deployment can use quick deploy if the org hasn't changed since validation, but this isn't guaranteed.[^s4] Gearset also tags each release with its name.[^s4]

## Trade-offs and gotchas

- **Long life means big merges.** DORA links long-lived branches to larger merges, code freezes and stabilization phases, and recommends three or fewer active branches.[^s2]
- **Not needed for frequent releases.** DORA notes that teams releasing several times a day need no release branches; fixes are merged back to trunk quickly or cherry-picked into a release.[^s2]
- **Back-merging is required.** Fixes made on the release branch must reach `develop` or `main`, or the next release loses them.[^s3]
- **Future-release drift.** CumulusCI warns that long-lived release branches build up large diffs, so problems after a major release are expected.[^s1]
- **Tool rules differ.** In Gearset, commits added later to a feature branch don't sync into an existing release. The user must recreate the release, or handle it through a sync pull request after promotion.[^s4]

## Connections

Release branches are one element of a **branching strategy** and a tool of **release management**.[^s3] They are **part of** **Gitflow**, and they **contrast with** **trunk-based development**, which avoids them when releases are frequent.[^s2][^s3] Like all branching patterns they **depend on** **version control for Salesforce**.[^s1] The `hotfix` branch merged into an open release branch connects them to the **hotfix process**, and carrying release fixes back to `develop` is a form of **back-promotion**.[^s3] Version numbers in branch names and tags follow **semantic versioning**.[^s1][^s3] Each long-lived branch adds more chances for **metadata merge conflicts**, and a validated release can reach production through **deployment validation and quick deploy**.[^s2][^s4]

## Sources

[^s1]: Salesforce.org, "CumulusCI Flow (CumulusCI documentation)". https://cumulusci.readthedocs.io/en/stable/cumulusci-flow.html (accessed 2027-01-01)
[^s2]: DORA, "Capabilities: Trunk-based development". https://dora.dev/capabilities/trunk-based-development/ (accessed 2027-01-01)
[^s3]: Amazon Web Services, "Branches in a Gitflow strategy". https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/branches-in-a-gitflow-strategy.html (accessed 2027-01-01)
[^s4]: Gearset, "Releases in the Pipelines (expanded branching model)". https://docs.gearset.com/en/articles/6963012-releases-in-pipelines (accessed 2027-01-01)
