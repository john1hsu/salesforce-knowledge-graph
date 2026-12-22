---
id: kt:tableau-prep-conductor
type: Feature
title: Tableau Prep Conductor
aliases: [Prep Conductor, Tableau Prep flow scheduling, scheduled flow tasks]
domain: data-cloud-and-ai
summary: >-
  The scheduling and monitoring layer for published Tableau Prep flows on Tableau Cloud and Tableau Server, licensed
  through the Data Management add-on: it runs single or linked flow tasks on a schedule, records run history, alerts
  owners on failure and suspends tasks that keep failing.
release: "Winter '27"
status: current
broader: [kt:tableau-prep]
related: [kt:tableau, kt:data-quality, kt:tableau-pulse, kt:tableau-next]
relations:
  - {predicate: partOf, object: kt:tableau-prep}
  - {predicate: requiresLicense, object: kt:tableau-data-management}
  - {predicate: integratesWith, object: kt:tableau-rest-api}
sources:
  - id: s1
    title: "Tableau Prep Conductor (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/prep_conductor_online_intro.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "Schedule Flow Tasks (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/prep_conductor_schedule_flow_task.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "About the Flow Workspace (Tableau Cloud help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/prep_conductor_workspace.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Step 3: Create Schedules for Flow Tasks (Tableau Server help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/prep_conductor_create_schedule_definitions.htm
    type: official-docs
    accessed: 2026-12-22
created: 2026-12-22
---

# Tableau Prep Conductor

Tableau Prep Conductor is the component that turns a published Tableau Prep flow into an operational data pipeline. Flows are authored in Prep Builder and published to Tableau Cloud or Tableau Server; Prep Conductor then runs them on a schedule and tracks how each run went.[^s1] It belongs to the **Data Management** add-on, which must be bought and licensed, after which an administrator enables Prep Conductor for the site.[^s1] Without it, people can still publish flows, edit them on the web and run them by hand, but they cannot schedule them or get failure emails.[^s1]

## How it works

A flow is eligible for scheduling only when it has output steps and contains no errors or unsupported features.[^s1] Schedules are attached from the flow's **Scheduled Tasks** tab (or from Explore via Actions > Schedule Flow), and since 2024.1 Tableau Cloud users with permission build custom schedules there instead of on a separate Schedules page.[^s2] Frequency can be hourly within a time window, daily (every 2, 4, 6, 8 or 12 hours, or once a day on chosen weekdays), weekly, or monthly by date or by nth weekday.[^s2]

There are two task shapes.[^s2]

- **Single task:** runs all current and future outputs of one flow, or only selected outputs, with a full or incremental refresh.[^s2]
- **Linked task:** chains flows so they run one after another in list order; Tableau Cloud allows up to 50 flows in a chain.[^s2]

Linked tasks arrived in 2021.3 and are on by default from 2022.1; administrators can switch them off in site settings.[^s2] Each link can add a data quality warning on failure, stop the remaining tasks, or email the flow owner and task creator.[^s2] An incremental refresh falls back to a full refresh when no previous output exists, and outputs that share one incremental input must run together with the same refresh type or the flow fails.[^s2]

On Tableau Server, flow schedules are server-level objects that only server administrators create. Each has a priority from 1 to 100 (lower runs first) and runs either serially or in parallel across the available backgrounder processes; linked tasks need a parallel schedule.[^s4]

## Monitoring

With Data Management enabled, the flow page adds a **Run History** tab showing each run's type, parameter values, duration and row counts. History is kept until the flow is deleted.[^s3] Admins also get administrative views that include flow performance history, detailed alerts for failed runs, and email alerts to flow owners that give the failure reason.[^s1] Flows can also be run through the REST API.[^s1]

## Limits and gotchas

- A flow task that fails 5 consecutive times is suspended automatically and must be resumed from the Scheduled Tasks or Schedules page.[^s3]
- Linked-task time counts against the site's job runtime capacity; if a task hits the limit it times out and downstream flows never run.[^s2]
- Only Creator site role and above can create or edit flow tasks, and adding a flow to a linked chain requires permission to run it.[^s2]
- Fixing a failed run usually means editing the connection on the Connections tab, or downloading the flow to Prep Builder and republishing it.[^s3]

## When to use it (and when not)

Use Prep Conductor when a Prep flow feeds dashboards or metrics that must stay fresh without someone pressing Run, and when ordered dependencies between flows matter, which linked tasks handle directly.[^s2] Its run history, suspension and owner alerts give the operational visibility a production pipeline needs.[^s1][^s3] If flows only run occasionally, the extra Data Management licence is unnecessary, since manual and web runs work without it.[^s1] Orchestration across tools beyond Tableau is better done by calling flows through the REST API from an external scheduler.[^s1]

## Connections

Prep Conductor is **part of** `kt:tableau-prep`, the scheduling half next to Prep Builder, and sits within `kt:tableau`.[^s1] It **requires the licence** `kt:tableau-data-management`, the add-on that unlocks scheduling and monitoring.[^s1] It **integrates with** `kt:tableau-rest-api`, which can trigger flow runs.[^s1] Its data quality warnings on failed links tie it to `kt:data-quality`.[^s2] Keeping scheduled outputs fresh is what makes downstream `kt:tableau-pulse` metrics and `kt:tableau-next` analytics trustworthy, since those read the data sources the flows write.

## Sources

[^s1]: Tableau (Salesforce), "Tableau Prep Conductor" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/prep_conductor_online_intro.htm (accessed 2026-12-22)
[^s2]: Tableau (Salesforce), "Schedule Flow Tasks" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/prep_conductor_schedule_flow_task.htm (accessed 2026-12-22)
[^s3]: Tableau (Salesforce), "About the Flow Workspace" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/prep_conductor_workspace.htm (accessed 2026-12-22)
[^s4]: Tableau (Salesforce), "Step 3: Create Schedules for Flow Tasks" (Tableau Server help). https://help.tableau.com/current/server/en-us/prep_conductor_create_schedule_definitions.htm (accessed 2026-12-22)
