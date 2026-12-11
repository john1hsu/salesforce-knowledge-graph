---
id: kt:flow-start-element
type: Feature
title: Flow Start Element
aliases: [start element, flow start node, flow trigger configuration]
domain: automation
summary: >-
  The fixed first element on every Flow Builder canvas, where the flow's launch is configured: the triggering object
  and event for record-triggered flows, the schedule and record filter for schedule-triggered flows, and the
  before-save or after-save optimization that decides what the flow is allowed to do.
release: "Winter '27"
status: current
broader: [kt:flow-builder]
related: [kt:record-triggered-flow, kt:schedule-triggered-flow, kt:flow-entry-conditions, kt:scheduled-paths, kt:flow-debugging, kt:flow-trigger-explorer]
relations:
  - {predicate: partOf, object: kt:flow-builder}
  - {predicate: hasPart, object: kt:flow-entry-conditions}
  - {predicate: hasPart, object: kt:scheduled-paths}
  - {predicate: dependsOn, object: kt:order-of-execution}
  - {predicate: governedBy, object: kt:flow-limits}
sources:
  - id: s1
    title: "Build a Record-Triggered Flow (Record-Triggered Flows module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/record-triggered-flows/build-a-record-triggered-flow
    type: official-learning
    accessed: 2026-12-11
  - id: s2
    title: "Schedule a Flow (Autolaunched and Scheduled Flows module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/autolaunched-scheduled-flows/schedule-a-flow
    type: official-learning
    accessed: 2026-12-11
  - id: s3
    title: "What Is a Record-Triggered Flow?"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2023/what-is-a-record-triggered-flow
    type: official-blog
    accessed: 2026-12-11
  - id: s4
    title: "What Is a Schedule-Triggered Flow?"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2023/what-is-a-schedule-triggered-flow
    type: official-blog
    accessed: 2026-12-11
  - id: s5
    title: "Record-Triggered Automation (Architect Decision Guide)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/trigger-automation
    type: official-docs
    accessed: 2026-12-11
  - id: s6
    title: "Meet Flow Builder (Flow Basics module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-basics/meet-flow-builder
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Flow Start Element

Every flow in Flow Builder begins with a Start element that cannot be removed. Admins pick a flow type in the New Automation window (screen flow, record-triggered, autolaunched with no trigger and so on), and that choice determines which settings the Start element exposes.[^s6] For flows that launch themselves, the Start element is effectively the trigger definition: it answers *what* launches the flow, *when*, *for which records*, and *in which save phase*. Elements added after it hold the logic; the Start element holds the contract with the platform.[^s1][^s2]

## How it works

**Record-triggered flows.** The Start element asks for an object (for example Opportunity), then the triggering event: a record being created, updated, created or updated, or deleted.[^s1][^s3] Next come the entry conditions with their condition logic, and the choice of whether an updated record runs the flow every time it meets the conditions or only when an edit makes it newly meet them.[^s1] Once configured, the element on the canvas summarizes the object, trigger, number of conditions and optimization setting.[^s1]

**Optimization (save phase).** Flow Builder does not use the words before-save and after-save. The Start element instead asks you to optimize for **Fast Field Updates** or **Actions and Related Records**.[^s3][^s5] Fast Field Updates runs before the record is committed and can only change fields on the triggering record. Salesforce Admins describes it as roughly ten times faster than an equivalent record-change process.[^s1][^s3] Actions and Related Records runs after the save, so the flow can update other records, send email or call another flow.[^s1][^s3] A delete trigger has no after-save option.[^s3] The architect decision guide adds that a before-save flow can't be extended with Apex invocable actions or subflows, and that cross-object work and asynchronous processing need the after-save mode.[^s5]

**Paths beyond the immediate run.** A record-triggered flow runs immediately unless you configure a scheduled path from the Start element. Scheduled paths are available only when the flow is optimized for Actions and Related Records. Each one is timed by an offset in minutes, hours, days or months before or after a date field on the record.[^s3] For work that should leave the user's transaction, Salesforce recommends the Run Asynchronously path in after-save flows.[^s5]

**Schedule-triggered flows.** Here the Start element offers *Set Schedule* (start date, start time and a frequency of once, daily or weekly) and an optional *Choose Object* step with filter conditions.[^s2][^s4] Choosing an object makes `$Record` available, and the flow processes the matching records in batches. Without an object, `$Record` is unavailable.[^s2] The start time follows the org's default time zone, not the running user's.[^s2][^s4]

## Limits and gotchas

- A schedule-triggered flow can query at most 50,000 records, and its maximum batch size is 200.[^s4]
- Schedule-triggered interviews per 24 hours are capped at 250,000 or 200 times the org's user licenses, whichever is greater.[^s4]
- A schedule can't start in the past. If you activate after the start time, the first run waits for the next slot in the frequency.[^s2][^s4]
- Scheduled runs need a Default Workflow User and an organization-wide email address set for the Automated Process user.[^s2]
- Picking Fast Field Updates and later needing a related-record update means changing the optimization. That choice also decides where the flow runs in the save order.[^s3][^s5]
- When debugging, you can skip the start conditions and run the flow as if the record were created or updated.[^s1]

## When to use which setting

Use Fast Field Updates for same-record field defaults and derivations. Use Actions and Related Records for cross-object changes, notifications or anything asynchronous.[^s5] Choose a scheduled path for time-relative follow-ups on one record, and a schedule-triggered flow for a recurring batch over many records.[^s2]

## Connections

The Start element is part of **flow builder** and is where **record-triggered flow** and **schedule-triggered flow** get their trigger definitions.[^s1][^s2] It contains **flow entry conditions** (the record filter) and is where **scheduled paths** are added.[^s1][^s3] Its save-phase choice places the flow within the **order of execution**, while volume caps fall under **flow limits**.[^s4][^s5] Start-condition overrides are a feature of **flow debugging**, which tests one path at a time.[^s1]

## Sources
[^s1]: Trailhead, "Build a Record-Triggered Flow". https://trailhead.salesforce.com/content/learn/modules/record-triggered-flows/build-a-record-triggered-flow (accessed 2026-12-11)
[^s2]: Trailhead, "Schedule a Flow". https://trailhead.salesforce.com/content/learn/modules/autolaunched-scheduled-flows/schedule-a-flow (accessed 2026-12-11)
[^s3]: Salesforce Admins, "What Is a Record-Triggered Flow?". https://admin.salesforce.com/blog/2023/what-is-a-record-triggered-flow (accessed 2026-12-11)
[^s4]: Salesforce Admins, "What Is a Schedule-Triggered Flow?". https://admin.salesforce.com/blog/2023/what-is-a-schedule-triggered-flow (accessed 2026-12-11)
[^s5]: Salesforce Architects, "Record-Triggered Automation". https://architect.salesforce.com/decision-guides/trigger-automation (accessed 2026-12-11)
[^s6]: Trailhead, "Meet Flow Builder". https://trailhead.salesforce.com/content/learn/modules/flow-basics/meet-flow-builder (accessed 2026-12-11)
