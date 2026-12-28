---
id: kt:flaky-apex-tests
type: AntiPattern
title: Flaky Apex Tests
aliases: [flaky tests, intermittent Apex test failures, nondeterministic Apex tests, order-dependent Apex tests]
domain: devops-and-alm
summary: >-
  The anti-pattern of Apex tests whose pass or fail result changes between runs of the same code, usually because they
  depend on org data, on the order of returned records or IDs, or on records shared with tests running in parallel.
  They erode trust in CI and deployment gates; the fix is test-owned data, explicit ordering and isolation, not re-runs.
release: "Winter '27"
status: current
broader: [kt:apex-testing, kt:testing-strategy]
related: [kt:parallel-apex-testing, kt:coverage-only-tests, kt:test-data-factory, kt:test-setup-methods, kt:deployment-test-levels, kt:seealldata]
relations:
  - {predicate: dependsOn, object: kt:record-locking}
  - {predicate: consumedBy, object: kt:continuous-integration-for-salesforce}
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
    title: "Understanding Test Data (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_data.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s5
    title: "Salesforce All Tests Execution"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/04/salesforce-all-tests-execution
    type: official-blog
    accessed: 2026-12-28
  - id: s6
    title: "An Empirical Analysis of Flaky Tests (Luo, Hariri, Eloussi, Marinov; FSE 2014)"
    publisher: University of Illinois at Urbana-Champaign / ACM SIGSOFT FSE
    url: https://huang.isis.vanderbilt.edu/cs8395/paper/flakytest.pdf
    type: peer-reviewed
    accessed: 2026-12-28
created: 2026-12-28
---

# Flaky Apex Tests

A flaky test is one whose outcome is not deterministic for a given version of the code: it can pass on one run and
fail on the next with nothing changed.[^s6] In Salesforce orgs the pattern shows up as Apex test classes that fail
"sometimes" in a CI job, a validation or a nightly Run All Tests, and then pass when someone re-runs them. Because
deployments to production gate on tests, a flaky suite either blocks good releases or teaches the team to ignore
red results, which is worse.[^s5]

## Why it happens in Apex

The general research gives the shape of the problem. A study of 201 fixes to flaky tests in 51 Apache projects
classified 161 of them and found asynchronous waits (45%), concurrency (20%) and test-order dependency (12%) to be the
three biggest causes; the rest came from resource leaks, network, time, I/O, randomness, floating point and unordered
collections.[^s6] Apex has its own versions of these causes.

- **Org data instead of test data.** Since API 24.0, tests can't see existing org records unless they opt in with `@IsTest(SeeAllData=true)`.[^s2][^s4] A test that opts in, or one saved against API 23.0 or earlier, depends on whatever data the org holds, so it can behave differently in each sandbox and over time.[^s2][^s4]
- **Shared records in parallel runs.** Tests started from the Setup UI or the Developer Console run asynchronously and in parallel.[^s3] When tests update the same records at once, typically because they use org data, they can fail with `UNABLE_TO_LOCK_ROW`.[^s1]
- **Unique-value deadlocks.** Parallel tests that insert records with the same unique index values can deadlock, each waiting for the other to roll back.[^s1] Creating users on the same profile record is another known contention point.[^s5]
- **Assumed ordering.** Salesforce warns against assuming that record IDs are sequential; they ascend only when inserted in the same request. Queries should use `ORDER BY` when a test expects records in a particular order.[^s1]
- **Setup mixed with the code under test.** Salesforce advises creating all test data before calling `Test.startTest()`, rather than building records in the middle of the code under test.[^s1]

## Why the same suite passes one place and fails another

Where a test runs changes how it runs. Apex tests in a metadata deployment, package install or change set deployment
always run synchronously and serially, while UI and Developer Console runs are parallel.[^s1][^s3] A class that is
stable in a deployment can therefore fail in a parallel UI run, and the reverse when it relies on org data that a
target org lacks. The Salesforce Developers blog adds that `SeeAllData` can make row-locking problems substantially
worse when many classes run together.[^s5]

## Fixing it

Salesforce's guidance points to deterministic tests rather than re-runs:[^s1]

- **Own the data.** Create every record a test needs inside the test class, so it does not depend on one org's data; tests never commit, so nothing needs cleaning up.[^s1][^s4]
- **Share setup safely.** Use `@TestSetup` methods, test utility classes or `Test.loadData` to build data once per class rather than reading org records.[^s4]
- **Make ordering explicit.** Add `ORDER BY` to queries and never compare records by ID order unless they were inserted together.[^s1]
- **Remove contention.** Give unique fields per-test values. If contention remains, select Disable Parallel Apex Testing in Setup's Apex Test Execution options, which stops those errors at the cost of speed.[^s1]
- **Opt in to parallelism carefully.** `@IsTest(IsParallel=true)` forces a class to run in parallel even when that option is set. Such classes can't create users or group members, call `System.schedule()` or `System.enqueueJob()`, or use `SeeAllData=true` on the same method.[^s2]

The research points the same way: just over half of asynchronous-wait fixes replaced timing guesses with an explicit
wait for the awaited event, and about three-quarters of order-dependency fixes cleaned shared state before and after
each test.[^s6] The authors argue against simply removing or disabling flaky tests, since that hides the defect.[^s6]

## Connections

Flaky tests are a failure mode of **Apex testing** and a risk that a **testing strategy** has to manage.[^s1] They
are closely tied to **parallel Apex testing**, which exposes shared-record conflicts, and they **depend on**
**record locking**, which produces `UNABLE_TO_LOCK_ROW` and deadlocks.[^s1][^s3] `SeeAllData` is a frequent cause.[^s2][^s5]
The fixes rely on a **test data factory** and **@TestSetup methods**.[^s4] Flaky tests hurt **continuous integration
for Salesforce** and the **deployment test levels** that gate releases, where tests run serially.[^s1][^s5] They are
a sibling of **coverage-only tests**: one fails without reason, the other passes without proving anything.[^s1]

## Sources

[^s1]: Salesforce Developers, "Testing Best Practices" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_best_practices.htm (accessed 2026-12-28)
[^s2]: Salesforce Developers, "IsTest Annotation" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_isTest.htm (accessed 2026-12-28)
[^s3]: Salesforce Developers, "Run Unit Test Methods" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_unit_tests_running.htm (accessed 2026-12-28)
[^s4]: Salesforce Developers, "Understanding Test Data" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_data.htm (accessed 2026-12-28)
[^s5]: Ritika Dhandia, "Salesforce All Tests Execution", Salesforce Developers Blog, April 2020. https://developer.salesforce.com/blogs/2020/04/salesforce-all-tests-execution (accessed 2026-12-28)
[^s6]: Q. Luo, F. Hariri, L. Eloussi, D. Marinov, "An Empirical Analysis of Flaky Tests", FSE 2014. https://huang.isis.vanderbilt.edu/cs8395/paper/flakytest.pdf (accessed 2026-12-28)
