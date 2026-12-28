---
id: kt:test-isrunningtest-misuse
type: AntiPattern
title: Test.isRunningTest Misuse
aliases: [Test.isRunningTest() misuse, isRunningTest branching, test-only code paths in Apex, extra logic for tests]
domain: devops-and-alm
summary: >-
  The anti-pattern of branching production Apex on Test.isRunningTest() so that tests skip callouts, return canned
  data or swallow errors. The tests pass and coverage rises, but the real path never runs under test; Salesforce
  guidance favours HttpCalloutMock with Test.setMock, the Stub API and @TestVisible instead.
release: "Winter '27"
status: current
broader: [kt:apex-testing, kt:testing-strategy]
related: [kt:coverage-only-tests, kt:apex-callouts, kt:apex-mocks, kt:technical-debt-in-salesforce]
relations:
  - {predicate: alternativeTo, object: kt:apex-stub-api}
  - {predicate: alternativeTo, object: kt:testvisible-annotation}
sources:
  - id: s1
    title: "Test Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_test.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Apex Best Practices: The 15 Apex Commandments"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2015/01/apex-best-practices-15-apex-commandments
    type: official-blog
    accessed: 2026-12-28
  - id: s3
    title: "Month of Testing: Advanced Topics in Salesforce Unit Testing (Part 3 of 3)"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2018/05/month-of-testing-advanced-topics-in-salesforce-unit-testing-part-3-of-3.html
    type: official-blog
    accessed: 2026-12-28
  - id: s4
    title: "Apex Testing: Write Unit Tests — Use Mock and Stub Objects"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apex-testing-write-unit-tests/use-mock-and-stub-objects
    type: official-learning
    accessed: 2026-12-28
  - id: s5
    title: "TestVisible Annotation (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_classes_annotation_testvisible.htm
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# Test.isRunningTest Misuse

`Test.isRunningTest()` is a static method on the Apex `Test` class that returns `true` when the code currently
executing was called from a test method and `false` otherwise.[^s1] The reference describes it as the way to run
different code depending on whether a test invoked it, so the method itself is legitimate.[^s1] The anti-pattern is
using it inside production classes to make tests pass: an `if (Test.isRunningTest())` branch that returns hard-coded
data instead of making an HTTP callout, skips a block that would fail in test context, or hides an exception. The
test then exercises the branch nobody runs in production, not the one that ships.

## Why teams reach for it

The usual trigger is a callout. Apex tests aren't allowed to make real callouts, and the Salesforce Developers blog
lists an `isRunningTest()` check, which lets code return data without calling out, as one of two ways to cope.[^s3]
Before the platform offered callout mocks, that check was often the only practical option: the "15 Apex
Commandments" post recalls that developers once needed it to avoid callouts and exception handling in tests.[^s2]
The habit outlived the reason, and it also spreads to other awkward cases, such as code that is hard to set up data
for, because a one-line branch is quicker than restructuring a class.

## Why it is a problem

- **The real path goes untested.** The branch taken in tests differs from the one taken in production, so request building, response parsing and error handling for the real callout can break without any test failing.[^s3]
- **Test logic leaks into shipped code.** Commandment 15 of the Developers blog post says plainly not to add extra logic for tests, because mocks now make it largely unnecessary.[^s2]
- **A better tool already exists.** With a registered mock, the unchanged production code runs and the test asserts on its result, so the fork buys nothing.[^s4]

The fork is also wider than it looks. Because the method returns `true` for any code called from a test method,
the test-only branch fires in every test that touches the class, including tests written later by other teams.[^s1]

## Better alternatives

- **Mock the callout.** Implement `HttpCalloutMock` (or `WebServiceMock` for WSDL-generated code) and register it with `Test.setMock`; the runtime then returns the mock response to the unchanged production code.[^s1][^s4]
- **Build reusable mocks.** The Developers blog shows a mock factory whose constructor takes the status, body and headers, and notes that `setMock()` can be called only once per test.[^s3]
- **Stub dependencies.** The Stub API (`Test.createStub` with a `StubProvider` implementation) replaces individual methods of a class that is injected as a dependency.[^s3][^s4]
- **Reach private members with @TestVisible.** The annotation lets test code read private or protected methods, variables and inner classes without changing what non-test classes can see.[^s5]

Stubs have limits: the 2018 post notes that properties, static and private methods, system types and Batchable
classes can't be stubbed, so some code needs light refactoring toward injectable dependencies first.[^s3] The
commandments post likewise points to `@TestVisible` as the way to inject values for tests without a production
branch.[^s2] A remaining `isRunningTest()` check is defensible only where no mock or stub mechanism exists, and it
should be small, documented and never the only path to coverage.[^s1][^s2]

## Spotting it in review

Search the codebase for `Test.isRunningTest` outside test classes and ask, for each hit, what the production path
does that the test path skips. Treat hits that wrap callouts as candidates for `Test.setMock`, and hits that wrap
logic needing setup as candidates for stubs or test-data refactoring.[^s2][^s4]

## Connections

This anti-pattern sits **broader** under **Apex testing** and the wider **testing strategy**, since it weakens what
a passing test suite proves.[^s2] It is closely **related** to **coverage-only tests**, which also inflate coverage
without checking behaviour, and to **Apex callouts**, the code it most often bypasses.[^s3] Its remedies are
**alternatives**: the **Apex Stub API** and the **@TestVisible annotation**, with `HttpCalloutMock` as the direct
replacement for skipped callouts.[^s4][^s5] It is also related to **ApexMocks**, a mocking framework with its own
node, and, because the commandments post treats test-only logic as something to remove, to **technical debt**.[^s2]

## Sources

[^s1]: Salesforce Developers, "Test Class" (Apex Reference Guide). https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_test.htm (accessed 2026-12-28)
[^s2]: Salesforce Developers Blog, James Loghry with Kevin Poorman, "Apex Best Practices: The 15 Apex Commandments" (2015). https://developer.salesforce.com/blogs/2015/01/apex-best-practices-15-apex-commandments (accessed 2026-12-28)
[^s3]: Salesforce Developers Blog, Kevin Poorman, "Month of Testing: Advanced Topics in Salesforce Unit Testing (Part 3 of 3)" (2018). https://developer.salesforce.com/blogs/2018/05/month-of-testing-advanced-topics-in-salesforce-unit-testing-part-3-of-3.html (accessed 2026-12-28)
[^s4]: Trailhead, "Apex Testing: Write Unit Tests — Use Mock and Stub Objects". https://trailhead.salesforce.com/content/learn/modules/apex-testing-write-unit-tests/use-mock-and-stub-objects (accessed 2026-12-28)
[^s5]: Salesforce Developers, "TestVisible Annotation" (Apex Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_classes_annotation_testvisible.htm (accessed 2026-12-28)
