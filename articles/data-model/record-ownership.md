---
id: kt:record-ownership
type: Concept
title: Record Ownership
aliases: [record owner, Owner field, change record owner, transfer record ownership, Transfer Record permission]
domain: data-model
summary: >-
  The rule that almost every Salesforce record has a single designated owner (a user, or a queue for supported
  objects) who receives full access to it and anchors role-hierarchy access, ownership-based sharing and transfers.
release: "Winter '27"
status: current
broader: [kt:salesforce-sharing-model]
related: [kt:queues, kt:role-hierarchy, kt:organization-wide-defaults, kt:manual-sharing, kt:lookup-vs-master-detail]
relations:
  - {predicate: enables, object: kt:sharing-rules}
  - {predicate: causes, object: kt:data-skew}
  - {predicate: dependsOn, object: kt:sharing-recalculation}
  - {predicate: integratesWith, object: kt:apex-managed-sharing}
sources:
  - id: s1
    title: "Understanding Sharing (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_bulk_sharing_understanding.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Ownership Data Skew (Designing Record Access for Enterprise Scale)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.draes.meta/draes/draes_group_membership_data_skew.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Change a Record's Owner"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewHelpDoc?id=account_owner.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Control Access to Records (Data Security module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_records
    type: official-learning
    accessed: 2026-12-03
  - id: s5
    title: "Design Your Data Model (Large Data Volumes module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/large-data-volumes/design-your-data-model
    type: official-learning
    accessed: 2026-12-03
  - id: s6
    title: "Behind the Scenes of Record Ownership in Salesforce"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2013/10/behind-the-scenes-of-record-ownership-in-salesforce
    type: official-blog
    accessed: 2026-12-03
created: 2026-12-03
---

# Record Ownership

Record ownership is the starting point of Salesforce record-level security. Each record is owned by a user, or, for custom objects, cases and leads, optionally by a queue.[^s1] The owner is shown in the record's Owner field, and every object carries that field except detail objects on the child side of a master-detail relationship, whose records take their access from the parent.[^s6][^s4] Record-level controls such as organization-wide defaults, the role hierarchy and sharing rules all describe access to records a user does *not* own, so ownership is the baseline everything else opens up from.[^s4]

## How it works

The owner is automatically granted Full Access: they can view, edit, transfer, share and delete the record, subject to their object permissions.[^s1] Behind the scenes Salesforce writes a share-table row for the owner, and access checks then consult object permissions, the object's share table and group-membership tables (groups, queues, roles and territories), granting the least restrictive access found.[^s6] In Apex the owner's row appears with the row cause `Owner`.[^s1]

Ownership drives several other mechanisms:

- **Role hierarchy.** Users above the owner implicitly get Full Access; it is computed at run time.[^s1]
- **Private defaults.** With a Private org-wide default, only the owner and users above them can see, edit and report on the records.[^s4]
- **Ownership-based sharing rules** grant access to records owned by members of a source group.[^s6][^s1]
- **Manual sharing.** The owner can share a record with others via the Share button.[^s4]

Disabling Grant Access Using Hierarchies on a custom object leaves only the owner and users reached through sharing features with access.[^s4]

## Changing the owner

A record can be handed to another user as long as that user has at least Read permission on that object type; transferring records also requires the Transfer Record user permission.[^s3] An owner change has side effects on sharing. Manual shares are removed when the owner changes, while Apex managed sharing survives an owner change or deactivation.[^s1] With a Private default, the user who transferred the record can lose access to it immediately.[^s3] If a trigger changes the owner, the running user generally needs read access to the new owner's user record unless the code runs in system mode.[^s1]

## Limits and gotchas

Salesforce defines ownership data skew as one user owning more than 10,000 records of a single object; the same concentration can occur on a queue, or across one role or public group.[^s2] A typical cause is parking all unassigned leads on a placeholder "dummy" user.[^s2][^s6] When such an owner moves within the role hierarchy, or into or out of a group used as a sharing-rule source, Salesforce must rewrite a very large number of sharing-table entries.[^s2] Owner updates and deletes must strip sharing from the old owner and every user above them, which is why Trailhead calls ownership changes one of the costliest transactions in the platform.[^s5]

Mitigations from Salesforce's guidance:

- Spread ownership across more users to reduce long-running updates.[^s2]
- If a few owners must hold many records, leave them without a role.[^s2][^s5]
- If a role is required, place them in a separate role at the top of the hierarchy and keep them there.[^s2]
- Keep skewed owners out of public groups that act as sharing-rule sources.[^s2]

Changing an account's owner is especially expensive, because sharing and inheritance must be recalculated for all data under the account.[^s2]

## When to use it (and when not)

Ownership is not optional configuration but a design decision. Assign owners who actually work the records so the role hierarchy and ownership-based rules grant sensible access. Use queues when a team, not a person, holds unassigned work, and use criteria-based sharing when access should follow field values rather than who owns the record.[^s1][^s6] For integration or system-owned data, plan the owner up front to avoid skew rather than fixing it after load.[^s5]

## Connections

Ownership sits under the **Salesforce sharing model**, with **organization-wide defaults** setting the baseline for non-owners and the **role hierarchy** extending owner access upward.[^s4][^s1] It enables owner-based **sharing rules** and **manual sharing**, while **Apex managed sharing** persists across owner changes.[^s1] **Queues** act as non-user owners, concentrated ownership causes **data skew**, and owner changes trigger **sharing recalculation**.[^s2] Master-detail children have no owner of their own (see **lookup vs. master-detail**).[^s6]

## Sources

[^s1]: Salesforce Developers, "Understanding Sharing (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_bulk_sharing_understanding.htm (accessed 2026-12-03)
[^s2]: Salesforce Developers, "Ownership Data Skew". https://developer.salesforce.com/docs/atlas.en-us.draes.meta/draes/draes_group_membership_data_skew.htm (accessed 2026-12-03)
[^s3]: Salesforce Help, "Change a Record's Owner". https://help.salesforce.com/HTViewHelpDoc?id=account_owner.htm (accessed 2026-12-03)
[^s4]: Trailhead, "Control Access to Records". https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_records (accessed 2026-12-03)
[^s5]: Trailhead, "Design Your Data Model". https://trailhead.salesforce.com/content/learn/modules/large-data-volumes/design-your-data-model (accessed 2026-12-03)
[^s6]: Salesforce Developers Blog, "Behind the Scenes of Record Ownership in Salesforce" (2013). https://developer.salesforce.com/blogs/engineering/2013/10/behind-the-scenes-of-record-ownership-in-salesforce (accessed 2026-12-03)
