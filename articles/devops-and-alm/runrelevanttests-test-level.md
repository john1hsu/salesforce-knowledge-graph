---
id: kt:runrelevanttests-test-level
type: Feature
title: RunRelevantTests Test Level
aliases: [RunRelevantTests, Run Relevant Tests, run relevant Apex tests, TestLevel.RunRelevantTests, RunRelevantTests deployment]
domain: devops-and-alm
summary: >-
  A beta deployment test level, introduced in Spring '26, that has Salesforce analyze a deployment's payload and its
  dependencies and run only the Apex tests relevant to it, with @IsTest critical and testFor annotations to force tests in.
release: "Winter '27"
status: beta
broader: [kt:apex-testing, kt:metadata-api]
related: [kt:deployment-validation-and-quick-deploy, kt:continuous-integration-for-salesforce, kt:testing-strategy, kt:deployment-test-levels]
relations:
  - {predicate: alternativeTo, object: kt:deployment-validation-and-quick-deploy}
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: consumedBy, object: kt:continuous-integration-for-salesforce}
  - {predicate: dependsOn, object: kt:apex-stub-api}
  - {predicate: coveredBy, object: kt:development-lifecycle-and-deployment-architect-certification}
sources:
  - id: s1
    title: "Run Relevant Apex Tests in a Deployment (Beta)"
    publisher: Salesforce Developers (Metadata API Developer Guide)
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-run-relevant-tests.html
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "IsTest Annotation"
    publisher: Salesforce Developers (Apex Developer Guide)
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_classes_annotation_isTest.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Tame the Deployment Tax: Faster, Smarter Test Runs"
    publisher: Salesforce (Avrom Roy-Faderman, 2026-06-08)
    url: https://www.salesforce.com/blog/faster-deployment-test-runs/
    type: official-blog
    accessed: 2026-12-04
  - id: s4
    title: "project deploy start"
    publisher: Salesforce Developers (Salesforce CLI Command Reference)
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Running a Subset of Tests in a Deployment (Using the Ant Migration Tool)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.daas.meta/daas/forcemigrationtool_deploy_run_specific_tests.htm
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
exam_checked: 2026-12-25
---

# RunRelevantTests Test Level

`RunRelevantTests` is a test level for Metadata API deployments in which Salesforce inspects the deployment payload and its dependencies and runs only the Apex tests it judges relevant to those changes.[^s1] Salesforce's engineering blog dates its introduction to Spring '26.[^s3] As of Winter '27 it is still a beta service under Salesforce's Beta Services Terms, as are the two `@IsTest` parameters that steer it.[^s1][^s2]

## How it works

Every production deployment that contains Apex has to run tests, and the classic choices force a trade-off. `RunLocalTests` runs every test in the org except those from installed managed and unlocked packages, so its cost grows with the org rather than with the change. `RunSpecifiedTests` is fast but leaves teams writing their own tooling to decide which tests to list.[^s1] `RunRelevantTests` aims to scale the number of tests with the size of the deployment, without that custom tooling.[^s1]

The level can be set in several places: `TestLevel.RunRelevantTests` on `DeployOptions` in Apex, the matching field in a REST deploy request, or `--test-level RunRelevantTests` on Salesforce CLI project deploy commands.[^s1][^s4] The CLI reference lists it as beta alongside `NoTestRun`, `RunSpecifiedTests`, `RunLocalTests` and `RunAllTestsInOrg`.[^s4]

Two class-level annotation parameters, both available from API version 66.0, let developers override the automatic choice:[^s2]

- `@IsTest(critical=true)` makes a test class run in every RunRelevantTests deployment, whatever the payload contains.[^s2]
- `@IsTest(testFor='ApexClass:AccountHandler,ApexTrigger:AccountTrigger')` runs the class whenever a named class or trigger is new or changed.[^s2]

`testFor` takes a comma-separated list of `ApexClass:` and `ApexTrigger:` entries, and components in another namespace use the fully qualified name, such as `ApexClass:MyNamespace.ClassName`.[^s2] Putting either parameter on a test method rather than a class is a compile error.[^s2]

## Limits and gotchas

- **Coverage rules still apply, per component.** Every class and trigger in the deployment must reach at least 75% coverage, checked individually, not as an org-wide average.[^s1][^s4]
- **Per-component coverage is stricter than it looks.** A deployment fails if any deployed component is under 75%, even when org-wide coverage is above it.[^s5]
- **Static analysis has blind spots.** Selection uses the compile-time dependency graph, so it misses dependencies created by dynamic dispatch such as `Type.forName` or by dependency injection; `testFor` exists to close that gap.[^s3]
- **Use `critical` sparingly.** Every critical class runs in every deployment, so overusing it erodes the time savings that motivate the feature.[^s3]
- **Beta caveat.** Salesforce's own blog advises against wiring the beta into production pipelines yet.[^s3]
- **No parallelism in deployments.** Deployment test runs share one transaction and are not parallelized, which is why trimming the test set matters.[^s3]

## When to use it (and when not)

RunRelevantTests suits large orgs where a full `RunLocalTests` run makes every deployment slow, and where teams would otherwise maintain scripts that map changed components to tests for `RunSpecifiedTests`.[^s1][^s3] Code that depends on runtime type resolution or injected implementations needs `testFor` annotations before the level can be trusted.[^s3] Until the feature is generally available, the conservative pattern is to try it in sandbox and scratch-org validation and keep `RunLocalTests` for production releases.[^s3][^s4] For scratch-org pull-request checks, the blog also notes that running tests as a separate post-deploy step can beat running them inside the deployment.[^s3]

## Connections

RunRelevantTests sits under **Apex testing**, because it changes which unit tests run, and under the **Metadata API**, whose deploy options define test levels.[^s1][^s2] It is most often set through **Salesforce CLI** and consumed by **continuous integration** pipelines, where deployment time matters most.[^s4][^s3] It is an alternative way to shorten production releases next to **deployment validation and quick deploy**, and it complements rather than replaces a team's broader **testing strategy**, since the 75% per-component coverage bar still applies.[^s1] Its reliance on compile-time dependencies ties it to the **Apex Stub API** and other dependency-injection patterns, which hide dependencies from the analyzer unless `testFor` names them.[^s3]

## Sources
[^s1]: Salesforce Developers, "Run Relevant Apex Tests in a Deployment (Beta)" (Metadata API Developer Guide). https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deploy-run-relevant-tests.html (accessed 2026-12-04)
[^s2]: Salesforce Developers, "IsTest Annotation" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_classes_annotation_isTest.htm (accessed 2026-12-04)
[^s3]: Avrom Roy-Faderman, "Tame the Deployment Tax: Faster, Smarter Test Runs", Salesforce blog, 2026-06-08. https://www.salesforce.com/blog/faster-deployment-test-runs/ (accessed 2026-12-04)
[^s4]: Salesforce Developers, "project deploy start" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_start.html (accessed 2026-12-04)
[^s5]: Salesforce Developers, "Running a Subset of Tests in a Deployment" (Using the Ant Migration Tool). https://developer.salesforce.com/docs/atlas.en-us.264.0.daas.meta/daas/forcemigrationtool_deploy_run_specific_tests.htm (accessed 2026-12-04)
