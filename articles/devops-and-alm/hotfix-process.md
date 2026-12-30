---
id: kt:hotfix-process
type: Pattern
title: Hotfix Process
aliases: [Salesforce hotfix process, hotfix workflow, emergency fix process, urgent production fix process, hotfix branch]
domain: devops-and-alm
summary: >-
  A defined fast path for shipping an urgent fix to a Salesforce production org outside the normal release
  cadence: the fix is cut from the code that matches production, tested and validated against production,
  deployed (often with a quick deploy), and then merged and back-promoted into every lower branch and sandbox
  so the next scheduled release doesn't overwrite it.
release: "Winter '27"
status: concept
broader: [kt:release-management, kt:application-lifecycle-management]
related: [kt:branching-strategy, kt:rollback-plan, kt:sandbox-refresh, kt:change-control-board, kt:devops-center]
relations:
  - {predicate: dependsOn, object: kt:deployment-validation-and-quick-deploy}
  - {predicate: dependsOn, object: kt:deployment-test-levels}
  - {predicate: dependsOn, object: kt:back-promotion}
  - {predicate: contrastsWith, object: kt:changes-made-directly-in-production}
sources:
  - id: s1
    title: "Build Your Release Pipeline (DevOps Center Setup)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/devops-center-setup/build-your-release-pipeline
    type: official-learning
    accessed: 2026-12-30
  - id: s2
    title: "project deploy quick (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_quick.html
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Running a Subset of Tests in a Deployment (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-run-specific-tests.html
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Deploy a Recently Validated Component Set Without Tests (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-rest-deploy-recentvalidation.html
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "What is back promotion in Salesforce, and why your DevOps platform needs to do it well"
    publisher: Gearset
    url: https://gearset.com/blog/salesforce-back-promotion/
    type: partner
    accessed: 2026-12-30
  - id: s6
    title: "Choosing the right Git branching strategy for your Salesforce team"
    publisher: Gearset
    url: https://gearset.com/blog/choosing-the-right-git-branching-strategy-for-your-team/
    type: partner
    accessed: 2026-12-30
created: 2026-12-30
---

# Hotfix Process

A **hotfix process** is the agreed fast lane for getting an urgent fix into a Salesforce production org without
waiting for the next scheduled release. It is not a product feature but a team practice built on platform
mechanics: source control branches, sandboxes, deployment validation, Apex test levels and back promotion. Its
goal is to be quick without turning into the anti-pattern of editing production directly in Setup. Urgent fixes
rarely wait for the full pipeline, so a team needs a known route for them, and a fix that exists only in
production gets lost unless it is moved back down the pipeline.[^s5]

## How it works

A normal Salesforce pipeline, such as one built in DevOps Center, runs through stages like Development,
Integration, UAT, Staging and Production, and each stage maps to one environment and one branch, with `main`
representing production.[^s1] A hotfix takes a shorter path through the same structure:

1. **Branch from production code.** In a Gitflow-style model, the hotfix branch is cut from `main` and merged back into it, kept apart from in-flight sprint work; it then has to be synced back into `develop`.[^s6]
2. **Build and test in a sandbox.** Develop the fix in a developer sandbox or scratch org seeded from production code, and test the deployment in a sandbox before production, as Salesforce recommends for any deployment.[^s1][^s3]
3. **Validate against production.** Run `sf project deploy validate`, which runs the Apex tests but deploys nothing yet, and returns a job ID.[^s2]
4. **Quick deploy in the change window.** `sf project deploy quick` deploys the validated job without rerunning tests; the job ID stays usable for 10 days from the start of the validation.[^s2]
5. **Back-promote.** Merge the fix into every long-lived branch and push it down to sandboxes so the next feature release can't overwrite it.[^s5]

## Limits and gotchas

- **Test levels still apply.** In production, a deployment that contains Apex classes or triggers runs tests by default, and a deployment fails if any Apex component it includes is below 75% coverage.[^s3]
- **RunSpecifiedTests is per class.** With `RunSpecifiedTests` you name test classes, not methods, and each deployed class and trigger must reach 75% coverage on its own; overall org coverage doesn't help.[^s3][^s4]
- **Quick deploy windows.** A validation must have succeeded within the last 10 days to be quick-deployed; the CLI's `--use-most-recent` flag only picks up validations from the past 3 days.[^s2][^s4]
- **Quick deploy is for production.** The CLI reference says not to use quick deploy against sandboxes, which don't run tests by default; use `sf project deploy start` there instead.[^s2]
- **Overwritten fixes.** If the fix isn't back-promoted, a developer can redeploy the pre-hotfix version from a stale branch or sandbox and silently undo it.[^s5]
- **Drift side-effects.** Skipping back promotion also leaves sandboxes and branches behind `main`, causing merge conflicts, missing-dependency failures and misleading Apex test results.[^s5]
- **Sandbox refresh is not a substitute.** Refresh intervals (1 day for Developer and Developer Pro, 5 for Partial Copy, 29 for Full) and the loss of uncommitted sandbox work make refreshing a poor way to pick up a hotfix.[^s5]

## When to use it (and when not)

Use the hotfix lane only for defects whose business impact can't wait for the next release; everything else
goes through the full pipeline. Gearset notes that Gitflow's hotfix branch gives a quicker route for burning
production issues, at the cost of more branches and syncing to manage.[^s6] Teams on trunk-based or feature-branch
models, where `main` should always be releasable, can often ship the fix as an ordinary short-lived branch
instead.[^s6] Validating ahead of the change window and then quick-deploying is most useful when a production
deployment's tests take a long time, since the tests run before the window opens.[^s2]

## Connections

The hotfix process is a sub-practice of `kt:release-management` and `kt:application-lifecycle-management`, and
the alternative to `kt:changes-made-directly-in-production`, which it replaces with a tested, tracked
path.[^s5] It is shaped by the team's `kt:branching-strategy`, where the hotfix branch's source and merge-back
targets are defined, and it runs on the stage-and-branch model of `kt:devops-center` pipelines.[^s1][^s6]
Production safety depends on `kt:deployment-validation-and-quick-deploy` and `kt:deployment-test-levels`, and on
a `kt:rollback-plan` in case the fix misbehaves.[^s2][^s3] After deployment, `kt:back-promotion` (rather than
waiting for `kt:sandbox-refresh`) brings lower environments back in line, while a `kt:change-control-board` is a natural
place to agree which defects qualify for the hotfix lane, since urgent fixes skip the usual pipeline.[^s5]

## Sources

[^s1]: Trailhead, "Build Your Release Pipeline (DevOps Center Setup)". https://trailhead.salesforce.com/content/learn/modules/devops-center-setup/build-your-release-pipeline (accessed 2026-12-30)
[^s2]: Salesforce Developers, "project deploy quick (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_quick.html (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Running a Subset of Tests in a Deployment". https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-run-specific-tests.html (accessed 2026-12-30)
[^s4]: Salesforce Developers, "Deploy a Recently Validated Component Set Without Tests". https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-rest-deploy-recentvalidation.html (accessed 2026-12-30)
[^s5]: Gearset, "What is back promotion in Salesforce, and why your DevOps platform needs to do it well". https://gearset.com/blog/salesforce-back-promotion/ (accessed 2026-12-30)
[^s6]: Gearset, "Choosing the right Git branching strategy for your Salesforce team". https://gearset.com/blog/choosing-the-right-git-branching-strategy-for-your-team/ (accessed 2026-12-30)
