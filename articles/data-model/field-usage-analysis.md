---
id: kt:field-usage-analysis
type: Concept
title: Field Usage Analysis
aliases: [unused field analysis, unused fields cleanup, field utilization analysis, abandoned fields, "Where is this used? button", WhereUsed button]
domain: data-model
summary: >-
  The practice of measuring, for each field on an object, whether it is populated and where its metadata is
  referenced (layouts, formulas, code, automation, reports), so admins can classify fields as active, unused or
  abandoned and retire them safely without breaking dependencies.
release: "Winter '27"
status: concept
broader: [kt:data-quality, kt:technical-debt-in-salesforce]
related: [kt:custom-fields, kt:data-dictionary, kt:deleted-fields-and-field-undelete, kt:org-check, kt:salesforce-optimizer]
relations:
  - {predicate: dependsOn, object: kt:dependency-api}
  - {predicate: queriedWith, object: kt:tooling-api}
  - {predicate: governedBy, object: kt:object-limits-and-allocations}
sources:
  - id: s1
    title: "Clean Up Unused Fields and Field Configuration — Data Cleanup Fundamentals (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cleanup-fundamentals/clean-up-unused-fields-and-field-configuration
    type: official-learning
    accessed: 2026-12-01
  - id: s2
    title: "MetadataComponentDependency — Tooling API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_metadatacomponentdependency.htm
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Where Is This Field Used With Vladimir Gerasimov — Salesforce Admins podcast"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2019/where-is-this-field-used-with-vladimir-gerasimov
    type: official-blog
    accessed: 2026-12-01
  - id: s4
    title: "Run a Scan and Review the Findings — Salesforce Optimizer (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-optimizer/run-a-report-and-review-the-findings
    type: official-learning
    accessed: 2026-12-01
  - id: s5
    title: "Where Is This Field Used? The Whereused Button in Salesforce"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/where-is-this-field-used-the-new-whereused-button-in-salesforce/
    type: community
    accessed: 2026-12-01
created: 2026-12-01
---

# Field Usage Analysis

**Field usage analysis** is the work of finding out, field by field, whether an object's fields actually hold data and what configuration depends on them. It answers two separate questions: is the field *populated*, and is the field *referenced*? Salesforce's data-cleanup guidance treats the answers together, because a field can be empty but still wired into automation, or full of old data that nobody reads any more.[^s1] The output is a cleanup backlog: fields to keep, fields to hide and deprecate, and fields that are safe to delete.

## Unused versus abandoned

Trailhead's cleanup module draws a useful line. An **unused** field or picklist value was never populated at all. An **abandoned** one held data in the past but has seen no activity during a chosen look-back window, such as the last 12 to 36 months.[^s1] A practical first filter is fields created more than about six months ago that no report, integration or automation touches.[^s1] The module's worked example profiles an object with 532 fields and finds 104 of them, roughly a fifth, either never used or idle since a cut-off date.[^s1]

Each candidate is then reviewed on a few criteria: when it was created, whether it was ever used, whether an admin or a managed package (identified by its namespace) created it, and how many metadata dependencies it has.[^s1] Crossing "empty or abandoned" with "has dependencies or not" gives four risk groups. Empty fields with no dependencies are the easiest wins. Abandoned fields may need their data archived before removal.[^s1]

## How usage is found

- **Population**: profile the data (record counts where the field is non-null, last-modified dates) with reports, SOQL or a data-profiling tool.[^s1]
- **References**: the **Where is this used?** button on a custom field's detail page in Setup lists the components that reference that field.[^s1][^s3]
- **Bulk references**: query `MetadataComponentDependency` through the Tooling API or Bulk API 2.0 to pull dependencies for many components at once.[^s2]

The Where is this used? button began as a sandbox beta in 2019. Its product manager said it covered custom fields on custom and standard objects, custom metadata types and custom settings, and found references in page layouts, formula fields, Apex and Visualforce, with partial coverage of flows.[^s3] At that time it did not cover reports, which he said were on the roadmap.[^s3] A later community write-up says report references were added in Winter '20, but that the button still handles only custom fields and not every metadata type.[^s5] Before the button existed, admins discovered references by trying to delete a field and reading the error.[^s3]

The older Salesforce Optimizer app also reported on fields. Its Field Usage finding showed whether fields were populated, and it flagged objects with more than 350 fields.[^s4] Trailhead notes that many customers are surprised by how many of their custom fields are empty.[^s4]

## Limits and gotchas

`MetadataComponentDependency` is still a **beta** feature. Its documentation says it is for evaluation only and not for production use.[^s2] A Tooling API query returns no more than 2,000 records, and a Bulk API 2.0 query no more than 100,000.[^s2] Reports are left out of Tooling API results, so dependency checks that must include reports have to go through Bulk API 2.0.[^s2] The object also rejects common SOQL features, including `ORDER BY`, `count()`, `OFFSET` and filters on component names.[^s2]

Treat any single tool's answer as partial. Community authors warn that the button does not inspect every metadata type, and that heavy dependency querying uses up API allocations.[^s5] Trailhead's review also asks whether integrations use a field, so confirm with integration owners as well as checking metadata.[^s1]

You cannot delete a field while dependencies still point at it, so the order is deprecate first: remove the field from layouts and permissions, wait for feedback, then delete.[^s1] For packaged fields, the right move may be uninstalling the whole package once you confirm the app is unused.[^s1] Run the assessment with admin-level visibility, but judge what to remove from a given page or process under the permissions of the people who use it.[^s1]

## Why it matters

Unused fields count against per-object field allocations, which Trailhead puts at up to 800 fields per object depending on edition.[^s4] They also clutter layouts and reports and slow down every later impact analysis. Cleanup aims at better data management, not at deleting as much as possible.[^s1]

## Connections

Field usage analysis sits **under** `kt:data-quality` and `kt:technical-debt-in-salesforce`, because unused fields are a common form of org clutter.[^s1] It **depends on** `kt:dependency-api` for reference data and is **queried with** `kt:tooling-api`, the main route to `MetadataComponentDependency`.[^s2] It is **governed by** `kt:object-limits-and-allocations`, since retiring fields frees space under per-object field limits.[^s4] It is **related** to `kt:custom-fields`, the main subject of the analysis, and to `kt:deleted-fields-and-field-undelete`, the step that follows a decision to remove a field.[^s1] It is related to `kt:data-dictionary`, where the findings are best recorded, and to `kt:salesforce-optimizer` and `kt:org-check`, org-scanning tools that surface field findings.[^s4]

## Sources

[^s1]: Salesforce Trailhead, "Clean Up Unused Fields and Field Configuration" (Data Cleanup Fundamentals). https://trailhead.salesforce.com/content/learn/modules/data-cleanup-fundamentals/clean-up-unused-fields-and-field-configuration (accessed 2026-12-01)
[^s2]: Salesforce Developers, "MetadataComponentDependency", Tooling API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_metadatacomponentdependency.htm (accessed 2026-12-01)
[^s3]: Salesforce Admins, "Where Is This Field Used With Vladimir Gerasimov" (2019). https://admin.salesforce.com/blog/2019/where-is-this-field-used-with-vladimir-gerasimov (accessed 2026-12-01)
[^s4]: Salesforce Trailhead, "Run a Scan and Review the Findings" (Salesforce Optimizer). https://trailhead.salesforce.com/content/learn/modules/salesforce-optimizer/run-a-report-and-review-the-findings (accessed 2026-12-01)
[^s5]: Ian Gotts, "Where Is This Field Used? The Whereused Button in Salesforce", Salesforce Ben (updated 2025-03-24). https://www.salesforceben.com/where-is-this-field-used-the-new-whereused-button-in-salesforce/ (accessed 2026-12-01)
