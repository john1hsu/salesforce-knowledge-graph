---
id: kt:apex-test-execution-limits
type: Limit
title: Apex Test Execution Limits
aliases: [Apex test run limits, test classes per 24 hours limit, ApexTestQueueItem limit, Apex test queue limit, daily test class limit]
domain: devops-and-alm
summary: >-
  The caps on how many Apex test classes an org can run and queue asynchronously in a rolling 24-hour period (the
  greater of 500 or 10 times the org's test classes, 20 times in sandboxes and Developer Edition), together with the
  per-test-method governor limits that Test.startTest and Test.stopTest reset and that ApexTestResultLimits records.
release: "Winter '27"
status: current
broader: [kt:governor-limits, kt:apex-testing]
related: [kt:parallel-apex-testing, kt:apex-test-suites, kt:deployment-test-levels, kt:test-setup-methods, kt:continuous-integration-for-salesforce]
relations:
  - {predicate: queriedWith, object: kt:tooling-api}
  - {predicate: queriedWith, object: kt:limits-class}
  - {predicate: configuredVia, object: kt:developer-console}
  - {predicate: contrastsWith, object: kt:daily-asynchronous-apex-execution-limit}
sources:
  - id: s1
    title: "Run Unit Test Methods (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_testing_unit_tests_running.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Using Limits, startTest, and stopTest (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_tools_start_stop_test.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "ApexTestResultLimits (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_apextestresultlimits.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "ApexTestQueueItem (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_apextestqueueitem.htm
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# Apex Test Execution Limits

Apex test execution limits are the platform caps that apply when an org runs its Apex unit tests. They come in two layers. The first is an **org-level throughput cap**: how many test classes can be run, and how many can sit in the Apex job queue, in a rolling 24-hour window.[^s1] The second is the **per-test-method governor limits** that every test executes under, which `Test.startTest()` and `Test.stopTest()` can partition so the code under test gets its own fresh allocation.[^s2] Both matter to release teams, because a CI pipeline that runs the full suite on every commit can exhaust the daily cap, and a test that burns its limits during setup can fail for reasons unrelated to the code it is meant to check.

## The 24-hour test class cap

Tests started from the Salesforce user interface, including the Developer Console, run asynchronously and in parallel and are placed in the Apex job queue.[^s1] For these runs, the number of test classes an org can run per 24 hours is the greater of 500 or 10 times the number of test classes in the org.[^s1] Sandbox and Developer Edition orgs get a higher multiplier: the greater of 500 or 20 times the number of test classes.[^s1] So an org with 120 test classes can run 1,200 test classes a day in production and 2,400 in a sandbox, while an org with 30 test classes still gets the floor of 500.[^s1]

The same formula caps the queue. Each class queued for testing is an `ApexTestQueueItem` record, and the number of items you can insert is the greater of 500 or 10 times the org's test classes (20 times in sandboxes and Developer Edition).[^s1] An `ApexTestQueueItem` represents one Apex class in the job queue; items inserted together share a parent `AsyncApexJob`, move through statuses such as Queued, Processing, Completed, Failed or Aborted, and can be cancelled by updating their status to Aborted.[^s4] Its `SkipCodeCoverage` field (API 43.0 and later) lets a run opt out of coverage calculation to finish faster.[^s4]

Tests that run as part of a deployment work differently: they always run synchronously and serially rather than through the parallel job queue.[^s1] The guide also notes that parallel execution is limited to one job until compilation completes, and that a queued run referencing Apex that fails to compile stays limited to one concurrent job.[^s1]

## Governor limits inside a test method

Each test method executes with governor limits, and the `Limits` methods report both usage and the maximum (for example `getCallouts()` and `getLimitCallouts()`).[^s2] Calling `Test.startTest()` gives the code between it and `Test.stopTest()` a new set of governor limits; it adds a context rather than refreshing the existing one.[^s2] Salesforce's own example: a test that uses 98 SOQL queries before `startTest()` can run 100 more inside the block, then has only its original 2 left after `stopTest()`.[^s2] Each test method may call `startTest()` and `stopTest()` only once.[^s2]

`stopTest()` also forces asynchronous work: asynchronous calls made after `startTest()` are collected and run synchronously when `stopTest()` executes, and an exception during that processing halts the rest of it.[^s2] This is why batch, queueable and future logic is asserted after `stopTest()`.[^s2]

To measure usage, the `ApexTestResultLimits` object (API 37.0 and later) records the limits a single test method consumed, such as SOQL queries, DML statements, callouts, CPU time and queried rows, with one record per `ApexTestResult`.[^s3] It only captures usage between `startTest()` and `stopTest()`, only when the test runs asynchronously, only for the default namespace, and not for asynchronous Apex called within the test.[^s3]

## Gotchas and design guidance

- Running the full suite on every commit in a large production org eats into the daily cap; target smaller groups with suites or test levels.[^s1]
- Queued items count toward the queue cap at insert time, so scripts that bulk-insert `ApexTestQueueItem` records should batch with the cap in mind.[^s1][^s4]
- Put expensive data setup before `startTest()` so the code under test is measured against a clean allocation.[^s2]
- `ApexTestResultLimits` shows nothing for tests that skip `startTest()` and `stopTest()`, so add them to every test whose limit headroom you want to track.[^s3]
- Test results are kept for 30 days after they finish, so archive results you need for audit trails.[^s1]

## Connections

This limit sits under **governor limits** and **Apex testing**: it bounds how often the testing framework can be exercised and what each test method may consume.[^s1][^s2] It is most visible with **parallel Apex testing** and **Apex test suites**, which run through the asynchronous queue, whereas **deployment test levels** govern the synchronous, serial runs inside a deployment.[^s1] Test runs are **configured via** the **Developer Console** (and Setup) and **queried with** the **Tooling API**, which exposes synchronous and asynchronous run endpoints, and with the **Limits class** inside test code.[^s1][^s2] **Test setup methods** shape how much of each method's allocation is spent before the code under test starts, and their runs appear as separate test results.[^s1] It **contrasts with** the **daily asynchronous Apex execution limit**, a separate org-wide 24-hour allocation for batch, queueable, scheduled and future executions. **Continuous integration** pipelines are where teams most often hit the daily cap.[^s1]

## Sources

[^s1]: Salesforce Developers, "Run Unit Test Methods" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_testing_unit_tests_running.htm (accessed 2026-12-28)
[^s2]: Salesforce Developers, "Using Limits, startTest, and stopTest" (Apex Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_tools_start_stop_test.htm (accessed 2026-12-28)
[^s3]: Salesforce Developers, "ApexTestResultLimits" (SOAP API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_apextestresultlimits.htm (accessed 2026-12-28)
[^s4]: Salesforce Developers, "ApexTestQueueItem" (SOAP API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_apextestqueueitem.htm (accessed 2026-12-28)
