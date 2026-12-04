---
id: kt:data-export-service
type: Feature
title: Data Export Service
aliases: [Data Export, Weekly Export, Weekly Data Export, Monthly Export, Export Backup Data]
domain: data-model
summary: >-
  The Setup tool that packages an org's record data into zipped CSV files on demand or on a weekly or monthly schedule;
  a point-in-time snapshot with no restore tooling, no metadata and a 48-hour download window.
release: "Winter '27"
status: current
broader: [kt:data-management]
related: [kt:recycle-bin, kt:read-only-mode, kt:shared-responsibility-model, kt:formula-fields, kt:salesforce-files]
relations:
  - {predicate: alternativeTo, object: kt:data-loader}
  - {predicate: alternativeTo, object: kt:backup-and-recover}
sources:
  - id: s1
    title: "Export Backup Data from Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.admin_exportdata.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "Salesforce Data Export FAQ"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000383962&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Export Data — Data Management (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management/lex_implementation_data_export
    type: official-learning
    accessed: 2026-12-04
  - id: s4
    title: "Back Up Data for Recovery"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.availability_back_up_data_for_recovery.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Get Started with Backup & Recover"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/backup-recover-basics/get-started-with-backup-recover
    type: official-learning
    accessed: 2026-12-04
created: 2026-12-04
---

# Data Export Service

The Data Export service (Setup > Data Export, often called the "weekly export") is Salesforce's built-in way to pull
a copy of an org's record data out of the platform. It produces a zip archive of CSV files, one per object, either
immediately (**Export Now**) or on a recurring schedule (**Schedule Export**), and emails the requesting user a link
when the files are ready.[^s1][^s3] Salesforce lists it among the native ways to back up data, next to Data Loader,
report exports, the Bulk API and its paid backup product.[^s4]

## How it works

Weekly export is available in Enterprise, Performance and Unlimited Editions; monthly export is available in every
edition except Database.com. Running it needs the Weekly Data Export permission, which by default only the System
Administrator profile has.[^s1] An org can generate files manually once every 7 days (weekly) or every 29 days
(monthly); Professional and Developer Editions are limited to the 29-day cadence.[^s1][^s3] Export Now only starts if
enough time has passed since the previous export, and a manual run resets the next scheduled export to the full
interval.[^s1][^s2]

When configuring an export, the admin picks:[^s1]

- **Encoding** for the CSV files, plus an option to replace carriage returns with spaces.[^s1]
- **Optional content**: images, documents and attachments, and Salesforce Files and CRM Content versions. Both slow the export down.[^s1][^s2]
- **Objects**: a specific list or "Include all data". A recurring schedule must have "Include all data" reselected to pick up objects created after the schedule was saved.[^s1]

Salesforce splits the output into zip files of roughly 512 MB each and emails only the user who scheduled the export;
the recipient can't be changed except by creating a new schedule. Only one schedule per org is supported.[^s1][^s2]
Files are downloaded one at a time with a 60-second wait between downloads, and downloading faster returns an HTTP 429
error.[^s1][^s2]

## Limits and gotchas

- **Short download window.** The Help article says zip files are deleted 48 hours after the email is sent, not counting weekends; the FAQ counts 48 hours from completion. Queuing a new export removes the old files at once.[^s1][^s2]
- **Not everything is included.** Formula and roll-up summary fields are always excluded, Recycle Bin data is left out, and Chatter posts and comments are cut at 1,000 characters. Archived records and data from all divisions are in.[^s1][^s2]
- **No delivery guarantee.** Jobs are queued, with no SLA, and Support can't speed them up. A delayed weekly job can push the next one back a full cycle, and the queue is chosen by total org storage, not by the objects selected.[^s1][^s2]
- **Running user matters.** Deactivating the scheduling user, or removing their export permission, makes runs fail with error emails. A start time that falls on a daylight saving change is skipped.[^s1][^s2]
- **Unsupported contexts.** Sandbox exports can be requested but never complete, and the service doesn't run while an org is in Read-Only Mode.[^s1][^s2]

## When to use it (and when not)

The export is a cheap, no-code way to keep periodic offline copies for audit, analysis or a last-resort archive. It is
not a recovery solution. Trailhead describes weekly exports as manual, point-in-time snapshots without automated
recovery tools, and they can't restore related records across objects or roll back metadata.[^s5] Salesforce's own
backups exist for infrastructure-level disaster recovery, and it can't restore business data outside such an event,
so protecting records is a shared responsibility.[^s4][^s5] For a one-off or filtered extract, Data Loader can back
up up to 5,000,000 records to CSV; for scheduled, restorable backups, use Backup & Recover or an AppExchange tool.[^s4][^s5]

## Connections

The service is a tool within `kt:data-management`. It is an **alternative to** `kt:data-loader` for bulk extraction and
to `kt:backup-and-recover` for protection, though only the latter restores data.[^s4][^s5] It complements the
short-term `kt:recycle-bin`, whose contents it does not include, and it exists because of the
`kt:shared-responsibility-model` for customer data.[^s2][^s5] Derived values from `kt:formula-fields` and roll-ups are
never exported, files from `kt:salesforce-files` are an opt-in, and the service is unavailable in
`kt:read-only-mode`.[^s1][^s2]

## Sources

[^s1]: Salesforce Help, "Export Backup Data from Salesforce". https://help.salesforce.com/s/articleView?id=sf.admin_exportdata.htm&language=en_US&type=5 (accessed 2026-12-04)
[^s2]: Salesforce Help, "Salesforce Data Export FAQ" (Knowledge article 000383962). https://help.salesforce.com/s/articleView?id=000383962&language=en_US&type=1 (accessed 2026-12-04)
[^s3]: Trailhead, "Export Data", Data Management module. https://trailhead.salesforce.com/content/learn/modules/lex_implementation_data_management/lex_implementation_data_export (accessed 2026-12-04)
[^s4]: Salesforce Help, "Back Up Data for Recovery". https://help.salesforce.com/s/articleView?id=xcloud.availability_back_up_data_for_recovery.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-04)
[^s5]: Trailhead, "Get Started with Backup & Recover", Backup & Recover Basics module. https://trailhead.salesforce.com/content/learn/modules/backup-recover-basics/get-started-with-backup-recover (accessed 2026-12-04)
