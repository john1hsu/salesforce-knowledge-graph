---
id: kt:package-version-creation-limits
type: Limit
title: Package Version Creation Limits
aliases: [Package2VersionCreates, Package2VersionCreatesWithoutValidation, daily package version limit, package version creation allocation, skip validation limit]
domain: devops-and-alm
summary: >-
  The per-Dev Hub daily caps on how many unlocked and second-generation managed package versions can be created,
  with a separate counter for versions built with skip validation; the cap tracks the Dev Hub's daily scratch org
  allocation and is checked through the Package2VersionCreates limits.
release: "Winter '27"
status: current
broader: [kt:salesforce-dx]
related: [kt:dev-hub, kt:unlocked-packages, kt:second-generation-managed-packages, kt:package-versioning-and-ancestry, kt:salesforce-cli]
relations:
  - {predicate: contrastsWith, object: kt:scratch-org-allocations}
  - {predicate: contrastsWith, object: kt:api-request-limits}
  - {predicate: dependsOn, object: kt:partner-business-org}
sources:
  - id: s1
    title: "Create New Versions of an Unlocked Package"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-unlocked-pkg-create-pkg-ver.html
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "Create Versions of a Second-Generation Managed Package"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev-dev2gp-create-pkg-ver.html
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "Scratch Org Allocations for Salesforce Partners"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/isv-partner-scratch-org-allocations.html
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "Select and Enable a Dev Hub Org"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-setup-enable-devhub.html
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "Limits (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-limits.html
    type: official-docs
    accessed: 2026-12-26
  - id: s6
    title: "package version create (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_version_create.html
    type: official-docs
    accessed: 2026-12-26
  - id: s7
    title: "Accelerate Your Package Builds by Leveraging Different Build Types"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/08/accelerate-your-package-builds-by-leveraging-different-build-types
    type: official-blog
    accessed: 2026-12-26
created: 2026-12-26
---

# Package Version Creation Limits

Package version creation limits cap how many versions of unlocked and second-generation managed packages (2GP) a team
can build each day. Versions are created in, and belong to, the Dev Hub org, so the Dev Hub's allocation is the one
that counts.[^s4][^s6] The REST API Limits resource exposes two counters: `Package2VersionCreates`, the daily number of
package versions you can create, and `Package2VersionCreatesWithoutValidation`, the daily number created with
validation skipped. Both apply to unlocked and 2GP packages.[^s5]

## How the limit is set

Salesforce ties the daily package version cap to the Dev Hub's daily scratch org allocation: the maximum number of
versions per day equals the number of scratch orgs the hub may create per day.[^s3] For partner business orgs (PBOs),
an active PBO gets 300 daily scratch orgs and therefore 300 package versions a day, and a trial PBO gets 40 daily.[^s3]
Versions built with skip validation have their own, separate cap of 500 per day.[^s3] A trial or Developer Edition
Dev Hub is far smaller: up to six scratch orgs and package versions per day, with at most three active scratch
orgs.[^s4] Those hubs are also risky homes for packages, because when such an org expires you lose access to the
package versions associated with it.[^s4]

## Checking remaining capacity

Run `sf limits api display` against the Dev Hub and look for the `Package2VersionCreates` entry, which shows the
remaining and maximum counts.[^s1][^s2] The same values come from `GET /services/data/vXX.X/limits/` (API 29.0 and
later, with the View Setup and Configuration permission); Salesforce says the figures are accurate within five
minutes.[^s5] To see what consumed the allocation, `sf package version create list --created-last-days 0` lists the
requests created today.[^s1]

## Build types and the limit

How a version is built decides which counter it uses and whether it can be released:

- **Full build (default).** Runs validations and Apex tests; promotable when code coverage reaches 75%.[^s6][^s7]
- **Async validation (`--async-validation`).** Returns the version before validations finish; it can be promoted only if all validations succeed.[^s1][^s6]
- **Skip validation (`--skip-validation`).** Fastest, counted against the separate skip-validation cap, and never promotable to released.[^s3][^s6]

Skip validation can't be combined with code coverage or with async validation, and the CLI warns that it can hide
important errors.[^s1][^s6] Code coverage is not calculated for org-dependent unlocked packages either.[^s6] A build
can take anywhere from seconds to hours.[^s7]

## Gotchas

- **Shared pool.** The per-day cap is per Dev Hub, so every pipeline, developer and package using that hub draws from the same daily allocation.[^s3][^s4]
- **CI waits.** `--wait` defaults to 0 minutes, and long silent builds can time out in CI unless `--verbose` keeps output flowing.[^s6]
- **Choose the hub carefully.** ISV and OEM partners should use their PBO as Dev Hub rather than a Developer Edition org with its tiny allocation.[^s4]

A practical pattern is to use skip-validation builds for frequent CI checks, saving full or async builds for release
candidates, since only validated versions can be promoted.[^s7][^s6]

## Connections

This limit sits **broader** under `kt:salesforce-dx`, the toolset that builds packages through the `kt:dev-hub`.[^s4]
It governs `kt:unlocked-packages` and `kt:second-generation-managed-packages`, whose versions are numbered and chained
as described in `kt:package-versioning-and-ancestry`.[^s1][^s2] It **contrasts with** `kt:scratch-org-allocations`,
the related Dev Hub cap from which its daily figure is derived,[^s3] and with `kt:api-request-limits`, another counter
surfaced by the same Limits resource.[^s5] It **depends on** the `kt:partner-business-org` for ISVs, whose allocation
sets the partner figures.[^s3] Teams monitor it with the `kt:salesforce-cli`.[^s1]

## Sources

[^s1]: Salesforce Developers, "Create New Versions of an Unlocked Package". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-unlocked-pkg-create-pkg-ver.html (accessed 2026-12-26)
[^s2]: Salesforce Developers, "Create Versions of a Second-Generation Managed Package". https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev-dev2gp-create-pkg-ver.html (accessed 2026-12-26)
[^s3]: Salesforce Developers, "Scratch Org Allocations for Salesforce Partners". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/isv-partner-scratch-org-allocations.html (accessed 2026-12-26)
[^s4]: Salesforce Developers, "Select and Enable a Dev Hub Org". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-setup-enable-devhub.html (accessed 2026-12-26)
[^s5]: Salesforce Developers, "Limits", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/resources-limits.html (accessed 2026-12-26)
[^s6]: Salesforce Developers, "package version create", Salesforce CLI Command Reference. https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_version_create.html (accessed 2026-12-26)
[^s7]: Salesforce Developers Blog, "Accelerate Your Package Builds by Leveraging Different Build Types". https://developer.salesforce.com/blogs/2024/08/accelerate-your-package-builds-by-leveraging-different-build-types (accessed 2026-12-26)
