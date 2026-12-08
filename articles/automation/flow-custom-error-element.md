---
id: kt:flow-custom-error-element
type: Feature
title: Custom Error Element (Flow)
aliases: [Flow Custom Error, Custom Error element, Custom Error flow element, FlowCustomError]
domain: automation
summary: >-
  A Flow Builder element for record-triggered flows that shows a builder-defined error message to the user,
  rolls back the current transaction and blocks the change that triggered the flow, giving admins a
  declarative way to stop saves and deletes that validation rules can't cover.
release: "Winter '27"
status: current
broader: [kt:record-triggered-flow, kt:flow-builder]
related: [kt:flow-fault-handling, kt:flow-transaction-boundaries, kt:order-of-execution, kt:flow-roll-back-records]
relations:
  - {predicate: alternativeTo, object: kt:validation-rules}
  - {predicate: alternativeTo, object: kt:apex-triggers}
  - {predicate: dependsOn, object: kt:transaction-control}
  - {predicate: configuredVia, object: kt:metadata-api}
sources:
  - id: s1
    title: "Flow Implementation 2: Roll Back Changes After an Error"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-implementation-2/roll-back-changes-after-an-error
    type: official-learning
    accessed: 2026-11-29
  - id: s2
    title: "Use a Custom Error Element and Flow to Prevent Record Deletion | Automate This!"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2024/use-a-custom-error-element-and-flow-to-prevent-record-deletion-automate-this
    type: official-blog
    accessed: 2026-11-29
  - id: s3
    title: "Flow (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-flow.html
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "Salesforce Flow: Custom Error Component"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforce-flow-custom-error-component/
    type: partner
    accessed: 2026-11-29
created: 2026-11-29
---

# Custom Error Element (Flow)

The **Custom Error** element is a Flow Builder element for record-triggered flows. When a flow reaches it, the element shows an error message that the builder designed, rolls back the current transaction and blocks the record change that started the flow.[^s1] It arrived with the Winter '24 release and gave admins a declarative way to stop a save or delete with their own logic.[^s2][^s4] Before that, a hard stop with a custom message usually meant a validation rule or an Apex before trigger that called `addError()`.[^s4]

## How it works

The element only works in record-triggered flows. Its screen-flow counterpart is **Roll Back Records**, and each element is limited to its own flow type.[^s1] A Custom Error can sit on a normal path, so it acts as a declarative validation step after Get Records or Decision logic. It can also sit at the end of a fault path, so a failed element produces a clear message instead of a generic one.[^s1] Several fault connectors in one flow can point to the same Custom Error element.[^s1]

Configuration has two parts:

- **Message text.** Each message can be up to 255 characters and can include merge fields such as `{!$Flow.FaultMessage}`, `$Record` fields or `$User` fields. This lets the message name the record or greet the running user.[^s1][^s2]
- **Where to show it.** The documented option is a window on the record page.[^s1] One element can also hold several messages, each placed on its own: on a specific field, in the window, or both, with different text for each.[^s4]

In metadata, a flow stores these elements in its `customErrors` field, an array of `FlowCustomError` entries. It sits next to the separate array that holds screen-flow Roll Back Records nodes.[^s3] That means Custom Error logic deploys with the flow definition through the Metadata API like any other element.[^s3]

## Why it matters: blocking deletes and richer messages

The best-known use is preventing deletion. Validation rules don't fire when a record is deleted, so a record-triggered flow on delete is the declarative way to enforce a "can't delete if…" rule.[^s1] Salesforce's admin team gives an example: a flow on Account delete looks up related contacts and opportunities. A Decision then routes each blocking condition to a Custom Error that explains why the delete was refused.[^s2] The same post points out that validation-rule messages are plain text and can't use global variables such as `$User`. Custom Error messages can, which makes them more helpful to the user.[^s2]

## Limits and gotchas

- It is record-triggered only. Screen flows use Roll Back Records instead, and other flow types have no equivalent element.[^s1]
- Messages are capped at 255 characters each, including merge-field output, so keep dynamic text short.[^s1]
- In a record-triggered flow, an error with no fault path already blocks the triggering change. Once you add a fault path, the triggering change completes even though the flow failed, unless that path ends in a Custom Error.[^s1]
- A fault path on its own does not undo earlier work in the transaction. Ending the path in a Custom Error restores all-or-nothing behavior.[^s1]
- It does not replace validation rules. Simple single-record field checks still belong in validation rules, while Custom Error suits multi-record lookups, deletes and personalized messages.[^s4][^s2]

## When to use it vs. alternatives

Use a **validation rule** when a formula on the record being saved can express the condition. Use the **Custom Error element** when the check needs queried related records or decision logic, must run on delete, or needs a message with merge fields.[^s1][^s2] An **Apex trigger** with `addError()` is still the choice when you need code-level control, but Custom Error removes the need for code in many common blocking scenarios.[^s4]

## Connections

Custom Error is an element of **Flow Builder** used inside **record-triggered flows**, and it is the record-triggered half of the rollback tools described under **flow fault handling**.[^s1] Its behavior depends on **transaction control** and **flow transaction boundaries**, because it reverses the whole current transaction, and it runs at the flow's point in the save **order of execution**.[^s1] It is a declarative **alternative to validation rules** and to **Apex triggers** that call `addError()`.[^s2][^s4] It is stored as `FlowCustomError` in flow metadata and deployed through the **Metadata API**.[^s3]

## Sources

[^s1]: Trailhead, "Flow Implementation 2: Roll Back Changes After an Error". https://trailhead.salesforce.com/content/learn/modules/flow-implementation-2/roll-back-changes-after-an-error (accessed 2026-11-29)
[^s2]: Salesforce Admins Blog, "Use a Custom Error Element and Flow to Prevent Record Deletion | Automate This!". https://admin.salesforce.com/blog/2024/use-a-custom-error-element-and-flow-to-prevent-record-deletion-automate-this (accessed 2026-11-29)
[^s3]: Salesforce Developers, "Flow" metadata type, Metadata API Developer Guide. https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-flow.html (accessed 2026-11-29)
[^s4]: Salesforce Ben, "Salesforce Flow: Custom Error Component". https://www.salesforceben.com/salesforce-flow-custom-error-component/ (accessed 2026-11-29)
