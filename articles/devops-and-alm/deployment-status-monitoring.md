---
id: kt:deployment-status-monitoring
type: Feature
title: Deployment Status Monitoring
aliases: [Deployment Status page, Monitor Deployments, sf project deploy report, checkDeployStatus, deploy status polling]
domain: devops-and-alm
summary: >-
  The ways to track a metadata deployment while it runs and after it finishes: the Deployment Status page in Setup,
  the Salesforce CLI's deploy report command, and the Metadata API's checkDeployStatus() call returning a DeployResult.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management, kt:metadata-api]
related: [kt:deployment-validation-and-quick-deploy, kt:change-sets, kt:release-management]
relations:
  - {predicate: queriedWith, object: kt:salesforce-cli}
  - {predicate: dependsOn, object: kt:apex-testing}
  - {predicate: consumedBy, object: kt:salesforce-extensions-for-vs-code}
sources:
  - id: s1
    title: "Monitor Deployments"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.deploy_monitoring.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Cancel an in progress deployment or validation"
    publisher: Salesforce Help (Knowledge Article 000392895)
    url: https://help.salesforce.com/s/articleView?id=000392895&language=en_US&type=1
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Monitor Deployments of Change Sets"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=changesets_monitor_deployment.htm&type=5
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "project deploy report"
    publisher: Salesforce Developers (Salesforce CLI Command Reference)
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_report.html
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "checkDeployStatus()"
    publisher: Salesforce Developers (Metadata API Developer Guide)
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_checkdeploystatus.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s6
    title: "DeployResult"
    publisher: Salesforce Developers (Metadata API Developer Guide)
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/result-objects/meta-deployresult.html
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# Deployment Status Monitoring

Every metadata deployment to a Salesforce org runs asynchronously, so a release engineer needs a way to see what is running, what is waiting, and why something failed. Salesforce offers three views of the same deployment jobs: the **Deployment Status** page in Setup, the Salesforce CLI's `sf project deploy report` command, and the Metadata API call `checkDeployStatus()`, which returns a `DeployResult` object.[^s1][^s4][^s5]

## The Deployment Status page

In Setup, typing "Deployment" into Quick Find and choosing **Deployment Status** opens a list of deployments that are in progress or finished in the last 30 days. It covers change sets, Metadata API deployments (including those started from the VS Code extensions) and package installations.[^s1] Change set admins can also reach a change set's own Deployment History from its Inbound Change Sets detail page.[^s3]

The page is organised into sections:[^s1]

- **In-progress and queued deployments**: name, type (change set or API), who deployed it, start time, and whether it was validated, plus progress charts for components processed and Apex tests run.[^s1]
- **Pending deployments**: jobs waiting their turn. Several deployments can be started, but only one runs at a time while the rest queue.[^s1]
- **Completed deployments**: split into Failed and Succeeded, with a status prefixed "Validate:" or "Deploy:" and values such as Failed, Canceled, Succeeded or Partially Succeeded.[^s1]

**View Details** on a completed job shows component error messages, Apex test failures with stack traces, code coverage warnings, and the slowest tests: the top five running longer than two minutes are flagged.[^s1] Viewing metadata deployments requires the "Modify Metadata Through Metadata API Functions" permission.[^s1]

A validation that qualifies shows a **Quick Deploy** button here: it must have been validated against the target within the last 10 days with passing tests and at least 75% coverage, and any later deployment to the org disqualifies it.[^s1]

## Cancelling a deployment

Clicking **Cancel** next to an in-progress or queued job moves it to a "Cancel Requested" state; once cancelled it appears under Failed, and nothing is committed.[^s1] Cancellation is not instant. The job finishes its current step, then rolls back changes it had applied, and it may keep showing "In Progress" for a while, so the documented advice is to confirm the outcome with `checkDeployStatus()`.[^s2] The same knowledge article lists API routes for cancelling: a REST PATCH on the deployRequest resource setting status to Canceling, CLI cancel commands, and the Ant `cancelDeploy` task.[^s2]

## Monitoring from the CLI

`sf project deploy report` checks the status of a standard deploy, quick deploy, validation or cancellation. It takes a `--job-id`, or `--use-most-recent`, which only finds jobs from the past 3 days.[^s4] Without `--wait` it reports once; with `--wait` it polls every second for up to the given minutes. The job ID is valid for 10 days after the deploy started.[^s4] The command can also write code coverage in formats such as cobertura or lcovonly, and JUnit results, into a results directory, which is how CI pipelines publish test reports.[^s4] A deploy that outlives its `--wait` returns its job ID, and `sf project deploy resume` picks it back up.[^s4]

## Monitoring through the Metadata API

`deploy()` returns an AsyncResult ID. A client then calls `checkDeployStatus(id, includeDetails)` in a loop until the result's `done` flag is true; `includeDetails` (API 29.0 and later) adds component and test detail.[^s5] `DeployResult` carries the `status` enum (Pending, InProgress, FinalizingDeploy, FinalizingDeployFailed, Succeeded, SucceededPartial, Failed, Canceling, Canceled), counts of components deployed, component errors and tests run, `stateDetail` naming the component or test class currently processing, and who created or cancelled the job.[^s6] While a deploy is still running, only component failures are populated in the details.[^s6] `numberTestsTotal` is not accurate until tests start, so progress bars built on it should wait for that phase.[^s6]

## Gotchas

Partial success only happens in non-production orgs with `rollbackOnError` set to false; production deployments are all-or-nothing.[^s1][^s6] The single-runner queue means a long validation blocks every other deployment, including change sets and package installs, so schedule large validations outside release windows.[^s1]

## Connections

Status monitoring is part of **application lifecycle management** (`kt:application-lifecycle-management`) and observes jobs submitted through the **Metadata API** (`kt:metadata-api`).[^s5] It is the operational companion to **deployment validation and quick deploy** (`kt:deployment-validation-and-quick-deploy`), since the Quick Deploy button lives on this page, and it covers **change set** (`kt:change-sets`) deployments as well as API ones.[^s1][^s3] Teams usually query it with the **Salesforce CLI** (`kt:salesforce-cli`) inside a **release management** (`kt:release-management`) pipeline, and deployments started from the **Salesforce Extensions for VS Code** (`kt:salesforce-extensions-for-vs-code`) land in the same list.[^s1][^s4] Much of a deployment's runtime and failure detail comes from **Apex testing** (`kt:apex-testing`).[^s1][^s6]

## Sources
[^s1]: Salesforce Help, "Monitor Deployments". https://help.salesforce.com/s/articleView?id=platform.deploy_monitoring.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-11-29)
[^s2]: Salesforce Help, "Cancel an in progress deployment or validation". https://help.salesforce.com/s/articleView?id=000392895&language=en_US&type=1 (accessed 2026-11-29)
[^s3]: Salesforce Help, "Monitor Deployments of Change Sets". https://help.salesforce.com/s/articleView?language=en_US&id=changesets_monitor_deployment.htm&type=5 (accessed 2026-11-29)
[^s4]: Salesforce Developers, "project deploy report". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_deploy_report.html (accessed 2026-11-29)
[^s5]: Salesforce Developers, "checkDeployStatus()". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_checkdeploystatus.htm (accessed 2026-11-29)
[^s6]: Salesforce Developers, "DeployResult". https://developer.salesforce.com/docs/platform/api-metadata/references/result-objects/meta-deployresult.html (accessed 2026-11-29)
