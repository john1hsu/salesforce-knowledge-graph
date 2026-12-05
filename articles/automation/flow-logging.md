---
id: kt:flow-logging
type: Feature
title: Flow Logging
aliases: [flow logs, persistent flow logging, Flow Logs tab, persistent logging for flows, log flow data to Data 360]
domain: automation
summary: >-
  A flow monitoring capability that persists run data for selected flows (completion time, status and errors) in
  Data 360, set up from the Flow Logs tab of the Automation Lightning app and surfaced through reports and dashboards.
release: "Winter '27"
status: current
broader: [kt:flow-builder]
related: [kt:flow-debugging, kt:flow-fault-handling, kt:reports-and-dashboards, kt:process-automation-settings, kt:data-model-objects]
relations:
  - {predicate: dependsOn, object: kt:data-cloud}
  - {predicate: configuredVia, object: kt:automation-lightning-app}
  - {predicate: integratesWith, object: kt:data-model-objects}
  - {predicate: contrastsWith, object: kt:apex-logging-and-debug-logs}
sources:
  - id: s1
    title: "Monitor Flow Performance with Flow Logs"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_ala_flow_logs_tab.htm&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Flow Run DMO (Data Cloud Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.250.0.c360a_api.meta/c360a_api/c360dm_flow_run_dmo.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Find and Fix Flow Errors With Flow Logging | Kate Clicks Through It"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2025/find-and-fix-flow-errors-with-flow-logging-kate-clicks-through-it
    type: official-blog
    accessed: 2026-12-05
  - id: s4
    title: "Managing and Monitoring Flows"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.flow_monitor.htm&type=5
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---
# Flow Logging

Flow Logging is Salesforce's way of keeping a durable record of how individual flows run in production. Once it is set up, each run of an enabled flow is tracked with its completion time, its status and any errors, and that data is stored and persisted in Data 360 rather than in short-lived debug logs.[^s1] Salesforce positions it as a way to find where and why a flow failed without combing through debug logs, and the captured run data can be surfaced in a standard Salesforce report and rolled up into an admin dashboard.[^s3]

## How it works

Setup happens in the **Automation Lightning app**, which must first be turned on with the *Enable the Automation Lightning App* process automation setting. In the app's Flow Logs tab, an admin uses the Enable Flow Logging section to set up Data 360 for the org, and then sets up persistent logging for the org. After that, logging is switched on or off flow by flow, and the tab lists every flow that has persistent logging enabled.[^s1]

Flow Logging sits beside other monitoring tools in Salesforce Help's flow monitoring topic, which also covers element error rates in flows and viewing on-canvas element run data, so it is one part of a broader observability toolkit rather than a replacement for it.[^s4]

## What gets captured

Run data lands in Data 360 data model objects. The Flow Run DMO (API name `ssot__FlowRun__dlm`) describes a single execution of a flow, keyed on Flow Run ID, with a child Flow Element Run object for the individual element executions and a link to the flow version that ran.[^s2] Its documented fields include:

- Completed DateTime, Scheduled DateTime, Flow Run Status and Flow Version, which show when and which version ran.[^s2]
- Primary Record ID and Primary Record Object, identifying the record (for example an Account or Case) the run was about.[^s2]
- Error Reason, Error Description and Stopped Reason, explaining failures and stops; Error Reason values include InternalError and ServiceError.[^s2]

Because the data is in Data 360, it can be reported on and combined with other data there, which is what lets admins build failure reports and dashboards over time.[^s3]

## Limits and gotchas

- Turning on flow logging consumes Data 360 (Data Cloud) credits, so logging every flow has a direct cost.[^s1]
- Data 360 has to be set up in the org before any flow can log persistently.[^s1]
- Permissions: managing flows needs Manage Flow, and logging flow data to Data Cloud needs View All Data.[^s1]
- The Help page gives no retention period or numeric credit rate, so check the Data 360 billing documentation before a wide rollout.[^s1]

## When to use it (and when not)

Use Flow Logging for business-critical flows where you need a persistent history of failures and run times that can be reported on, instead of digging through debug logs after the fact.[^s1][^s3] Because each enabled flow consumes credits, enable it selectively rather than org-wide.[^s1] It is a monitoring tool: Flow Builder's debugging and flow tests remain the build-time loop, and fault paths are still what handle errors at run time, since a log records that a failure happened but does not recover from it.[^s4]

## Connections

Flow Logging is a monitoring feature of **Flow Builder** flows and is configured through the **Automation Lightning App**, which itself depends on a **Process Automation Settings** toggle.[^s1] It **depends on Data 360**, writes into **Data Model Objects** such as Flow Run and Flow Element Run, and feeds **Reports and Dashboards**.[^s2][^s3] It contrasts with **Apex Logging and Debug Logs**, which are transient trace output, and complements **Flow Debugging** and **Flow Fault Handling** in the wider flow monitoring toolkit.[^s4]

## Sources

[^s1]: Salesforce Help, "Monitor Flow Performance with Flow Logs". https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_ala_flow_logs_tab.htm&type=5 (accessed 2026-12-05)
[^s2]: Salesforce Developers, "Flow Run DMO", Data Cloud Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.250.0.c360a_api.meta/c360a_api/c360dm_flow_run_dmo.htm (accessed 2026-12-05)
[^s3]: Salesforce Admins Blog, "Find and Fix Flow Errors With Flow Logging | Kate Clicks Through It". https://admin.salesforce.com/blog/2025/find-and-fix-flow-errors-with-flow-logging-kate-clicks-through-it (accessed 2026-12-05)
[^s4]: Salesforce Help, "Managing and Monitoring Flows". https://help.salesforce.com/s/articleView?language=en_US&id=platform.flow_monitor.htm&type=5 (accessed 2026-12-05)
