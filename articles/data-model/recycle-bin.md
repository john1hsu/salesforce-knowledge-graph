---
id: kt:recycle-bin
type: Feature
title: Recycle Bin
aliases: [Salesforce Recycle Bin, Org Recycle Bin, My Recycle Bin, soft-deleted records, undelete records]
domain: data-model
summary: >-
  The holding area for soft-deleted Salesforce records: deleted data stays restorable for 15 days, through the UI, the
  API or Apex undelete, until it is emptied or Salesforce schedules it for hard deletion.
release: "Winter '27"
status: current
broader: [kt:data-management]
related: [kt:lookup-vs-master-detail, kt:deleted-fields-and-field-undelete, kt:large-data-volumes, kt:backup-and-recover, kt:data-loader]
relations:
  - {predicate: alternativeTo, object: kt:bulk-api-2}
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:apex-dml}
sources:
  - id: s1
    title: "View, Restore, and Manage Items in the Recycle Bin in Salesforce Classic"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=home_delete.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Restoring Deleted Records — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/langCon_apex_dml_examples_undelete.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Deleting Records — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/langCon_apex_dml_examples_delete.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "Deleting Data — Best Practices for Deployments with Large Data Volumes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-techniques-deleting-data.html
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "Data Loader Behavior with Bulk API Enabled — Data Loader Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.dataLoader.meta/dataLoader/loader_using_bulk_api.htm
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# Recycle Bin

The Recycle Bin is where Salesforce puts records that users, integrations or code delete. A standard delete is a
*soft* delete: the record is flagged as deleted and moved to the Recycle Bin, where it can be restored for 15 days.
After that window it is permanently (hard) deleted.[^s3][^s4] The feature is available in every edition except
Database.com.[^s1]

## How it works

Each user has a personal view of the items they deleted. Administrators also have an organization-wide view of
everything deleted in the org. In Salesforce Classic these appear as "My Recycle Bin" and "All Recycle Bin".[^s1]
Access follows permissions. To see and restore your own deleted records you need Read access to them. To see or
restore records other users deleted, or to empty the org's bin, you need the Modify All Data permission.[^s1]
Restoring is a select-and-undelete action. Emptying purges items for good, and they can't be brought back.[^s1]

Deletes cascade. When a parent record is deleted, Salesforce also deletes child records that depend on it, as long
as each child can be deleted. Deleting a case, for example, also removes its case comments, case history and
solutions. If any child can't be deleted or is in use, the whole parent delete fails.[^s3] When you undelete the
parent, Salesforce restores a defined set of associations. These include parent accounts and cases, Reports To
contacts, indirect account-contact relationships, tags and every custom lookup. It restores only lookups
that haven't since been replaced.[^s3]

Programmatically, the same lifecycle is exposed through DML and SOQL. Apex `delete` sends records to the Recycle
Bin, and `undelete` brings them back.[^s3][^s2] Deleted rows are hidden from normal queries, so the restore example
in the Apex guide finds them with `ALL ROWS`. That clause returns deleted records and archived activities for both
top-level and aggregate relationships.[^s2] The bin can also be emptied through the UI, the API or Apex rather than
waiting out the 15 days.[^s4]

## Limits and gotchas

- **Retention is 15 days, and the purge time isn't guaranteed.** After the window, items are scheduled for hard deletion, but Salesforce doesn't promise exactly when that runs.[^s4]
- **No storage or count cap.** Recycle Bin items don't count against the org's data storage, and there's no limit on how many deleted items it can hold.[^s4]
- **Soft-deleted data still costs performance.** Until it's hard-deleted, the data stays in the database and queries must work around it. That matters in large data volume orgs.[^s4]
- **Merges are only half reversible.** You can undelete the losing records of a merge, but the child records the merge reparented stay where they are.[^s2]
- **Hard delete skips the bin.** Bulk API and Bulk API 2.0 have a hard delete option that bypasses the Recycle Bin. Data Loader exposes it only to users with the required permission and license.[^s4][^s5]

## When to use it (and when not)

The Recycle Bin is a short-term safety net for mistakes caught within days: an accidental mass delete, a bad cleanup
job or a premature record removal. It is not a backup. After 15 days, or as soon as someone empties the bin, the data
is gone. Field-level changes and overwritten values were never captured in it.[^s1][^s4] For deliberate removal of
large data sets, Salesforce recommends Bulk API 2.0 hard delete, which avoids filling the bin with soft-deleted
rows that slow down queries.[^s4]

## Connections

The Recycle Bin is part of `kt:data-management`. Its cascade and restore behavior follows the relationship types
described in `kt:lookup-vs-master-detail`: dependent children go into the bin with their parent, and custom lookups are
re-linked on restore.[^s3] It's the record-level counterpart of `kt:deleted-fields-and-field-undelete`, which applies
the same 15-day soft-delete idea to field metadata. Code reaches it through `kt:apex-dml` (`delete`/`undelete`) and
`kt:soql` with `ALL ROWS`.[^s2][^s3] `kt:bulk-api-2` hard delete is the alternative path that skips it. That path is
usually driven from `kt:data-loader` and is the recommended pattern in `kt:large-data-volumes` guidance.[^s4][^s5]
Because the bin offers only short-term recovery, longer-term protection belongs to `kt:backup-and-recover`.[^s4]

## Sources

[^s1]: Salesforce Help, "View, Restore, and Manage Items in the Recycle Bin in Salesforce Classic". https://help.salesforce.com/apex/HTViewHelpDoc?id=home_delete.htm (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Restoring Deleted Records", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/langCon_apex_dml_examples_undelete.htm (accessed 2026-11-29)
[^s3]: Salesforce Developers, "Deleting Records", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/langCon_apex_dml_examples_delete.htm (accessed 2026-11-29)
[^s4]: Salesforce Developers, "Deleting Data", Best Practices for Deployments with Large Data Volumes. https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-techniques-deleting-data.html (accessed 2026-11-29)
[^s5]: Salesforce Developers, "Data Loader Behavior with Bulk API Enabled", Data Loader Guide. https://developer.salesforce.com/docs/atlas.en-us.dataLoader.meta/dataLoader/loader_using_bulk_api.htm (accessed 2026-11-29)
