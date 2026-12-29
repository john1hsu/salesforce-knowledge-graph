---
id: kt:document-management-strategy
type: Concept
title: Document Management Strategy
aliases: [Salesforce document management strategy, file management strategy, file storage strategy, Salesforce file strategy]
domain: architecture-practice
summary: >-
  The architect's plan for where documents and files linked to Salesforce records live (Salesforce Files or an
  external repository through Files Connect), how they are shared, versioned and secured, and how they count
  against file storage, including retiring legacy Attachments, Documents and CRM Content.
release: "Winter '27"
status: concept
broader: [kt:data-architecture]
related: [kt:salesforce-files, kt:content-document-model, kt:notes-and-attachments, kt:salesforce-crm-content, kt:archiving-strategy, kt:file-upload-and-download-security]
relations:
  - {predicate: dependsOn, object: kt:files-connect}
  - {predicate: governedBy, object: kt:data-and-file-storage-allocations}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Salesforce Files Storage Allocations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=files_storage.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s2
    title: "Salesforce Files Connect Implementation Guide (Spring '23)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_files_connect_implementation.pdf
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "ContentVersion (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contentversion.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "Work with Notes and Files (Lightning Experience Productivity)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/modules/lightning-experience-productivity/units/work-with-notes-and-files
    type: official-learning
    accessed: 2026-12-29
  - id: s5
    title: "Pro Tip: Simplify File Management with Salesforce Files in Lightning Experience"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2017/pro-tip-simplify-file-management-salesforce-files-lightning-experience
    type: official-blog
    accessed: 2026-12-29
created: 2026-12-29
---

# Document Management Strategy

A document management strategy decides where the contracts, images, scans and other files that belong to Salesforce records are stored, who can see them, how versions are kept, and what that costs in storage. On the platform the choice is mostly between keeping the binary in **Salesforce Files** and pointing at a file held in an outside repository such as SharePoint Online, OneDrive for Business, Google Drive or Box through **Files Connect**.[^s2] Salesforce Files is the single model that brings together what used to be separate files, documents, CRM Content and attachments, so a modern strategy starts from Files and treats the older stores as things to migrate.[^s4][^s5]

## The building blocks

Each file is a ContentDocument with one or more ContentVersion rows. The version object stores the binary, a checksum and the file's origin, which marks whether the file lives in Salesforce or outside it, together with a reference to the external data source for outside files.[^s3] Setting FirstPublishLocationId when a version is first inserted through the API creates the file already linked to a record or group in one transaction.[^s3] In the user interface, files uploaded to a record land in Salesforce Files, and the Files related list can also show library files and files from external repositories such as Google Drive or Box.[^s4]

Sharing is per file. People or groups get Viewer or Collaborator access; collaborators can edit, change permissions and upload new versions; and a public link gives an encrypted URL that outsiders can use to view and download until the link is deleted.[^s4] Visibility in queries is narrower than many expect: by default, queries on ContentDocument or ContentVersion return files the user owns, files shared with them and files posted to groups they can see, not every file reachable through a record, and the Query All Files permission needs View All Data.[^s3]

## Legacy stores to retire

- **Attachments** are tied to one record, don't show in Files home or the Files related list, can't be shared, and are read-only in Lightning Experience.[^s4][^s5]
- **Documents** have no tab in Lightning Experience; Salesforce suggested moving logo-type assets to the Asset Library, but documents used in email templates had to stay put.[^s4][^s5]
- **CRM Content** libraries are converted to Salesforce Files and appear under the Libraries filter, with some limitations.[^s4][^s5]
- **Conversion**: a free Salesforce Labs tool on AppExchange converts attachments to files, and a Setup option makes uploads to the Attachments related list create files instead.[^s5]

## Inside Salesforce or outside it

Files Connect offers two modes per external source. **Copy** stores a copy of the external file in Salesforce, which suits sharing with customers or partners; **Reference** points to the file in the outside system, so it reflects that system's access rules and latest version but offers no preview, and downloading needs access to the external system.[^s2] In either mode, files in Salesforce don't pick up revisions made in the external system.[^s2] Reference mode keeps binaries out of Salesforce storage, but it adds setup: the admin enables Files Connect, grants the Files Connect Cloud permission and each data source through profiles or permission sets, and picks per-user or named-principal authentication.[^s2] Searching an external repository works through an external object that must be created and synced, and field queries only return documents the source has indexed.[^s2]

Keeping files in Salesforce is simpler to secure and report on, but each copy consumes file storage, which is an edition base plus a per-user amount multiplied by licensed users.[^s1] Large binaries push in the same direction: the ContentSize field covers files below 2 GB, and from API 66.0 Salesforce recommends ContentSizeLong, which reports sizes up to 10 GB.[^s3] High-volume upload jobs also meet a cap of 200,000 versions published in a 24-hour period.[^s3]

## Designing the strategy

An architect usually settles these questions per document class: the system of record for the binary (Salesforce or the enterprise content system); whether external users need access, which favours Copy or public links; how versions and retention are handled, and whether that belongs in the external repository; the storage forecast against the org's allocation; and how legacy Attachments, Documents and CRM Content will be migrated.[^s1][^s2][^s5] Writing those answers down as a decision record keeps later integrations and archiving work consistent.

## Connections

The strategy is part of **data architecture** and is **used by** the Salesforce architect. It builds on **Salesforce Files** and the **content document model** (ContentDocument and ContentVersion), and replaces the patterns of **Notes and Attachments** and **Salesforce CRM Content**.[^s3][^s4][^s5] It **depends on Files Connect** whenever binaries stay in an outside repository, and it is **governed by** the org's **data and file storage allocations**.[^s1][^s2] It sits next to the **archiving strategy**, which moves old records and their files out of the live org, and to **file upload and download security**, which controls what files may enter and leave.[^s3]

## Sources

[^s1]: Salesforce Help, "Salesforce Files Storage Allocations". https://help.salesforce.com/apex/HTViewHelpDoc?id=files_storage.htm (accessed 2026-12-29)
[^s2]: Salesforce, "Salesforce Files Connect Implementation Guide" (Spring '23). https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_files_connect_implementation.pdf (accessed 2026-12-29)
[^s3]: Salesforce Developers, "ContentVersion", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contentversion.htm (accessed 2026-12-29)
[^s4]: Trailhead, "Work with Notes and Files". https://trailhead.salesforce.com/en/modules/lightning-experience-productivity/units/work-with-notes-and-files (accessed 2026-12-29)
[^s5]: Salesforce Admins, "Pro Tip: Simplify File Management with Salesforce Files in Lightning Experience" (2017). https://admin.salesforce.com/blog/2017/pro-tip-simplify-file-management-salesforce-files-lightning-experience (accessed 2026-12-29)
