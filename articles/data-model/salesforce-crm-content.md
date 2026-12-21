---
id: kt:salesforce-crm-content
type: Feature
title: Salesforce CRM Content
aliases: [CRM Content, Salesforce Content, content libraries, ContentWorkspace, Salesforce CRM Content User]
domain: data-model
summary: >-
  The library-based content management feature of Salesforce Classic: files are published into shared libraries
  (ContentWorkspace) with role-like library permissions, tagging, custom content fields, subscriptions and content
  deliveries, and the same libraries surface in Salesforce Files in Lightning Experience.
release: "Winter '27"
status: current
broader: [kt:content-document-model]
related: [kt:salesforce-files, kt:files-connect, kt:notes-and-attachments, kt:knowledge-base, kt:salesforce-classic, kt:lightning-experience]
relations:
  - {predicate: dependsOn, object: kt:content-document-model}
  - {predicate: contrastsWith, object: kt:salesforce-files}
  - {predicate: hasPart, object: kt:content-deliveries}
sources:
  - id: s1
    title: "Salesforce CRM Content Overview"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=content_about.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "Salesforce CRM Content Implementation Guide"
    publisher: Salesforce
    url: https://login.salesforce.com/help/pdfs/en/salesforce_content_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "ContentWorkspace (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contentworkspace.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "ContentWorkspacePermission (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contentworkspacepermission.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "ContentWorkspaceDoc (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_contentworkspacedoc.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s6
    title: "Work with Notes and Files (Lightning Experience Productivity)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/modules/lightning-experience-productivity/units/work-with-notes-and-files
    type: official-learning
    accessed: 2026-12-21
created: 2026-12-21
---

# Salesforce CRM Content

**Salesforce CRM Content** is Salesforce's older, library-centred way to organize, share, search and manage files of
any type inside an org and alongside records such as leads, accounts, opportunities and cases.[^s1] Content lives in
searchable repositories called **libraries**, which teams usually build around a department, job function or team,
and each user also has a private personal library.[^s1][^s2] Salesforce Help lists it as a Salesforce Classic feature
in Contact Manager, Group, Professional, Enterprise, Performance, Unlimited and Developer Editions.[^s1] In Lightning
Experience, library folders and files appear inside Salesforce Files, so most orgs now meet CRM Content as the
"Libraries" part of Files home.[^s6]

## How it works

Admins turn the feature on per user with the **Salesforce CRM Content User** checkbox on the user record, plus
optional alert settings that send notifications as individual emails or a daily digest.[^s2] Administrative user
permissions include Manage Salesforce CRM Content (a superset of the others), Create Libraries, Manage Content
Permissions and Manage Content Properties; the System Administrator profile has them by default.[^s2] Since API 40.0
an **Access Libraries** user permission can expose libraries without the legacy CRM Content feature license.[^s3]

Publishing a file means choosing a library and a content type (record type), adding a description and tags, and
uploading new versions later; there is no check-in or check-out.[^s2] Default content fields are Title, Description
and Tags, and custom fields are added on the Content Version object.[^s2] Each library sets a tagging rule (open,
guided or restricted), and tags are case insensitive.[^s2] Users can subscribe to a file, author, tag or library to
get notified of new versions or property changes.[^s1]

Access inside a library comes from **library permissions**, bundles of privileges granted to members. The object
reference names Library Administrator, Author, Viewer and Custom as the permission types.[^s4] The privileges cover
managing the library, adding content (including on behalf of others), archiving, deleting, featuring, tagging,
commenting, attaching content to records or Chatter, organizing folders, and sharing outside the org.[^s2][^s4]
Library permissions don't apply to personal libraries.[^s4]

## Data model

A library is a **ContentWorkspace** record, available since API 17.0 and writable through the API since 40.0; its
fields include the name, a 15-character DeveloperName, a default content type, a tagging type and a library type
that distinguishes regular libraries from org asset libraries.[^s3] **ContentWorkspacePermission** (API 40.0) stores
a library permission and its privilege flags.[^s4] **ContentWorkspaceDoc** links a document to a library; a document
can sit in several libraries, but only one owns it and controls its permissions (the IsOwner flag).[^s5] The files
themselves are ordinary ContentDocument and ContentVersion records, the same objects behind Salesforce Files.[^s5]

## Limits and gotchas

- **Classic for administration.** Depending on org setup, creating or managing libraries may still need Salesforce Classic.[^s6]
- **Content deliveries.** They are Classic-only and not available in Lightning, which supports link sharing instead.[^s2][^s6]
- **Delivery caps.** Views across content deliveries are capped at 50,000 per 24 hours, with bandwidth limited to 50 GB.[^s2]
- **Large files.** Documents over 25 MB aren't supported for online viewing through a delivery.[^s2]
- **Folders.** Library folders can't be enabled in a library that holds more than 5,000 files.[^s2]

## When to use it (and when not)

For new work, design around Salesforce Files: Trailhead describes Files as bringing files, documents and libraries
together in one place, with Viewer and Collaborator sharing on each file.[^s6] Libraries remain the right tool when a
team needs a curated, centrally owned collection with member roles, enforced tagging and content types, for example
sales collateral that reps attach to opportunities.[^s1][^s2]

## Connections

CRM Content sits under the `kt:content-document-model` and **dependsOn** it, because library documents are
ContentDocument and ContentVersion records joined to libraries through ContentWorkspaceDoc.[^s5] It **contrastsWith**
`kt:salesforce-files`, the per-file sharing model that now surfaces its libraries in Lightning Experience, and it is
**related** to `kt:salesforce-classic` and `kt:lightning-experience` because administration and deliveries still
split across the two interfaces.[^s6] It **hasPart** `kt:content-deliveries`, the tracked links for sharing content outside the org.[^s1][^s2] It is also **related** to
`kt:files-connect`, `kt:notes-and-attachments` and `kt:knowledge-base`, the other places Salesforce stores
content.[^s1][^s6]

## Sources

[^s1]: Salesforce Help, "Salesforce CRM Content Overview". https://help.salesforce.com/apex/HTViewHelpDoc?id=content_about.htm (accessed 2026-12-21)
[^s2]: Salesforce, "Salesforce CRM Content Implementation Guide". https://login.salesforce.com/help/pdfs/en/salesforce_content_implementation_guide.pdf (accessed 2026-12-21)
[^s3]: Salesforce Developers, "ContentWorkspace". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contentworkspace.htm (accessed 2026-12-21)
[^s4]: Salesforce Developers, "ContentWorkspacePermission". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_contentworkspacepermission.htm (accessed 2026-12-21)
[^s5]: Salesforce Developers, "ContentWorkspaceDoc". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_contentworkspacedoc.htm (accessed 2026-12-21)
[^s6]: Trailhead, "Work with Notes and Files". https://trailhead.salesforce.com/en/modules/lightning-experience-productivity/units/work-with-notes-and-files (accessed 2026-12-21)
