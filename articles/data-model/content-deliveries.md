---
id: kt:content-deliveries
type: Feature
title: Content Deliveries
aliases: [content delivery, ContentDistribution, ContentDistribution object, Content Distribution, ContentDistributionView, Content Deliveries and Public Links]
domain: data-model
summary: >-
  Salesforce's mechanism for sharing a file with people outside the org through an encrypted, trackable URL, stored as a
  ContentDistribution record with optional password, expiry and download controls; Lightning public links use the same
  object.
release: "Winter '27"
status: current
broader: [kt:salesforce-crm-content, kt:content-document-model]
related: [kt:salesforce-files, kt:file-upload-and-download-security, kt:event-monitoring, kt:salesforce-classic]
relations:
  - {predicate: partOf, object: kt:salesforce-crm-content}
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: configuredVia, object: kt:permission-sets}
sources:
  - id: s1
    title: "Set Up Content Deliveries"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.content_delivery_about.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "Enable Content Deliveries and Public Links"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=admin_files_libraries_content_deliveries_public_links.htm&type=0
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Salesforce Content Distribution: Share Files Externally Using a Public Link"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=005318930&type=1
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "ContentDistribution (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_contentdistribution.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "ContentDistributionView (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_contentdistributionview.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s6
    title: "Content Distribution Event Type"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_eventlogfile_contentdistribution.htm
    type: official-docs
    accessed: 2026-12-21
created: 2026-12-21
---

# Content Deliveries

A **content delivery** shares a file with people outside Salesforce through an encrypted URL instead of an email
attachment. Salesforce converts common documents into a web-viewable version, and the sender can track who viewed or
downloaded it.[^s1] Under the hood every delivery, and every Lightning **public link**, is a `ContentDistribution`
record, which the object reference describes as information about sharing a document externally.[^s3][^s4]

## How it works

An admin with Customize Application turns the feature on in Setup under **Content Deliveries and Public Links**. The
public links option can only be switched on after content deliveries.[^s1][^s2] Users then need a user permission to
create them (**Create Public Links** for files), while files in a Salesforce CRM Content library need library
membership plus the **Deliver Content** library permission instead.[^s2] In Lightning a user opens the file, chooses
Share or Public Link, creates the link, sets its options and saves. The file's related list shows its distributions,
which can be edited or revoked later.[^s3]

Each delivery carries its own settings:[^s1][^s4]

- **Password.** An org-wide default makes it optional (off or on) or required; a required password is generated per delivery and must be sent alongside the URL.[^s1]
- **Expiry.** The link stops working after an expiry date; only the delivery's creator can change that date.[^s1]
- **Download format.** Recipients may view only, or download the original file or a PDF version where a PDF preview exists.[^s1][^s4]
- **Version.** The link can always point to the latest version of the file or stay on the version that was shared.[^s1][^s4]
- **Notification.** The owner can get an email the first time a recipient views or downloads the file.[^s1][^s4]

## Data model

`ContentDistribution` has existed since API version 32.0 and supports create, update, delete, query and upsert, plus
Apex triggers.[^s4] It points to a `ContentVersion` and its parent document, and
exposes the public URL, separate download and PDF download URLs, the expiry date, a view count and first and last view
dates. A polymorphic `RelatedRecordId` ties the delivery to a record such as an account, case, contact, lead or
opportunity.[^s4] Each access lands in the read-only `ContentDistributionView` object, which records whether the access
was a download or a view and whether it came from an internal user.[^s5] Deleting the source document cascade-deletes
its distributions and views, though they remain visible to `queryAll`.[^s4][^s5]

## Limits and gotchas

- **Throughput.** Deliveries are capped at 50,000 views per 24 hours and a 50 GB bandwidth allocation; over the limit, recipients are asked to retry later.[^s1]
- **Size and formats.** Files over 25 MB can't be viewed online. Online viewing covers Office Word, Excel and PowerPoint files, PDFs without copy protection, and common image types; others are download-only.[^s1]
- **Every click counts.** Each click on the URL counts as a view, even on a password-protected delivery where the password is never entered.[^s1]
- **Required passwords don't bind public links.** The org-wide "required" password setting is not enforced on public links.[^s1]
- **Classic vs. Lightning.** Help describes content deliveries as available in Salesforce Classic only, and Lightning users share through public links and Lightning email delivery links instead, all on the same object.[^s1][^s3]
- **Storage and deletion.** Outside CRM Content, each delivery uses file storage, and deleting the delivery deletes its source file.[^s1]
- **Restricted users.** Portal users, Experience Cloud guest users and Chatter Free users cannot create deliveries or access the objects.[^s1][^s4]
- **Visibility of the URL.** Even users with View All Data only see distributions for files they can access, and only the owner, people the file is shared with, or users with access to the related record can read the URL and password.[^s4]

## When to use it (and when not)

Use a delivery or public link when an external person who has no Salesforce login needs one file and you want an
expiry, a password or view tracking.[^s1][^s3] Treat creation of
public links as a security decision: restrict the permission, prefer passwords and expiries, and audit distributions
with SOQL and Event Monitoring.[^s2][^s4][^s6]

## Connections

Content deliveries are **part of** `kt:salesforce-crm-content`, which lists them as its external-sharing feature, and
sit on top of the `kt:content-document-model` objects, since each distribution references a `ContentVersion` and its
document.[^s1][^s4] They are the external-link side of `kt:salesforce-files` and an access path that
`kt:file-upload-and-download-security` reviews should cover.[^s3][^s4] They are **queried with** `kt:soql` against
`ContentDistribution` and `ContentDistributionView`, and `kt:event-monitoring` logs a Content Distribution event each
time a delivery is created, updated or viewed.[^s4][^s5][^s6] Access is **configured via** `kt:permission-sets` or
profiles that grant Create Public Links.[^s2] The Classic-only status of the original delivery UI links it to
`kt:salesforce-classic`.[^s1]

## Sources

[^s1]: Salesforce Help, "Set Up Content Deliveries". https://help.salesforce.com/s/articleView?language=en_US&id=sf.content_delivery_about.htm&amp=&type=5 (accessed 2026-12-21)
[^s2]: Salesforce Help, "Enable Content Deliveries and Public Links". https://help.salesforce.com/s/articleView?language=en_US&id=admin_files_libraries_content_deliveries_public_links.htm&type=0 (accessed 2026-12-21)
[^s3]: Salesforce Help, "Salesforce Content Distribution: Share Files Externally Using a Public Link". https://help.salesforce.com/s/articleView?language=en_US&id=005318930&type=1 (accessed 2026-12-21)
[^s4]: Salesforce Developers, "ContentDistribution". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_contentdistribution.htm (accessed 2026-12-21)
[^s5]: Salesforce Developers, "ContentDistributionView". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_contentdistributionview.htm (accessed 2026-12-21)
[^s6]: Salesforce Developers, "Content Distribution Event Type". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_eventlogfile_contentdistribution.htm (accessed 2026-12-21)
