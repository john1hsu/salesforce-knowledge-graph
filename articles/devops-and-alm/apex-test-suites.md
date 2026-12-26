---
id: kt:apex-test-suites
type: Feature
title: Apex Test Suites
aliases: [Apex test suite, ApexTestSuite, test suite (Apex), TestSuiteMembership, .testSuite]
domain: devops-and-alm
summary: >-
  Named, reusable groups of Apex test classes that run together from the Developer Console, VS Code or Salesforce CLI,
  stored as the ApexTestSuite metadata type and Tooling API object with class links in TestSuiteMembership.
release: "Winter '27"
status: current
exam_checked: 2026-12-26
broader: [kt:apex-testing]
related: [kt:runrelevanttests-test-level, kt:continuous-integration-for-salesforce, kt:package-xml-manifest, kt:flow-tests, kt:testing-strategy]
relations:
  - {predicate: partOf, object: kt:apex-testing}
  - {predicate: configuredVia, object: kt:developer-console}
  - {predicate: configuredVia, object: kt:salesforce-extensions-for-vs-code}
  - {predicate: consumedBy, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:tooling-api}
  - {predicate: coveredBy, object: kt:development-lifecycle-and-deployment-architect-certification}
sources:
  - id: s1
    title: "ApexTestSuite (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_apextestsuite.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "ApexTestSuite (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_apextestsuite.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "ApexTestSuite (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_apextestsuite.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "Run Unit Test Methods (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/apex_testing_unit_tests_running.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "apex run test (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_apex_run_test.html
    type: official-docs
    accessed: 2026-12-07
  - id: s6
    title: "Get Started with Apex Unit Tests (Apex Testing module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_intro
    type: official-learning
    accessed: 2026-12-07
created: 2026-12-07
---

# Apex Test Suites

An Apex test suite is a named collection of Apex test classes that you run together as one unit.[^s6] The Apex Developer Guide lists it alongside running single methods, whole classes or every test as one of the ways to group tests for a run, and it can be run from the Developer Console, the VS Code extensions or the API.[^s4] Suites let a team define, once, the regression set for a feature or a release (say, all billing tests) and rerun exactly that set without re-selecting classes each time.[^s4][^s6]

## How it is stored

A suite exists in two forms. In the **Metadata API** it is the `ApexTestSuite` type, available from API version 38.0, saved with the `.testSuite` suffix in a `testSuites` folder; its one field, `testClassName`, is an optional list of test class names.[^s1] That makes suites deployable source that can live in version control with the classes they reference.[^s1]

In the **Tooling API** and SOAP object model, `ApexTestSuite` is an object available from API version 36.0, and a separate `TestSuiteMembership` object links each class to a suite.[^s2][^s3] The suite's `TestSuiteName` must be unique and is case-sensitive; it is the name shown in the user interface.[^s2] To add a class you insert a membership record, and to remove it you delete that record; deleting a class or a suite deletes every membership that points to it.[^s2] Neither object can be changed through Apex DML.[^s2] From API version 49.0, querying `ApexTestSuite` needs the View Setup and Configuration permission.[^s3]

### Wildcards in package.xml

When a suite is deployed, its `testClassName` entries may use wildcards: a pattern such as `A*Class`, a bare `*` meaning every local test, or `Namespace1.*` for all tests in one namespace.[^s1] Local tests are those not installed from managed packages, and namespaced tests have to be listed namespace by namespace.[^s1] A `package.xml` manifest can name suites individually or retrieve all of them with `*` under the `ApexTestSuite` type.[^s1]

## Creating and running suites

- **Developer Console**: you can set up and run test suites there, as well as run selected classes or all tests.[^s4]
- **VS Code**: the command `SFDX: Create Apex Test Suite` prompts for a name and the classes; the suite then appears in the Testing panel with a run icon.[^s6]
- **Salesforce CLI**: `sf apex run test --suite-names <name>` runs one suite, and repeating the flag runs several.[^s5]
- **CLI exclusivity**: `--suite-names` can't be combined with `--class-names` or `--tests`.[^s5]
- **CLI permission**: the command needs the View All Data system permission.[^s5]

CLI results come out as `human` (default), `tap`, `junit` or `json` and can include detailed code coverage, which suits CI servers that publish JUnit reports.[^s5]

## Limits and gotchas

- **Daily quota**: test classes run per 24 hours are capped at the greater of 500 or 10 × the org's test classes (20 × in sandboxes and Developer Edition).[^s4]
- **Async by default**: runs from the UI and the Developer Console are asynchronous and parallel; tests run during a deployment are synchronous and serial.[^s4]
- **Not a deployment test level.** The CLI's test levels are `RunLocalTests`, `RunAllTestsInOrg` and `RunSpecifiedTests`; suites are chosen only through `--suite-names` on a test run.[^s5]
- **Stale membership**: a suite lists class names, so new test classes are left out unless someone adds them or a wildcard pattern catches them.[^s1][^s2]

## When to use it

Use suites for repeatable subsets: a fast smoke set for every commit, a feature's regression set before a merge, or a team's own set in a shared sandbox.[^s4][^s5] For deployments, the gate is still the test level: `RunLocalTests` is the default when a production deployment includes Apex.[^s5] Keep the suite file next to its classes so reviewers see when a test is added or dropped.[^s1]

## Connections

Test suites are **part of Apex testing**, the broader practice of unit tests, coverage and test runs.[^s4] They are **configured via the Developer Console** and **the Salesforce Extensions for VS Code**, and **consumed by Salesforce CLI**, which runs them in **continuous integration** pipelines.[^s4][^s5][^s6] They **depend on the Metadata API** (the `ApexTestSuite` type in a **package.xml manifest**) and the **Tooling API** (`ApexTestSuite` and `TestSuiteMembership`).[^s1][^s2] They relate to **RunRelevantTests**, a different way to pick a subset of tests at deploy time, and sit within an org's overall **testing strategy**, next to declarative **Flow tests**; choosing between suites, explicit class lists and test levels is a strategy decision.[^s4][^s5]

## Sources

[^s1]: Salesforce Developers, "ApexTestSuite" (Metadata API Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_apextestsuite.htm (accessed 2026-12-07)
[^s2]: Salesforce Developers, "ApexTestSuite" (Tooling API Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_apextestsuite.htm (accessed 2026-12-07)
[^s3]: Salesforce Developers, "ApexTestSuite" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_apextestsuite.htm (accessed 2026-12-07)
[^s4]: Salesforce Developers, "Run Unit Test Methods" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/apex_testing_unit_tests_running.htm (accessed 2026-12-07)
[^s5]: Salesforce Developers, "apex run test" (Salesforce CLI Command Reference). https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_apex_run_test.html (accessed 2026-12-07)
[^s6]: Trailhead, "Get Started with Apex Unit Tests" (Apex Testing module). https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_intro (accessed 2026-12-07)
