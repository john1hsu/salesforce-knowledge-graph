---
id: kt:external-system-change-triggered-flow
type: Feature
title: External System Change-Triggered Flow
aliases: [external system change-triggered flows, External System Change-Triggered flow type]
domain: automation
summary: >-
  The Flow type that starts automation when data changes in a connected outside system such as NetSuite or Jira. A
  MuleSoft for Flow: Integration connector polls the system on a schedule and launches the flow for new or changed
  records.
release: "Winter '27"
status: current
broader: [kt:flow-builder, kt:process-automation]
related: [kt:record-triggered-flow, kt:schedule-triggered-flow, kt:platform-event-triggered-flow, kt:wait-elements, kt:flow-fault-handling]
relations:
  - {predicate: requiresLicense, object: kt:mulesoft-for-flow-integration}
  - {predicate: configuredVia, object: kt:automation-lightning-app}
  - {predicate: alternativeTo, object: kt:platform-event-triggered-flow}
sources:
  - id: s1
    title: "Get Started with MuleSoft for Flow: Integration"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_flow_get_started_mfi.htm&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "Create a Flow with a Connector as an Action"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_build_flow_esct_third_party_as_action.htm&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Connecting with External Systems and Data"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.flow_build_data_integrate.htm&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "Explore New Integration Features for Winter '26 Release (Salesforce Architect Certification Maintenance)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-architect-certification-maintenance-winter-26/discover-whats-new-with-integration-for-winter-26
    type: official-learning
    accessed: 2026-12-12
  - id: s5
    title: "Maintain Your MuleSoft Hyperautomation Developer Certification for Winter '26"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/mulesoft-hyperautomation-developer-certification-maintenance-winter-26/maintain-your-mulesoft-hyperautomation-developer-certification-for-winter-26
    type: official-learning
    accessed: 2026-12-12
created: 2026-12-12
---

# External System Change-Triggered Flow

An **External System Change-Triggered Flow** is the Flow type that starts automation when something changes in a system outside Salesforce, rather than when a Salesforce record changes or a clock ticks.[^s3][^s4] You pick a prebuilt MuleSoft for Flow: Integration connector, tell Salesforce which system to watch, and the flow runs when that system reports something new. Trailhead's example is a new NetSuite contact that creates a Salesforce lead.[^s4] Jira issues and NetSuite records are the other common examples in the documentation.[^s1][^s5]

## How it works

The trigger is a **poller**, not a push. The connector fetches records from the external system on the schedule you choose and launches the flow for what it finds.[^s1][^s4] Two settings shape the trigger. **Polling frequency** controls how often the flow checks for updates, trading response speed against usage.[^s1][^s5] **Trigger conditions** let you define AND/OR logic on the external system's trigger fields, so the flow runs only when certain fields change and fewer API calls are made.[^s1][^s5]

Connections hold the authentication to the outside system. You can create a connection while building the flow in Flow Builder or in the Automation Lightning app, but you can edit or delete it only in the Automation app, on its Connections tab.[^s1][^s4] One connection can be reused across many flows. Because of that, changes to a connection take effect at once in every active flow that uses it, and a connection that any flow uses can't be deleted.[^s1][^s4]

To get started, an admin enables the Automation Lightning App in Process Automation Settings, opens the app's Integrations tab, and chooses a connector to use as a trigger, as an action, or through a template.[^s1] Connector minor and patch versions update automatically, but major versions need a manual upgrade.[^s5]

## Licensing and permissions

The flow type depends on the **MuleSoft for Flow: Integration** add-on; Professional Edition orgs also need the API access add-on.[^s1][^s2] To create and edit these flows in the Automation app regardless of sharing settings, a user needs Manage Flow, or Create or Edit Flows plus View Flows plus View All Non-Admin Flows.[^s1][^s2] Creating and managing connections takes the separate **Manage Integration Connections** permission, which Trailhead advises granting only to people who need it.[^s2][^s4]

## Limits and gotchas

- **Polling, not real time**: changes are picked up on the next poll, so this is near-real-time at best; tune the frequency to how fresh the data must be.[^s1][^s4]
- **Automatic deactivation**: when a poll fails, the flow retries up to 3 consecutive times; after the third consecutive poller failure the flow is deactivated, and you must fix the cause and reactivate it manually.[^s1]
- **No fault path before execution**: if the poller fails before the flow starts, there is no fault path at the Start element to catch it, so monitor activation status as well as flow errors.[^s1]
- **Payload size**: a poll response over 128,000 characters, counting data and metadata, exceeds the payload limit.[^s1]
- **Write-then-read timing**: Salesforce Help suggests a Wait element of about 1 minute after a connector Create, Update or Delete action, so the external system has settled before later steps.[^s2]

## When to use it

Use it when an admin-owned process should react to events in a business system that has a MuleSoft for Flow connector, such as ERP, project-tracking or service tools, and polling latency is acceptable.[^s1][^s4] If the source system can publish events to Salesforce itself, a platform event-triggered flow reacts to pushed messages instead of polling. If the change happens in Salesforce, a record-triggered flow is the right start; for fixed timetables, a schedule-triggered flow fits.[^s3]

## Connections

It is one of the flow types built in `kt:flow-builder` and part of `kt:process-automation`, alongside `kt:record-triggered-flow` and `kt:schedule-triggered-flow`.[^s3] It **requires the license** for `kt:mulesoft-for-flow-integration`, whose connectors supply both the trigger and outbound actions.[^s1][^s2] Its connections are **configured via** the `kt:automation-lightning-app`.[^s1] It is an **alternative to** `kt:platform-event-triggered-flow`: poll the outside system versus let it push events in.[^s1][^s4] Its connector actions pair with `kt:wait-elements` for timing, and poller failures make `kt:flow-fault-handling` and activation monitoring important.[^s1][^s2]

## Sources

[^s1]: Salesforce Help, "Get Started with MuleSoft for Flow: Integration". https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_flow_get_started_mfi.htm&type=5 (accessed 2026-12-12)
[^s2]: Salesforce Help, "Create a Flow with a Connector as an Action". https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_build_flow_esct_third_party_as_action.htm&type=5 (accessed 2026-12-12)
[^s3]: Salesforce Help, "Connecting with External Systems and Data". https://help.salesforce.com/s/articleView?id=platform.flow_build_data_integrate.htm&type=5 (accessed 2026-12-12)
[^s4]: Trailhead, "Explore New Integration Features for Winter '26 Release". https://trailhead.salesforce.com/content/learn/modules/salesforce-architect-certification-maintenance-winter-26/discover-whats-new-with-integration-for-winter-26 (accessed 2026-12-12)
[^s5]: Trailhead, "Maintain Your MuleSoft Hyperautomation Developer Certification for Winter '26". https://trailhead.salesforce.com/content/learn/modules/mulesoft-hyperautomation-developer-certification-maintenance-winter-26/maintain-your-mulesoft-hyperautomation-developer-certification-for-winter-26 (accessed 2026-12-12)
