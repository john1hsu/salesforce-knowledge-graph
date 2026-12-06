---
id: kt:feature-flags
type: Concept
title: Feature Flags
aliases: [feature toggles, feature flags in Salesforce, feature switches, feature flippers, release toggles, permissioning toggles]
domain: devops-and-alm
summary: >-
  The practice of shipping code or configuration to an org with its behaviour switched by a runtime check, so a
  feature can be released, piloted or turned off without a new deployment; on Salesforce the switches are usually
  custom permissions or custom metadata type records.
release: "Winter '27"
status: concept
broader: [kt:release-management, kt:application-lifecycle-management]
related: [kt:branching-strategy, kt:continuous-integration-for-salesforce, kt:rollback-plan, kt:custom-settings, kt:lightning-web-components]
relations:
  - {predicate: configuredVia, object: kt:custom-permissions}
  - {predicate: configuredVia, object: kt:custom-metadata-types}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: integratesWith, object: kt:dynamic-actions}
  - {predicate: contrastsWith, object: kt:feature-management-app}
sources:
  - id: s1
    title: "Feature Toggles (aka Feature Flags)"
    publisher: martinfowler.com (Pete Hodgson)
    url: https://www.martinfowler.com/articles/feature-toggles.html
    type: community
    accessed: 2026-12-06
  - id: s2
    title: "FeatureManagement Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/apex_class_System_FeatureManagement.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "Check Permissions (Lightning Web Components Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-get-permissions.html
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "Get Started with Custom Metadata Types (Custom Metadata Types Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/custom_metadata_types_dec/cmt_overview
    type: official-learning
    accessed: 2026-12-06
  - id: s5
    title: "Why You Should Add Custom Permissions to Your #AwesomeAdmin Tool Belt"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2021/why-you-should-add-custom-permissions-to-your-awesomeadmin-tool-belt
    type: official-blog
    accessed: 2026-12-06
  - id: s6
    title: "Selectively Show Components to Users Using Custom Permissions"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2021/selectively-show-components-to-users-using-custom-permissions
    type: official-blog
    accessed: 2026-12-06
created: 2026-12-06
---

# Feature Flags

A **feature flag** (also called a feature toggle, bit or flipper) is a switch that lets a team change what a system does without changing its code: the new path ships dark, and a runtime check decides whether a given user or transaction sees it.[^s1] Salesforce has no single product called "feature flags". Teams build them from platform primitives, mainly **custom permissions** for per-user switches and **custom metadata type** records for org-wide configuration, and read them from Apex, Lightning Web Components, formulas, flows and Lightning pages.[^s2][^s3][^s4][^s5]

## Kinds of flag

Pete Hodgson's widely cited taxonomy sorts toggles by how long they live and how dynamic their decision is.[^s1]

- **Release toggles** let incomplete code reach production switched off; they should normally be gone within a week or two.[^s1]
- **Experiment toggles** split users into cohorts for A/B tests and live for hours or weeks, long enough for a result.[^s1]
- **Ops toggles** degrade or disable a feature under load; a few become long-lived kill switches that must flip without a release.[^s1]
- **Permissioning toggles** expose features to particular users, such as beta testers, and can last for years.[^s1]

The same article warns that every toggle adds complexity, so the number in play should be kept small.[^s1]

## How it works on Salesforce

**Custom permissions as the switch.** A custom permission is a named access check that admins grant through a profile (everyone on it) or a permission set (selected users).[^s5] Validation rules, formula resources in flows and other formulas read it through the `$Permission` global variable, and Apex reads it with `FeatureManagement.checkPermission('API_Name')`, which returns true when the permission is enabled for the user.[^s5][^s2] A Lightning web component imports it statically from `@salesforce/customPermission/Name` (or `namespace__Name` for a packaged permission); the value is true or undefined, and Salesforce notes the static import avoids a network call.[^s3] Turning the feature on for a pilot group is then just assigning a permission set, and removing it turns the feature off again.[^s5]

**Hiding UI without code.** In Lightning App Builder, Dynamic Actions, Dynamic Forms fields and components can carry an Advanced visibility filter on Permissions > Custom Permission; a filtered item stays hidden until the filter logic is met.[^s6] The Admins blog favours this over listing profiles in every filter, because the permission can later be granted to more profiles or users in one place.[^s6]

**Custom metadata for org-wide settings.** A custom metadata type's records are metadata rather than data, so a flag record travels with the code in packages, change sets or the Metadata API, whereas custom setting and custom object records are left behind and must be loaded separately.[^s4] Records can be read with SOQL and used directly in Apex, flows, formula fields and validation rules; Apex can create and update but not delete them.[^s4] Hierarchy custom settings remain the option when a value must differ by user, profile or org level, which custom metadata types do not support.[^s4] Hodgson's guidance to prefer static, source-controlled toggle configuration deployed through the pipeline fits this model well.[^s1]

## Gotchas and practice

- **Keep the decision in one place.** Wrap checks in a single class or method per decision rather than scattering raw permission names through triggers and components, so the logic can change in one spot.[^s1]
- **Don't confuse it with ISV feature parameters.** `FeatureManagement` also reads and writes Boolean, Date and Integer feature parameters and hides custom permissions in subscriber orgs; those methods serve managed-package licensing.[^s2]
- **Test both states.** Set methods on `FeatureManagement` perform DML on setup objects, so mixed-DML rules apply inside test methods.[^s2]
- **Plan removal.** A release toggle left in place becomes dead code; delete the check and the permission once the feature is fully live.[^s1]

## When to use it (and when not)

Use flags to decouple deployment from release: merge unfinished work to a shared branch, deploy it dark, then pilot it with a permission set before a wider launch.[^s1][^s5] Prefer a profile-free permission check over hard-coded profile lists, which must be edited every time access changes.[^s6] For managed-package entitlements in subscriber orgs, Salesforce's own mechanism is feature parameters read through the same `FeatureManagement` class, not a hand-built flag.[^s2] Avoid flags for changes that are small, short-lived and safe to deploy directly, since each toggle adds complexity that must later be removed.[^s1]

## Connections

Feature flags are a **release management** technique within **application lifecycle management**, and they shape the **branching strategy** and **continuous integration** setup by letting incomplete work merge early.[^s1] The switches are **configured via custom permissions** (assigned through **permission sets**) and **custom metadata types**, with **custom settings** as the hierarchy-aware alternative.[^s5][^s4] They surface in **Lightning web components** and in **Dynamic Actions** visibility filters.[^s3][^s6] They contrast with the ISV **Feature Management App**, whose parameters are managed-package licensing controls, and they complement, not replace, a **rollback plan**.[^s2]

## Sources

[^s1]: Pete Hodgson, "Feature Toggles (aka Feature Flags)", martinfowler.com. https://www.martinfowler.com/articles/feature-toggles.html (accessed 2026-12-06)
[^s2]: Salesforce Developers, "FeatureManagement Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/apex_class_System_FeatureManagement.htm (accessed 2026-12-06)
[^s3]: Salesforce Developers, "Check Permissions", Lightning Web Components Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/create-get-permissions.html (accessed 2026-12-06)
[^s4]: Trailhead, "Get Started with Custom Metadata Types". https://trailhead.salesforce.com/content/learn/modules/custom_metadata_types_dec/cmt_overview (accessed 2026-12-06)
[^s5]: Salesforce Admins Blog, "Why You Should Add Custom Permissions to Your #AwesomeAdmin Tool Belt". https://admin.salesforce.com/blog/2021/why-you-should-add-custom-permissions-to-your-awesomeadmin-tool-belt (accessed 2026-12-06)
[^s6]: Salesforce Admins Blog, "Selectively Show Components to Users Using Custom Permissions". https://admin.salesforce.com/blog/2021/selectively-show-components-to-users-using-custom-permissions (accessed 2026-12-06)
