---
id: kt:merge-records
type: Feature
title: Merge Records
aliases: [merge duplicate records, record merge, merge duplicate accounts, merge duplicate contacts, merge duplicate leads, Apex merge statement, Database.merge]
domain: data-model
summary: >-
  Salesforce's operation for consolidating up to three duplicate leads, contacts, cases or accounts into one master
  record: the duplicates are deleted, their related records are reparented, and the master's field values win.
release: "Winter '27"
status: current
broader: [kt:duplicate-management, kt:data-quality]
related: [kt:recycle-bin, kt:apex-triggers, kt:contacts-to-multiple-accounts, kt:person-accounts, kt:standard-objects]
relations:
  - {predicate: dependsOn, object: kt:order-of-execution}
  - {predicate: consumedBy, object: kt:apex-dml}
  - {predicate: dependsOn, object: kt:apex-user-mode}
  - {predicate: contrastsWith, object: kt:external-id-fields}
sources:
  - id: s1
    title: "Merging Records — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/langCon_apex_dml_examples_merge.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Triggers and Merge Statements — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_triggers_merge_statements.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "MergeResult Class — Apex Reference Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexcode/apex_class_database_mergeresult.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Manage Duplicate Contacts and Accounts — Contact and Account Settings in Nonprofit Success Pack"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/contact-and-account-settings-in-nonprofit-success-pack/merge-duplicate-contacts-and-accounts-npsp
    type: official-learning
    accessed: 2026-12-05
  - id: s5
    title: "Deal with Duplicates: Two Tactics to Use Today"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/deal-duplicates-two-tactics-use-today
    type: official-blog
    accessed: 2026-12-05
created: 2026-12-05
---

# Merge Records

Merging is how Salesforce consolidates duplicate records into a single surviving record. It is supported only for leads, contacts, cases and accounts; other objects have no merge operation.[^s1] A merge takes one master (main) record plus up to two duplicates, so at most three records of the same object can be merged at once. The duplicates are folded into the master, deleted, and any records related to them are reparented to the master.[^s1] Users with the right permissions can do the same thing in the UI, picking the correct value for each field before they confirm, which is how most admins clean up the duplicates that duplicate rules surface.[^s5]

## How it works

In the UI the user selects the duplicates (up to three on the same object), compares them side by side, picks a master, and chooses which record supplies each field value.[^s5] The Nonprofit Success Pack walk-through shows the same pattern: select up to three contacts, choose the primary record, choose field values from either record, and confirm a warning that the merge can't be reverted. Any field value not chosen is overwritten, and related items such as opportunities move to the surviving contact.[^s4]

In Apex the operation is the `merge` DML statement, for example merging a duplicate account into a main account inside a `try` block that catches `DmlException`.[^s1] The `Database.merge` method takes the main record, the duplicates, an all-or-none flag and an access level; passing `false` for all-or-none returns failures in the results instead of throwing.[^s1] Each call returns `Database.MergeResult` objects whose methods expose the master record's ID (`getId`), the IDs merged into it (`getMergedRecordIds`), the related records that were reparented and are visible to the running user (`getUpdatedRelatedIds`), plus `isSuccess` and `getErrors`.[^s3]

Field values on the master always win in an Apex merge, and that includes null and empty values: an empty field on the master stays empty even if a duplicate had data. To keep a duplicate's value, copy it onto the master before merging.[^s1]

## Triggers and order of events

A merge has no trigger event of its own. Instead it fires delete triggers for the losing records and update triggers for the winner.[^s2] The sequence is: before delete fires; the system deletes the losing records, reparents their children and stamps each loser's `MasterRecordId` with the winner's ID; after delete fires; then the master is updated and the normal update triggers run.[^s2] `MasterRecordId` is only populated in the after delete context, so that is where trigger code identifies which record survived.[^s2] Reparented child records do not fire triggers: merging two contacts runs only contact delete and update triggers, not account or opportunity triggers.[^s2]

## Limits and gotchas

- **Three records maximum:** one master plus up to two duplicates per merge call, all of the same sObject type.[^s1]
- **Four objects only:** leads, contacts, cases and accounts are the only mergeable objects.[^s1]
- **No external IDs:** external ID fields can't be used with merge, so integrations can't target the master by external key.[^s1]
- **Permissions:** to merge contacts a user needs to be able to delete contacts, see every field on the records, and access both records; NPSP guidance recommends limiting merges to admins.[^s4]
- **Child automation is silent:** because reparented children fire no triggers, rollups or flags maintained by child-object triggers won't recalculate on their own.[^s2]
- **Contacts and accounts:** merging contacts that belong to different accounts leaves the survivor on the primary record's account and removes it from the other one.[^s4]
- **Managed data models:** in NPSP the standard merge doesn't understand household versus organization accounts, so NPSP's own Contact Merge page should be used instead.[^s4]

## When to use it (and when not)

Use merge to fix duplicates that already exist, ideally after duplicate rules flag them for review.[^s5] Use `Database.merge` with all-or-none off for scripted, bulk-safe clean-up where some merges may fail.[^s1] Because a merge deletes records and moves children, plan it as an irreversible data change and back up first.[^s4]

## Connections

Merge is the clean-up half of `kt:duplicate-management`: matching and duplicate rules find candidates, and merge resolves them.[^s5] It is an `kt:apex-dml` operation whose side effects run through `kt:apex-triggers` and the `kt:order-of-execution` as delete and update events.[^s2] `Database.merge` accepts an access level, so it is subject to `kt:apex-user-mode` enforcement.[^s1] Merged-away records are deletions, which ties merge to the `kt:recycle-bin`, and the Apex documentation's examples include `AccountContactRelation`, linking it to `kt:contacts-to-multiple-accounts`.[^s1] Its incompatibility with `kt:external-id-fields` contrasts it with upsert-style matching.[^s1]

## Sources

[^s1]: Salesforce Developers, "Merging Records", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/langCon_apex_dml_examples_merge.htm (accessed 2026-12-05)
[^s2]: Salesforce Developers, "Triggers and Merge Statements", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_triggers_merge_statements.htm (accessed 2026-12-05)
[^s3]: Salesforce Developers, "MergeResult Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexcode/apex_class_database_mergeresult.htm (accessed 2026-12-05)
[^s4]: Trailhead, "Manage Duplicate Contacts and Accounts", Contact and Account Settings in Nonprofit Success Pack. https://trailhead.salesforce.com/content/learn/modules/contact-and-account-settings-in-nonprofit-success-pack/merge-duplicate-contacts-and-accounts-npsp (accessed 2026-12-05)
[^s5]: Salesforce Admins, "Deal with Duplicates: Two Tactics to Use Today". https://admin.salesforce.com/deal-duplicates-two-tactics-use-today (accessed 2026-12-05)
