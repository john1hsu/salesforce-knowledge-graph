---
id: kt:macros
type: Feature
title: Macros
aliases: [Salesforce macros, Service Cloud macros, Macro Builder, bulk macros, irreversible macros]
domain: automation
summary: >-
  Saved sets of instructions that a user runs from the Macros utility to perform a repetitive sequence of
  record actions, such as inserting an email template, updating fields and sending, on the open record in one
  click; built with the point-and-click Macro Builder and widely used by Service Cloud reps.
release: "Winter '27"
status: current
broader: [kt:process-automation, kt:service-cloud]
related: [kt:lightning-service-console, kt:quick-text, kt:email-templates, kt:permission-sets]
relations:
  - {predicate: dependsOn, object: kt:quick-actions}
  - {predicate: alternativeTo, object: kt:screen-flow}
  - {predicate: configuredVia, object: kt:app-manager}
sources:
  - id: s1
    title: "Drive Automation with Macros"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/macros-for-admins-quick-look/drive-automation-with-macros
    type: official-learning
    accessed: 2026-12-04
  - id: s2
    title: "Use Macros to Save Time"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/macros-quick-look-for-agents/use-macros-to-save-time
    type: official-learning
    accessed: 2026-12-04
  - id: s3
    title: "Create Macros and Quick Text to Reduce Clicks"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service-cloud-agent-productivity/create-a-macro-and-quick-text
    type: official-learning
    accessed: 2026-12-04
created: 2026-12-04
---

# Macros

A **macro** in Salesforce is a stored set of instructions that performs a system task. When a user runs a macro from the Macros item in an app's utility bar, Salesforce carries out each instruction, in order, on the record that is open.[^s1] The point is to collapse a routine multi-click sequence, for example choosing an email template, filling fields and changing the case status, into one action a service rep can trigger in seconds.[^s1][^s2] Macros are most associated with the Service Console, but they work on standard and custom objects that allow quick actions and have a customizable page layout.[^s3]

## Types of macro

Salesforce distinguishes three kinds of macro by what their instructions do.[^s1] **Regular** macros perform actions that are not submitted, sent or saved, such as inserting an email template into the email composer without sending it, so the user can still review and change the result. **Irreversible** macros perform permanent actions, such as sending an email to a customer or changing a case's status; they contain a *Submit Action* instruction. **Bulk** macros run their actions on multiple records rather than just the open one.[^s1] Creating, editing or running an irreversible macro needs the **Manage Macros Users Can't Undo** permission, which gives admins a separate control over the macros that cannot be rolled back.[^s1]

Typical uses Salesforce cites include sending a canned answer and closing the case in one click, logging a voicemail and creating a follow-up task, updating escalation fields while adding a comment, and closing a case while sending a closure email and satisfaction survey.[^s1]

## How it works

Macros are built in the **Macro Builder**. From a record, the user opens the Macros utility, clicks Create Macro, gives it a name and description, and picks the object it applies to (the object being viewed by default) and, if folders are enabled, a folder; Edit Instructions then opens the builder.[^s1][^s3] The builder's canvas shows a representation of the starting record page rather than live data. The user clicks Add Instruction, then clicks an element on the canvas, such as the Email action in the publisher, and configures the step in the instruction panel. Clicking Send on the canvas adds the irreversible Submit Action step.[^s3] **Add Logic** inserts IF/ELSE branches, so a single macro can behave differently depending on the record's values.[^s3]

To run a macro, the user opens a supported record, selects the macro in the Macros utility, reviews its description and instructions, and clicks Run Macro. Each instruction then shows a green dot if it succeeded or a red dot with an error if it failed.[^s2] Several macros can be opened in the utility at once with the + button.[^s3]

**Quick Text** is the companion feature: reusable snippets of up to 4,000 characters, with merge fields, line breaks and lists, inserted into emails, chats and logged calls. A macro can insert quick text automatically as one of its steps.[^s2][^s3]

## Setup

Rolling out macros takes a few admin steps.[^s1]

- The record page must include a publisher, such as the Chatter component, carrying the actions macros will drive, for example Email or Log a Call.[^s1]
- Add Macros as a utility item to each console app in App Manager, and add Macros and Quick Text to the app's navigation items.[^s1]
- Give users create, edit and delete access on the macro object through a permission set; the Macros tab is hidden by default, even for System Administrators.[^s1][^s3]
- Decide on sharing: macros and quick text are private by default and can be shared through folders or public org-wide defaults.[^s3]

In Lightning Experience, sharing works through **folders**, which must be enabled in Setup; folder sharing overrides item-level sharing, and an item outside a folder is visible only to its owner, creator and admins. Classic shares individual macros with the Share button. Setting the org-wide default for macros and quick text to public also works, but Salesforce does not recommend it for most orgs.[^s3]

## Limits and gotchas

- Macros cannot be created or run from list views; the message "This page doesn't support macros" means the user is not on a supported record page.[^s3]
- If the Run Macro button is missing, the page most likely doesn't support macros.[^s2]
- After folders are enabled, earlier Classic-style sharing on individual items is ignored, so plan the folder structure before switching.[^s3]
- Quick text needs at least one channel. Without one it can't be used in any action, and the Portal and Internal channels have no Lightning equivalent.[^s3]
- Irreversible and bulk steps act immediately; Salesforce's rep training warns that some macros can't be undone or touch many records, so users should review a macro's instructions before running it.[^s2]

## When to use it (and when not)

Use macros when a rep repeats the same sequence of publisher actions and field changes on a record many times a day, and the steps can be recorded once. They are a user-run productivity tool working through the page's own actions, so they suit consistent replies and case updates.[^s1][^s2] When a process needs guided input, data lookups, or branching that depends on more than the current record, a **screen flow** is usually the better fit. Changes that should happen without anyone clicking anything belong in record-triggered automation; these are design judgments for this graph rather than Salesforce guidance.

## Connections

Macros sit under **process automation** and are a core productivity feature of **Service Cloud**, surfaced in the **Lightning Service Console** utility bar.[^s1] They **depend on quick actions**, since their instructions drive the publisher's actions such as Email and Log a Call, and they commonly insert **email templates** and **quick text**.[^s1][^s3] Access is granted through **permission sets**, and the Macros utility is **configured via App Manager**.[^s1] For guided, multi-step work they are an **alternative to screen flows**.

## Sources

[^s1]: Trailhead, "Drive Automation with Macros". https://trailhead.salesforce.com/content/learn/modules/macros-for-admins-quick-look/drive-automation-with-macros (accessed 2026-12-04)
[^s2]: Trailhead, "Use Macros to Save Time". https://trailhead.salesforce.com/content/learn/modules/macros-quick-look-for-agents/use-macros-to-save-time (accessed 2026-12-04)
[^s3]: Trailhead, "Create Macros and Quick Text to Reduce Clicks". https://trailhead.salesforce.com/content/learn/modules/service-cloud-agent-productivity/create-a-macro-and-quick-text (accessed 2026-12-04)
