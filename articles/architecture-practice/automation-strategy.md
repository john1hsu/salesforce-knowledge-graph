---
id: kt:automation-strategy
type: Concept
title: Automation Strategy
aliases: [Salesforce automation strategy, org automation strategy, record-triggered automation strategy, automation design standards]
domain: architecture-practice
summary: >-
  The org-wide plan an architect sets for how business logic is automated on Salesforce: which tool owns each
  object's record-triggered logic (Flow, Apex or a hybrid) based on automation density, how many entry points an
  object gets, how they are ordered, bypassed, named, tested and logged, and how legacy workflow rules and processes
  are retired.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs, kt:salesforce-governance]
related: [kt:process-automation, kt:declarative-vs-programmatic-development, kt:record-triggered-flow, kt:trigger-framework-pattern, kt:flow-trigger-explorer]
relations:
  - {predicate: dependsOn, object: kt:order-of-execution}
  - {predicate: dependsOn, object: kt:custom-permissions}
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Record-Triggered Automation (Platform Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/decision-guides/guide/record-triggered
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "Salesforce Record-Triggered Automation: Apex or Flow?"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/record-triggered-automation-apex-or-flow
    type: official-blog
    accessed: 2026-12-30
  - id: s3
    title: "Planning for Flow Success: Building Automation That Scales"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2025/planning-for-flow-success-building-automation-that-scales
    type: official-blog
    accessed: 2026-12-30
  - id: s4
    title: "Understand Automation Changes in Salesforce (Migrate Workflows and Processes to Flows)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/migrate-workflows-and-processes-to-flows/understand-automation-changes
    type: official-learning
    accessed: 2026-12-30
  - id: s5
    title: "Automate This! — Tom Hoffman's 'One Per Object' Flow Design Pattern"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2022/automate-this-tom-hoffmans-one-per-object-flow-design-pattern
    type: official-blog
    accessed: 2026-12-30
  - id: s6
    title: "Automate This! — Narender Singh's 'Multiple Flows Per Object' Flow Design Pattern"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2022/automate-this-narender-singhs-multiple-flows-per-object-flow-design-pattern
    type: official-blog
    accessed: 2026-12-30
created: 2026-12-30
---

# Automation Strategy

An automation strategy is the set of org-wide decisions that keeps Salesforce automation predictable as it grows: which tool owns the record-triggered logic on each object, how many entry points that object has, and the standards for ordering, bypassing, naming, testing and error handling. Salesforce's architect guidance frames the core choice not by who builds the automation (admin or developer) but by the **automation density** of the object.[^s1][^s2] With Workflow Rules and Process Builder now disabled and Flow positioned as the main automation tool, the strategy is also how an org retires those legacy tools.[^s4]

## Choosing the tool by automation density

The Record-Triggered Automation decision guide measures density on three dimensions: how many automations act on the object, how much record volume they process, and how far their downstream DML sprawls.[^s1] Its rough bands are:[^s1]

- **Low density:** fewer than 15 automations, up to one downstream DML, UI-driven or 1–200 records. Record-triggered Flow fits.[^s1]
- **Medium density:** 15–30 automations, two to four downstream DML operations, some recursion risk. Use a hybrid where Flow orchestrates invocable Apex.[^s1]
- **High density:** more than 30 automations, five or more downstream DML operations, and bulk loads of thousands of records. Use Apex triggers.[^s1]

The guide calls Flow the right default for most teams and keeps Apex for high density, high performance or fine transaction control; Flow can't use savepoints, rollback or partial-success DML.[^s1] The companion Salesforce blog counts legacy processes and workflow rules toward an object's quantity, treats a cascade touching five or more related objects as a high-density signal, and suggests decoupling such cascades with Change Data Capture or asynchronous paths.[^s2] It recommends running a density assessment on busy objects such as Account, Case and Lead, then consolidating each on one approach.[^s2]

## Entry points per object

The decision guide's rule is one entry point per object: don't split an object's record-triggered logic between Flow and Apex triggers, and keep a single Apex trigger per object because trigger order isn't guaranteed.[^s1] A Salesforce Admins post goes further and says never to mix Apex triggers, record-triggered flows and legacy processes on one object.[^s3]

Within Flow, Salesforce has published two competing patterns. The **one-per-object** pattern builds one flow per event (create, update, delete) and timing (before or after save), with no entry criteria and Decision elements acting as handlers, which mirrors an Apex trigger-handler design.[^s5] The **multiple-flows-per-object** pattern gives each piece of logic its own flow with targeted entry conditions, so only matching flows run, and it lets team members work on different flows in parallel.[^s6] The decision guide does not set a cap on flows per object; it calls one giant flow per object an anti-pattern and says splitting flows costs little in performance.[^s1] The 2025 Admins guidance also favors several focused, ordered flows.[^s3] Whichever pattern an org picks, the strategy should state it so builders don't mix both.

## Standards the strategy should fix

- **Order.** Use Flow Trigger Explorer to set the relative order of flows on an object, and a metadata-driven trigger framework for Apex.[^s1][^s4]
- **Same-record updates.** Use before-save (Fast Field Updates) flows for changes to the triggering record. They avoid an extra DML and a second save; Trailhead calls them almost 10 times faster.[^s1][^s4]
- **Bypass.** Check a custom permission in flow entry conditions, and store the permission on Apex trigger-action metadata, so data loads and integrations can skip automation.[^s1]
- **Recursion.** Run logic only when a field the automation cares about has actually changed.[^s1]
- **Configuration.** Don't hard-code IDs. Prefer custom metadata types, whose records deploy, over custom settings or labels.[^s3]
- **Resilience.** Give every data element a fault path, and log failures with the Flow Execution Error platform event or persistent logging.[^s3]
- **Naming and documentation.** Use a convention such as Object_FlowType_Action, and fill in flow and element descriptions.[^s3]
- **Testing.** Build in a sandbox, test at real volumes (a flow that handles 50 records can fail at 5,000), and use Flow Tests and debug mode.[^s3]

## Migrating legacy automation

The Migrate to Flow tool converts qualifying workflow rules, using Fast Field Updates when a rule only updates the triggering record, and gives partial support for processes. Scheduled actions, platform-event-started processes and field traversals aren't supported.[^s4] Recursion behavior can differ after migration, so migrated automation needs testing before it reaches production.[^s4] A strategy should treat migration as a chance to reassess density and consolidate entry points, not as a one-to-one copy.[^s2][^s4]

## Connections

Automation strategy is a case of `kt:solution-design-tradeoffs` and part of `kt:salesforce-governance`, used by the `kt:salesforce-architect`.[^s1] It is the org-level policy above `kt:process-automation` (the toolset) and applies `kt:declarative-vs-programmatic-development` object by object.[^s1][^s2] Its Flow side rests on `kt:record-triggered-flow` and `kt:flow-trigger-explorer`; its Apex side rests on the `kt:trigger-framework-pattern`.[^s1][^s4] It **depends on** the `kt:order-of-execution`, which decides when before-save, after-save and trigger logic run, and on `kt:custom-permissions` for bypass.[^s1] It is **governed by** `kt:governor-limits`, which push dense, high-volume objects toward Apex.[^s1][^s3]

## Sources

[^s1]: Salesforce Architects, "Record-Triggered Automation" (Platform Decision Guides). https://architect.salesforce.com/docs/architect/decision-guides/guide/record-triggered (accessed 2026-12-30)
[^s2]: Salesforce, "Salesforce Record-Triggered Automation: Apex or Flow?". https://www.salesforce.com/blog/record-triggered-automation-apex-or-flow (accessed 2026-12-30)
[^s3]: Salesforce Admins, "Planning for Flow Success: Building Automation That Scales". https://admin.salesforce.com/blog/2025/planning-for-flow-success-building-automation-that-scales (accessed 2026-12-30)
[^s4]: Trailhead, "Understand Automation Changes in Salesforce". https://trailhead.salesforce.com/content/learn/projects/migrate-workflows-and-processes-to-flows/understand-automation-changes (accessed 2026-12-30)
[^s5]: Salesforce Admins, "Automate This! — Tom Hoffman's 'One Per Object' Flow Design Pattern". https://admin.salesforce.com/blog/2022/automate-this-tom-hoffmans-one-per-object-flow-design-pattern (accessed 2026-12-30)
[^s6]: Salesforce Admins, "Automate This! — Narender Singh's 'Multiple Flows Per Object' Flow Design Pattern". https://admin.salesforce.com/blog/2022/automate-this-narender-singhs-multiple-flows-per-object-flow-design-pattern (accessed 2026-12-30)
