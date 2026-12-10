---
id: kt:batch-management
type: Feature
title: Batch Management
aliases: [Salesforce Batch Management, Batch Management job, Batch Management job definition, BatchProcessJobDefinition]
domain: automation
summary: >-
  A Salesforce Industries automation feature that runs an autolaunched flow (or another supported process) over a
  high volume of standard or custom object records in sized, retryable batches, defined as a BatchProcessJobDefinition,
  started by an invocable action and tracked in Monitor Workflow Services.
release: "Winter '27"
status: current
broader: [kt:process-automation, kt:salesforce-industries]
related: [kt:data-processing-engine, kt:schedule-triggered-flow, kt:invocable-actions-api, kt:apex-flex-queue, kt:governor-limits]
relations:
  - {predicate: dependsOn, object: kt:autolaunched-flow}
  - {predicate: alternativeTo, object: kt:batch-apex}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: queriedWith, object: kt:tooling-api}
  - {predicate: consumedBy, object: kt:loyalty-management}
  - {predicate: integratesWith, object: kt:monitor-workflow-services}
sources:
  - id: s1
    title: "Batch Management (Industries Common Resources Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/batch_management_dev_overview.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "Batch Management (Loyalty Management Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/batch_management_dev_overview.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "BatchProcessJobDefinition (Metadata API type, Loyalty Management Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/meta_batchprocessjobdefinition.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Batch Job Actions (Loyalty Management Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/batch_mgt_actions_batch_job.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "Submit Failed Records Batch Job (Loyalty Management Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/actions_obj_submit_failed_records_batchjob.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s6
    title: "Monitor Workflow Services (Industries Common Resources Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/monitor_workflow_services_dev_overview.htm
    type: official-docs
    accessed: 2026-12-10
created: 2026-12-10
---

# Batch Management

Batch Management is a Salesforce automation feature for processing a high volume of standard and custom object records through scheduled flows.[^s1] Instead of letting one flow interview touch every record in a single pass, an admin defines a **Batch Management job**: which records to select, which process to run on each one, how many records go into each batch, and how failures are retried. Salesforce describes the feature as three Tooling API objects, a standard object, a Metadata API type and an invocable action, which together let you view, create, edit and run jobs.[^s1][^s2] It ships with industry clouds: the Loyalty Management guide lists it for Enterprise, Unlimited and Performance Editions with Loyalty Management, Manufacturing Cloud, Rebate Management or Accounting Subledger.[^s2]

## How it works

A job is stored as the **BatchProcessJobDefinition** metadata type (file suffix `.batchProcessJobDefinition`), available in API version 51.0 and later.[^s3] Its main settings are:

- **type** and **executionProcessApiName**: the process each record runs through. For a Flow job, this is an active flow's API name.[^s3]
- **flowInputVariable**: the flow input variable that receives the ID identifying each record.[^s3]
- **dataSource**: the source object, filter conditions and sort order that pick the records.[^s3]
- **batchSize**, **retryCount** and **retryInterval**: batch sizing and automatic retry settings, covered under limits.[^s3]
- **processGroup** and **status**: the team the job belongs to, and whether the job is Active or Inactive.[^s3]

Besides Flow, the `type` picklist lists many industry processes, among them Data Processing Engine (`Calc`), `LoyaltyProgramProcess`, `DecisionTableRefresh` and invoice runs.[^s3] Jobs are read through the Tooling API, and the standard object BatchProcessJobDefinitionView lists every batch job in the org, file-based jobs included.[^s1]

To run a job, a flow or an external client calls the **Batch Job** invocable action (REST path `actions/custom/batchJobAction`). The action takes the job definition plus any input variables the flow expects, runs asynchronously and returns a `batchJobId`.[^s4] A common design is a schedule-triggered flow that simply invokes the action on a timetable, which matches the feature's stated purpose of processing records in scheduled flows.[^s1][^s4]

## Monitoring and failed records

Runs are tracked in **Monitor Workflow Services**, which covers both Batch Management jobs and Data Processing Engine definitions.[^s6] A run is broken into parts. While it runs you can see each part, and afterwards you can see its status and the records that weren't processed. These are stored in the BatchJob, BatchJobPart and BatchJobPartFailedRecord objects, which don't appear in Object Manager.[^s6] The **Submit Failed Records Batch Job** action (`submitFailedRecordsBatchJob`, API 52.0 and later) reruns only the chosen failed record IDs from a parent batch job instead of the whole job.[^s5]

## Limits and gotchas

- `batchSize` is required. Flow-type jobs accept up to 2,000 records and Loyalty Program Process jobs up to 250.[^s3]
- `retryCount` accepts 1 to 3, and `retryInterval` accepts 1,000 to 10,000 milliseconds.[^s3]
- `masterLabel` holds up to 80 characters and `description` up to 255.[^s3]
- The metadata reference says database-based Apex classes let a job place more than 5 jobs in a queue.[^s3]
- The Batch Job action always needs a request body. With no flow inputs, send an empty input object.[^s4]
- The flow must be active, and the metadata type requires a Loyalty Management or Rebate Management license.[^s3]

## When to use it (and when not)

Batch Management suits admins who already express per-record logic as an autolaunched flow and need it applied to more records than one scheduled flow run should handle. It adds sized batches, automatic retries, per-part monitoring and failed-record resubmission without code.[^s1][^s3][^s5] Batch Apex is still the better fit when you need custom chunking, complex Apex logic or an org without an industry-cloud license. **Data Processing Engine**, which Batch Management can also run as its `Calc` job type, is the sibling tool for data transformations rather than per-record flow logic.[^s3][^s6]

## Connections

Batch Management belongs to **process automation** and the **Salesforce Industries** portfolio whose licenses unlock it.[^s2] It **depends on autolaunched flows** for its per-record logic and is usually started from a **schedule-triggered flow** or through the **Invocable Actions API**.[^s1][^s4] It is **configured via the Metadata API** and **queried with the Tooling API**.[^s1][^s3] **Loyalty Management** consumes it for program processes.[^s3] It shares **Monitor Workflow Services** with its sibling, **Data Processing Engine**.[^s6] It is a declarative **alternative to Batch Apex**, and its queueing touches the **Apex flex queue**. Like Batch Apex, it exists to keep large jobs inside **governor limits**.[^s3]

## Sources

[^s1]: Salesforce, "Batch Management (Industries Common Resources Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/batch_management_dev_overview.htm (accessed 2026-12-10)
[^s2]: Salesforce, "Batch Management (Loyalty Management Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/batch_management_dev_overview.htm (accessed 2026-12-10)
[^s3]: Salesforce, "BatchProcessJobDefinition (Metadata API type)". https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/meta_batchprocessjobdefinition.htm (accessed 2026-12-10)
[^s4]: Salesforce, "Batch Job Actions". https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/batch_mgt_actions_batch_job.htm (accessed 2026-12-10)
[^s5]: Salesforce, "Submit Failed Records Batch Job". https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/actions_obj_submit_failed_records_batchjob.htm (accessed 2026-12-10)
[^s6]: Salesforce, "Monitor Workflow Services (Industries Common Resources Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/monitor_workflow_services_dev_overview.htm (accessed 2026-12-10)
