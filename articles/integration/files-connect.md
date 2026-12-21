---
id: kt:files-connect
type: Feature
title: Files Connect
aliases: [Salesforce Files Connect, Files Connect Cloud, ContentHub, Files Connect repositories]
domain: integration
summary: >-
  A Salesforce Files feature that connects an org to external content repositories (Box, Google Drive, SharePoint
  Online and OneDrive for Business) through OAuth-authenticated external data sources, so users can browse, search,
  share and attach those files from Salesforce without migrating them.
release: "Winter '27"
status: current
broader: [kt:salesforce-files, kt:external-objects]
related: [kt:salesforce-connect, kt:permission-sets, kt:named-credentials]
relations:
  - {predicate: dependsOn, object: kt:openid-connect-authentication-providers}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: queriedWith, object: kt:sosl}
  - {predicate: consumedBy, object: kt:connect-api}
sources:
  - id: s1
    title: "Salesforce Files Connect Implementation Guide (Winter '27)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_files_connect_implementation.pdf
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "Manage Your Files Connect External Data Source Authentication Credentials"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.collab_files_connect_cred.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "ContentHub Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_ConnectAPI_ContentHub_static_methods.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "Files Connect Repository Resources (Connect REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.chatterapi.meta/chatterapi/connect_resources_content-hub.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "ContentHubItem (Object Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_contenthubitem.htm
    type: official-docs
    accessed: 2026-12-21
created: 2026-12-21
---

# Files Connect

Files Connect is the part of Salesforce Files that reaches into document repositories outside the org. The Winter '27 implementation guide covers four cloud sources: Box, Google Drive, SharePoint Online and OneDrive for Business.[^s1] Instead of migrating documents into Salesforce storage, an admin registers each repository as an external data source, and users then work with its folders and files from Files home, records and feeds.[^s1] It is available in Professional, Enterprise, Performance, Unlimited and Developer Editions.[^s1]

## How it works

Setup has four steps. An admin turns on Files Connect in Setup, grants the **Files Connect Cloud** permission (a system permission in a permission set, or an administrative permission in a profile), creates an authentication provider for the repository, and then defines the external data source.[^s1] The source type names the repository (for example "Files Connect: Google Drive"), and every one of the four authenticates with OAuth 2.0 through the provider the admin built.[^s1] SharePoint Online and OneDrive need an app registration in Microsoft Azure that supplies the client credentials and redirect URI.[^s1]

The **identity type** decides whose access Salesforce uses. With Per User, each user signs in with their own repository account, and the admin must also grant access to the data source in permission sets or profiles. With Named Principal, one shared credential serves everyone.[^s1] Per-user credentials are entered under the user's own settings, in Authentication Settings for External Systems, and the OAuth flow must be repeated when a token expires.[^s2]

Under the hood, repository content is modelled as the `ContentHubItem` object, which represents a file or folder in a Files Connect source. It has been available since API version 33.0 and supports describe, query and search but not create or update.[^s5] Developers can go further with the `ConnectApi.ContentHub` Apex class, which lists repositories, browses folders, fetches files and previews, and adds or updates repository files.[^s3] The same operations are exposed as `/connect/content-hub/...` resources in the Connect REST API.[^s4]

## Copy vs. reference, search and previews

When a user shares an external file in Salesforce, the org's setting decides what happens. **Copy** mode stores a copy in Salesforce. **Reference** mode only points at the source, so downloads need access to the external system and no preview is shown.[^s1] Neither mode tracks later revisions in the source, and the guide recommends Copy when files are shared with customers or partners outside the company.[^s1]

To make repository files show up in global search, an admin creates an external object for the source by running Validate and Sync, then grants Read access to it. The guide calls this optional but strongly recommended, and in Lightning Experience the object also needs a custom tab.[^s1] SOQL and SOSL then reach the external content through that object, with field support varying by repository.[^s1]

## Limits and gotchas (Winter '27)

- Google Drive queries allow only one `%` wildcard, match only on prefixes, and have no sortable fields.[^s1]
- The Google Drive "Recent" list shows only the 24 most recently opened documents from the last 30 days.[^s1]
- SharePoint folders whose names contain `#` or `%` are listed, but users can't open the files inside them.[^s1]
- Box, SharePoint and OneDrive files don't preview in the Salesforce file player, and Reference-mode files never preview.[^s1]
- For SharePoint, the site URL must use https and must not be the browser address that ends in `/SitePages/Home.aspx`.[^s1]
- In feeds, only the first repository link in each post becomes a file reference; links in comments don't.[^s1]

## When to use it (and when not)

Files Connect suits organizations whose documents must stay in an existing content system for governance or cost reasons but need to be found and attached from CRM records.[^s1] Its items are files and folders, not business records, so when the need is structured external data such as orders or invoices, a Salesforce Connect adapter is the closer match.[^s5] Copy mode trades storage for availability, while Reference mode keeps one source of truth but depends on every viewer having repository access.[^s1]

## Connections

Files Connect extends **Salesforce Files** to outside repositories and builds on **external objects** for search.[^s1] It **dependsOn** an **OpenID Connect authentication provider** and **OAuth 2.0** for every source, with access granted through **permission sets**.[^s1] Per-user credentials sit alongside the user's other external system authentication settings, the same mechanism used with **named credentials**.[^s2] Content is **queriedWith** **SOSL** through the external object, and it is **consumedBy** the **Connect REST API** through the Files Connect repository resources.[^s1][^s4] It is a sibling of **Salesforce Connect**: both register external data sources and surface them as external objects, but Files Connect sources are document repositories whose items are files and folders.[^s1][^s5]

## Sources

[^s1]: Salesforce, "Salesforce Files Connect Implementation Guide" (Winter '27). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/salesforce_files_connect_implementation.pdf (accessed 2026-12-21)
[^s2]: Salesforce Help, "Manage Your Files Connect External Data Source Authentication Credentials". https://help.salesforce.com/s/articleView?id=sf.collab_files_connect_cred.htm&language=en_US&type=5 (accessed 2026-12-21)
[^s3]: Salesforce Developers, "ContentHub Class" (Apex Reference Guide). https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_ConnectAPI_ContentHub_static_methods.htm (accessed 2026-12-21)
[^s4]: Salesforce Developers, "Files Connect Repository Resources" (Connect REST API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.chatterapi.meta/chatterapi/connect_resources_content-hub.htm (accessed 2026-12-21)
[^s5]: Salesforce Developers, "ContentHubItem" (Object Reference). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_contenthubitem.htm (accessed 2026-12-21)
