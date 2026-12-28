---
id: kt:parallel-apex-testing
type: Feature
title: Parallel Apex Testing
aliases: [parallel Apex test execution, Disable Parallel Apex Testing, isParallel annotation, parallel test classes, enableDisableParallelApexTesting]
domain: devops-and-alm
summary: >-
  The default behavior in which Apex test classes started from the Salesforce UI, the Developer Console or the
  asynchronous APIs run concurrently, controlled org-wide by the Disable Parallel Apex Testing option and per class by
  @IsTest(IsParallel=true); deployment test runs always run serially.
release: "Winter '27"
status: current
broader: [kt:apex-testing]
related: [kt:apex-test-suites, kt:testing-strategy, kt:seealldata, kt:deployment-test-levels, kt:continuous-integration-for-salesforce]
relations:
  - {predicate: causes, object: kt:record-locking}
  - {predicate: governedBy, object: kt:apex-test-execution-limits}
  - {predicate: configuredVia, object: kt:developer-console}
  - {predicate: consumedBy, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:tooling-api}
  - {predicate: contrastsWith, object: kt:mixed-dml-error}
sources:
  - id: s1
    title: "Testing Best Practices (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_best_practices.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "IsTest Annotation (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_isTest.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "Run Unit Test Methods (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_unit_tests_running.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "Salesforce All Tests Execution"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/04/salesforce-all-tests-execution
    type: official-blog
    accessed: 2026-12-28
  - id: s5
    title: "apex run test (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_apex_run_test.html
    type: official-docs
    accessed: 2026-12-28
  - id: s6
    title: "Parallel Apex Unit Tests and Salesforce CLI Plugins"
    publisher: Bob Buzzard Blog
    url: https://bobbuzzard.blogspot.com/2019/09/parallel-apex-unit-tests-and-salesforce.html
    type: community
    accessed: 2026-12-28
created: 2026-12-28
---

# Parallel Apex Testing

Parallel Apex testing is how Salesforce runs several Apex test classes at the same time to shorten a test run. Every test run started from the Salesforce user interface, including the Developer Console, runs asynchronously and in parallel by default.[^s3] Tests run during a deployment are different: they always run synchronously and serially, and the Apex Developer Guide notes that metadata deployments, package installations and change set deployments never run tests in parallel.[^s1][^s3] The speed gain therefore applies to day-to-day and CI test runs, not to the tests that gate a production deploy.

## How it works

Two switches control concurrency. The org-wide **Disable Parallel Apex Testing** option sits under Setup → Apex Test Execution → Options; when it is checked, UI and asynchronous runs execute one class at a time.[^s1] Parallel testing is on by default, which shows as the option being unchecked.[^s6] A community write-up says the option arrived in Winter '20 and is stored in the `ApexSettings` metadata field `enableDisableParallelApexTesting` from API version 47.0.[^s6]

The per-class switch is the annotation `@IsTest(IsParallel=true)`. It marks a class as safe to run alongside more than the default number of concurrent test classes, and it forces parallel execution even when the org-wide option is set.[^s1][^s2]

How a run is started decides its mode. The Developer Console runs asynchronously unless the run holds only one class and "Always Run Asynchronously" is off.[^s3] The SOAP `runTests()` call is synchronous, while the Tooling API offers both `runTestsAsynchronous` and `runTestsSynchronous` REST resources.[^s3] Salesforce CLI's `sf apex run test` is asynchronous by default and returns a run ID; its `--synchronous` flag runs the methods of one class synchronously.[^s5]

## Limits and gotchas

- **Row locks.** Parallel tests that update the same records can fail with `UNABLE_TO_LOCK_ROW`, and parallel inserts with duplicate unique index values can deadlock.[^s1]
- **Parent locks.** A Salesforce blog notes that inserting child records can lock their parents, and that `SeeAllData` makes locking much worse.[^s4]
- **Annotation restrictions.** `IsParallel=true` can't be combined with `SeeAllData=true` on the same method.[^s2]
- **Banned calls in parallel classes.** They can't call `Test.getStandardPricebookId()`, `System.schedule()` or `System.enqueueJob()`, or insert a `ContentNote`.[^s2]
- **Banned objects in parallel classes.** They can't create `User` or `GroupMember` records or use objects from the non-mixed DML list.[^s2]
- **Daily cap.** Per 24 hours an org can run test classes up to the greater of 500 or 10 times its test classes (20 times in sandboxes and Developer Edition orgs).[^s3]
- **Queue cap.** The same formula caps the number of `ApexTestQueueItem` records.[^s3]
- **Compilation.** Parallel execution is restricted to one job until the org's code finishes compiling.[^s3]

## When to use it (and when not)

Lock errors come from tests touching the same records at the same time, so the durable fix is in the test data: have each class create its own records instead of sharing org data, and keep parallel testing on.[^s1][^s4] Turning the org-wide option on is a blunt workaround that slows every UI run; reserve it for orgs whose legacy tests can't yet be isolated.[^s1][^s4] Mark a class `IsParallel=true` only when it avoids the restricted calls and objects above.[^s2] Remember that a green parallel run does not predict deploy time, because the deploy runs serially.[^s3]

## Connections

Parallel testing is a **part of** `kt:apex-testing`, and it changes how `kt:apex-test-suites` and other grouped runs behave outside deployments.[^s3] It **causes** lock contention described under `kt:record-locking`, and it interacts with `kt:seealldata`, which can't be combined with `IsParallel` and worsens locking.[^s2][^s4] It **contrasts with** `kt:mixed-dml-error`, which governs mixing setup and non-setup DML in one transaction; a parallel class goes further and may not use the non-mixed DML objects at all.[^s2] It is **configured via** Setup and the `kt:developer-console`, **consumed by** `kt:salesforce-cli` in `kt:continuous-integration-for-salesforce` pipelines, and **depends on** the `kt:tooling-api` run resources.[^s3][^s5] Daily and queue caps belong to `kt:apex-test-execution-limits`, while `kt:deployment-test-levels` decide what runs serially at deploy time, a choice a `kt:testing-strategy` should make deliberately.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "Testing Best Practices" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_best_practices.htm (accessed 2026-12-28)
[^s2]: Salesforce Developers, "IsTest Annotation" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_isTest.htm (accessed 2026-12-28)
[^s3]: Salesforce Developers, "Run Unit Test Methods" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_unit_tests_running.htm (accessed 2026-12-28)
[^s4]: Ritika Dhandia and Imran Rasheed, "Salesforce All Tests Execution", Salesforce Developers Blog, 2020-04-27. https://developer.salesforce.com/blogs/2020/04/salesforce-all-tests-execution (accessed 2026-12-28)
[^s5]: Salesforce Developers, "apex run test" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_apex_run_test.html (accessed 2026-12-28)
[^s6]: Bob Buzzard, "Parallel Apex Unit Tests and Salesforce CLI Plugins", Bob Buzzard Blog, 2019-09-01. https://bobbuzzard.blogspot.com/2019/09/parallel-apex-unit-tests-and-salesforce.html (accessed 2026-12-28)
