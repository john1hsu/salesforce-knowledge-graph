---
id: kt:large-file-transfer-integration
type: Pattern
title: Large File Transfer Integration
aliases: [large file integration, binary file integration, file upload integration, blob data integration, moving large files into Salesforce]
domain: integration
summary: >-
  The design choices for moving large binary files (documents, images, media) between Salesforce and other
  systems: multipart uploads of blob fields through the REST, Connect REST or UI APIs instead of base64 JSON,
  keeping Apex callouts out of the file path, and referencing files in external storage with Files Connect
  rather than copying them in.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns]
related: [kt:salesforce-files, kt:content-document-model, kt:idempotent-integration-design, kt:data-and-file-storage-allocations, kt:rest-api]
relations:
  - {predicate: governedBy, object: kt:integration-payload-size-limits}
  - {predicate: dependsOn, object: kt:content-document-model}
  - {predicate: configuredVia, object: kt:connect-api}
  - {predicate: integratesWith, object: kt:user-interface-api}
  - {predicate: alternativeTo, object: kt:files-connect}
  - {predicate: dependsOn, object: kt:apex-callouts}
sources:
  - id: s1
    title: "Insert or Update Blob Data (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/dome-sobject-insert-update-blob.html
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "Inputs and Binary File Upload Examples (Connect REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/connect-rest-api/guide/intro_input.html
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Upload Files (User Interface API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.uiapi.meta/uiapi/ui_api_features_records_content_document.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Callout Limits and Limitations (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "Salesforce Files Connect Implementation Guide"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_files_connect_implementation.pdf
    type: official-docs
    accessed: 2026-12-30
created: 2026-12-30
---

# Large File Transfer Integration

Large file transfer integration is the set of design decisions for getting big binary content (contracts, scanned documents, images, recordings) into, out of, or alongside Salesforce. Record data travels comfortably as JSON, but files do not: how they are encoded, which API carries them and whether they are copied into Salesforce at all decide whether the integration works at the sizes users actually produce. On the platform, files usually land as `ContentVersion` records, whose `VersionData` field holds the binary.[^s1]

## How it works

**Multipart instead of base64 JSON.** The REST API accepts blob data in two ways. A plain JSON request carries the file base64-encoded inside the body, and is limited to 50 MB of text data or 37.5 MB of base64-encoded data.[^s1] A `multipart/form-data` request instead sends a first part with the record's field values as JSON and a second part with the raw binary, named after the blob field (`VersionData` for ContentVersion, `Body` for Document) and carrying a filename.[^s1] Through the sObject Basic Information or sObject Rows resources, multipart uploads can be up to 2 GB for ContentVersion and 500 MB for other standard objects with blob fields; an sObject Collections request can carry several files, but their total is capped at 500 MB.[^s1] ContentVersion records can only be inserted, not updated, so a changed file arrives as a new version.[^s1]

**Connect REST API.** The Connect REST API takes binary uploads in a `multipart/form-data` part whose name depends on the resource, such as `fileData` for Files home and external repository uploads.[^s2] It allows files up to 2 GB including headers, but only 75 MB when the target is an external repository and 512 MB for bulk conversations.[^s2] Since version 36.0 a feed post and a binary upload can't be combined in one request, and several files go through the batch resource.[^s2]

**UI API.** For client apps, User Interface API offers a single multipart POST that creates the ContentDocument, ContentVersion and ContentDocumentLink together, plus a second resource that adds a new version to an existing document.[^s3] Salesforce recommends pairing it with idempotent record writes so a retried upload doesn't create a duplicate file.[^s3]

## Limits and gotchas

- Base64 costs capacity: the same JSON endpoint that takes 50 MB of text takes only 37.5 MB once a file is base64-encoded.[^s1]
- Multipart parts must be formatted precisely; the Connect REST API guide warns that spacing and line endings in part headers matter.[^s2]
- Apex callouts are a poor carrier for large files. A transaction can make at most 100 callouts, with a 10-second default timeout and a cumulative ceiling of 120 seconds across all callouts.[^s4] Payload and heap caps (see `kt:integration-payload-size-limits`) bind even sooner, so files are better pushed by the external system or middleware calling a Salesforce API than pulled by Apex.[^s1][^s4]

## Copy or reference

Not every file has to move. Files Connect lets users reach files held in SharePoint Online, OneDrive, Google Drive or Box from inside Salesforce.[^s5] When it is enabled, an admin chooses **Copy**, which stores a copy of external files in Salesforce, or **Reference**, which only points to files that stay in the external system; reference mode offers no previews, and users need access to the external system to download.[^s5] Data sources authenticate per user, or for Google Drive and SharePoint/OneDrive also through a single named principal.[^s5] Referencing suits very large or frequently changing files whose system of record is elsewhere; copying suits files that must be shared with external users or processed on the platform.[^s5]

## When to use which

Use the REST sObject multipart upload for server-to-server loads of individual large files up to the 2 GB ContentVersion ceiling, and sObject Collections for batches of smaller files under 500 MB in total.[^s1] Use Connect REST or UI API when the upload belongs to a feed, Files home or a client app.[^s2][^s3] Choose Files Connect reference mode when the content should stay in a document management system.[^s5]

## Connections

This pattern sits **broader** under `kt:integration-patterns`. It is **governed by** `kt:integration-payload-size-limits`, the byte ceilings that decide which channel a file fits. It **depends on** `kt:content-document-model`, because uploads create ContentVersion, ContentDocument and ContentDocumentLink records,[^s3] and on `kt:apex-callouts` whenever Salesforce has to fetch a file itself.[^s4] It is **configured via** `kt:connect-api` and **integrates with** `kt:user-interface-api`, the two APIs with file-specific upload resources.[^s2][^s3] `kt:files-connect` is the **alternative** of leaving files where they are.[^s5] It is **related** to `kt:salesforce-files` (where uploaded files surface), `kt:idempotent-integration-design` (safe retries),[^s3] `kt:data-and-file-storage-allocations` (the storage that copied files draw on) and `kt:rest-api` (the sObject resources that take multipart blobs).[^s1]

## Sources

[^s1]: Salesforce Developers, "Insert or Update Blob Data (REST API Developer Guide)". https://developer.salesforce.com/docs/platform/api-rest/guide/dome-sobject-insert-update-blob.html (accessed 2026-12-30)
[^s2]: Salesforce Developers, "Inputs and Binary File Upload Examples (Connect REST API Developer Guide)". https://developer.salesforce.com/docs/platform/connect-rest-api/guide/intro_input.html (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Upload Files (User Interface API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.uiapi.meta/uiapi/ui_api_features_records_content_document.htm (accessed 2026-12-30)
[^s4]: Salesforce Developers, "Callout Limits and Limitations (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm (accessed 2026-12-30)
[^s5]: Salesforce, "Salesforce Files Connect Implementation Guide". https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_files_connect_implementation.pdf (accessed 2026-12-30)
