---
id: kt:cascade-delete-behavior
type: Concept
title: Cascade Delete Behavior
aliases: [cascade delete, cascading delete, deleteConstraint, delete this record also, lookup deletion options, DELETE_OPERATION_TOO_LARGE]
domain: data-model
summary: >-
  How deleting a parent record propagates to related records in Salesforce: master-detail children are always deleted
  with their master, while each custom lookup chooses to clear the reference, block the delete, or (when Support has
  enabled it) cascade, subject to a 100,000-record ceiling and trigger and history side effects.
release: "Winter '27"
status: current
broader: [kt:object-relationships, kt:data-management]
related: [kt:lookup-vs-master-detail, kt:recycle-bin, kt:junction-object, kt:roll-up-summary-field, kt:field-history-tracking]
relations:
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: consumedBy, object: kt:apex-triggers}
sources:
  - id: s1
    title: "Considerations for Object Relationships"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.relationships_considerations.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Enable the Cascade Delete on Custom Lookup Relationships Feature in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000382017&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "Error 'Record Has Too Many Associations with Other Objects' When Deleting a Salesforce Record in a Master-Detail Junction Object Relationship"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000386246&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "Operations That Don't Invoke Triggers — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_ignoring_operations.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s5
    title: "CustomField — Metadata API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-customfield.html
    type: official-docs
    accessed: 2026-12-11
  - id: s6
    title: "Triggers and Recovered Records — Apex Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_triggers_recovered_records.htm
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
---

# Cascade Delete Behavior

Cascade delete is what happens to dependent records when a parent record is deleted. On Salesforce the outcome is decided per relationship field, not per object: the relationship type and, for lookups, a deletion option chosen on the field determine whether children are removed, left orphaned with an empty reference, or protect the parent from deletion.[^s1][^s5] Understanding the rule matters most for data cleanup jobs, integrations that delete records, and Apex code that assumes every deletion fires a trigger.

## How it works

**Master-detail.** Deletion always cascades. Removing a master record also removes its detail and subdetail records, and restoring the master from the Recycle Bin brings them back with it; deleting a detail on its own simply sends that one record to the Recycle Bin.[^s1] A junction object, which has two master-detail parents, loses its junction records when either parent is deleted.[^s1]

**Lookup.** A lookup field carries one of three deletion options. In metadata this is the `deleteConstraint` attribute of the field:[^s5]

- `SetNull` (the default, "Clear the value"): the parent is deleted and the child's lookup is emptied.[^s5]
- `Restrict` ("Don't allow deletion"): the parent can't be deleted while children still point to it.[^s5]
- `Cascade` ("Delete this record also"): the children are deleted along with the parent.[^s5][^s1]

Because `deleteConstraint` lives on the field definition, the choice is versioned and deployed like any other field setting rather than being configured per org by hand.[^s5]

## Enabling cascade on lookups

The Cascade option is not available out of the box. Salesforce keeps it disabled by default to prevent accidental data loss, and an org gets it only through Salesforce Support: a System Administrator raises an activation request, which must include an answer to an acknowledgment about bypassing security.[^s2] Even once enabled, cascade and its related options apply to custom lookup relationships and aren't offered for lookups to standard objects.[^s2][^s1] The bypass matters because a cascading delete removes child records without checking the deleting user's sharing access or security settings on those children.[^s1][^s2]

## Limits and gotchas

- **Size ceiling.** One delete can't remove more than 100,000 combined parent and child records; exceeding it raises `DELETE_OPERATION_TOO_LARGE`.[^s2]
- **Junction plus roll-up.** Deleting a master fails with "too many associations" when it has 200 or more junction records and the other master rolls up the junction; trim junction rows to 200 or fewer first.[^s3]
- **Chained lookups.** Options apply at each level, so a Cascade at one level can collide with a Restrict below it and the delete fails as still linked.[^s2]
- **No trigger on children.** Cascading deletes don't invoke Apex triggers on the removed children; only the record that started the delete is evaluated.[^s4]
- **Silent history.** The parent's deletion isn't recorded in the child's field history, so audit trails on the child show no event.[^s2]
- **Undelete is parent-driven.** After undelete triggers run only on the top-level record; recovering it restores cascaded children without firing their triggers.[^s6]

The trigger gap is the most common design bug. Logic that must run when a child disappears — maintaining a counter, cleaning up an external system, writing an audit row — belongs in the parent's delete trigger or in a separate cleanup job, not in the child's own trigger.[^s4][^s6]

## When to use which option

Choose master-detail when the child has no meaning without the parent and should share its lifecycle and security.[^s1] For lookups, keep the default clear-value option when children are independent records, use Restrict when orphaned children would corrupt reporting or integrations, and request Cascade only for custom child objects that should vanish with their parent and whose deletion may safely skip sharing checks.[^s1][^s2][^s5] Large purges should be batched under the 100,000-record ceiling, so each delete stays within the limit.[^s2]

## Connections

Cascade delete is a facet of **object relationships** and of broader **data management**, and it is the deletion dimension of the **lookup vs. master-detail** choice.[^s1] Cascaded records land in the **Recycle Bin** and are restored with their parent.[^s1][^s6] **Junction objects** and **roll-up summary fields** interact to produce the 200-association error.[^s3] The behavior **depends on** the **sharing model** because cascade bypasses it, is **configured via** the **Metadata API** `deleteConstraint` attribute, and is **consumed by** **Apex triggers**, which see only the initiating record.[^s2][^s5][^s4] Missing **field history** entries on children are a side effect worth flagging to auditors.[^s2]

## Sources

[^s1]: Salesforce Help, "Considerations for Object Relationships". https://help.salesforce.com/s/articleView?id=platform.relationships_considerations.htm&language=en_US&type=5 (accessed 2026-12-11)
[^s2]: Salesforce Help, "Enable the Cascade Delete on Custom Lookup Relationships Feature in Salesforce". https://help.salesforce.com/s/articleView?id=000382017&language=en_US&type=1 (accessed 2026-12-11)
[^s3]: Salesforce Help, "Error 'Record Has Too Many Associations with Other Objects' When Deleting a Salesforce Record in a Master-Detail Junction Object Relationship". https://help.salesforce.com/s/articleView?id=000386246&language=en_US&type=1 (accessed 2026-12-11)
[^s4]: Salesforce Developers, "Operations That Don't Invoke Triggers — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_triggers_ignoring_operations.htm (accessed 2026-12-11)
[^s5]: Salesforce Developers, "CustomField — Metadata API Developer Guide". https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-customfield.html (accessed 2026-12-11)
[^s6]: Salesforce Developers, "Triggers and Recovered Records — Apex Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_triggers_recovered_records.htm (accessed 2026-12-11)
