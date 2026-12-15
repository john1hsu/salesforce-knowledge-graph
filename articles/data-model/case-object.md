---
id: kt:case-object
type: StandardObject
title: Case Object
aliases: [Case, Cases, Salesforce case, support case, Case standard object]
domain: data-model
summary: >-
  The standard object that stores a customer issue or problem, linking it to an account, contact, owner and optional
  parent case, with a Status picklist that decides whether the case counts as open or closed.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:service-cloud, kt:web-to-case, kt:email-to-case, kt:record-types, kt:merge-records, kt:escalation-rules]
relations:
  - {predicate: consumedBy, object: kt:service-cloud}
  - {predicate: dependsOn, object: kt:business-processes}
  - {predicate: integratesWith, object: kt:assignment-rules}
  - {predicate: integratesWith, object: kt:entitlement-management}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: implements, object: kt:self-relationships}
  - {predicate: coveredBy, object: kt:service-cloud-consultant-certification}
sources:
  - id: s1
    title: "Object Reference for the Salesforce Platform: Case"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-case.html
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Salesforce Field Reference: CaseStatus"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-casestatus.html
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Set Up Case Merge in Lightning Experience"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=service.cases_set_up_lex_case_merge.htm&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Merge Duplicate Cases in Lightning Experience"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=service.cases_merge.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Related Cases"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.cases_related.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Guidelines for Working with Cases"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.cases_edit.htm&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s7
    title: "Set Up Case Escalation and Entitlements: Create Support Processes for Cases"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-support-processes-cases
    type: official-learning
    accessed: 2026-12-15
  - id: s8
    title: "Salesforce Certified Agentforce Service Consultant Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298989&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-15
  - id: s9
    title: "Things to Know About Cases"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=sf.cases_intro_considerations.htm&language=en_us
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# Case Object

The **Case** object represents a customer issue or problem.[^s1] It is the record that support teams assign, work, escalate and close, and the one that intake channels, service-level tracking and service reporting attach to. In the API it supports create, update, upsert, delete, undelete, query and search, among other calls.[^s1]

## Key fields

- **CaseNumber** is an autonumber assigned on insert. It can't be set directly or changed later.[^s1]
- **Status** is a picklist that controls **IsClosed**. Each status value implies open or closed, and IsClosed can't be written directly.[^s1]
- **ClosedDate** records when the case was closed and is read-only.[^s1]
- **AccountId and ContactId** identify the customer. If you omit the account on create, it defaults to the contact's account.[^s1]
- **ParentId** is a lookup to another case, which creates a case hierarchy.[^s1]
- **Origin, Priority, Type and Reason** are picklists that classify the case, for example an origin of Email, Phone or Web.[^s1]
- **Subject** holds up to 255 characters, and **Description** up to 32 KB.[^s1]
- **SuppliedEmail and SuppliedName** are stored on the case itself, separately from the linked contact. Auto-response rules fall back to SuppliedEmail when the contact has no email address.[^s1]
- **IsEscalated** is a flag that can be set through the API. It doesn't change how the case can be used, queried, updated or deleted.[^s1]

## Status and support processes

The available statuses are themselves records. The CaseStatus object stores each value's label, API name, sort order, whether it is the default, and whether it means closed.[^s2] Code and reports should therefore test IsClosed rather than compare Status with the word "Closed", because an org can define several closed statuses.[^s1][^s2]

Different teams rarely share one lifecycle. A support process selects which Status values apply, and a record type ties that process to a page layout. In Trailhead's example, an Inquiry process offers only New, Working, On Hold and Closed, while a separate Product Support process keeps statuses for logging and fixing defects.[^s7]

## Ownership and access

Active assignment rules can reassign a case. If no rule entry matches, the case goes to the org's default case owner.[^s6] API clients choose this behavior with the assignment rule header: set either a specific rule ID or the use-default-rule flag, not both.[^s1]

The Manage Cases permission covers creating, editing, deleting and transferring cases.[^s6] Sharing is stored in CaseShare and CaseOwnerSharingRule, and field history in CaseHistory.[^s1]

## Related and merged cases

A parent case can have a Related Cases list showing the cases directly below it. From that list, users can close cases, change their owner or change their status in bulk.[^s5]

Merging is different: it combines duplicates. Users can merge up to three cases into one, choosing a master and which field values it keeps.[^s4] An admin must first turn on Merge Cases in Setup and decide whether duplicates are deleted or kept with a chosen merged status.[^s3] Deleted duplicates go to the recycle bin for 15 days,[^s4] and their MasterRecordId points to the surviving case.[^s1]

## Limits and gotchas

- **Merges are final.** A case merge can't be undone.[^s3]
- **Attachments are at risk.** Merging cases that have attachments isn't supported and may delete those attachments.[^s3]
- **Some children stay behind.** Case milestones, case shares and case team records aren't merged into the master.[^s3]
- **Omni-Channel blocks merges.** Duplicates waiting in an Omni-Channel queue, or assigned to reps as Opened or Assigned work, can't be merged.[^s3]
- **Changing the contact doesn't move the account.** The existing account stays until someone edits it.[^s6] The API fills it from the new contact only when AccountId is empty.[^s1]
- **Changing the account can remove access.** Manual shares are deleted for users who can't read the new account.[^s6]
- **Portal visibility isn't security.** IsVisibleInSelfService doesn't alter sharing, so users with access can still open the case by direct URL.[^s1]
- **Case is a reserved word in Java.** Java API clients must use `_case` instead.[^s1]

## When to use it (and when not)

Use Case when a customer problem needs an owner, a status and a closure. Use a parent case to group similar issues under one record, or to split one problem among several people.[^s9] Use merge only when two cases describe the same issue, because the action can't be reversed.[^s3] Before building a custom ticket object, weigh what it would lack: assignment rules, support processes and case merge are already built around Case.[^s3][^s6][^s7]

## Connections

- **broader** [[kt:standard-objects]]: Case is part of the standard object reference.[^s1]
- **consumedBy** and **related** [[kt:service-cloud]], whose consultant exam asks candidates to design case management from creation to closure. That is the basis for the **coveredBy** edge to [[kt:service-cloud-consultant-certification]].[^s8]
- **dependsOn** [[kt:business-processes]] and **related** [[kt:record-types]]: together they decide which statuses a team sees.[^s7]
- **integratesWith** [[kt:assignment-rules]] for ownership; **related** [[kt:escalation-rules]], the automation counterpart to the case's IsEscalated flag.[^s1][^s6]
- **integratesWith** [[kt:entitlement-management]]: the EntitlementId lookup links a case to the support a customer is owed.[^s1]
- **integratesWith** [[kt:change-data-capture]] through CaseChangeEvent, available from API version 44.0.[^s1]
- **implements** [[kt:self-relationships]] through ParentId, and **related** [[kt:merge-records]] through MasterRecordId.[^s1]
- **related** [[kt:web-to-case]] and [[kt:email-to-case]]: intake channels that match the Web and Email origin values.[^s1]

## Sources

[^s1]: Salesforce Developers, "Object Reference for the Salesforce Platform: Case". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-case.html (accessed 2026-12-15)
[^s2]: Salesforce Developers, "Salesforce Field Reference: CaseStatus". https://developer.salesforce.com/docs/platform/field-reference/references/field-reference/salesforce-field-reference-casestatus.html (accessed 2026-12-15)
[^s3]: Salesforce Help, "Set Up Case Merge in Lightning Experience". https://help.salesforce.com/s/articleView?language=en_US&id=service.cases_set_up_lex_case_merge.htm&type=5 (accessed 2026-12-15)
[^s4]: Salesforce Help, "Merge Duplicate Cases in Lightning Experience". https://help.salesforce.com/s/articleView?id=service.cases_merge.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s5]: Salesforce Help, "Related Cases". https://help.salesforce.com/s/articleView?id=sf.cases_related.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s6]: Salesforce Help, "Guidelines for Working with Cases". https://help.salesforce.com/s/articleView?language=en_US&id=sf.cases_edit.htm&type=5 (accessed 2026-12-15)
[^s7]: Trailhead, "Set Up Case Escalation and Entitlements: Create Support Processes for Cases". https://trailhead.salesforce.com/content/learn/projects/set-up-case-escalation-entitlements/create-support-processes-cases (accessed 2026-12-15)
[^s8]: Salesforce Help, "Salesforce Certified Agentforce Service Consultant Exam Guide". https://help.salesforce.com/s/articleView?id=005298989&language=en_US&type=1 (accessed 2026-12-15)
[^s9]: Salesforce Help, "Things to Know About Cases". https://help.salesforce.com/apex/HTViewHelpDoc?id=sf.cases_intro_considerations.htm&language=en_us (accessed 2026-12-15)
