---
id: kt:coverage-only-tests
type: AntiPattern
title: Coverage-Only Tests
aliases: [coverage-only Apex tests, tests without assertions, assertion-free tests, code coverage padding, ApexUnitTestClassShouldHaveAsserts]
domain: devops-and-alm
summary: >-
  The anti-pattern of writing Apex test methods that execute code only to reach the 75% code coverage needed to
  deploy, without asserting results, testing invalid inputs or exercising bulk and user-context cases. Such tests pass
  the deployment gate but catch few regressions; Salesforce advises not to focus on the coverage percentage and to
  prove behaviour with the Assert class.
release: "Winter '27"
status: current
broader: [kt:apex-testing, kt:testing-strategy]
related: [kt:deployment-test-levels, kt:code-analyzer, kt:test-data-factory, kt:flaky-apex-tests, kt:seealldata, kt:test-setup-methods]
sources:
  - id: s1
    title: "Testing Best Practices (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_best_practices.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Writing Tests (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_intro_writing_tests.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "Write Clear and Intentional Apex Assertions with the New Assert Class"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2022/11/write-clear-and-intentional-apex-assertions-with-the-new-assert-class
    type: official-blog
    accessed: 2026-12-28
  - id: s4
    title: "Best Practices (Apex rules, PMD 7.14.0 documentation)"
    publisher: PMD
    url: https://docs.pmd-code.org/pmd-doc-7.14.0/pmd_rules_apex_bestpractices.html
    type: community
    accessed: 2026-12-28
created: 2026-12-28
---

# Coverage-Only Tests

A coverage-only test is an Apex test method that runs production code just so its lines count toward code coverage,
but never checks what the code did. Typical signs are a test that inserts a record and stops, a test with no
assertions, or a single "happy path" call that skips every branch. The pattern grows because coverage is a hard
deployment gate: unit tests must cover at least 75% of an org's Apex code, every one of them must pass, and every
trigger needs some coverage before code can reach production.[^s2] Salesforce's own guidance pushes the other way:
it tells developers not to focus on the percentage of code that is covered.[^s2]

## Why it is a problem

Coverage measures which lines ran, not whether they produced the right result. A test with no assertions passes as
long as no unexpected exception is thrown, so a change that silently writes the wrong value still deploys.[^s1]
The Apex Developer Guide says tests should prove that code behaves properly by using the methods of the `Assert`
class.[^s1] Without them, the 75% gate stops only code that crashes, and the test suite gives false confidence when
a team relies on it for regression checks during deployments.[^s2]

The pattern also hides missing cases. Salesforce's best practices ask tests to run each branch of conditional
logic, including ternary operators, to call methods with both valid and invalid inputs, and to exercise bulk trigger
behaviour with at least 20 records.[^s1] A coverage-only suite usually tests one record, one user and one valid
input. It also misses the guidance to test different user contexts with `runAs`, so sharing and permission bugs go
unnoticed.[^s1]

Some coverage tricks add nothing at all. Calls to `System.debug` do not count toward coverage, and test classes and
test methods are not counted either.[^s2] Padding a test or the code under test with such lines does not raise the
percentage; only real code paths that run in a test count.[^s2]

## What good tests do instead

The Apex Developer Guide's best practices describe the alternative:[^s1]

- **Assert outcomes.** Check field values, record counts and thrown exceptions with `Assert` methods after the action under test.[^s1]
- **Cover positive and negative cases.** Call methods with valid and invalid inputs, and run every branch of conditional logic.[^s1]
- **Test in bulk and as real users.** Use at least 20 records for trigger logic, and use `runAs` to test as users with different access.[^s1]
- **Own the test data.** Create the data each test needs in the test class, and create all of it before calling `Test.startTest`.[^s1]
- **Handle exceptions deliberately.** A test should catch only errors it expects and then check them, not swallow every exception.[^s1]

The `Assert` class, added in Winter '23, makes intent clearer than the older `System.assert` methods. It offers
methods such as `Assert.areEqual`, `Assert.isTrue`, `Assert.isNull`, `Assert.isInstanceOfType` and `Assert.fail`.[^s3]
Its methods take a string message, which Salesforce says encourages writing good failure messages, and failures are
easier to read and understand.[^s3] The older system methods remain available, with no immediate plans to retire
them.[^s3]

## Detecting it

Static analysis can flag the most obvious form. PMD's Apex best-practice rule **ApexUnitTestClassShouldHaveAsserts**
reports unit tests that include no assertion; teams that wrap assertions in helper methods can register them through
the rule's `additionalAssertMethodPattern` property.[^s4] Related PMD rules ask that assertions carry a message
(**ApexAssertionsShouldIncludeMessage**) and that tests avoid `@isTest(seeAllData=true)`, which exposes existing org
data to modification by tests (**ApexUnitTestShouldNotUseSeeAllDataTrue**).[^s4] A rule only proves that an
assertion exists, not that it checks something useful, so code review is still needed.[^s4]

## Connections

Coverage-only tests are a failure mode of **Apex testing** and of a weak **testing strategy**: the 75% coverage
requirement they game is defined in the Apex testing rules.[^s2] They matter most under the **deployment test
levels**, because production deployments run the org's unit tests by default and judge them only by pass/fail and
coverage.[^s2] Good test data habits, such as a **test data factory** or **test setup methods**, and avoiding the
**SeeAllData** annotation, are part of the fix.[^s1][^s4] The node links to **Salesforce Code Analyzer** for
automated static checks such as the PMD rules above,[^s4] and to **flaky Apex tests**, since the same suites often
assume record order or sequential IDs, which the best practices warn against.[^s1]

## Sources
[^s1]: Salesforce Developers, "Testing Best Practices (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_best_practices.htm (accessed 2026-12-28)
[^s2]: Salesforce Developers, "Writing Tests (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_intro_writing_tests.htm (accessed 2026-12-28)
[^s3]: Salesforce Developers Blog, "Write Clear and Intentional Apex Assertions with the New Assert Class". https://developer.salesforce.com/blogs/2022/11/write-clear-and-intentional-apex-assertions-with-the-new-assert-class (accessed 2026-12-28)
[^s4]: PMD, "Best Practices (Apex rules, PMD 7.14.0)". https://docs.pmd-code.org/pmd-doc-7.14.0/pmd_rules_apex_bestpractices.html (accessed 2026-12-28)
