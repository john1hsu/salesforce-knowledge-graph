---
id: kt:package-migrations
type: Feature
title: Package Migrations (1GP to 2GP)
aliases: [package migration, package conversion, sf package convert, convert managed 1GP to 2GP, Move to 2GP, migrate-to-2gp]
domain: devops-and-alm
summary: >-
  The two-step path that moves an ISV's managed 1GP package to managed 2GP: convert a released 1GP version into an
  identical 2GP version with Salesforce CLI, then install that version over the 1GP package in each subscriber org.
release: "Winter '27"
status: current
exam_checked: 2026-12-31
broader: [kt:second-generation-managed-packages, kt:application-lifecycle-management]
related: [kt:first-generation-managed-packages, kt:push-upgrades, kt:package-dependencies, kt:package-versioning-and-ancestry, kt:package-installation, kt:apex-testing]
relations:
  - {predicate: dependsOn, object: kt:dev-hub}
  - {predicate: dependsOn, object: kt:namespace-registry}
  - {predicate: dependsOn, object: kt:metadata-coverage-report}
  - {predicate: configuredVia, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "About Package Conversion and Package Migration"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-get-started.html
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Convert Your Managed 1GP Package to 2GP"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-conversion-workflow.html
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "Migrate Your Subscribers from 1GP to 2GP"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-pkg-migration-workflow.html
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Considerations for Package Migrations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migrations-known-limitations.html
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "Plan Your Package Migration"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-planning.html
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Three Phases of Package Migration Development"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-three-stages.html
    type: official-docs
    accessed: 2026-12-17
  - id: s7
    title: "Complete the Move to 2GP Package Development"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-move-to-2gp-workflow.html
    type: official-docs
    accessed: 2026-12-17
  - id: s8
    title: "Before You Begin Package Migrations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-prerequistes.html
    type: official-docs
    accessed: 2026-12-17
  - id: s9
    title: "package convert (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_convert.html
    type: official-docs
    accessed: 2026-12-17
  - id: s10
    title: "Managed 2GP with Package Migrations Is Now Generally Available"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/06/move-to-managed-2gp-with-package-migrations
    type: official-blog
    accessed: 2026-12-17
  - id: s11
    title: "package push-upgrade schedule (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_push-upgrade_schedule.html
    type: official-docs
    accessed: 2026-12-17
  - id: s12
    title: "Move to 2GP: Migrate Your Managed Packages with Ease"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/move-to-second-gen-pkg.html
    type: official-docs
    accessed: 2026-12-17
created: 2026-12-17
---

# Package Migrations (1GP to 2GP)

Package migrations let an ISV move an existing managed 1GP package, and the customers running it, to managed 2GP. There are two separate stages. **Conversion** creates a 2GP version with the same metadata as a released 1GP version and leaves the original package unaltered. **Migration** then upgrades each 1GP subscriber to the 2GP package without changing package metadata or customer data.[^s1] The capability became generally available with Summer '25.[^s10]

## Before converting

- The Partner Business Org needs Dev Hub and second-generation managed packaging enabled, and users need the 2GP packaging permissions.[^s8]
- The package's namespace must be linked to that Dev Hub, and conversion runs from a Salesforce DX project.[^s2]
- Every metadata type in the package must be supported in managed 2GP. Check the Metadata Coverage Report, or run the convert command as a safe test: it reports blocking types and doesn't alter the 1GP package.[^s8]

## Converting a version

`sf package convert` takes the 1GP package ID (starting `033`) and converts the latest released major.minor version. A patch needs `--patch-version`.[^s9] Its major.minor version must be converted first.[^s2] The caller must supply either an installation key or `--installation-key-bypass`.[^s9]

The result is a beta version, which is enough for scratch org testing. It must be promoted before it can migrate subscribers.[^s2] Promotion requires converting with `--code-coverage` and meeting the 75% Apex minimum.[^s9] If tests rely on metadata outside the package, declare it under `unpackagedMetadata` in `sfdx-project.json`. If the source 1GP version passed AgentExchange security review, the converted version needs no new review.[^s2]

## Migrating subscribers

Migration means installing the converted version in an org that already has the matching 1GP version.[^s3] Subscribers on a version that was never converted must first upgrade to one that was.[^s5] There are two routes:

- **Installation URL.** Subscribers who don't allow push upgrades can migrate themselves with the package's install link.[^s3]
- **Push upgrade (beta).** `sf package push-upgrade schedule` with `--migrate-to-2gp` targets a list of orgs, using the converted version's `04t` ID. The major.minor.patch numbers must be identical, and the documented limit is 5 subscriber orgs per day.[^s3]

Salesforce strongly recommends a staggered rollout, with sandboxes before production.[^s3] Push upgrades for managed 2GP also require a package that has passed security review, and are enabled through a support case.[^s11]

## Three phases

1. **Plan and test.** Keep building in 1GP, and convert and migrate only in scratch orgs or test environments.[^s6]
2. **Transition.** Still build in 1GP, but convert and promote each release, migrate subscribers in waves, and push converted versions to those already migrated.[^s6]
3. **Fully transitioned.** Build every new version in 2GP, while still migrating any remaining 1GP subscribers.[^s6]

To enter phase three, retrieve the converted version's source with `sf package version retrieve`, update the version and ancestor settings in `sfdx-project.json`, then choose **Move to 2GP** in the packaging org's Package Manager.[^s7]

## Limits and gotchas

- **Two API version floors.** Conversion needs a 1GP version created with API version 57 or later; promotion needs API version 64 or later.[^s4]
- **Unsupported packages.** Packages with 20,000 or more metadata files, or with Data Cloud metadata, can't be converted.[^s4]
- **Old conversions are unusable.** Anything converted before June 15, 2025 can't be promoted or migrated; convert the latest version again.[^s4]
- **Dev Hub choice is permanent.** A converted package can't move to another Dev Hub, and later conversions of it must use the same one.[^s2]
- **Daily conversion cap.** The number of conversions per day equals the Dev Hub's scratch org allocation.[^s4]
- **Light validation.** Conversion checks are limited, so some problems are masked and some errors are cryptic.[^s4] Test by installing the converted package in a new scratch org, sandbox or Developer Edition org.[^s2]
- **Migrated subscribers stay on 2GP.** All their future upgrades must be 2GP versions.[^s2]
- **Move to 2GP closes the 1GP line.** No new major or minor 1GP versions can be created. Patches remain possible only for earlier versions, not the one moved.[^s7]

## Planning package families

A 1GP package can't depend on a 2GP package, so Salesforce recommends starting with leaf packages, the ones nothing else depends on, and working down to the base package. Migrating the base first is possible but adds complexity.[^s5]

## When to use it (and when not)

Use migrations when paying customers already run a 1GP package and the team wants source-driven 2GP development. If no customers are on 1GP, Salesforce says to skip migration and simply build new 2GP packages.[^s12] Because phases one and two leave 1GP development running, a team can delay the one-way Move to 2GP step until its conversions are proven.[^s6]

## Connections

Package migrations are the bridge from **first-generation** to **second-generation managed packages**.[^s1] They depend on a **Dev Hub**, a linked namespace (**namespace registry**) and the 2GP support shown in the **Metadata Coverage Report**.[^s2][^s8] The work is driven by **Salesforce CLI**, and **Apex testing** coverage gates promotion.[^s9] **Package installation** and **push upgrades** deliver the converted version to customers.[^s3] **Package dependencies** set the migration order, and **package versioning** decides which subscribers are eligible.[^s5]

## Sources

[^s1]: Salesforce Developers, "About Package Conversion and Package Migration". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-get-started.html (accessed 2026-12-17)
[^s2]: Salesforce Developers, "Convert Your Managed 1GP Package to 2GP". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-conversion-workflow.html (accessed 2026-12-17)
[^s3]: Salesforce Developers, "Migrate Your Subscribers from 1GP to 2GP". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-pkg-migration-workflow.html (accessed 2026-12-17)
[^s4]: Salesforce Developers, "Considerations for Package Migrations". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migrations-known-limitations.html (accessed 2026-12-17)
[^s5]: Salesforce Developers, "Plan Your Package Migration". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-planning.html (accessed 2026-12-17)
[^s6]: Salesforce Developers, "Three Phases of Package Migration Development". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-three-stages.html (accessed 2026-12-17)
[^s7]: Salesforce Developers, "Complete the Move to 2GP Package Development". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-move-to-2gp-workflow.html (accessed 2026-12-17)
[^s8]: Salesforce Developers, "Before You Begin Package Migrations". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/migration-prerequistes.html (accessed 2026-12-17)
[^s9]: Salesforce Developers, "package convert (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_convert.html (accessed 2026-12-17)
[^s10]: Salesforce Developers Blog, "Managed 2GP with Package Migrations Is Now Generally Available". https://developer.salesforce.com/blogs/2025/06/move-to-managed-2gp-with-package-migrations (accessed 2026-12-17)
[^s11]: Salesforce Developers, "package push-upgrade schedule (Salesforce CLI Command Reference)". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_package_push-upgrade_schedule.html (accessed 2026-12-17)
[^s12]: Salesforce Developers, "Move to 2GP: Migrate Your Managed Packages with Ease". https://developer.salesforce.com/docs/platform/pkg1-dev/guide/move-to-second-gen-pkg.html (accessed 2026-12-17)
