---
id: kt:deployment-test-levels
type: Feature
title: Deployment Test Levels
aliases: [test levels, testLevel, TestLevel deploy option, Apex test level for deployments, NoTestRun, RunLocalTests, RunSpecifiedTests, RunAllTestsInOrg, --test-level]
domain: devops-and-alm
summary: >-
  The Metadata API deploy option that decides which Apex tests run during a deployment: NoTestRun, RunSpecifiedTests,
  RunLocalTests, RunAllTestsInOrg or the beta RunRelevantTests, each with its own defaults and code coverage rules.
release: "Winter '27"
status: current
exam_checked: 2027-01-01
broader: [kt:metadata-api, kt:apex-testing]
related: [kt:deployment-validation-and-quick-deploy, kt:continuous-integration-for-salesforce, kt:testing-strategy, kt:apex-test-suites]
relations:
  - {predicate: hasPart, object: kt:runrelevanttests-test-level}
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: consumedBy, object: kt:continuous-integration-for-salesforce}
  - {predicate: dependsOn, object: kt:apex-testing}
  - {predicate: coveredBy, object: kt:development-lifecycle-and-deployment-architect-certification}
sources:
  - id: s1
    title: "Running Tests in a Deployment"
    publisher: Salesforce Developers (Metadata API Developer Guide)
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-running-tests.html
    type: official-docs
    accessed: 2026-12-27
  - id: s2
    title: "Running a Subset of Tests in a Deployment"
    publisher: Salesforce Developers (Metadata API Developer Guide)
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-run-specific-tests.html
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "Run the Same Tests in Sandbox and Production Deployments"
    publisher: Salesforce Developers (Metadata API Developer Guide)
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_deploy_run_local_tests.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s4
    title: "project deploy start"
    publisher: Salesforce Developers (Salesforce CLI Command Reference)
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "Testing and Code Coverage"
    publisher: Salesforce Developers (Apex Developer Guide, Winter '27)
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_code_coverage_intro.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s6
    title: "Run Relevant Apex Tests in a Deployment (Beta)"
    publisher: Salesforce Developers (Metadata API Developer Guide)
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-run-relevant-tests.html
    type: official-docs
    accessed: 2026-12-27
created: 2026-12-27
---

# Deployment Test Levels

A **test level** is the deploy option that tells Salesforce which Apex unit tests to run while a Metadata API deployment is applied. It is set as `testLevel` on `DeployOptions` (or in a REST deploy request) and surfaces in the Salesforce CLI as the `--test-level` (`-l`) flag of `sf project deploy start`.[^s2][^s4] The choice decides how long a deployment takes, which code coverage rule applies, and whether a sandbox rehearsal really predicts what production will do.[^s1][^s3]

## The five levels

The CLI accepts five values.[^s4]

- **`NoTestRun`**: runs no tests. It is allowed only in development environments such as sandboxes, Developer Edition and trial orgs, where it is also the default.[^s4]
- **`RunSpecifiedTests`**: runs only the test classes you name, with `--tests` in the CLI or a list of class names on `DeployOptions`.[^s2][^s4]
- **`RunLocalTests`**: runs every test in the org except tests from installed managed and unlocked packages.[^s4]
- **`RunAllTestsInOrg`**: runs all tests, including those that come from managed packages.[^s4]
- **`RunRelevantTests`** (beta): Salesforce analyzes the deployment payload and its dependencies and runs only the tests it judges relevant.[^s6]

## Defaults when no level is set

If you omit the level, the default depends on what is in the package and on the target org.[^s4] In production, from API version 34.0, tests run only when the package contains Apex classes or triggers; managed package tests are skipped, and a package with no Apex runs no tests at all.[^s1] In API 33.0 and earlier, a much longer list of component types (custom fields, objects, flows, profiles, permission sets and others) triggered a run of all local tests.[^s1] In a sandbox or Developer Edition org, no tests run unless you set a level.[^s3]

## Coverage rules differ by level

Deploying Apex to production requires that at least 75% of Apex code is covered by unit tests and that every test passes.[^s5] Test classes themselves do not count toward coverage, and lines such as a lone `System.debug()` or brace are excluded from the calculation.[^s5]

`RunSpecifiedTests` and `RunRelevantTests` add a stricter rule: each class and trigger in the deployment must reach 75% coverage on its own, not as an org-wide average.[^s4][^s6] A deployment can therefore fail even when the org's overall coverage is above 75%, because one component falls short.[^s2] With `RunSpecifiedTests` you can name only test classes, not individual test methods, and a failing named test fails the whole deployment.[^s2]

## Rehearsing production in a sandbox

Before API 34.0, turning on tests in a sandbox deployment meant managed package tests also ran, so sandbox runs did not match production.[^s3] Since then, `RunLocalTests` can be used for both sandbox and production deployments and is enforced whatever the package contains, so the rehearsal runs the same tests the release will.[^s3] Salesforce recommends running all local tests in a sandbox before deploying to production.[^s1]

## Choosing a level

- **Routine sandbox and scratch-org deploys:** the default there is `NoTestRun`, which keeps iterative deploys fast because no tests run.[^s4]
- **Production releases and their rehearsals:** use `RunLocalTests` for a predictable, complete run that ignores package tests the team cannot fix.[^s3][^s4]
- **Small, well-understood changes:** use `RunSpecifiedTests` with a minimal set of test classes, accepting the per-component coverage bar.[^s2]
- **Large orgs where full runs are slow:** consider the beta `RunRelevantTests`, which steers selection with `@IsTest(critical=true)` and `@IsTest(testFor=...)` annotations.[^s6]
- **`RunAllTestsInOrg`:** reserve it for cases where managed package behaviour must be proven too, since it adds tests outside your code.[^s4]

## Connections

Test levels are **part of** the **Metadata API** deploy options and sit under **Apex testing**, because they decide which unit tests run and which coverage rule applies.[^s1][^s5] They are usually **configured via** the **Salesforce CLI** `--test-level` flag and consumed by **continuous integration** pipelines, where deployment time matters most.[^s4] The beta **RunRelevantTests** level is one of its parts, with its own article.[^s6] They are **related** to **deployment validation and quick deploy**, the other main lever for shortening production releases, which works alongside a well-chosen test level rather than replacing it. Picking a level per environment is a concrete piece of a team's **testing strategy**, and **Apex test suites** are a related way to group the test classes a team runs together, such as the minimal set `RunSpecifiedTests` calls for.[^s2]

## Sources
[^s1]: Salesforce Developers, "Running Tests in a Deployment" (Metadata API Developer Guide). https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-running-tests.html (accessed 2026-12-27)
[^s2]: Salesforce Developers, "Running a Subset of Tests in a Deployment" (Metadata API Developer Guide). https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-run-specific-tests.html (accessed 2026-12-27)
[^s3]: Salesforce Developers, "Run the Same Tests in Sandbox and Production Deployments" (Metadata API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_deploy_run_local_tests.htm (accessed 2026-12-27)
[^s4]: Salesforce Developers, "project deploy start" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html (accessed 2026-12-27)
[^s5]: Salesforce Developers, "Testing and Code Coverage" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_code_coverage_intro.htm (accessed 2026-12-27)
[^s6]: Salesforce Developers, "Run Relevant Apex Tests in a Deployment (Beta)" (Metadata API Developer Guide). https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-run-relevant-tests.html (accessed 2026-12-27)
