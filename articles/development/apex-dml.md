---
id: kt:apex-dml
type: Feature
title: Apex DML
aliases: [Data Manipulation Language in Apex, DML statements, Database class DML methods, Database.insert, Database.SaveResult, DmlException]
domain: development
summary: >-
  Apex's Data Manipulation Language: the insert, update, upsert, delete, undelete and merge statements and their
  Database class method equivalents, which write sObject records to the database inside a transaction, either
  all-or-none or with partial success.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:dml-statement-limits, kt:upsert, kt:merge-records, kt:recycle-bin, kt:lead-conversion, kt:mixed-dml-error, kt:bulkification]
relations:
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: dependsOn, object: kt:transaction-control}
  - {predicate: dependsOn, object: kt:apex-user-mode}
sources:
  - id: s1
    title: "DML Statements vs. Database Class Methods — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_dml_database.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "DML Operations — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_dml_operations.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Apex DML Operations — Apex Reference Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_dml_section.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Manipulate Records with DML — Apex Basics & Database"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apex_database/apex_database_dml
    type: official-learning
    accessed: 2026-12-05
  - id: s5
    title: "The Salesforce Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-12-05
created: 2026-12-05
---

# Apex DML

**Apex DML** (Data Manipulation Language) is how Apex code creates, changes and removes records. Apex offers two
equivalent surfaces for it: language-level **DML statements** such as `insert acctList;`, and static **methods of the
`Database` class** such as `Database.insert(acctList, false)`.[^s1][^s3] Both operate on a single sObject or a list of
sObjects, and both run inside the current Apex transaction.[^s3][^s4] The Apex Developer Guide pages describing them
are current for Winter '27, API version 68.0.[^s1][^s5]

## The operations

The Apex Reference documents six DML statements, each with a matching `Database` method for all but merge:[^s3]

- **insert / update** write new or changed records; after an insert, the new record's ID is set on the sObject variable, so the same variable can be updated next.[^s3][^s4]
- **upsert** inserts or updates by matching on the record ID, an `idLookup` field or an external ID field (see `kt:upsert`).[^s3][^s4]
- **delete** removes records to the Recycle Bin, where they stay for 15 days, and cascades to children where allowed.[^s3][^s4]
- **undelete** restores deleted records, typically found with a query using the `ALL ROWS` keyword.[^s3]
- **merge** folds up to three records of the same type into one, deleting the others and re-parenting related records.[^s2][^s3]

Merge is limited to leads, contacts, cases and accounts and cannot match on external ID fields.[^s2][^s4] Lead
conversion is the reverse case: `Database.convertLead` has no statement form.[^s1][^s3] The `Database` class also holds
methods with no DML equivalent, such as transaction control and rollback and emptying the Recycle Bin.[^s1]

## Statements vs. Database methods

The practical difference is error handling. A DML statement is all-or-none: if any record fails, Apex throws a
`DmlException` that interrupts control flow, and the caller handles it with try/catch.[^s1][^s4] A `Database` method
takes an optional `allOrNone` Boolean that defaults to true, giving the same throwing behavior; set to false, it allows
**partial success**, committing the valid records and reporting the failures instead of throwing.[^s1][^s4]

Partial success is reported through result objects, one per input record: `Database.SaveResult` for insert and
update, `Database.UpsertResult` for upsert and `Database.DeleteResult` for delete.[^s1][^s4] Each result exposes
`isSuccess()`, `getId()` and `getErrors()`, and each `Database.Error` gives a status code, message and the affected
fields.[^s1][^s4] Salesforce's guidance is to use statements when any error should stop processing immediately, and
`Database` methods when the code should inspect rejected records and possibly retry them.[^s1][^s4]

## Limits and gotchas

- **Statement count.** An Apex transaction may issue at most 150 DML statements; a DML call on a list counts once, so bulk DML is the norm.[^s4]
- **Transactions roll back.** If an all-or-none operation fails, the whole transaction rolls back, including earlier DML in it, unless `allOrNone` is false.[^s4]
- **Related records.** Setting a lookup such as `AccountId` links a child, but fields on the related record need their own DML call.[^s4]
- **Access mode.** From API version 67.0, Apex database operations run in user mode by default; `insert as user` and `AccessLevel.USER_MODE` state it explicitly.[^s1][^s4]
- **Upsert duplicates.** An upsert key that matches several records errors for that record, and a non-unique key needs View All Records or View All Data.[^s3]

## When to use which

Use a DML statement inside a try/catch for transactional work where a single bad record means the whole unit should
fail, such as creating a parent and its children together.[^s1][^s4] Use `Database` methods with `allOrNone` false for
batch-style loads and integrations, where one invalid row should not block the rest and failures are logged or
retried.[^s1][^s4] In both cases, collect records into lists and write them once, because the per-transaction statement
limit counts calls, not rows.[^s4]

## Connections

DML is a core feature of **Apex** (`kt:apex`) and is **governed by** the per-transaction **governor limits**
(`kt:governor-limits`), which is why it pairs with **bulkification** (`kt:bulkification`).[^s4] It **depends on**
**transaction control** (`kt:transaction-control`) for savepoints and rollback, and on **Apex user mode**
(`kt:apex-user-mode`) for whether sharing and field permissions are enforced.[^s1][^s4] Its operations have their own
nodes: **upsert** (`kt:upsert`), **merge** (`kt:merge-records`), restore from the **Recycle Bin** (`kt:recycle-bin`)
and `Database.convertLead` in **lead conversion** (`kt:lead-conversion`).[^s1][^s2][^s3] A DML-specific failure mode,
the **mixed DML error**, is covered in its own node (`kt:mixed-dml-error`).

## Sources
[^s1]: Salesforce Developers, "DML Statements vs. Database Class Methods — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_dml_database.htm (accessed 2026-12-05)
[^s2]: Salesforce Developers, "DML Operations — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_dml_operations.htm (accessed 2026-12-05)
[^s3]: Salesforce Developers, "Apex DML Operations — Apex Reference Guide". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_dml_section.htm (accessed 2026-12-05)
[^s4]: Trailhead, "Manipulate Records with DML — Apex Basics & Database". https://trailhead.salesforce.com/content/learn/modules/apex_database/apex_database_dml (accessed 2026-12-05)
[^s5]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Winter '27 Release". https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-12-05)
