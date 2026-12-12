---
id: kt:entitlement-process-metadata
type: MetadataType
title: EntitlementProcess Metadata Type
aliases: [EntitlementProcess, entitlementProcesses, .entitlementProcess file, SLA process metadata]
domain: devops-and-alm
summary: >-
  The Metadata API type that represents an entitlement process (SLA policy), including its versions, entry and exit
  criteria, business hours and timed milestones, so service-level timelines can be retrieved and deployed between orgs.
release: "Winter '27"
status: current
broader: [kt:metadata-api, kt:entitlement-management]
related: [kt:change-sets, kt:ant-migration-tool, kt:package-xml-manifest, kt:salesforce-cli]
relations:
  - {predicate: partOf, object: kt:metadata-api}
  - {predicate: consumedBy, object: kt:entitlement-management}
  - {predicate: dependsOn, object: kt:business-hours}
sources:
  - id: s1
    title: "EntitlementProcess (Metadata API Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_entitlementprocess.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "The Admin's Guide to Entitlement Management"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_entitlements_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Set Up Support Milestones (Entitlement Management for Lightning Experience)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/entitlement-management-for-lightning-experience/set-up-milestones
    type: official-learning
    accessed: 2026-12-12
  - id: s4
    title: "EntitlementTemplate (Metadata API Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_entitlementtemplate.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "The Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-12-12
created: 2026-12-12
---

# EntitlementProcess Metadata Type

`EntitlementProcess` is the Metadata API type for an entitlement process, the SLA timeline that Service Cloud runs on cases or work orders. It has been available since API version 27.0. Each component is stored in the `entitlementProcesses` folder with the `.entitlementProcess` suffix, and `package.xml` accepts the `*` wildcard for it.[^s1] Checked against Winter '27, which ships API version 68.0.[^s5]

## How it works

One file holds one process. If entitlement versioning is turned on, one file holds one version of a process. The file name is the process name with the version number added, as in `gold_support_v2.entitlementProcess`. This name comes from the normalized, lowercase name field of the underlying SLA process object. The display `name` can stay the same across versions.[^s1]

These are the main top-level elements:[^s1]

- **Activation and scope:** `active`, `SObjectType`, `recordType` and `isRecordTypeApplied` say whether the process runs and on which records.[^s1]
- **Timing:** `entryStartDateField` sets the start of the clock. Valid values are `SlaStartDate`, `CreatedDate`, `ClosedDate`, `LastModifiedDate` and `StopStartDate`. `businessHours` was added in API 30.0.[^s1]
- **Exit:** `exitCriteriaFilterItems`, `exitCriteriaBooleanFilter` and `exitCriteriaFormula` decide when a record leaves the process.[^s1]
- **Versioning (API 28.0+):** `versionMaster` must be identical across all versions, `versionNumber` must be 1 or greater, and there are also `isVersionDefault` and `versionNotes`.[^s1]
- **Rules:** `entitlementRules` holds ordered criteria that link entitlement names to the process.[^s1]

Each entry in `milestones` is an `EntitlementProcessMilestoneItem`. An item names its milestone and sets the time to complete it, either as a fixed `minutesToComplete` or through an Apex class in `minutesCustomClass`. It can also carry entry criteria, completion and pause criteria, success actions and time triggers. `useCriteriaStartTime` chooses whether the milestone clock starts when its criteria are met or when the record enters the process.[^s1] Each time trigger has a `timeLength` and a unit (minutes, hours or days). Negative lengths are warnings and positive lengths are violations. Trigger actions run only if the milestone is still incomplete at that point.[^s1] In Setup, these same pieces appear as the process's milestones, their time triggers and their warning and violation actions.[^s3]

## Limits and gotchas

- **Business hours and change sets:** change sets don't support business hours on entitlement processes. You can rebuild the process in the target org, deploy it with a Metadata API tool such as the Ant Migration Tool, or remove the business hours before adding it.[^s2]
- **Activated processes are partly locked:** after activation you can't delete milestones or create milestone actions. The fix is a new version with different milestone settings.[^s2]
- **Hard caps:** an org can have at most 1,000 entitlement processes, and each process can have at most 10 milestones.[^s2]
- **Type matching:** a process runs only on records of its own type, Case or Work Order. All versions of a process must share that type.[^s2]
- **Default business hours:** if a process sets no business hours, the org defaults to 24/7 business hours.[^s3]
- **Not self-applying:** deploying a process doesn't attach entitlements to new cases. That still takes automation, such as an Apex trigger.[^s3]

The milestone actions and the business hours a process refers to must already exist in the target org. That is why deployment order matters, and why the change-set gap above causes trouble.[^s1][^s2]

## When to use it (and when not)

Use the type whenever SLA policies move through source control. Retrieve every version with the wildcard and deploy with the CLI or another Metadata API client, so business hours travel with the process.[^s1][^s2] Plan versioning carefully. A newly deployed version doesn't move existing entitlements by itself. In Setup you choose to apply the new version to entitlements on the previous version or only to new ones, and records that already exited the old version are not moved.[^s2] Support terms that you add to products belong to the separate `EntitlementTemplate` type (API 18.0+). A template refers to an entitlement process by name but doesn't contain one.[^s4]

## Connections

The type is **part of** `kt:metadata-api`, and its deployable definition is **consumed by** `kt:entitlement-management`, which runs the timelines at runtime.[^s1] It **depends on** `kt:business-hours`, which sets when milestone clocks run.[^s1][^s3] It is related to `kt:change-sets` because of the business-hours limitation, and to `kt:ant-migration-tool` and `kt:salesforce-cli` as Metadata API deployment routes.[^s2] It is listed in a `kt:package-xml-manifest` under its type name, with wildcard support.[^s1]

## Sources

[^s1]: Salesforce, "EntitlementProcess", Metadata API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_entitlementprocess.htm (accessed 2026-12-12)
[^s2]: Salesforce, "The Admin's Guide to Entitlement Management". https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_entitlements_implementation_guide.pdf (accessed 2026-12-12)
[^s3]: Trailhead, "Set Up Support Milestones". https://trailhead.salesforce.com/content/learn/modules/entitlement-management-for-lightning-experience/set-up-milestones (accessed 2026-12-12)
[^s4]: Salesforce, "EntitlementTemplate", Metadata API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_entitlementtemplate.htm (accessed 2026-12-12)
[^s5]: Salesforce Developers Blog, "The Developer's Guide to the Winter '27 Release". https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-12-12)
