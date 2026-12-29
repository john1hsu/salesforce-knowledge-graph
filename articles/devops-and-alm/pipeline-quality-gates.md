---
id: kt:pipeline-quality-gates
type: Pattern
title: Pipeline Quality Gates
aliases: [quality gates, DevOps quality gates, quality gate rules, Salesforce release quality gates]
domain: devops-and-alm
summary: >-
  Automated pass/fail checkpoints in a Salesforce delivery pipeline that evaluate test results, code coverage and
  static-analysis findings against agreed rules and block a change from moving to the next stage when it falls short.
release: "Winter '27"
status: concept
broader: [kt:application-lifecycle-management, kt:continuous-integration-for-salesforce]
related: [kt:testing-strategy, kt:peer-code-review, kt:pull-request-validation-builds, kt:deployment-test-levels, kt:secure-coding]
relations:
  - {predicate: dependsOn, object: kt:apex-testing}
  - {predicate: integratesWith, object: kt:code-analyzer}
  - {predicate: configuredVia, object: kt:devops-testing}
  - {predicate: partOf, object: kt:devops-center}
sources:
  - id: s1
    title: "Shift Left Natively: Testing and Quality Gates in DevOps Center"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/08/shift-left-natively-testing-and-quality-gates-in-devops-center
    type: official-blog
    accessed: 2026-12-29
  - id: s2
    title: "Improve Release Quality with Lifecycle Center Testing (DevOps Center Tests: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/devops-center-tests-quick-look/improve-release-quality-with-devops-center-testing
    type: official-learning
    accessed: 2026-12-29
  - id: s3
    title: "DevopsQualityGateRule (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_devopsqualitygaterule.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "CI/CD Integration (Salesforce Code Analyzer)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/ci-cd.html
    type: official-docs
    accessed: 2026-12-29
  - id: s5
    title: "Understanding Testing in Apex (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_intro.htm
    type: official-docs
    accessed: 2026-12-29
created: 2026-12-29
---

# Pipeline Quality Gates

A **quality gate** is an automated checkpoint in a delivery pipeline: before a change moves to the next stage, the pipeline evaluates objective results (test pass rates, coverage, static-analysis severity) against agreed rules, and a failing result stops the change. On Salesforce the pattern shows up in two places. DevOps Center has built-in gate rules that block a work item's promotion, and external CI tools (GitHub Actions, Jenkins and the like) build gates from Salesforce CLI and Code Analyzer exit codes.[^s1][^s4] Underneath both sits a gate the platform itself enforces on every production deployment.[^s5]

## The platform's own gate

Production deployments already carry a minimum bar. The Winter '27 Apex Developer Guide requires that unit tests cover at least 75% of Apex code, that all those tests pass, that every trigger has some coverage, and that all classes and triggers compile.[^s5] DevOps Center gates can add an org-specific coverage threshold and other rules on top of this floor.[^s1]

## How gates work in DevOps Center

DevOps Center Testing, announced as generally available in August 2026, lets an admin assign test suites to pipeline stages and attach gate rules to them.[^s1] Supported providers are Apex tests, Flow tests and Salesforce Code Analyzer (with its PMD, ESLint and Flow Scanner engines); partner tools such as Provar, Copado and Tricentis were listed as coming soon.[^s1] Trailhead describes two automatic test moments: left-shift testing when a developer creates a review, and testing before promotion to the next stage, such as integration, staging or production.[^s2] Trailhead now calls the product Lifecycle Center in that unit.[^s2]

Gate rules come in three kinds: a minimum test pass percentage, a severity threshold for findings, and essential tests that must never fail.[^s2] In the data model each rule is a `DevopsQualityGateRule` record (introduced in API version 67.0) under a parent `DevopsQualityGate`, with a rule type picklist of `ESSENTIAL`, `PASS_PERCENTAGE` or `SEVERITY` (the default) and an optional numeric threshold.[^s3] When a gate fails, the promotion is blocked and the developer sees line-level feedback in the work item; examples include a failing Apex test, coverage below the org's threshold, or a critical security finding from Code Analyzer.[^s1] After a fix, an on-demand run can confirm the problem is gone, and retrying the promotion starts a fresh automated run.[^s2] The blog also mentions a CLI and REST API so external CI tools can trigger the same gates.[^s1]

## Building gates in external CI

Outside DevOps Center, the gate is simply a pipeline step whose exit code fails the job. Code Analyzer's `code-analyzer run` command takes `-t`/`--severity-threshold`, which returns a non-zero exit code when any violation meets or exceeds the given severity, and `--output-file` to save results (for example as XML) for the CI server to publish.[^s4] The `run-code-analyzer` GitHub Action (v2, which uses Code Analyzer v5) exposes the exit code, the total violation count and counts per severity (critical, high, medium, low, info) so a workflow can decide what blocks a merge; the v1 action relies on the retired Code Analyzer v4.[^s4]

## Design guidance and gotchas

- **Tighten gates by stage.** Trailhead shows a stricter Code Analyzer security scan at staging than in development, so early stages give fast feedback while later stages hold the line.[^s2]
- **Gate on outcomes, not just coverage.** The platform's 75% rule is a floor; essential-test rules let a team insist that its most critical tests never fail regardless of the overall pass rate.[^s5][^s2]
- **Make failures actionable.** A gate that only says "failed" slows teams down; DevOps Center returns line-level detail in the work item, and Code Analyzer can write result files for the CI server.[^s1][^s4]
- **Gate early as well as late.** Gates can be set at pull request creation as well as before promotion, so problems surface before a change reaches a shared stage.[^s1]

## Connections

Quality gates are an enforcement step within **application lifecycle management** and a core part of **continuous integration for Salesforce**, its broader nodes.[^s1] They **depend on Apex testing**, whose results and coverage feed most gates, and on the platform's coverage rule for production.[^s5] They **integrate with Code Analyzer**, whose severity threshold turns static analysis into a pass/fail signal.[^s4] In DevOps Center they are **part of** the product and **configured via DevOps Testing**, where suites and gate rules are assigned to stages.[^s2][^s3] They put a **testing strategy** into force, complement human **peer code review**, run inside **pull request validation builds**, interact with **deployment test levels**, and back **secure coding** standards by blocking critical security findings.[^s1][^s2]

## Sources

[^s1]: Salesforce Developers Blog, "Shift Left Natively: Testing and Quality Gates in DevOps Center" (August 2026). https://developer.salesforce.com/blogs/2026/08/shift-left-natively-testing-and-quality-gates-in-devops-center (accessed 2026-12-29)
[^s2]: Trailhead, "Improve Release Quality with Lifecycle Center Testing". https://trailhead.salesforce.com/content/learn/modules/devops-center-tests-quick-look/improve-release-quality-with-devops-center-testing (accessed 2026-12-29)
[^s3]: Salesforce Developers, "DevopsQualityGateRule" (Object Reference). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_devopsqualitygaterule.htm (accessed 2026-12-29)
[^s4]: Salesforce Developers, "CI/CD Integration" (Salesforce Code Analyzer). https://developer.salesforce.com/docs/platform/salesforce-code-analyzer/guide/ci-cd.html (accessed 2026-12-29)
[^s5]: Salesforce Developers, "Understanding Testing in Apex" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_intro.htm (accessed 2026-12-29)
