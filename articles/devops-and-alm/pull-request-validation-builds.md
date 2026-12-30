---
id: kt:pull-request-validation-builds
type: Pattern
title: Pull Request Validation Builds
aliases: [PR validation builds, pull request validation, PR checks, pull request CI build, validate-on-PR]
domain: devops-and-alm
summary: >-
  A CI pattern in which every pull request automatically triggers a build that lints, tests and check-only deploys the
  proposed Salesforce change to a scratch org, sandbox or production before the branch can be merged.
release: "Winter '27"
status: concept
broader: [kt:continuous-integration-for-salesforce, kt:application-lifecycle-management]
related: [kt:peer-code-review, kt:pipeline-quality-gates, kt:branching-strategy, kt:delta-deployments, kt:deployment-test-levels]
relations:
  - {predicate: dependsOn, object: kt:deployment-validation-and-quick-deploy}
  - {predicate: dependsOn, object: kt:salesforce-cli}
  - {predicate: integratesWith, object: kt:github-actions}
  - {predicate: integratesWith, object: kt:scratch-orgs}
  - {predicate: integratesWith, object: kt:lwc-jest-testing}
  - {predicate: dependsOn, object: kt:jwt-bearer-flow}
sources:
  - id: s1
    title: "project deploy validate (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_validate.html
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "project deploy pipeline validate (Beta) (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_pipeline_validate.html
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Set Up Continuous Integration for Your Salesforce Projects"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/01/set-up-continuous-integration-for-your-salesforce-projects.html
    type: official-blog
    accessed: 2026-12-30
  - id: s4
    title: "Effective Strategies for Testing and Continuous Delivery (Package Development Model)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sfdx_dev_model/sfdx_dev_model_release
    type: official-learning
    accessed: 2026-12-30
created: 2026-12-30
---

# Pull Request Validation Builds

A **pull request validation build** is an automated CI job that runs whenever a developer opens or updates a pull request, and reports a pass or fail result on that pull request before anyone merges it. On Salesforce the build usually lints and unit-tests front-end code, runs static analysis, and then proves the metadata actually deploys and its Apex tests pass in a real org, either a fresh scratch org or a check-only deployment to a sandbox or production. The Salesforce Developers blog frames the goal of such a workflow as confirming that a new pull request will not introduce regressions.[^s3] Trailhead describes continuous integration more broadly as automating consistent test runs against every set of changes merged into the application, and notes that scratch orgs fit easily into that process.[^s4]

## How a typical build is structured

Salesforce's reference CI workflow splits the build into at least two jobs.[^s3]

- **Front-end job:** installs dependencies, then verifies formatting, runs the linter and runs LWC Jest unit tests with coverage, failing fast on the cheapest checks.[^s3]
- **Org job:** optionally runs a PMD scan of Apex, installs the CLI, authorizes a Dev Hub, creates a scratch org, pushes source, assigns permission sets, loads sample data and runs Apex tests with coverage.[^s3]
- **Cleanup:** a final step that always runs deletes the scratch org, so failed builds do not leak org allocations.[^s3]

For headless authorization the blog calls the JWT bearer flow with a self-signed certificate the most secure option, with a stored SFDX auth URL as the alternative.[^s3] It also recommends running cheap checks locally before commit (for example with Husky and lint-staged) so the pull request build fails less often.[^s3]

## Check-only deployments against a real target

A scratch-org build proves the change works in isolation; teams that deploy org-based also validate against the org the change is headed to. `sf project deploy validate` performs a deployment without committing it: Apex tests must run, and the command returns a job ID instead of deploying.[^s1] Its test level defaults to `RunLocalTests`; the other options are `RunAllTestsInOrg`, `RunSpecifiedTests` and `RunRelevantTests` (beta).[^s1] With `RunSpecifiedTests`, each class and trigger in the package needs at least 75% coverage, computed individually.[^s1] Useful CI flags include `--async`, `--wait` (33 minutes by default), `--junit` and `--coverage-formatters` (for example cobertura or lcovonly) so the CI server can publish results.[^s1]

The reference page says this command is meant for production orgs; for a sandbox target it recommends `sf project deploy start --dry-run --test-level RunLocalTests`, because sandboxes do not run tests by default.[^s1] A successful validation's job ID stays valid for 10 days and can be passed to `sf project deploy quick`, which deploys without re-running the tests.[^s1] That lets a pipeline validate on the pull request and quick-deploy after merge, as long as nothing else has changed in between.

Teams on DevOps Center can use the beta `sf project deploy pipeline validate` command, which performs a validate-only deployment from a branch to a pipeline stage's org. It requires the branch name, DevOps Center project name and DevOps Center username, and defaults to `NoTestRun` for development environments and `RunLocalTests` for production deployments that include Apex.[^s2]

## Gotchas

- **Validate the right scope.** The validate command takes `--source-dir`, `--metadata` or `--manifest`, and the manifest cannot be combined with the other two, so delta builds usually generate a manifest.[^s1]
- **Destructive changes need care.** `--ignore-warnings` helps when destructive changes reference components missing from the target org, but it also hides other warnings.[^s1]
- **Validation is not source tracking.** The command does not support source tracking, and a quick deploy overwrites matching metadata in the org.[^s1]
- **Packages validate differently.** In the package development model, release testing means building package versions and installing them in each test environment rather than deploying source.[^s4]

## Connections

Pull request validation builds are a core practice of **continuous integration for Salesforce** and part of **application lifecycle management**.[^s4] They **depend on deployment validation and quick deploy** and on the **Salesforce CLI**, which supplies the validate and quick commands.[^s1] They usually run in **GitHub Actions** or a similar CI server, spin up **scratch orgs**, run **LWC Jest tests**, and authenticate with the **JWT bearer flow**.[^s3] Automated gates in the build are where **pipeline quality gates** are enforced, complementing human **peer code review** on the same pull request; **deployment test levels** decide which Apex tests run, **delta deployments** narrow what gets validated, and the **branching strategy** decides which branches receive pull requests.[^s1][^s2]

## Sources

[^s1]: Salesforce Developers, "project deploy validate" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_validate.html (accessed 2026-12-30)
[^s2]: Salesforce Developers, "project deploy pipeline validate (Beta)" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_pipeline_validate.html (accessed 2026-12-30)
[^s3]: Salesforce Developers Blog, "Set Up Continuous Integration for Your Salesforce Projects" (January 2022). https://developer.salesforce.com/blogs/2022/01/set-up-continuous-integration-for-your-salesforce-projects.html (accessed 2026-12-30)
[^s4]: Trailhead, "Effective Strategies for Testing and Continuous Delivery". https://trailhead.salesforce.com/content/learn/modules/sfdx_dev_model/sfdx_dev_model_release (accessed 2026-12-30)
