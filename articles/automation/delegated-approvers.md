---
id: kt:delegated-approvers
type: Feature
title: Delegated Approvers
aliases: [delegated approver, Delegated Approver field, DelegatedApproverId, approval delegation, ApprovalDelegation, delegate approvals]
domain: automation
summary: >-
  Mechanisms that let another user act on approval requests on an approver's behalf: the long-standing
  Delegated Approver lookup on the User record used by classic approval processes, and the ApprovalDelegation
  object (API 68.0) that transfers approval responsibilities to a user, group or queue for a date range.
release: "Winter '27"
status: current
broader: [kt:approval-processes]
related: [kt:user-management, kt:public-groups, kt:queues, kt:record-locking, kt:revenue-cloud]
relations:
  - {predicate: dependsOn, object: kt:flow-orchestrator}
  - {predicate: configuredVia, object: kt:user-management}
sources:
  - id: s1
    title: "ApprovalDelegation | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-approvaldelegation.html
    type: official-docs
    accessed: 2026-12-09
  - id: s2
    title: "User | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-user.html
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "Approval Process Checklist"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.salesforce_approvals_cheatsheet.meta/salesforce_approvals_cheatsheet/approvals_checklist.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s4
    title: "Delegated Approver cannot see anything in the 'Items to Approve' list"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385979&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-09
  - id: s5
    title: "User Fields"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.user_fields.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-09
  - id: s6
    title: "Salesforce Winter '27: 3 New Advanced Approvals Features"
    publisher: Nebula Consulting
    url: https://nebulaconsulting.co.uk/insights/salesforce-winter-27-release-whats-new-for-advanced-approvals-in-revenue-cloud/
    type: partner
    accessed: 2026-12-09
created: 2026-12-09
---

# Delegated Approvers

A **delegated approver** is a person (or group) allowed to approve or reject approval requests on behalf of the user who was actually assigned as approver. Salesforce has two generations of the idea. The original is a lookup field on the User record that classic approval processes honour step by step.[^s3][^s5] The newer one is the **ApprovalDelegation** object, which hands a user's approval responsibilities to someone else for a defined window of time.[^s1]

## The Delegated Approver field (classic approvals)

Every user record carries a **Delegated Approver** lookup, which admins or users fill in to name the stand-in for that user's approval requests.[^s5] In the API it is a polymorphic reference (relationship name `DelegatedApprover`) that can point to a User or a Group, and it has existed since API version 8.0.[^s2] Salesforce's approval planning checklist tells admins to decide on delegated approvers up front and to populate this field on each approver's user detail page.[^s3] Delegation is enabled per step: an approval request can be acted on by the approver's designated delegate, but the option can be switched off.[^s3] On the step it appears as a checkbox stating that the approver's delegate may also approve the request.[^s4]

## Gotchas with classic delegation

- **Items to Approve is blind to delegates.** A delegate can approve, but pending records do not show in their Items to Approve list; only directly assigned approvers see them there, and Salesforce calls this expected behaviour.[^s4]
- **Email routing needs a preference.** Setting the delegate's "Receive Approval Request Emails" option to include delegated approvals makes Salesforce email them when a record enters a process where they are the delegate.[^s4]
- **Visibility workaround.** Salesforce suggests a custom checkbox set by field updates on submission and cleared on final approval, rejection or recall, then a list view filtered on it.[^s4]
- **Static by design.** The lookup has no start or end date, so the delegate stays in place until someone edits the user record.[^s2][^s5]

## ApprovalDelegation (date-ranged delegation)

API version 68.0 introduced the **ApprovalDelegation** standard object. Each record transfers one user's approval responsibilities to another user, group or queue for a specified date range.[^s1] The record names the delegating user (`DelegatedFromUser`) and a polymorphic `DelegatedTo` target, holds optional comments, and has start and end datetimes interpreted in the delegator's time zone; leaving the end empty keeps the delegation active indefinitely.[^s1] Records are auto-numbered (for example `AD-000000001`), support the usual create, update, query and upsert calls, and have an associated history object for field tracking.[^s1] The object is available in Enterprise, Unlimited and Developer Editions where Advanced Approvals is enabled.[^s1]

Partner coverage of the Winter '27 release describes this as letting approvers in Advanced Approvals, which run on Flow Orchestration, assign delegates who approve or reject on their behalf by creating Approval Delegation records.[^s6]

## When to use which

Use the User field when an org still runs classic approval processes and a standing deputy (an executive assistant, a regional lead) should always be able to act.[^s3][^s5] Use ApprovalDelegation where Advanced Approvals is enabled and cover is temporary, such as holidays or leave, since the date range makes the hand-off start and stop on its own and can target a group or queue rather than one person.[^s1][^s6]

## Connections

- **Broader:** [[kt:approval-processes]] — delegation only exists as a property of approval steps and approval work items.[^s3]
- **Related:** [[kt:user-management]] holds the Delegated Approver lookup;[^s5] [[kt:public-groups]] and [[kt:queues]] are valid delegation targets;[^s1][^s2] [[kt:record-locking]] is the companion approval behaviour on the record under review; [[kt:revenue-cloud]] is where Advanced Approvals and its delegation records surface.[^s6]
- **dependsOn** [[kt:flow-orchestrator]] — Advanced Approvals, and therefore ApprovalDelegation, run on the orchestration engine.[^s6]
- **configuredVia** [[kt:user-management]] — classic delegates are set on the user record.[^s3]

## Sources

[^s1]: Salesforce Developers, "ApprovalDelegation". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-approvaldelegation.html (accessed 2026-12-09)
[^s2]: Salesforce Developers, "User". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-user.html (accessed 2026-12-09)
[^s3]: Salesforce Developers, "Approval Process Checklist". https://developer.salesforce.com/docs/atlas.en-us.salesforce_approvals_cheatsheet.meta/salesforce_approvals_cheatsheet/approvals_checklist.htm (accessed 2026-12-09)
[^s4]: Salesforce Help, "Delegated Approver cannot see anything in the 'Items to Approve' list". https://help.salesforce.com/s/articleView?id=000385979&language=en_US&type=1 (accessed 2026-12-09)
[^s5]: Salesforce Help, "User Fields". https://help.salesforce.com/s/articleView?language=en_US&id=sf.user_fields.htm&amp=&type=5 (accessed 2026-12-09)
[^s6]: Nebula Consulting, "Salesforce Winter '27: 3 New Advanced Approvals Features". https://nebulaconsulting.co.uk/insights/salesforce-winter-27-release-whats-new-for-advanced-approvals-in-revenue-cloud/ (accessed 2026-12-09)
