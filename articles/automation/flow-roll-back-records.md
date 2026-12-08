---
id: kt:flow-roll-back-records
type: Feature
title: Roll Back Records Element (Flow)
aliases: [Roll Back Records, Rollback element, Flow Rollback element, FlowRecordRollback, roll back records in screen flows]
domain: automation
summary: >-
  A Flow Builder element, available only in screen flows, that rolls back the current transaction and cancels its
  pending record changes; usually placed on a fault path before the error screen, it cannot undo work committed
  before an earlier screen.
release: "Winter '27"
status: current
broader: [kt:screen-flow, kt:flow-builder]
related: [kt:flow-fault-handling, kt:flow-transaction-boundaries, kt:flow-data-elements, kt:apex-callouts]
relations:
  - {predicate: alternativeTo, object: kt:flow-custom-error-element}
  - {predicate: dependsOn, object: kt:transaction-control}
  - {predicate: configuredVia, object: kt:metadata-api}
sources:
  - id: s1
    title: "Roll Back Changes After an Error (Flow Implementation II)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-implementation-2/roll-back-changes-after-an-error
    type: official-learning
    accessed: 2026-12-08
  - id: s2
    title: "Flow (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-flow.html
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Building Forms (Platform Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/decision-guides/guide/build-forms.html
    type: official-docs
    accessed: 2026-12-08
  - id: s4
    title: "Learn MOAR in Winter '22 with Flow Enhancements"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2021/learn-moar-in-winter-22-with-flow-enhancements
    type: official-blog
    accessed: 2026-12-08
created: 2026-12-08
---

# Roll Back Records Element (Flow)

**Roll Back Records** is a Flow Builder element that rolls back the current transaction and cancels the record changes still pending in it.[^s2] It is available only in screen flows.[^s1][^s2] Its typical job is error recovery: when one data operation in a multi-step screen flow fails, the element undoes the creates, updates and deletes that ran earlier in the same transaction, so the org is not left with half-finished work.[^s1][^s3]

## How it works

By default, an element that fails and follows a **fault path** does not roll anything back; the changes made before the failure stay in the transaction and are committed.[^s1] The Salesforce Architects forms guide gives the classic case: if the first two DML elements succeed and the third fails, the first two still create and update records unless the flow rolls back.[^s3] Adding Roll Back Records to the fault path cancels those pending changes, so a group of operations behaves as all-or-nothing.[^s1][^s3]

The element was introduced as the screen-flow "Rollback" element in Winter '22, described as a way to cancel pending record changes when a flow element fails at run time.[^s4] In flow metadata it is stored as an array of `FlowRecordRollback` nodes, available from API version 52.0.[^s2] Each node has a single optional connector that names the element to run after the rollback completes, so the flow can carry on, typically to an error screen.[^s2]

## Transaction boundaries

The element rolls back only the **current** transaction.[^s1] In a screen flow, each screen (and each local action) ends one transaction and starts another, and pending DML is committed at that point.[^s1][^s3] So a rollback placed after a screen cannot undo changes that were saved before that screen.[^s1] Trailhead's example: a rollback on the fault path of a later Create Records element does not reverse an Update Records or Create Records that ran before an intervening screen.[^s1]

## Placement and gotchas

- **Put it before the error screen.** Flows pause at screens, and a user who closes the window never reaches later elements, so the rollback must run first.[^s1]
- **Screen flows only.** Record-triggered flows use the Custom Error element instead, which also rolls back the transaction; other flow types have no rollback element.[^s1]
- **Design the boundaries.** Group the operations that must succeed together between the same pair of screens, because a rollback cannot reach across a screen.[^s1][^s3]
- **Callouts break the transaction.** Pending DML blocks a synchronous callout, and the guide's Flow fix is "Always start a new transaction" on the action.[^s3]
- **Partial-success saves.** From API 62.0, Create Records can be set to save only the successful records instead of rolling back the transaction when one record fails; the default is to roll back.[^s2]

## When to use it vs. alternatives

Use Roll Back Records in screen flows that perform several dependent data operations, such as creating a parent and its children, where a partial save would leave inconsistent data.[^s1][^s3] In record-triggered flows the equivalent is the Custom Error element, which also shows the user a message and blocks the triggering change.[^s1] The element always rolls back the whole current transaction rather than to a chosen point.[^s2]

## Connections

Roll Back Records is a Flow Builder element (`kt:flow-builder`) that exists only in screen flows (`kt:screen-flow`), hence the two `broader` edges.[^s1][^s2] It is the main recovery tool in `kt:flow-fault-handling`, and how far it reaches is set by `kt:flow-transaction-boundaries`, where screens commit pending work.[^s1][^s3] It undoes the changes made by the Create, Update and Delete Records elements (`kt:flow-data-elements`).[^s1] It is an `alternativeTo` `kt:flow-custom-error-element`, which plays the same role for record-triggered flows.[^s1] It `dependsOn` platform `kt:transaction-control`, the rollback semantics that Apex exposes as savepoints, and `kt:apex-callouts` constrain it because pending DML must be resolved before a callout.[^s3] Its definition deploys as part of Flow metadata through the `kt:metadata-api`.[^s2]

## Sources

[^s1]: Trailhead, "Roll Back Changes After an Error (Flow Implementation II)". https://trailhead.salesforce.com/content/learn/modules/flow-implementation-2/roll-back-changes-after-an-error (accessed 2026-12-08)
[^s2]: Salesforce Developers, "Flow (Metadata API Developer Guide)". https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-flow.html (accessed 2026-12-08)
[^s3]: Salesforce Architects, "Building Forms (Platform Decision Guides)". https://architect.salesforce.com/docs/architect/decision-guides/guide/build-forms.html (accessed 2026-12-08)
[^s4]: Salesforce Admins Blog, "Learn MOAR in Winter '22 with Flow Enhancements". https://admin.salesforce.com/blog/2021/learn-moar-in-winter-22-with-flow-enhancements (accessed 2026-12-08)
