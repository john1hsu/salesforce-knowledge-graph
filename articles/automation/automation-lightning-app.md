---
id: kt:automation-lightning-app
type: Tool
title: Automation Lightning App
aliases: [Automation app, Automation App Home, Enable the Automation Lightning App, enableFlowsLightningApp]
domain: automation
summary: >-
  A standard Lightning app, introduced in Summer '24 and turned on from Process Automation Settings, that gives admins
  one place outside Setup to create, find, monitor and troubleshoot flows and orchestrations, track failed and paused
  flow interviews, and set up Flow Logging.
release: "Winter '27"
status: current
broader: [kt:flow-builder, kt:lightning-apps]
related: [kt:flow-logging, kt:wait-elements, kt:flow-debugging, kt:flow-orchestrator, kt:approval-processes, kt:flow-templates]
relations:
  - {predicate: configuredVia, object: kt:process-automation-settings}
  - {predicate: partOf, object: kt:process-automation}
  - {predicate: integratesWith, object: kt:data-cloud}
sources:
  - id: s1
    title: "Monitor Flow Performance with Flow Logs"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_ala_flow_logs_tab.htm&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "FlowSettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-flowsettings.html
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Flow Enhancements | Summer '24 Be Release Ready"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2024/flow-enhancements-summer-24-be-release-ready
    type: official-blog
    accessed: 2026-12-05
  - id: s4
    title: "Unlock New Automation Possibilities With Spring '25 Flow Features | Be Release Ready"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2025/unlock-new-automation-possibilities-with-spring-25-flow-features-be-release-ready
    type: official-blog
    accessed: 2026-12-05
  - id: s5
    title: "Accelerate Automation With Summer '25 Flow Features | Be Release Ready"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2025/accelerate-automation-with-summer-25-flow-features-be-release-ready
    type: official-blog
    accessed: 2026-12-05
  - id: s6
    title: "Salesforce Spring '25 Release Notes (PDF)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/254/latest/en-us/sfdc/pdf/salesforce_spring25_release_notes.pdf
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# Automation Lightning App

The **Automation Lightning App** (usually just "the Automation app") is a standard Lightning app for working with
Salesforce Flow outside the Setup menu. Salesforce introduced it in Summer '24 as a full Lightning app for managing
flows, where admins can search and filter flows and build their own list views.[^s3] Since then it has grown into
the main console for flow operations: creating flows, monitoring interviews, and configuring Flow Logging.[^s4][^s1]

## What it does

The Metadata API describes the app's scope directly: users with the right permissions use it to create, manage and
monitor flows, orchestrations and flow approval processes, track flow interviews, browse available actions, and
configure flow logging.[^s2] Salesforce Help organizes the app's documentation around tabs including Automation App
Home, Flows, Tags, Orchestrations, Integrations and Flow Logs, and covers flow approval process dependencies in a
separate Approvals app.[^s1]

Its main capabilities, roughly in the order Salesforce added them:

- **Flow list management.** Searchable, filterable flow lists with custom list views, which the Setup Flows page didn't offer.[^s3]
- **Interview monitoring.** Spring '25 added a view of all failed and paused flow interviews in the app.[^s6] Admins can check each interview's status and error message and resume paused interviews from there.[^s4]
- **Create New Flow experience.** Spring '25 added a new create dialog with search, filtering and an Einstein option for generating a flow.[^s4] Summer '25 extended it, opening it from both Setup and the Automation app with categories plus frequently used flow types and templates.[^s5]
- **Flow Logs tab.** The Enable Flow Logging section sets up Data 360 for the org, then turns on persistent logging. A list shows the flows whose run data (completion time, status, errors) is being kept.[^s1]

## Enabling it and who can use it

The app is off until an admin selects **Enable the Automation Lightning App** in Setup on the Process Automation
Settings page; it is available in Lightning Experience.[^s1] In metadata the switch is the `enableFlowsLightningApp`
boolean on `FlowSettings`, which the Metadata API guide lists as introduced in API version 68.0 (Winter '27).[^s2] Turning
the app on doesn't grant flow access by itself. Opening, creating, editing, activating or deactivating flows with every
flow type and feature needs the **Manage Flow** permission, and logging flow data to Data 360 also needs **View All
Data**.[^s1] The Summer '25 create-flow dialog needed no changes to user permissions.[^s5]

## Limits and gotchas

- **Settings-as-code timing.** Because `enableFlowsLightningApp` only appears at API version 68.0, a deployment pinned to an older API version can't carry the setting.[^s2]
- **Chart visibility.** `isManageFlowRequiredForAutomationCharts` (default false) limits the full set of Automation Home charts (beta) to Manage Flow users. With it on, users with only View Setup and Configuration see just one chart, Total Started Automations by Process Type.[^s2]
- **Logging costs credits.** Turning on Flow Logging from the Flow Logs tab consumes Data Cloud credits, so pick the logged flows deliberately.[^s1]
- **Pause and resume depend on other settings.** Separate Process Automation Settings control whether screens show a Pause button and whether users can resume interviews shared with them.[^s2]

## When to use it

Use the Automation app as the day-to-day home for flow operations: finding a flow among hundreds, triaging failed or
paused interviews after a release, and switching on persistent logging for business-critical autolaunched
processes.[^s4][^s1][^s5] Flow Builder is still where flows are designed and debugged; the app is the inventory and
monitoring layer around it.[^s3][^s4]

## Connections

The app is a Lightning app built around **Flow Builder**, so its broader nodes are Flow Builder and **Lightning
Apps**.[^s3] It is **configured via Process Automation Settings**, where the enabling switch lives, and it is part of
the **process automation** toolset, covering flows, orchestrations (see **Flow Orchestrator**) and flow approval
processes (see **Approval Processes**).[^s1][^s2] Its Flow Logs tab is where **Flow Logging** is set up, and that
feature **integrates with Data 360**.[^s1] Its monitoring view of paused and failed interviews ties it to **Wait
elements**, which pause interviews, and to **flow debugging**, while the create dialog surfaces **flow
templates**.[^s6][^s4][^s5]

## Sources

[^s1]: Salesforce Help, "Monitor Flow Performance with Flow Logs". https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_ala_flow_logs_tab.htm&type=5 (accessed 2026-12-05)
[^s2]: Salesforce Developers, "FlowSettings" (Metadata API Developer Guide). https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-flowsettings.html (accessed 2026-12-05)
[^s3]: Salesforce Admins Blog, "Flow Enhancements | Summer '24 Be Release Ready". https://admin.salesforce.com/blog/2024/flow-enhancements-summer-24-be-release-ready (accessed 2026-12-05)
[^s4]: Salesforce Admins Blog, "Unlock New Automation Possibilities With Spring '25 Flow Features". https://admin.salesforce.com/blog/2025/unlock-new-automation-possibilities-with-spring-25-flow-features-be-release-ready (accessed 2026-12-05)
[^s5]: Salesforce Admins Blog, "Accelerate Automation With Summer '25 Flow Features". https://admin.salesforce.com/blog/2025/accelerate-automation-with-summer-25-flow-features-be-release-ready (accessed 2026-12-05)
[^s6]: Salesforce, "Salesforce Spring '25 Release Notes" (Flow Management: monitor all failed and paused flow interviews from the Automation Lightning app). https://resources.docs.salesforce.com/254/latest/en-us/sfdc/pdf/salesforce_spring25_release_notes.pdf (accessed 2026-12-05)
