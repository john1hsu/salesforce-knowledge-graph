---
id: kt:flow-global-variables
type: Feature
title: Flow Global Variables
aliases: [global variables in flow, $Flow global variable, $Record global variable, $Record__Prior, "Running Flow Interview resource"]
domain: automation
summary: >-
  Built-in values that Salesforce supplies to every flow without a resource being created, such as the running
  user, the org, the current interview, custom labels and, in triggered flows, the triggering record.
release: "Winter '27"
status: current
broader: [kt:flow-builder]
related: [kt:flow-formula-resources, kt:flow-run-context, kt:flow-stages, kt:custom-labels, kt:custom-permissions, kt:custom-settings]
relations:
  - {predicate: contrastsWith, object: kt:flow-variables}
  - {predicate: consumedBy, object: kt:record-triggered-flow}
  - {predicate: consumedBy, object: kt:flow-fault-handling}
  - {predicate: consumedBy, object: kt:flow-orchestrator}
sources:
  - id: s1
    title: "$Flow Global Variables Resource"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.flow_ref_resources_system_variables.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "$Flow Global Variables Flow Orchestration Resource"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.orchestrator_ref_resources_system_variables.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Make the Most of Global Variables and Values"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/global-variables-values
    type: official-learning
    accessed: 2026-12-16
  - id: s4
    title: "Handle Flow Errors with Fault Paths"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-implementation-2/handle-flow-errors-with-fault-paths
    type: official-learning
    accessed: 2026-12-16
  - id: s5
    title: "Global Variables in Flow"
    publisher: Salesforce Time
    url: https://salesforcetime.com/2021/04/21/global-variables-in-flow/
    type: community
    accessed: 2026-12-16
  - id: s6
    title: "10 Salesforce Flow Formula Limitations and How to Solve Them"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/10-salesforce-flow-formula-limitations-and-how-to-solve-them/
    type: partner
    accessed: 2026-12-16
created: 2026-12-16
---

# Flow Global Variables

Global variables are values the platform hands to a flow ready-made. You don't create them, and in general you can't change what they hold; you only reference them where a value of a compatible type is accepted.[^s3] They answer questions such as who is running this flow, when it is running, which org it is in, and which record set it off, without a Get Records element or a hard-coded value.[^s3]

## The main groups

Flow Builder's resource picker shows friendly labels, while merge fields and formulas use the `$` names. "Running Flow Interview > FaultMessage", for example, is written `{!$Flow.FaultMessage}`.[^s4]

- **Running user** (`$User`, `$UserRole`, `$Profile`): the user's fields, such as name, email and manager ID, plus details of their role and profile.[^s3][^s5]
- **Running org** (`$Organization`): what the Company Information page in Setup holds, such as the org's name and address.[^s3][^s5]
- **Triggering record** (`$Record`): the record that started a triggered flow, which the flow can also use to update that record and its related records.[^s3]
- **Prior record** (`$Record__Prior`): the field values as they stood before the update, for comparison with `$Record` in a record-triggered flow.[^s6]
- **Custom labels** (`$Label`): usable wherever text is accepted, and shown in the user's own language when a translation exists.[^s3][^s5]
- **Access and settings** (`$Permission`, `$Setup`): custom permissions and hierarchy custom settings. List custom settings aren't reachable this way.[^s5]
- **Interview** (`$Flow`): facts about the running interview itself, covered next.[^s1]

A 2021 community inventory also lists `$Api` for API URLs and the session ID, `$System` for the fixed origin date 1900-01-01 used in offset calculations, and `$Client`, which it describes as limited to Decision elements in Lightning Scheduler flows.[^s5]

## Inside `$Flow`

Salesforce Help documents these values. Most are set by the system, but a few can be set with an Assignment, so "read-only" isn't quite true of the whole family:[^s1]

- `CurrentDate` and `CurrentDateTime` are evaluated when the element that references them runs, not when the flow starts.[^s1][^s2]
- `InterviewStartTime` is fixed at the start. In a subflow it reflects when the outermost flow began.[^s1]
- `FaultMessage` carries the system's error text for troubleshooting.[^s1][^s2]
- `InterviewGuid` uniquely identifies the interview. Help's example uses it to find and delete paused interviews that hold personal data.[^s1]
- `CurrentRecord` is assignable. It holds one record ID, and links the interview to that record when the interview is paused.[^s1]
- `CurrentStage` and `ActiveStages` track progress through a staged screen flow, and can be updated by Assignment.[^s1]

## Limits and gotchas

- **Role and profile return IDs by default.** The plain role or profile value on the running user is only an ID. Use the role's DeveloperName or the profile's Name instead, because IDs can differ between sandboxes and production.[^s3]
- **Types must match.** A date/time field needs a date or date/time global variable, for example.[^s3]
- **Custom metadata isn't included.** Trailhead says to read custom metadata records with Get Records, using the object name that ends in `__mdt`.[^s3]
- **Prior values depend on the trigger.** `$Record__Prior` is offered only when the flow runs on update, or on create or update. On a create, all its values are null, so test for that before comparing.[^s5]
- **A bad `CurrentRecord` breaks pausing.** If the assigned value isn't a single valid ID, the interview fails to pause. All custom objects and most standard objects are supported.[^s1]
- **Orchestrations differ.** Flow Orchestration exposes most of the same `$Flow` values, but Help marks `CurrentStage` as unsupported there.[^s2]
- **Fault text is technical.** Trailhead shows raw output such as a `REQUIRED_FIELD_MISSING` error, so wrap it in plain instructions when end users will see it.[^s4]

## When to use them

Reach for a global variable first when the value describes the context of the run: the user, the org, the moment or the trigger. It saves a query and removes a hard-coded ID that might break after deployment.[^s3] Use a flow variable instead when the flow must calculate, collect or pass on a value, since you define that resource yourself and control its contents. Use a Get Records element when you need records the globals don't reach, including custom metadata.[^s3]

A typical pattern compares `$Record.FieldName` with `$Record__Prior.FieldName` to act only when a field really changed.[^s6] Another places `$Flow.FaultMessage` on a screen in the fault path, next to the values the user entered, so that support staff can see what failed.[^s4]

## Connections

Global variables are a resource family within **Flow Builder** and **contrast with flow variables**, which the builder creates and the flow can change.[^s3] **Record-triggered flows** consume `$Record` and `$Record__Prior`.[^s3][^s6] **Flow fault handling** consumes `$Flow.FaultMessage`.[^s4] **Flow Orchestrator** has its own documented subset of `$Flow`.[^s2] **Flow stages** surface at run time through `CurrentStage` and `ActiveStages`.[^s1] **Custom labels**, **custom permissions** and hierarchy **custom settings** are defined elsewhere in Setup and reach a flow through `$Label`, `$Permission` and `$Setup`.[^s5] **Flow run context** matters because `$User` describes the user who caused the flow to run, and **flow formula resources** are a common place to reference these values.[^s5][^s6]

## Sources
[^s1]: Salesforce Help, "$Flow Global Variables Resource". https://help.salesforce.com/s/articleView?language=en_US&id=platform.flow_ref_resources_system_variables.htm&type=5 (accessed 2026-12-16)
[^s2]: Salesforce Help, "$Flow Global Variables Flow Orchestration Resource". https://help.salesforce.com/s/articleView?id=sf.orchestrator_ref_resources_system_variables.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s3]: Trailhead, "Make the Most of Global Variables and Values". https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/global-variables-values (accessed 2026-12-16)
[^s4]: Trailhead, "Handle Flow Errors with Fault Paths". https://trailhead.salesforce.com/content/learn/modules/flow-implementation-2/handle-flow-errors-with-fault-paths (accessed 2026-12-16)
[^s5]: Salesforce Time, "Global Variables in Flow". https://salesforcetime.com/2021/04/21/global-variables-in-flow/ (accessed 2026-12-16)
[^s6]: Salesforce Ben, "10 Salesforce Flow Formula Limitations and How to Solve Them". https://www.salesforceben.com/10-salesforce-flow-formula-limitations-and-how-to-solve-them/ (accessed 2026-12-16)
