---
id: kt:monitor-workflow-services
type: Feature
title: Monitor Workflow Services
aliases: [MWS, Monitor Workflow Services page, batch job run monitoring, BatchJob object]
domain: automation
summary: >-
  The Salesforce Industries Setup page and shared data model (BatchJob, BatchJobPart, BatchJobPartFailedRecord)
  that track every Batch Management job and Data Processing Engine run, show each part's progress and failed records,
  and let admins cancel in-progress runs or resubmit failed records.
release: "Winter '27"
status: current
broader: [kt:process-automation, kt:salesforce-industries]
related: [kt:batch-management, kt:data-processing-engine, kt:apex-flex-queue, kt:deployment-status-monitoring]
relations:
  - {predicate: integratesWith, object: kt:batch-management}
  - {predicate: integratesWith, object: kt:data-processing-engine}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: consumedBy, object: kt:loyalty-management}
sources:
  - id: s1
    title: "Monitor Workflow Services (Industries Common Resources Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/monitor_workflow_services_dev_overview.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "Monitor Your Batch Jobs"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=ind.task_monitor_batches.htm&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Key Batch Management Terms"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.concept_batch_key_terms.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "Cancel a Batch Job Run"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=ind.task_cancel_batch_job_run.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "Submit Failed Records"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=ind.task_submit_failed_records.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s6
    title: "Things to Keep in Mind While Using Batch Management"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=ind.concept_batch_management_limits.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# Monitor Workflow Services

**Monitor Workflow Services** (MWS) is the monitoring layer that Salesforce Industries uses for its two batch-style automation engines: **Batch Management** jobs and **Data Processing Engine** (DPE) definition runs. It is both a set of standard objects and a Setup page. While a run is in progress you can follow each of its parts; once it finishes you see its final status and the records it could not process.[^s1]

## How it works

Salesforce documents three standard objects behind MWS, each available from API version 51.0:[^s1]

- **BatchJob**: one instance of a batch job run, whether it is running or has already run.[^s1]
- **BatchJobPart**: one slice of a run. A run is split into parts so records process faster within platform limits.[^s1][^s3]
- **BatchJobPartFailedRecord**: a record that a job part could not process successfully.[^s1]

These objects do not appear in Object Manager. MWS is documented for Enterprise, Unlimited and Performance Editions in orgs that have DPE or Batch Management, and it works only in Lightning Experience.[^s1]

To open it, go to **Setup**, type *Monitor Workflow Services* in Quick Find and select it. The list shows every batch job run instance to date, and each run has the same name as its batch job. A run record has three tabs. **Details** shows the parameters, **Tasks** has one entry per job part, and **Failed Records** lists the records that were not processed.[^s2] Salesforce's terms page gives an example of how runs are split: 500 records with a batch size of 50 produce 10 parts, and a part can hold up to 2,000 records.[^s3]

## Actions and their gotchas

- **Cancel Run** stops an in-progress run. Only parts that have not started are cancelled. Completed parts are not rolled back, and you can't cancel a run after it completes.[^s4]
- While in-progress parts finish, the run shows **Canceling**, then **Canceled**. Depending on licenses, some process types skip the Canceling status.[^s4]
- **Submit Failed Records** resubmits all failed records, or up to 200 selected ones, as a new run. Each resubmitted record's status changes from Failed to Resubmitted.[^s5]
- If resubmitted records fail again, you can't resubmit them from the original run. Work from the new batch job that the resubmission created.[^s5]
- A job part is retried automatically up to three times, 1,000 to 10,000 milliseconds apart.[^s3]

Batch Management doesn't let you rerun a completed batch job, run more than five batch jobs at the same time, or see details of successfully processed records. That last limit is why MWS focuses on run status and failures, not on per-record success logs.[^s6]

## When to use it

Use MWS whenever a Batch Management job or a DPE definition runs. Examples include loyalty point processing, rebate aggregation, and scheduled flows that run over large record volumes. It is the first place to check status, cancel a runaway run, or resubmit failures after fixing the data.[^s1][^s2] Its documented scope is DPE definitions and Batch Management jobs, so Batch Apex and other asynchronous Apex are still monitored through the platform's own Apex job tooling.[^s1]

## Connections

MWS sits under **process automation** and the **Salesforce Industries** toolset, and it **integrates with** both engines it monitors. **Batch Management** creates a run record in MWS every time a job runs, and **Data Processing Engine** definition runs share the same data model.[^s1][^s2] Users need the right permission set to run, monitor, cancel and resubmit jobs, so it **depends on permission sets**. **Loyalty Management** is one of the industry clouds whose documentation covers it. It is related to the **Apex flex queue** and **deployment status monitoring**, which are the platform's other job-monitoring surfaces for Apex jobs and deployments.

## Sources

[^s1]: Salesforce Developers, "Monitor Workflow Services" (Industries Common Resources Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.industries_reference.meta/industries_reference/monitor_workflow_services_dev_overview.htm (accessed 2026-12-12)
[^s2]: Salesforce Help, "Monitor Your Batch Jobs". https://help.salesforce.com/s/articleView?language=en_US&id=ind.task_monitor_batches.htm&type=5 (accessed 2026-12-12)
[^s3]: Salesforce Help, "Key Batch Management Terms". https://help.salesforce.com/s/articleView?id=sf.concept_batch_key_terms.htm&language=en_US&type=5 (accessed 2026-12-12)
[^s4]: Salesforce Help, "Cancel a Batch Job Run". https://help.salesforce.com/s/articleView?id=ind.task_cancel_batch_job_run.htm&language=en_US&type=5 (accessed 2026-12-12)
[^s5]: Salesforce Help, "Submit Failed Records". https://help.salesforce.com/s/articleView?id=ind.task_submit_failed_records.htm&language=en_US&type=5 (accessed 2026-12-12)
[^s6]: Salesforce Help, "Things to Keep in Mind While Using Batch Management". https://help.salesforce.com/s/articleView?id=ind.concept_batch_management_limits.htm&language=en_US&type=5 (accessed 2026-12-12)
