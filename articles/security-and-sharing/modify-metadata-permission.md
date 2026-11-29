---
id: kt:modify-metadata-permission
type: SecurityControl
title: Modify Metadata Through Metadata API Functions
aliases: [Modify Metadata permission, Modify Metadata, ModifyMetadata, Modify Metadata (beta)]
domain: security-and-sharing
summary: >-
  The Salesforce user permission that lets a user read and change org metadata through Metadata API (and the
  tools built on it, such as Salesforce CLI and change sets) without granting access to record data, making it
  the least-privilege alternative to Modify All Data for deployment and release roles.
release: "Winter '27"
status: current
broader: [kt:permission-sets, kt:metadata-api]
related: [kt:principle-of-least-privilege, kt:salesforce-cli, kt:change-sets, kt:profiles, kt:in-app-guidance, kt:apex]
relations:
  - {predicate: alternativeTo, object: kt:view-all-data-and-modify-all-data}
  - {predicate: enables, object: kt:metadata-api}
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: consumedBy, object: kt:change-sets}
sources:
  - id: s1
    title: "Metadata API Edit Access (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_metadata_perm.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Prerequisites to Build Client Applications (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-quickstart-prereqs.html
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "SaaS Security Series: Understanding Salesforce Administrative Permissions"
    publisher: Cloud Security Alliance (AppOmni)
    url: https://cloudsecurityalliance.org/blog/2020/08/19/saas-security-series-understanding-salesforce-administrative-permissions
    type: partner
    accessed: 2026-11-29
created: 2026-11-29
---

# Modify Metadata Through Metadata API Functions

**Modify Metadata Through Metadata API Functions** (often shortened to Modify Metadata) is a user permission that authorizes a user to retrieve and edit org metadata through Metadata API. Salesforce documents it as one of two ways to get Metadata API edit access: a user needs either this permission or Modify All Data, plus whatever feature permission an individual metadata type requires and the permission for the deployment tool in use, such as Salesforce CLI or change sets.[^s1] The difference is scope: Modify All Data also lets a user see and edit all data, while Modify Metadata is aimed at configuration only.[^s1]

## How it works

Metadata API edit access is available in Enterprise, Unlimited and Developer editions.[^s1] For a client application or integration user, the Metadata API guide lists API Enabled together with either Modify Metadata or Modify All Data as the prerequisites for calling Metadata API, and it advises choosing Modify Metadata when the user needs metadata but not data.[^s2]

The permission applies only to the Metadata API path. It does not change what a user can customize directly in Setup, because Setup pages don't use Metadata API to save changes; those still depend on the user's ordinary Setup permissions.[^s1] Some metadata types carry their own additional permission requirements, which the Metadata API Developer Guide lists type by type.[^s1]

Salesforce turns Modify Metadata on automatically when an admin grants Deploy Change Sets or Author Apex, so anyone who can deploy change sets or write Apex already holds it.[^s1] It also combines with other permissions for specific features: Manage Prompts plus Modify Metadata lets a user manage in-app guidance in Lightning Experience.[^s1]

According to a 2020 AppOmni analysis published by the Cloud Security Alliance, the permission first shipped in 2018 as "Modify Metadata (beta)" and was later renamed; before it existed, Metadata API work required Modify All Data. The same analysis lists View Setup and Configuration as its only dependency.[^s3]

## Limits and gotchas

- It is not a harmless permission. Apex runs in system context, so the ability to deploy Apex is indirect power over data; Salesforce warns admins to be careful how they delegate it.[^s1]
- Deploying Apex metadata works with Modify Metadata, but certain Apex development and debugging features still require Modify All Data.[^s1]
- Granting Deploy Change Sets or Author Apex silently adds Modify Metadata, so access reviews should look for those permissions as well.[^s1]
- AppOmni describes Author Apex as effectively an administrative permission, because Apex can read all data or reconfigure the org through Metadata API.[^s3]
- Because Metadata API covers schema, profiles and permission sets, a holder can change the very access controls that govern other users.[^s3]

## When to use it (and when not)

Use Modify Metadata for release managers, deployment pipelines and CI integration users that move configuration between orgs but have no business need to read records; this separates metadata administration from data administration, which AppOmni calls best practice.[^s3][^s2] In production, the same analysis recommends limiting it to release-management roles and to integrations that perform configuration management or security posture monitoring, while it can be granted more freely in developer and low-tier sandboxes where teams use SFDX tooling.[^s3]

Choose Modify All Data instead only when the user truly administers data as well, or needs one of the Apex debugging features that still require it.[^s1][^s2] Users who only click through Setup don't need Modify Metadata at all, since Setup edits bypass Metadata API.[^s1]

## Connections

Modify Metadata is a user permission assigned through `kt:permission-sets` (or `kt:profiles`), and it **enables** access to `kt:metadata-api`, the interface behind `kt:salesforce-cli` and `kt:change-sets`; change sets **consume** it because Deploy Change Sets switches it on.[^s1][^s2] It is the least-privilege **alternative to** `kt:view-all-data-and-modify-all-data` for configuration work, applying the `kt:principle-of-least-privilege`.[^s2][^s3] Its risk is tied to `kt:apex` running in system context, which is why delegation needs care.[^s1] Together with Manage Prompts it unlocks `kt:in-app-guidance` management.[^s1]

## Sources

[^s1]: Salesforce Developers, "Metadata API Edit Access". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_metadata_perm.htm (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Prerequisites to Build Client Applications". https://developer.salesforce.com/docs/platform/api-metadata/guide/meta-quickstart-prereqs.html (accessed 2026-11-29)
[^s3]: Cloud Security Alliance (AppOmni), "SaaS Security Series: Understanding Salesforce Administrative Permissions". https://cloudsecurityalliance.org/blog/2020/08/19/saas-security-series-understanding-salesforce-administrative-permissions (accessed 2026-11-29)
