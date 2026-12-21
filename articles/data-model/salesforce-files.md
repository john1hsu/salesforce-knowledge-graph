---
id: kt:salesforce-files
type: Feature
title: Salesforce Files
aliases: [Files home, Files related list, Salesforce Files feature]
domain: data-model
summary: >-
  Salesforce's unified file feature: users upload, version, share and preview files from Files home, record Files
  related lists and feeds, with libraries and external Box, Google Drive and Microsoft sources reachable through
  Files Connect; it replaces legacy attachments, Documents and Salesforce CRM Content as the place to keep files.
release: "Winter '27"
status: current
broader: [kt:salesforce-platform]
related: [kt:content-document-model, kt:notes-and-attachments, kt:data-and-file-storage-allocations, kt:file-upload-and-download-security, kt:lightning-experience, kt:file-upload-screen-component]
relations:
  - {predicate: dependsOn, object: kt:content-document-model}
  - {predicate: replaces, object: kt:notes-and-attachments}
  - {predicate: integratesWith, object: kt:files-connect}
  - {predicate: contrastsWith, object: kt:salesforce-crm-content}
  - {predicate: governedBy, object: kt:data-and-file-storage-allocations}
sources:
  - id: s1
    title: "Lightning Experience Productivity: Work with Notes and Files"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/modules/lightning-experience-productivity/units/work-with-notes-and-files
    type: official-learning
    accessed: 2026-12-21
  - id: s2
    title: "Salesforce Files Storage Allocations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=files_storage.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Salesforce CRM Content Overview"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=content_about.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "Pro Tip: Simplify File Management with Salesforce Files in Lightning Experience"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2017/pro-tip-simplify-file-management-salesforce-files-lightning-experience
    type: official-blog
    accessed: 2026-12-21
  - id: s5
    title: "5 Reasons You Should Use the Files Related List"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2017/5-reasons-use-files-related-list
    type: official-blog
    accessed: 2026-12-21
  - id: s6
    title: "Salesforce Files Connect Implementation Guide (Spring '23)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_files_connect_implementation.pdf
    type: official-docs
    accessed: 2026-12-21
created: 2026-12-21
---

# Salesforce Files

Salesforce Files is the platform's single home for user content: Trailhead describes it as bringing files, documents and libraries together in one place.[^s1] A file lives once in Files and can then be attached to many records, shared with people and groups, versioned, previewed and searched, which is the key difference from legacy attachments that exist only inside one parent record.[^s5] Under the covers every file is stored in the ContentDocument, ContentVersion and ContentDocumentLink objects, so architects reason about Files through that data model.

## How it works

Users reach files in three main places:[^s1]

- **Files home**, from the navigation bar: files you own or can see, libraries and folders, search, upload and the preview player.[^s1]
- **The Files related list** on a record: drag a file onto it to upload, or use Add Files to pick an existing file.[^s1]
- **Feeds, file detail pages and the preview player**, from which files can also be shared.[^s1]

The Files related list holds only files, works in both Salesforce Classic and Lightning Experience, and is where new file features land; the older Notes & Attachments list does not let users select an existing file.[^s5] Each upload becomes a new file or a new version of an existing one; a file owner or collaborator can upload new versions, edit details, and delete or share the file from the preview player.[^s1]

## Sharing model

Files are shared directly with people or groups at one of two levels. A **Viewer** can view, download and (if allowed) reshare; a **Collaborator** can also edit, upload new versions and change sharing.[^s1] A **public link** creates an encrypted URL that anyone can open to view and download the file; it never grants collaboration and the owner can delete the link at any time.[^s1]

## Files versus the older options

- **Attachments** are not files: they don't appear in Files home or the Files related list and are read-only in Lightning Experience, where new ones can't be created.[^s1]
- An org setting makes uploads to the Attachments related list become Salesforce Files instead of attachments.[^s4]
- Salesforce Labs offers a free tool to convert attachments to files; Professional Edition orgs need an API approach instead.[^s4]
- **Documents**: the Documents tab is not coming to Lightning Experience; the guidance is to re-upload those files to the Asset Library in Files home.[^s1][^s4]
- **Salesforce CRM Content** stores content in searchable libraries; its libraries surface in Files, but creating and managing libraries may still need Salesforce Classic.[^s1][^s3]

## External files: Files Connect

Files Connect lets users browse, search and share files held in Box, Google Drive, SharePoint Online and OneDrive for Business from inside Salesforce.[^s6] Admins enable it, give users the Files Connect Cloud permission, and register each source as an external data source that authenticates through OAuth 2.0 with an authentication provider.[^s6] The identity type is **Named Principal** (one shared credential for every user) or **Per User** (each user signs in to the source).[^s6] Files are added in **copy** mode, which stores a copy in Salesforce, or **reference** mode, which points to the external file so downloads need access to the external system and no preview is shown.[^s6] The Files selector on records can also pull from Google Drive or Box.[^s1]

## Limits and gotchas

- File storage is a separate allocation from data storage: an edition base amount plus a per-user amount for each licensed user.[^s2]
- Reference-mode files in Files Connect can't be previewed, and copies made in Salesforce don't track later revisions in the source.[^s6]
- Removing the Notes & Attachments related list from page layouts is the usual way to stop users adding legacy attachments.[^s4]

Plan for file volume early: large file counts and sizes eat file storage, and migrations that move attachments into Files must recreate record links, not just bytes.[^s2][^s4]

## Connections

Salesforce Files **dependsOn** the `kt:content-document-model` (ContentDocument, ContentVersion, ContentDocumentLink) for its storage and sharing links, and **replaces** `kt:notes-and-attachments` as the recommended way to store files on records.[^s4][^s5] It **integratesWith** `kt:files-connect` for external repositories[^s6] and **contrastsWith** `kt:salesforce-crm-content`, the older library-based content feature.[^s3] It is **governedBy** `kt:data-and-file-storage-allocations`.[^s2] Related nodes include `kt:file-upload-and-download-security` (file-type and download controls), `kt:file-upload-screen-component` (uploading files from flows) and `kt:lightning-experience`, where attachments became read-only.[^s1]

## Sources

[^s1]: Trailhead, "Lightning Experience Productivity: Work with Notes and Files". https://trailhead.salesforce.com/en/modules/lightning-experience-productivity/units/work-with-notes-and-files (accessed 2026-12-21)
[^s2]: Salesforce Help, "Salesforce Files Storage Allocations". https://help.salesforce.com/apex/HTViewHelpDoc?id=files_storage.htm (accessed 2026-12-21)
[^s3]: Salesforce Help, "Salesforce CRM Content Overview". https://help.salesforce.com/apex/HTViewHelpDoc?id=content_about.htm (accessed 2026-12-21)
[^s4]: Salesforce Admins Blog, "Pro Tip: Simplify File Management with Salesforce Files in Lightning Experience". https://admin.salesforce.com/blog/2017/pro-tip-simplify-file-management-salesforce-files-lightning-experience (accessed 2026-12-21)
[^s5]: Salesforce Admins Blog, "5 Reasons You Should Use the Files Related List". https://admin.salesforce.com/blog/2017/5-reasons-use-files-related-list (accessed 2026-12-21)
[^s6]: Salesforce, "Salesforce Files Connect Implementation Guide" (Spring '23). https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_files_connect_implementation.pdf (accessed 2026-12-21)
