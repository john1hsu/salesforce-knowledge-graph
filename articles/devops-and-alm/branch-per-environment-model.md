---
id: kt:branch-per-environment-model
type: Pattern
title: Branch-per-Environment Model
aliases: [environment branches, environment branching model, expanded branching model, stage branches, branch per sandbox]
domain: devops-and-alm
summary: >-
  A Git branching pattern in which each pipeline stage keeps its own long-lived branch that is tied to one Salesforce
  org, such as int for an integration sandbox, uat for a Full Copy sandbox and main for production, so a change is
  promoted by merging it from one stage branch into the next and deploying that branch to the stage's org.
release: "Winter '27"
status: concept
broader: [kt:branching-strategy]
related: [kt:environment-strategy, kt:back-promotion, kt:metadata-merge-conflicts, kt:org-drift-detection, kt:pipeline-quality-gates, kt:long-lived-feature-branches]
relations:
  - {predicate: configuredVia, object: kt:devops-center}
  - {predicate: dependsOn, object: kt:sandbox-types}
  - {predicate: alternativeTo, object: kt:trunk-based-development}
  - {predicate: alternativeTo, object: kt:gitflow}
sources:
  - id: s1
    title: "Build and Activate a Lifecycle Center Release Pipeline (Lifecycle Center Setup)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/devops-center-setup/build-your-release-pipeline
    type: official-learning
    accessed: 2026-12-31
  - id: s2
    title: "devops stage branch add (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_devops_stage_branch_add.html
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "project deploy pipeline start (Beta) (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_pipeline_start.html
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "Choosing the right Git branching strategy for your Salesforce team"
    publisher: Gearset
    url: https://gearset.com/blog/choosing-the-right-git-branching-strategy-for-your-team/
    type: partner
    accessed: 2026-12-31
  - id: s5
    title: "Salesforce Branching Strategies: The Five Models and How to Choose"
    publisher: Flosum
    url: https://www.flosum.com/blog/salesforce-branching-strategies
    type: partner
    accessed: 2026-12-31
  - id: s6
    title: "How to avoid and resolve merge conflicts in your Salesforce CI/CD pipeline"
    publisher: Gearset
    url: https://gearset.com/blog/how-to-resolve-salesforce-merge-conflicts/
    type: partner
    accessed: 2026-12-31
created: 2026-12-31
---

# Branch-per-Environment Model

The **branch-per-environment model** (also called environment branches, stage branches or the expanded branching model) gives every shared Salesforce org in the release path its own permanent Git branch. Work starts on short feature branches, but the integration sandbox, the UAT sandbox and production each have a branch whose contents are meant to match what is deployed there. A change moves toward production by being merged from one environment branch into the next and then deployed to that environment's org.[^s4][^s5]

## How it works on Salesforce

Salesforce's own release tool is built around this shape. In a Lifecycle Center (formerly DevOps Center) pipeline, each stage represents one environment and one branch, and the default stages are Development, Integration, UAT, Staging and Production.[^s1] The Trailhead walkthrough pairs a Partial Copy sandbox with an `int` branch, a Full Copy sandbox with `uat`, and production with `main`, which the tool creates by default.[^s1] Branches are created from right to left, so `uat` is cut from `main` and `int` from `uat`; a pipeline can't be activated until every stage has both an environment and a branch.[^s1] The development stage is the exception: it gets no stage branch, and a feature branch named after the work item is created when that item moves to In Progress.[^s1]

The same wiring can be scripted. The `sf devops stage branch add` command links a repository branch to a stage, and its `--create-vcs-branch` flag creates the branch in the remote repository if it doesn't exist yet.[^s2] Each stage supports only one branch, so adding a branch replaces the one already linked.[^s2] For deployment, the beta `sf project deploy pipeline start` command deploys a stage branch to that stage's org, but only after the changes have already been merged into the branch in source control.[^s3] By default it deploys only the changes in the branch; `--deploy-all` sends all of its metadata, and a bundle version is required when deploying to the first stage after the bundling stage.[^s3]

## Strengths and trade-offs

Partner comparisons list both sides of the model:[^s4][^s5]

- **Alignment.** One branch per sandbox makes it easy to see what is in each org and to put a quality gate in front of each stage.[^s4]
- **Selective promotion.** Work items can move forward one at a time, and each request is reviewed on its own, which suits asynchronous releases.[^s4]
- **More branches to run.** Every extra long-lived branch adds merges and gates, so throughput can drop depending on how heavy the gates are.[^s4]
- **Coupled work is awkward.** Building on another in-flight item tends to drag that item forward early or tie the two together.[^s4]

Long-lived branches also raise merge-conflict risk. Partner guidance cites DORA research that long-lived branches see more conflicts, and recommends merging early and often.[^s5][^s6] Orgs and their branches drift apart when hotfixes are made directly in production or projects are abandoned; regular back-promotion from production to lower environments is the suggested remedy.[^s6]

## When to use it

The model fits teams that promote through a fixed set of sandboxes with formal sign-off at each stage, such as integration testing, UAT and staging, and that want a clear, auditable promotion path.[^s4][^s5] Because Lifecycle Center pipelines are laid out this way, teams that adopt Salesforce's own release tool get the model without custom tooling.[^s1] Teams whose features depend on each other, or who need stages to stay tightly in step, are pointed toward Gitflow instead, and teams chasing speed with few gates usually prefer short-lived feature branches merged straight to `main`.[^s4]

## Connections

This is one concrete model within the broader branching strategy, and in practice it is configured through DevOps Center pipelines, whose stages are branch-and-org pairs.[^s1] It depends on the sandbox types assigned to each stage and so mirrors the environment strategy.[^s1] It is the main alternative to trunk-based development and to Gitflow.[^s4][^s5] Its long-lived branches make metadata merge conflicts and long-lived-branch problems more likely, while back-promotion and drift detection keep environment branches in line with their orgs.[^s6] Each stage branch is a natural place for a pipeline quality gate.[^s4]

## Sources
[^s1]: Trailhead, "Build and Activate a Lifecycle Center Release Pipeline (Lifecycle Center Setup)". https://trailhead.salesforce.com/content/learn/modules/devops-center-setup/build-your-release-pipeline (accessed 2026-12-31)
[^s2]: Salesforce Developers, "devops stage branch add (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_devops_stage_branch_add.html (accessed 2026-12-31)
[^s3]: Salesforce Developers, "project deploy pipeline start (Beta) (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_pipeline_start.html (accessed 2026-12-31)
[^s4]: Gearset, "Choosing the right Git branching strategy for your Salesforce team" (2024-07-26). https://gearset.com/blog/choosing-the-right-git-branching-strategy-for-your-team/ (accessed 2026-12-31)
[^s5]: Flosum, "Salesforce Branching Strategies: The Five Models and How to Choose" (2025-09-30). https://www.flosum.com/blog/salesforce-branching-strategies (accessed 2026-12-31)
[^s6]: Gearset, "How to avoid and resolve merge conflicts in your Salesforce CI/CD pipeline" (2024-06-28). https://gearset.com/blog/how-to-resolve-salesforce-merge-conflicts/ (accessed 2026-12-31)
