---
id: kt:gitflow
type: Pattern
title: Gitflow
aliases: [git-flow, Git Flow, Gitflow branching model, Gitflow workflow, Driessen branching model]
domain: devops-and-alm
summary: >-
  A multi-branch Git model with two permanent branches (main for production, develop for integration) plus
  short-lived feature, release and hotfix branches. On Salesforce it maps develop to an integration sandbox and a
  release branch to test and staging orgs, which suits batched, scheduled releases but not continuous delivery.
release: "Winter '27"
status: concept
broader: [kt:branching-strategy, kt:application-lifecycle-management]
related: [kt:hotfix-process, kt:release-management, kt:version-control-for-salesforce, kt:semantic-versioning, kt:back-promotion, kt:metadata-merge-conflicts]
relations:
  - {predicate: alternativeTo, object: kt:trunk-based-development}
  - {predicate: alternativeTo, object: kt:branch-per-environment-model}
  - {predicate: contrastsWith, object: kt:long-lived-feature-branches}
sources:
  - id: s1
    title: "A successful Git branching model"
    publisher: nvie.com (Vincent Driessen)
    url: https://nvie.com/posts/a-successful-git-branching-model
    type: community
    accessed: 2026-12-31
  - id: s2
    title: "Branches in a Gitflow strategy (Choosing a Git branching approach)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/branches-in-a-gitflow-strategy.html
    type: partner
    accessed: 2026-12-31
  - id: s3
    title: "Advantages and disadvantages of the Gitflow strategy (Choosing a Git branching approach)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/advantages-and-disadvantages-of-the-gitflow-strategy.html
    type: partner
    accessed: 2026-12-31
  - id: s4
    title: "CumulusCI Flow (CumulusCI documentation)"
    publisher: Salesforce.org
    url: https://cumulusci.readthedocs.io/en/stable/cumulusci-flow.html
    type: official-docs
    accessed: 2026-12-31
  - id: s5
    title: "Collaborative Teamwork with GitHub Branching (Work with Teams in GitHub, Git and GitHub Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/work-with-teams-in-git-hub
    type: official-learning
    accessed: 2026-12-31
  - id: s6
    title: "The Gitflow branching strategy in Pipelines"
    publisher: Gearset Help Center
    url: https://docs.gearset.com/en/articles/14151578-the-gitflow-branching-strategy-in-pipelines
    type: partner
    accessed: 2026-12-31
created: 2026-12-31
---

# Gitflow

**Gitflow** is a Git branching model that Vincent Driessen published in January 2010, after using it for about a year. It keeps two branches that live forever: `master` (now usually `main`), which always holds production-ready code and gets a tag for each release, and `develop`, the integration branch for the next release.[^s1] Short-lived supporting branches sit around them for features, releases and hotfixes.[^s1] It is one of the named options within a Salesforce team's branching strategy, next to trunk-based development and the branch-per-environment model.[^s2][^s5]

## How it works

Driessen's original rules set where each supporting branch starts and ends:[^s1]

- **Feature** branches start from `develop` and merge back into it. They can have any name except the reserved ones.[^s1]
- **Release** branches (`release-*`) start from `develop` once the planned features are in. They take only final fixes and version metadata, then merge into both `master` and `develop`.[^s1]
- **Hotfix** branches (`hotfix-*`) start from `master` for an urgent production fix and merge back into `master` and `develop`. If a release branch is open, the fix goes there instead of `develop`.[^s1]

He also advised merging with `--no-ff`, so that each feature stays visible as a group of commits and can be reverted in one step.[^s1]

AWS's prescriptive guidance gives a pipeline-oriented version. A merge into `develop` needs a passing build and two approvals and deploys to the development environment. A `release/v{major}.{minor}` branch is built once and promoted through test, staging and production behind manual approval gates. A `bugfix` branch fixes unreleased issues on the release branch, and `main` receives the release after the production deployment succeeds.[^s2]

## Applying it on Salesforce

On Salesforce the branches map to orgs. Gearset's Pipelines documentation, for example, ties `develop` to one integration environment and the release branch to one or more release and testing sandboxes, which the release must reach in order before production. `main` maps to production, and no long-lived environment branch is kept for the release stage.[^s6] A hotfix is branched from `main` after a production deployment, then carried back into `develop` and any open release branch. A bug fix on the release branch is also carried back to `develop`.[^s6] That back-merging is the price of keeping a second permanent branch, and AWS lists the number of branches to keep in line as a core cost of the model.[^s3]

Salesforce's own guidance leans toward simpler models. Trailhead's Git and GitHub module says complex branching workflows are often overcomplicated. It recommends short-lived, single-purpose branches and the simpler GitHub flow.[^s5] CumulusCI Flow, Salesforce.org's workflow for package projects, began by looking at git-flow and chose a single permanent `main` branch instead.[^s4] Its reasons: the team only ships new releases and never patches old ones; git-flow needs tooling that Git and GitHub don't provide natively; and auto-merging `main` into feature branches already gives the integration a `develop` branch would.[^s4]

## Trade-offs and gotchas

- **Fits** larger, distributed teams with strict release and compliance needs, a regular release cadence and several production versions to support at once.[^s3]
- **Poor fit for continuous delivery.** AWS calls the rigid release-branch workflow ill-suited to continuous deployment.[^s3] In a 2020 note Driessen himself pointed continuously delivered web apps to GitHub flow.[^s1]
- **Overhead.** The model is complex and needs strict discipline. It creates many branches to keep in line, and slow releases let features and technical debt build up.[^s3]
- **Tooling limits.** Gearset's Pipelines currently allow only one open release branch. Merging a bug fix into it marks the release undeployed in every release environment, so it has to be redeployed to each.[^s6]

## Connections

Gitflow is one choice within a **branching strategy** and a practice of **application lifecycle management**.[^s2][^s5] It is an **alternative to** **trunk-based development**, which keeps one permanent branch, and to the **branch-per-environment model**, which keeps a branch per org rather than a release branch.[^s4][^s6] It **contrasts with** **long-lived feature branches**: its feature branches are meant to be short, and only `main` and `develop` live on.[^s1] Its back-merges of hotfixes and release fixes into `develop` are a form of **back-promotion**, and every extra branch to keep in line is another place for **metadata merge conflicts**.[^s3][^s6] It supports **release management** on a fixed schedule, with release branches named by **semantic versioning**.[^s2][^s3] Its hotfix branch is one route for the **hotfix process**, and the whole model rests on **version control for Salesforce**.[^s1][^s6]

## Sources

[^s1]: Vincent Driessen, "A successful Git branching model". https://nvie.com/posts/a-successful-git-branching-model (accessed 2026-12-31)
[^s2]: Amazon Web Services, "Branches in a Gitflow strategy". https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/branches-in-a-gitflow-strategy.html (accessed 2026-12-31)
[^s3]: Amazon Web Services, "Advantages and disadvantages of the Gitflow strategy". https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/advantages-and-disadvantages-of-the-gitflow-strategy.html (accessed 2026-12-31)
[^s4]: Salesforce.org, "CumulusCI Flow". https://cumulusci.readthedocs.io/en/stable/cumulusci-flow.html (accessed 2026-12-31)
[^s5]: Trailhead, "Collaborative Teamwork with GitHub Branching". https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/work-with-teams-in-git-hub (accessed 2026-12-31)
[^s6]: Gearset, "The Gitflow branching strategy in Pipelines". https://docs.gearset.com/en/articles/14151578-the-gitflow-branching-strategy-in-pipelines (accessed 2026-12-31)
