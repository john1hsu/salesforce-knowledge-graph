---
id: kt:profile-metadata-deployment-pitfalls
type: AntiPattern
title: Profile Metadata Deployment Pitfalls
aliases: [profile deployment problems, deploying profiles with the Metadata API, profile retrieve pitfalls, profiles in source control]
domain: devops-and-alm
summary: >-
  The recurring ways that moving Profile metadata between orgs goes wrong: retrieves that only contain permissions
  for the components named in the same request, standard objects and fields silently left out, results that differ
  by org and tracking state, and very large files that are hard to merge or split into packages. The usual remedy is
  to keep profiles thin and move access in permission sets.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management, kt:metadata-api]
related: [kt:profiles, kt:permission-sets, kt:source-tracking, kt:forceignore-file, kt:package-xml-manifest, kt:second-generation-managed-packages]
relations:
  - {predicate: contrastsWith, object: kt:permission-set-led-deployment}
  - {predicate: causes, object: kt:deployment-failures}
  - {predicate: dependsOn, object: kt:login-ip-ranges-and-trusted-ip-ranges}
sources:
  - id: s1
    title: "Profile (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-profile.html
    type: official-docs
    accessed: 2026-12-29
  - id: s2
    title: "Retrieve Changes to Profiles with Source Tracking (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_source_tracking_source_tracking_profiles.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "Permission Sets and Profile Settings in Packages (Second-Generation Managed Packaging Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg2-dev/guide/pd-distribution-perm-sets-profile-settings.html
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "Migrating to Permission Sets for DX"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2018/12/migrating-to-permission-sets-for-dx
    type: official-blog
    accessed: 2026-12-29
  - id: s5
    title: "DevOps and the transition from Profiles to Permission Sets"
    publisher: Gearset
    url: https://gearset.com/blog/devops-and-the-transition-from-profiles-to-permission-sets/
    type: partner
    accessed: 2026-12-29
created: 2026-12-29
---

# Profile Metadata Deployment Pitfalls

Profiles look like ordinary metadata, so teams often retrieve a `.profile` file, commit it and deploy it like an Apex class. In practice the Profile type behaves unlike almost any other component, and treating it as a self-contained file is one of the most common sources of surprise in Salesforce release pipelines. A Salesforce DX blog post notes that profiles are where things tend to get tangled when an org is split into packages, because an admin profile references nearly everything ever built in the org.[^s4] This anti-pattern covers the specific traps and how teams avoid them.

## Pitfall 1: a retrieve is only a partial view

A retrieved profile is not the whole profile. The Metadata API returns security settings only for the other components named in the same retrieve request; user permissions, IP address ranges and login hours always come back.[^s1] Retrieve a profile alone and you get almost no field or object permissions; retrieve it with three custom objects and you get permissions for those three. The file in source control therefore reflects whatever was in the manifest at that moment, not the org's real access.[^s1]

Standard components add a second gap. The `*` wildcard on CustomObject does not match standard objects, and the API deliberately makes it hard to pull standard fields into a retrieve so that their settings are not changed by accident.[^s1] Field-level security on Account or Opportunity fields is easy to lose unless those objects and fields are listed by name.[^s1]

## Pitfall 2: the result depends on the org and the tracking state

The Salesforce DX guide warns that profiles are not consistent across orgs, and that what you retrieve and deploy depends on the org type, the tracking state and other metadata.[^s2] Without source tracking, a retrieve returns only profile information tied to the items in `package.xml`. With source tracking, it also returns profile settings for anything that changed between the project and the org, so a new field that was never in the manifest can still add lines to the profile file.[^s2] Two developers retrieving the "same" profile from different orgs can commit very different files, which turns profiles into a constant source of merge noise.[^s2]

## Pitfall 3: quiet rules inside the file

Several Profile rules change what lands without raising an error:[^s1]

- Only enabled user permissions are retrieved, and object permissions come back only when read access is granted, so a missing entry does not mean the same thing as an explicit "false".[^s1]
- Permissions for required fields cannot be retrieved or deployed, and record type visibility for inactive record types is skipped.[^s1]
- For a profile with Modify All Data, `modifyAllRecords` entries are ignored without an error, and editing standard objects on standard profiles is disabled from API 50.0.[^s1]
- To clear existing login hours you must deploy an empty `loginHours` tag; leaving the tag out means no restriction is set by that file.[^s1]

Salesforce also recommends creating new custom profiles through the Profile object rather than by deploying Profile metadata.[^s1]

## Pitfall 4: profiles don't split into packages

Because a profile maps one-to-one to a user and touches almost every component, it cannot be divided between packages the way permission sets can.[^s4] A partner write-up adds that the profile file carries login ranges, login hours, object and field permissions and over a hundred user permissions, which slows comparisons and deployments and creates dependencies between packages.[^s5] In second-generation managed packages, the build keeps only profile settings directly related to the package's metadata, and on install or upgrade those settings are applied to existing subscriber profiles only for components new in that version.[^s3] Salesforce advises using a profile setting only when a permission set cannot grant the access needed.[^s3]

## How to avoid it

- **Move access into permission sets.** The DX guide recommends permission sets over profiles, and suggests excluding profiles with `.forceignore` if a team still keeps them.[^s2]
- **Keep profiles thin.** Leave only the settings that must be one per user, such as page layout assignment, login IP ranges and login hours, which still require profiles.[^s5]
- **Retrieve with context.** When a profile must move, list every object, field, class and page whose access it should carry in the same manifest, and name standard objects explicitly.[^s1]
- **Expect manual steps.** The partner write-up notes that profiles can't be renamed through the Metadata API, so renames fall outside the pipeline.[^s5]

## Connections

This anti-pattern sits under **application lifecycle management** and the **Metadata API**, whose retrieve semantics cause most of the trouble.[^s1] It **contrasts with** **permission set-led deployment**, the pattern that removes most access from **profiles** and moves it into **permission sets**.[^s2][^s4] It is linked to **deployment failures** as a cause: a profile file built from a partial retrieve carries only the settings that retrieve happened to include.[^s1][^s2] **Source tracking** and the **package.xml manifest** decide which profile settings come back, and **.forceignore** can keep profiles out of a project.[^s2] **Second-generation managed packages** apply packaged profile settings only for new components.[^s3] It **depends on** settings that only profiles carry, such as **login IP ranges**.[^s1][^s5]

## Sources

[^s1]: Salesforce Developers, "Profile" (Metadata API Developer Guide). https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-profile.html (accessed 2026-12-29)
[^s2]: Salesforce Developers, "Retrieve Changes to Profiles with Source Tracking" (Salesforce DX Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_source_tracking_source_tracking_profiles.htm (accessed 2026-12-29)
[^s3]: Salesforce Developers, "Permission Sets and Profile Settings in Packages" (Second-Generation Managed Packaging Developer Guide). https://developer.salesforce.com/docs/platform/pkg2-dev/guide/pd-distribution-perm-sets-profile-settings.html (accessed 2026-12-29)
[^s4]: Salesforce Developers Blog, "Migrating to Permission Sets for DX" (Shane McLaughlin, 2018). https://developer.salesforce.com/blogs/2018/12/migrating-to-permission-sets-for-dx (accessed 2026-12-29)
[^s5]: Gearset, "DevOps and the transition from Profiles to Permission Sets" (Eric Kintzer, 2024). https://gearset.com/blog/devops-and-the-transition-from-profiles-to-permission-sets/ (accessed 2026-12-29)
