---
id: kt:emailmessage-object
type: StandardObject
title: EmailMessage Object
aliases: [EmailMessage, Email Message object, EmailMessage standard object, Enhanced Email records]
domain: data-model
summary: >-
  The standard object that stores an email as its own record in orgs using Email-to-Case or Enhanced Email, with
  sender and recipients held in EmailMessageRelation and access driven by the parent case or the linked task.
release: "Winter '27"
status: current
broader: [kt:standard-objects, kt:activity-data-model]
related: [kt:email-to-case, kt:case-object, kt:shared-activities, kt:einstein-activity-capture, kt:send-email-action]
relations:
  - {predicate: dependsOn, object: kt:polymorphic-relationships}
  - {predicate: consumedBy, object: kt:email-to-case}
  - {predicate: integratesWith, object: kt:content-document-model}
  - {predicate: integratesWith, object: kt:experience-cloud}
sources:
  - id: s1
    title: "EmailMessage (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_emailmessage.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "EmailMessageRelation (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_emailmessagerelation.htm
    type: official-docs
    accessed: 2026-12-31
  - id: s3
    title: "Boost Sales Rep Productivity with Salesforce Activities: Email Integration with Salesforce Guide"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sales_admin_maximize_productivity/sales_admin_maximize_productivity_unit_2
    type: official-learning
    accessed: 2026-12-31
created: 2026-12-31
---

# EmailMessage Object

**EmailMessage** is the standard object that represents an email in Salesforce. It has existed since API version 6.0,
but it is available only in orgs that use Email-to-Case or Enhanced Email, which the object reference says is turned on
automatically for most customers.[^s1] Trailhead adds that Enhanced Email comes enabled out of the box unless the
company is set up for Email-to-Case.[^s3] The object supports the usual create, query, update, upsert, delete and
undelete calls, so integrations and Apex can read and write email history like any other record.[^s1]

## How it works

**One email, two records.** With Enhanced Email, an email sent from Salesforce is saved both as an EmailMessage and as
a Task, but only the EmailMessage appears on the record's detail page.[^s3] The `ActivityId` field links the email to
that Task. On cases it usually points to an open task created for the case owner when an unread email arrives; for
other records Salesforce creates the task automatically.[^s1] Some sources still log email only as Tasks: Trailhead
lists Web-to-Lead, Salesforce for Outlook and Lightning for Outlook as exceptions.[^s3]

**Linking to records.** `ParentId` holds a Case ID and is what Email-to-Case uses.[^s1] `RelatedToId` is polymorphic and
can point to accounts, assets, campaigns, cases, contracts and many custom and industry objects; when `ParentId` is set,
the two should match.[^s1] `Incoming` marks a received email (true) or a sent one (false), and `MessageIdentifier` and
`ThreadIdentifier` carry the message and thread IDs that email clients use to keep conversations together.[^s1]

**Senders and recipients.** Each address on an email is stored as an **EmailMessageRelation** record, which links the
email to a Contact, Lead or User and carries a `RelationType` of FromAddress, ToAddress, CcAddress, BccAddress or
OtherAddress.[^s2] When an address matches no such record, `RelationId` stays null and only the address is kept.[^s2]
The object reference recommends passing record IDs in `CcIds` and `BccIds` instead of raw addresses, so those people are
linked to the email automatically.[^s1]

## Limits and gotchas

- **Sent email is nearly read-only.** Once an email is no longer a draft, only `IsExternallyVisible` and custom fields can be updated.[^s1]
- **Status moves one way.** The `Status` field is mostly read-only; users can change it only from New to Read.[^s1]
- **Private drafts.** With `IsPrivateDraft` true, only the creator can view, update or send the draft, and such drafts show only in Lightning.[^s1]
- **Automation timing.** Trigger and flow updates to a non-draft EmailMessage do not change what was sent; set content with quick action defaults instead.[^s1]
- **Schema limits.** Trailhead notes that custom currency fields are not supported and an EmailMessage can have only one record type.[^s3]
- **Workflow rules.** Legacy workflow rules on EmailMessage can only update fields on the parent case.[^s3]
- **Automated users.** The Update Email Message permission lets automated processes change relations and files on sent emails; Salesforce says not to grant it to people.[^s1]

## Security and sharing

The record's creator always has access unless they are a guest user.[^s1] Beyond that, the access model depends on how
the email got there. For Email-to-Case, access follows the parent case, and drafts are visible only to their creator
or to users with Modify All Data.[^s1] For Enhanced Email, access is activity-based through `ActivityId`, so it follows
the linked task and the Access Activities permission.[^s1] Guest users get read access only when
`IsExternallyVisible` is true, and only emails with a case parent can be shown to external users in Experience Cloud
case feeds.[^s1] Architects reporting on email should therefore expect visibility to mirror cases and activities rather
than a separate sharing model.

## When to use it

Query EmailMessage, not Task, when you need full email content, sender and recipient detail, threading IDs or reply
history; use Task when you only need the activity timeline. Because the object supports triggers, custom fields and
page layouts, it is also the place to add email-specific automation, such as classifying incoming case email.[^s3][^s1]

## Connections

- **Broader:** a [[kt:standard-objects]] member that extends the [[kt:activity-data-model]], since each Enhanced Email record is paired with a Task.[^s1][^s3]
- **Email-to-Case and Case:** [[kt:email-to-case]] stores each inbound and outbound case email here, with `ParentId` pointing to the [[kt:case-object]].[^s1]
- **Polymorphic links:** `RelatedToId`, `From` and `RelationId` are polymorphic lookups, so [[kt:polymorphic-relationships]] rules apply to queries.[^s1][^s2]
- **Files and sites:** attachments are tied to the email as Salesforce files ([[kt:content-document-model]]), and `IsExternallyVisible` controls display in [[kt:experience-cloud]] case feeds.[^s1]

## Sources

[^s1]: Salesforce Developers, "EmailMessage" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_emailmessage.htm (accessed 2026-12-31)
[^s2]: Salesforce Developers, "EmailMessageRelation" (SOAP API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_emailmessagerelation.htm (accessed 2026-12-31)
[^s3]: Trailhead, "Email Integration with Salesforce Guide". https://trailhead.salesforce.com/content/learn/modules/sales_admin_maximize_productivity/sales_admin_maximize_productivity_unit_2 (accessed 2026-12-31)
