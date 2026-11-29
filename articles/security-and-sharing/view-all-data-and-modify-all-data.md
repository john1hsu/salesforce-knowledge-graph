---
id: kt:view-all-data-and-modify-all-data
type: SecurityControl
title: View All Data and Modify All Data
aliases: [View All Data, Modify All Data, VAD and MAD, global View All Data permission, global Modify All Data permission]
domain: security-and-sharing
summary: >-
  The org-wide administrative user permissions that let a user see (View All Data) or change (Modify All Data)
  every record of every object regardless of sharing, normally held by system administrators; Modify All Data
  also works as a catch-all admin gate, including access to the Metadata API.
release: "Winter '27"
status: current
broader: [kt:salesforce-sharing-model, kt:profiles]
related: [kt:principle-of-least-privilege, kt:delegated-administration, kt:organization-wide-defaults, kt:sarbanes-oxley-act, kt:user-management]
relations:
  - {predicate: alternativeTo, object: kt:view-all-and-modify-all-permissions}
  - {predicate: contrastsWith, object: kt:sharing-rules}
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: enables, object: kt:metadata-api}
  - {predicate: alternativeTo, object: kt:modify-metadata-permission}
sources:
  - id: s1
    title: "User Profile permission descriptions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000198725
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Delegating Data Administration (Lightning Platform Fundamentals)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.214.0.fundamentals.meta/fundamentals/adg_securing_data_delegating_admin.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Overriding Sharing with Object Permissions (Force.com Platform Fundamentals)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.196.0.fundamentals.meta/fundamentals/adg_securing_data_override_sharing_object_perm.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "Metadata API Edit Access (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_metadata_perm.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "Prerequisites to Build Client Applications (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_quickstart_prereqs.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s6
    title: "SaaS Security Series: Understanding Salesforce Administrative Permissions"
    publisher: AppOmni
    url: https://appomni.com/blog/understanding-salesforce-administrative-permissions/
    type: partner
    accessed: 2026-11-29
created: 2026-11-29
---

# View All Data and Modify All Data

**View All Data** and **Modify All Data** are the two broadest data permissions in Salesforce. Salesforce Help's profile permission reference describes them simply: one lets a user view all data in the org, the other lets a user change it.[^s1] They are system (user) permissions rather than object permissions, so a single checkbox covers every object at once.[^s3] The System Administrator profile includes both, alongside other global admin permissions such as Customize Application and Manage Users.[^s2]

## What they grant

View All Data lets the holder see records owned by any other user in the org. Modify All Data goes further: it lets the holder edit any user's records, mass update and mass delete records, and undelete records that other users deleted.[^s2] Both permissions ignore the sharing model entirely. Org-wide defaults, the role hierarchy and sharing rules simply stop applying to the holder, which is why Salesforce frames them as an override of the security configuration an admin has built.[^s2][^s3] A security vendor's analysis adds that View All Data bypasses object-level read settings as well as record-level ones, and that Modify All Data pulls in View All Data and many other dependent permissions.[^s6]

## Modify All Data as an admin gate

Modify All Data is more than a data permission. AppOmni notes that many administrative actions check for it as a generic signal that the user is a highly privileged administrator.[^s6] The clearest example is the Metadata API. To call it, a user needs API Enabled plus either Modify All Data or the narrower Modify Metadata Through Metadata API Functions permission.[^s5] The Metadata API guide spells out the difference: the narrower permission covers metadata only, while Modify All Data opens all data too, and some Apex development and debugging features still require Modify All Data.[^s4] Salesforce's own advice is to grant the metadata-only permission when a user needs metadata access without data access.[^s5]

## Risks and governance

Salesforce warns that every administrative privilege granted raises the risk of exposing sensitive company data, and recommends that medium and large companies spread admin work across narrower grants instead of concentrating it.[^s2] The two narrower tools it names are object-level permissions and delegated administration groups.[^s2] When the global permissions are too broad for a job, the guidance is to switch to object permissions, which apply the same sharing override to one object at a time.[^s3]

AppOmni's practical guidance for production orgs follows the same line:[^s6]

- Reserve View All Data for management and IT data administrators; integrations should usually get object-level View All instead.[^s6]
- Reserve Modify All Data for IT data administrators and integrations with a documented need such as ETL, and ask vendors to name that need.[^s6]
- Treat full-copy sandboxes like production, because they hold recent copies of real data.[^s6]
- Public companies whose financial reporting draws on Salesforce data should review Modify All Data holders with Sarbanes-Oxley in mind.[^s6]

Because these permissions defeat any sharing design, a review of who holds them belongs in every security audit alongside profiles, permission sets, roles and groups.[^s6]

## When to use them (and when not)

Use them for the small group of true org administrators and for tightly scoped service accounts that must touch every object. For a contractor cleaning up a few objects, Salesforce's example is a permission set with Modify All on just those objects, so the rest of the company's data stays private.[^s3] For deployment users, prefer the metadata-only permission.[^s4][^s5] For delegated user administration, use delegated administration groups rather than granting global admin rights.[^s2]

## Connections

These permissions are the org-wide override of the `kt:salesforce-sharing-model`: they bypass `kt:organization-wide-defaults` and **contrast with** `kt:sharing-rules`, which they make irrelevant for the holder.[^s2][^s3] They ship on the System Administrator profile in `kt:profiles` and can be **configured via** `kt:permission-sets`.[^s2][^s3] The object-scoped **alternative** is `kt:view-all-and-modify-all-permissions`, and `kt:delegated-administration` is the recommended way to share `kt:user-management` work without them.[^s2][^s3] Modify All Data **enables** the `kt:metadata-api`, where `kt:modify-metadata-permission` is the narrower alternative.[^s4][^s5] Broad grants strain the `kt:principle-of-least-privilege` and draw scrutiny under the `kt:sarbanes-oxley-act`.[^s6]

## Sources

[^s1]: Salesforce Help, "User Profile permission descriptions". https://help.salesforce.com/apex/HTViewSolution?id=000198725 (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Delegating Data Administration". https://developer.salesforce.com/docs/atlas.en-us.214.0.fundamentals.meta/fundamentals/adg_securing_data_delegating_admin.htm (accessed 2026-11-29)
[^s3]: Salesforce Developers, "Overriding Sharing with Object Permissions". https://developer.salesforce.com/docs/atlas.en-us.196.0.fundamentals.meta/fundamentals/adg_securing_data_override_sharing_object_perm.htm (accessed 2026-11-29)
[^s4]: Salesforce Developers, "Metadata API Edit Access". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_metadata_perm.htm (accessed 2026-11-29)
[^s5]: Salesforce Developers, "Prerequisites to Build Client Applications". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_quickstart_prereqs.htm (accessed 2026-11-29)
[^s6]: AppOmni, "SaaS Security Series: Understanding Salesforce Administrative Permissions". https://appomni.com/blog/understanding-salesforce-administrative-permissions/ (accessed 2026-11-29)
