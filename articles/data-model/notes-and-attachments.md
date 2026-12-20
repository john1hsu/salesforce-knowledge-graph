---
id: kt:notes-and-attachments
type: Feature
title: Notes and Attachments
aliases: [Notes & Attachments, Notes and Attachments related list, legacy attachments, Attachment object, classic notes, legacy notes]
domain: data-model
summary: >-
  The legacy way to keep files and notes on records: the Attachment and Note standard objects, each tied to one parent
  record and shown in the Notes & Attachments related list, now superseded by Salesforce Files and enhanced notes
  (ContentNote) in Lightning Experience.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:polymorphic-relationships, kt:data-loader, kt:salesforce-classic, kt:lightning-experience, kt:data-and-file-storage-allocations, kt:data-migration-strategy]
relations:
  - {predicate: replacedBy, object: kt:content-document-model}
  - {predicate: queriedWith, object: kt:soql}
sources:
  - id: s1
    title: "Attachment (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-attachment.html
    type: official-docs
    accessed: 2026-12-20
  - id: s2
    title: "Salesforce Notes and Files: Considerations and Transition from Notes & Attachments"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000387397&type=1
    type: official-docs
    accessed: 2026-12-20
  - id: s3
    title: "Compare classic and enhanced note-taking tools"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000384089&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-20
  - id: s4
    title: "ContentNote (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contentnote.htm
    type: official-docs
    accessed: 2026-12-20
  - id: s5
    title: "Increase the Maximum Attachment File Size for the Salesforce Notes and Attachments Related List"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000386090&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-20
  - id: s6
    title: "Working with Attachments (Data Loader Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/dataloader/guide/attachments.html
    type: official-docs
    accessed: 2026-12-20
created: 2026-12-20
---

# Notes and Attachments

**Notes and Attachments** is the original, Classic-era model for keeping documents and free-text notes on records. It rests on two standard objects, **Attachment** and **Note**, and on the **Notes & Attachments** related list that shows them on a record page. Salesforce Help describes this legacy functionality as superseded and replaced by enhanced Notes and Salesforce Files, with Notes designed for Lightning Experience.[^s2] Architects still meet it constantly, because older orgs hold years of attachments and classic notes that have to be migrated, reported on or kept readable.

## How it works

An Attachment record represents a file that a user uploaded and attached to a parent record.[^s1] Its `Body` field holds the base64-encoded file data and is required, as are `Name` (up to 255 characters) and `ParentId`.[^s1] `ParentId` is polymorphic: one attachment belongs to exactly one parent, which can be an account, asset, campaign, case, contact, contract, email message, email template, event, lead, opportunity, product, solution, task or custom object record.[^s1] `IsPrivate` defaults to false, and attachments on tasks and events can't be marked private.[^s1]

Classic notes follow the same one-parent pattern. Help states that a classic note can relate to only one record, can be marked private, and notes on contacts and opportunities roll up under the related account.[^s2][^s3] The old tool works in Salesforce Classic and the mobile app, and adding a note needs read and edit access to the record.[^s3]

Their successors use a different data model. An enhanced note is a **ContentNote**, introduced in API version 32.0 and built on ContentVersion; it is linked to records through ContentDocumentLink, so one note can sit on several records.[^s4] Enhanced notes support rich text, lists, search and, in Lightning Experience, autosave and version history.[^s3] Notes created with one tool can be read and edited only with that same tool.[^s3]

## Behaviour in Lightning Experience

In Lightning Experience the Notes & Attachments related list has no New Note button, and its Upload Files button adds Salesforce Files rather than legacy attachments, so new attachments can't be created there.[^s2] New notes come from the separate Notes related list.[^s2] In Classic, New Note on the legacy list still creates a classic note even when enhanced notes are on.[^s2] A Files setting in General Settings makes uploads to the Attachments related list save as Salesforce Files, replacing Classic's Attach File button with Upload File and effectively stopping new legacy attachments.[^s2] Enhanced notes and Files also need Chatter permissions when Chatter is rolled out by profile.[^s2]

## Limits and gotchas (Winter '27)

- **UI size limit.** The default Classic attachment limit is 25 MB, and Support can raise it to 65 MB on request.[^s5]
- **API size is fixed.** Attachments over 36 MB can only be added through the UI, and API limits can't be raised.[^s5]
- **Data Loader.** Each attachment can be up to 25 MB, and a run processes up to 2,000 attachments because of the task timeout.[^s6]
- **Ownership and privacy.** Deleting needs ownership or Modify All Data; private items are visible only to the uploader and users with View All Data.[^s2]
- **Note truncation.** Lightning notes saved too quickly may lose some or all of their body, so users should wait for the save confirmation.[^s2]

## Migrating

To load legacy attachments with Data Loader, zip the files, build a CSV with File Name, Parent ID and Body (the path inside the zip), and import into the Attachment object; exports select the Body field and download a zip.[^s6] For new work, notes should be loaded as ContentNote, whose base64 `Content` field accepts plain text or well-formed HTML with special characters escaped.[^s4] Help recommends keeping the legacy related list only to reference existing items.[^s2]

## Connections

Notes and Attachments sits **broader** under `kt:standard-objects`, since Attachment and Note are standard objects whose `ParentId` is one of the platform's `kt:polymorphic-relationships`.[^s1] It is **replaced by** `kt:content-document-model`, the ContentDocument, ContentVersion and ContentDocumentLink objects behind Salesforce Files and ContentNote.[^s4] Its records are **queried with** `kt:soql` and loaded or exported with `kt:data-loader`.[^s1][^s6] It is **related** to `kt:salesforce-classic` and `kt:lightning-experience`, whose different buttons decide which model users create,[^s2] to `kt:data-and-file-storage-allocations`, which file bodies consume, and to `kt:data-migration-strategy`, where moving legacy attachments and notes into Files is a recurring work item.[^s6]

## Sources

[^s1]: Salesforce Developers, "Attachment" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-attachment.html (accessed 2026-12-20)
[^s2]: Salesforce Help, "Salesforce Notes and Files: Considerations and Transition from Notes & Attachments". https://help.salesforce.com/s/articleView?id=000387397&type=1 (accessed 2026-12-20)
[^s3]: Salesforce Help, "Compare classic and enhanced note-taking tools". https://help.salesforce.com/s/articleView?id=000384089&language=en_US&type=1 (accessed 2026-12-20)
[^s4]: Salesforce Developers, "ContentNote" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contentnote.htm (accessed 2026-12-20)
[^s5]: Salesforce Help, "Increase the Maximum Attachment File Size for the Salesforce Notes and Attachments Related List". https://help.salesforce.com/s/articleView?id=000386090&language=en_US&type=1 (accessed 2026-12-20)
[^s6]: Salesforce Developers, "Working with Attachments" (Data Loader Guide). https://developer.salesforce.com/docs/platform/dataloader/guide/attachments.html (accessed 2026-12-20)
