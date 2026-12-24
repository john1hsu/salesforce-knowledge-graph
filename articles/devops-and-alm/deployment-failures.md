---
id: kt:deployment-failures
type: Concept
title: Deployment Failures
aliases: [failed deployment, Metadata API deployment errors, deploy errors, componentFailures]
domain: devops-and-alm
summary: >-
  The ways a Metadata API deployment (CLI, change set, DevOps Center or a release tool) can fail, such as missing
  dependencies, failing Apex tests, coverage below 75%, size limits or a service upgrade, and how the deploy result
  and rollback setting tell an architect what happened and what landed in the target org.
release: "Winter '27"
status: concept
broader: [kt:metadata-api, kt:release-management]
related: [kt:deployment-validation-and-quick-deploy, kt:deployment-status-monitoring, kt:package-xml-manifest, kt:rollback-plan, kt:change-sets, kt:runrelevanttests-test-level]
relations:
  - {predicate: dependsOn, object: kt:apex-testing}
  - {predicate: consumedBy, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "deploy() (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/file-based-calls/meta-deploy.html
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "Slow Deployments (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deployment-service-upgrade.html
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Master Metadata API Deployments with Best Practices"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/10/master-metadata-api-deployments-with-best-practices
    type: official-blog
    accessed: 2026-12-24
  - id: s4
    title: "Let's Talk Deployment (And Reasons Why They Succeed or Fail)"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2018/06/lets-talk-deployment-and-reasons-why-they-succeed-or-fail
    type: official-blog
    accessed: 2026-12-24
  - id: s5
    title: "Error Handling (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-error-handling.html
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Deployment Failures

Every metadata release on Salesforce, whether it starts from Salesforce CLI, a change set, DevOps Center or a
third-party release tool, ends up as a Metadata API `deploy()` job, so deployments fail in the same few ways
whatever the front end.[^s1][^s2] Knowing those failure modes lets an architect design packages, test plans and
release windows that fail early in a sandbox or validation run instead of during a production cut-over.[^s3]

## How a failure is reported

The deploy result lists a message per component. For each failure you get the component's name, file, line and
column, and a problem description; warnings carry the problem type `Warning`, and if `ignoreWarnings` is false a
warning is treated as an error.[^s1][^s5] Apex test failures come back with the method name, message and stack
trace, and coverage problems appear as code coverage warnings.[^s1] Setup's Deployment Status page shows jobs in
progress or finished in the last 30 days, with a count of processed components, errors and a separate chart for
Apex tests.[^s1] An older Salesforce blog notes that a plain Metadata API deploy can show little detail on that
page, and recommends pulling the full result as JSON from the CLI instead.[^s4]

Whether anything lands depends on `rollbackOnError`. When it is true, any failure rolls back the whole job; when
false, components that succeeded stay deployed. Production deployments must use true.[^s1][^s3] A partial deploy
in a sandbox can therefore leave an org in a mixed state that a later release has to account for.[^s3]

## Common causes

- **Missing dependencies.** Salesforce's own blog calls leaving out dependencies a common cause of errors; a custom object must deploy before its fields.[^s3]
- **Cascading errors.** One missing piece, such as a global value set behind a picklist, can trigger many follow-on errors, so fix the least dependent types first.[^s4]
- **Failing tests or low coverage.** With `RunSpecifiedTests` or `RunRelevantTests`, each class and trigger in the deploy needs at least 75% coverage on its own.[^s1]
- **Size limits.** The zip can be about 39 MB compressed and about 600 MB uncompressed, and holds up to 10,000 files (35,000 for reviewed first-generation managed packages).[^s1]
- **Manifest mismatches.** By default the job fails when `package.xml` names files missing from the zip; `allowMissingFiles` relaxes that but shouldn't be used for production.[^s1]

## Timing, locks and the queue

Only one deployment runs at a time in an org, and queued jobs don't always run in the order they were submitted, so
dependent releases should be sent one at a time after each succeeds.[^s1] A deploy locks write access to the
resources it touches until it finishes, which is why Salesforce advises deploying off-peak.[^s1] A job you no
longer want can be cancelled while queued or running, but from API 65.0 not once it reaches Finalizing
Deploy.[^s1]

Service upgrades are another cause of slow or restarted jobs. A deploy running during an upgrade starts again from
the beginning, though Apex tests that already ran aren't rerun; this affects file-based deploys, change sets, some
package installs and CLI deploys, but not CRUD-based Metadata API calls.[^s2] Major upgrades happen three times a
year, so check Salesforce Trust for maintenance windows before booking a release.[^s2] Field type conversions and
Apex recompilation also make deploys slow; turning off synchronous compile on deploy speeds Apex deploys but moves
compile errors to runtime.[^s3]

## Reducing the risk

Validate first, then quick deploy the validated job so tests don't run again in the release window.[^s3] Split very
large releases into smaller, staggered units, and check the target org's Setup Audit Trail for changes made outside
the pipeline before you deploy.[^s4][^s3] Apex tests in a deployment always run synchronously and one after another,
so a slow test suite directly lengthens every failed-and-retried attempt.[^s1]

## Connections

Deployment failures are a concept **under** `kt:metadata-api`, the service every deploy uses, and
`kt:release-management`, which plans around them.[^s1] They **depend on** `kt:apex-testing`, since test results and
coverage decide many production deploys, and are surfaced through `kt:salesforce-cli`, which returns the detailed
result.[^s1][^s4] They are **related** to `kt:deployment-validation-and-quick-deploy` (finding failures before the
window), `kt:deployment-status-monitoring` (watching jobs), `kt:package-xml-manifest` (missing or extra
components), `kt:change-sets`, `kt:runrelevanttests-test-level` (per-class coverage) and `kt:rollback-plan`, which
covers what to do when a release has to be backed out.[^s1][^s3]

## Sources

[^s1]: Salesforce Developers, "deploy() (Metadata API Developer Guide)". https://developer.salesforce.com/docs/platform/api-metadata/references/file-based-calls/meta-deploy.html (accessed 2026-12-24)
[^s2]: Salesforce Developers, "Slow Deployments (Metadata API Developer Guide)". https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-deployment-service-upgrade.html (accessed 2026-12-24)
[^s3]: Salesforce Developers Blog, "Master Metadata API Deployments with Best Practices". https://developer.salesforce.com/blogs/2025/10/master-metadata-api-deployments-with-best-practices (accessed 2026-12-24)
[^s4]: Salesforce Developers Blog, "Let's Talk Deployment (And Reasons Why They Succeed or Fail)". https://developer.salesforce.com/blogs/2018/06/lets-talk-deployment-and-reasons-why-they-succeed-or-fail (accessed 2026-12-24)
[^s5]: Salesforce Developers, "Error Handling (Metadata API Developer Guide)". https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-error-handling.html (accessed 2026-12-24)
