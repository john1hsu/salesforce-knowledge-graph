---
id: kt:file-upload-screen-component
type: Feature
title: File Upload Screen Component
aliases: [Flow File Upload component, File Upload screen input component, file upload in screen flow]
domain: automation
summary: >-
  A standard screen flow input component, built on the lightning-file-upload base component, that lets the running user
  pick one or more files and saves them immediately as Salesforce Files, optionally attached to a related record, and
  returns the new ContentDocument IDs, ContentVersion IDs and file names to the flow.
release: "Winter '27"
status: current
broader: [kt:screen-flow]
related: [kt:content-document-model, kt:data-table-screen-component, kt:repeater-screen-component, kt:experience-cloud]
relations:
  - {predicate: alternativeTo, object: kt:custom-flow-screen-components}
  - {predicate: dependsOn, object: kt:guest-user-record-access}
  - {predicate: dependsOn, object: kt:lightning-web-components}
sources:
  - id: s1
    title: "File Upload (lightning-file-upload)"
    publisher: Salesforce Developers (Lightning Component Reference)
    url: https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-file-upload.html
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Enhance User Choices with Screen Options (Screen Flows)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen-flows/add-more-options-to-your-screens
    type: official-learning
    accessed: 2026-12-07
  - id: s3
    title: "How to Upload Files Using Screen Flow"
    publisher: Salesforce Time (Yumi Ibrahimzade)
    url: https://salesforcetime.com/2023/09/27/how-to-upload-files-using-screen-flow/
    type: community
    accessed: 2026-12-07
  - id: s4
    title: "How to Upload Multiple Files in Salesforce Screen Flows"
    publisher: Salesforce Ben (Mariel Domingo)
    url: https://www.salesforceben.com/how-to-upload-multiple-files-in-salesforce-screen-flows/
    type: community
    accessed: 2026-12-07
  - id: s5
    title: "From Josh Dayment & Ryan Mercer: Improved File Upload in Flow Screens"
    publisher: UnofficialSF
    url: https://unofficialsf.com/from-josh-dayment-improved-file-upload-in-flow-screens/
    type: community
    accessed: 2026-12-07
created: 2026-12-07
---

# File Upload Screen Component

The **File Upload** screen component is the standard way to collect attachments in a **screen flow**. The running user picks one or more files, and the component stores them as Salesforce Files without any Create Records element; if a Related Record ID is supplied, the files are attached to that record as soon as they are uploaded.[^s2] It is the Flow wrapper of the `lightning-file-upload` base component, which is available in Lightning Experience, Experience Builder sites and the Salesforce mobile app.[^s1]

## How it works

In Flow Builder you configure a handful of inputs: a required API name and label, optional **Accepted Formats** (a comma-separated list of extensions such as `.png`), **Allow Multiple Files**, **Disabled**, hover text, and **Related Record ID**, the record the files should be linked to.[^s3] Behind the scenes these map to the base component's `accept`, `multiple`, `disabled`, `label` and `record-id` attributes; when no format restriction is set, every file type Salesforce supports is accepted.[^s1]

Each upload creates the normal file records: a ContentDocument with its ContentVersion, plus a ContentDocumentLink when the file is tied to a record.[^s4] The component exposes three text-collection outputs, **Content Document IDs**, **Content Version IDs** and **Uploaded File Names**, which later elements can loop over or store.[^s3] Uploaded files appear in Files home under Owned by Me and in the related record's attachments list; with no record ID, a file stays private to the person who uploaded it.[^s1]

A typical case-intake flow creates the Case first and then shows a File Upload screen whose Related Record ID is the new case's ID, because the component needs a record to attach to.[^s2] When the record cannot exist yet, a common pattern is to leave Related Record ID blank, capture the Content Document IDs, and later build one ContentDocumentLink per file (ContentDocumentId plus LinkedEntityId) in a loop or with a Transform element, then insert them with Create Records.[^s3][^s4]

## Limits and gotchas

- **Count and size.** By default up to 10 files can be uploaded at once; an admin can set the org value anywhere from 1 to 25. The base component's documented maximum file size is 10 GB, but Experience Builder sites cap each file at 128 MB on a my.site.com domain and 500 MB on a custom domain.[^s1]
- **Uploads are immediate.** Files are saved the moment they are uploaded, not when the flow finishes, so a user who abandons the flow or hits a later fault can leave saved files that are linked to nothing.[^s3]
- **Batches overwrite outputs.** If users upload in several rounds on the same screen, every file is stored but the output collections hold only the last batch, so downstream linking misses earlier files; ask users to select all files together.[^s3][^s4]
- **No native "required" behavior in Flow.** There is no standard setting that forces a Flow user to upload something before continuing, and the component does not list what was already uploaded.[^s3]
- **Guest users.** Guest uploads are off until an admin enables "Allow site guest users to upload files" under Salesforce Files settings, and attaching to a record also needs guest sharing rules; with secure guest record access on, record-linked guest uploads fail unless a custom ContentVersion field ending in `fileupload__c` is used instead.[^s1]
- **Context restrictions.** Multiple-file selection is unsupported on Android, the input is disabled in Lightning Out and standalone apps, and server-side failures such as an invalid record ID or a validation rule on ContentVersion surface only as a generic error.[^s1]

## When to use it vs. alternatives

Use the standard component when users attach files to a record the flow already has, such as a case, opportunity or expense, and the limits above are acceptable.[^s2] Teams that need deletion of mistaken uploads, a list of existing files, or a required-upload rule often install a **custom flow screen component**; the community-maintained "File Upload Improved" package, for example, adds those options but must be installed and granted through a permission set.[^s5]

## Connections

The component is part of **screen flows** and writes records of the **content document model** (ContentDocument, ContentVersion, ContentDocumentLink), so its outputs feed loops and Create Records steps that link files to records.[^s4] It is built on a **Lightning web component** base component and inherits its limits and site behavior, which is why **Experience Cloud** domains and **guest user record access** settings change what it can do.[^s1] It sits beside other standard inputs such as the **Data Table** and **Repeater** components, and a **custom flow screen component** is the usual alternative when its behavior falls short.[^s5]

## Sources

[^s1]: Salesforce Developers, "File Upload" (lightning-file-upload, Lightning Component Reference). https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-file-upload.html (accessed 2026-12-07)
[^s2]: Trailhead, "Enhance User Choices with Screen Options" (Screen Flows module). https://trailhead.salesforce.com/content/learn/modules/screen-flows/add-more-options-to-your-screens (accessed 2026-12-07)
[^s3]: Salesforce Time, "How to Upload Files Using Screen Flow". https://salesforcetime.com/2023/09/27/how-to-upload-files-using-screen-flow/ (accessed 2026-12-07)
[^s4]: Salesforce Ben, "How to Upload Multiple Files in Salesforce Screen Flows". https://www.salesforceben.com/how-to-upload-multiple-files-in-salesforce-screen-flows/ (accessed 2026-12-07)
[^s5]: UnofficialSF, "From Josh Dayment & Ryan Mercer: Improved File Upload in Flow Screens". https://unofficialsf.com/from-josh-dayment-improved-file-upload-in-flow-screens/ (accessed 2026-12-07)
