---
id: kt:reporting-snapshots
type: Feature
title: Reporting Snapshots
aliases: [analytic snapshots, analytic snapshot, report snapshots, Salesforce reporting snapshot]
domain: data-model
summary: >-
  A reports feature that runs a custom tabular or summary report on a daily, weekly or monthly schedule and loads
  its results as new records into a custom target object, so admins can report and build dashboards on how data
  looked at past points in time.
release: "Winter '27"
status: current
broader: [kt:reports-and-dashboards]
related: [kt:report-types, kt:field-history-tracking, kt:apex-triggers]
relations:
  - {predicate: dependsOn, object: kt:custom-objects}
  - {predicate: dependsOn, object: kt:view-all-data-and-modify-all-data}
  - {predicate: contrastsWith, object: kt:historical-trending}
sources:
  - id: s1
    title: "Report on Historical Data with Reporting Snapshots"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=analytics.data_about_analytic_snap.htm&type=5
    type: official-docs
    accessed: 2026-12-20
  - id: s2
    title: "Define a Reporting Snapshot"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=analytics.data_defining_analytic_snap.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-20
  - id: s3
    title: "Schedule and Run a Reporting Snapshot"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.data_scheduling_analytic_snap.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-20
  - id: s4
    title: "Map Reporting Snapshot Fields"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=data_mapping_analytic_snap.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-20
  - id: s5
    title: "Mappable Field Data Types for Reporting Snapshots"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005232625&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-20
  - id: s6
    title: "Manage Reporting Snapshots"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=analytics.data_managing_analytic_snap.htm&type=5
    type: official-docs
    accessed: 2026-12-20
created: 2026-12-20
---

# Reporting Snapshots

A reporting snapshot captures the output of a report at a scheduled moment and stores it as records in a custom object. Each run takes the results of a tabular or summary source report and writes them into mapped fields on a **target object**; admins then build reports, dashboards and list views on that object to see trends over time.[^s1] The feature is available in Professional, Enterprise, Performance, Unlimited and Developer editions, in both Salesforce Classic and Lightning Experience.[^s1] Salesforce's Help page addresses still use the older name, analytic snapshot.[^s1]

## How it works

Setup follows a fixed order: prepare a source report and a custom target object with fields, define the snapshot, map fields, then schedule it. Everything is managed from Setup under **Reporting Snapshots**.[^s1][^s6]

- **Source report.** Any custom tabular or summary report can be chosen; standard reports are not offered, and legacy forecast, Quota vs. Actual and Leads by Source reports are excluded.[^s2]
- **Target object.** Must be a custom object; each run creates new records in it rather than updating old ones.[^s1][^s2]
- **Running user.** The snapshot runs with this user's data access, which bypasses the viewer's sharing, so people who can see the target object may see data they couldn't see in the source.[^s2]
- **Field mapping.** At least one field must be mapped or nothing loads. For summary reports you pick a **grouping level** (or Grand Summary), and only summary fields at that level can be mapped.[^s4]
- **Schedule.** Runs are daily, weekly or monthly between a start and end date, at a preferred start time; the run can happen at any point within that hour.[^s3]

Mapping is type-checked. Number, currency, checkbox, picklist and date/time columns can feed matching target types or text fields, while multi-select picklists, long and rich text areas and object relationships cannot be mapped.[^s5] Audit fields such as Created By and Last Modified Date can't be targets, and a lookup on the target must be fed the related record's ID, which may need a custom report type to expose.[^s4]

## Permissions

Creating, saving and scheduling a snapshot requires **Manage Reporting Snapshots**. The running user needs Run Reports and Create on the target object, and choosing someone other than yourself as running user requires **Modify All Data**.[^s2][^s6] If the running user lacks read or write access to a mapped target field, that mapping is silently skipped; if a required target field is left unmapped, the run fails.[^s4]

## Limits and gotchas (Winter '27)

The Help pages describe many failure conditions rather than a single limits table:[^s3]

- A run fails if the source report has more than 100 fields, or the target object has more than 100 custom fields.[^s3]
- A run also fails if the target has validation rules, a workflow, an Apex trigger on record creation, or is the detail side of a master-detail relationship.[^s3]
- Changing a summary source to tabular, or invalidating the mapped grouping level, breaks later runs.[^s3]
- If the running user is deactivated, the snapshot stops running; keep a dedicated, stable user for it.[^s3]
- A monthly run on day 31 only fires in 31-day months; pick "last" for month-end captures.[^s3]
- The number of snapshots you can schedule depends on edition, and several snapshots in one time slot can fail.[^s3]
- Run history keeps 200 entries; the 201st run deletes the oldest, and deleted history can't be recovered.[^s6]
- Changing the source report or target object on a mapped snapshot deletes its mappings; a running snapshot can't be paused.[^s6]

Row-level formula fields in the source report are not supported.[^s1] Times change with daylight saving, so Salesforce suggests a running user in a time zone without it when exact timing matters.[^s3]

## When to use it (and when not)

Reporting snapshots suit long-running trend reporting on aggregates, such as month-end pipeline totals or weekly open-case counts, where each run's rows become a permanent, reportable history.[^s1][^s4] Because each run creates new target records rather than updating old ones, the target object grows with every run, so plan how long to keep that history.[^s1][^s2] For short-term, field-level comparisons, Historical Trending is the lighter option because it needs no target object or field mapping.

## Connections

Reporting snapshots extend **Reports and Dashboards**, using a custom tabular or summary report as input.[^s1] They **depend on** a **custom object** as the target, and their running user can **depend on Modify All Data** to be assigned.[^s2] They **contrast with Historical Trending**, which keeps field history without a target object you build and map. Custom **report types** are often needed to expose lookup IDs for mapping.[^s4] **Field History Tracking** records each field change, whereas a snapshot records periodic aggregates. **Apex triggers** and validation rules on the target object cause runs to fail.[^s3]

## Sources

[^s1]: Salesforce Help, "Report on Historical Data with Reporting Snapshots". https://help.salesforce.com/s/articleView?id=analytics.data_about_analytic_snap.htm&type=5 (accessed 2026-12-20)
[^s2]: Salesforce Help, "Define a Reporting Snapshot". https://help.salesforce.com/s/articleView?id=analytics.data_defining_analytic_snap.htm&language=en_US&type=5 (accessed 2026-12-20)
[^s3]: Salesforce Help, "Schedule and Run a Reporting Snapshot". https://help.salesforce.com/s/articleView?id=sf.data_scheduling_analytic_snap.htm&language=en_US&type=5 (accessed 2026-12-20)
[^s4]: Salesforce Help, "Map Reporting Snapshot Fields". https://help.salesforce.com/s/articleView?id=data_mapping_analytic_snap.htm&language=en_US&type=5 (accessed 2026-12-20)
[^s5]: Salesforce Help, "Mappable Field Data Types for Reporting Snapshots". https://help.salesforce.com/s/articleView?id=005232625&language=en_US&type=1 (accessed 2026-12-20)
[^s6]: Salesforce Help, "Manage Reporting Snapshots". https://help.salesforce.com/s/articleView?language=en_US&id=analytics.data_managing_analytic_snap.htm&type=5 (accessed 2026-12-20)
