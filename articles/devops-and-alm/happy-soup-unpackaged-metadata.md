---
id: kt:happy-soup-unpackaged-metadata
type: AntiPattern
title: Happy Soup (Unpackaged Metadata)
aliases: [happy soup, unpackaged metadata, monolith of unpackaged metadata, org-based metadata monolith]
domain: devops-and-alm
summary: >-
  Salesforce's name for an org whose metadata has grown into one large, unpackaged mass: every team's code and
  customizations deployed together, with no clear boundaries, owners or release units. It makes changes hard to
  track, upgrade and release independently. The usual remedy is to carve the org, step by step, into unlocked
  packages kept in a Salesforce DX project under version control.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management]
related: [kt:change-sets, kt:unmanaged-packages, kt:salesforce-dx, kt:package-dependencies, kt:metadata-coverage-report, kt:org-drift-detection]
relations:
  - {predicate: contrastsWith, object: kt:unlocked-packages}
  - {predicate: configuredVia, object: kt:package-xml-manifest}
sources:
  - id: s1
    title: "Break Up Your Metadata (Unlocked Packages for Customers)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/unlocked-packages-for-customers/break-up-your-metadata
    type: official-learning
    accessed: 2026-12-29
  - id: s2
    title: "Imagine a New Source of Truth (App Development with Salesforce DX)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sfdx_dev_model/sfdx_dev_model_neworganization
    type: official-learning
    accessed: 2026-12-29
  - id: s3
    title: "Package-Based Development Model (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_unlocked_pkg_pkg_dev.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "Organize Your Metadata (Unlocked Packages for Customers)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/it/content/learn/modules/unlocked-packages-for-customers/organize-your-metadata
    type: official-learning
    accessed: 2026-12-29
  - id: s5
    title: "Specify Unpackaged Metadata or Apex Access for Apex Tests (Unlocked Packages)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.sfdx_dev.meta/sfdx_dev/sfdx_dev_unlocked_pkg_unpackaged_md.htm
    type: official-docs
    accessed: 2026-12-29
created: 2026-12-29
---

# Happy Soup (Unpackaged Metadata)

**Happy soup** is Salesforce's own nickname for an org that has turned into one huge container for all the metadata a company manages.[^s1] Years of change-set releases make production the source of truth, and the org's code and customizations end up deployed together as one intermingled mass.[^s1][^s2] The Salesforce DX Developer Guide calls the same state a monolith of unpackaged metadata holding everything for each custom app or extension.[^s3] It is an anti-pattern not because unpackaged metadata is invalid, but because nothing in it marks which parts belong together, who owns them or which can ship on their own.

## Why it hurts

In the org-based model everything goes into one `package.xml` manifest, so changes from different teams mix together and working out what to deploy becomes tricky and manual.[^s2] The source repository mirrors the whole org rather than any one app, so there is no smaller unit to version, test or roll back.[^s2] Because the metadata is neither isolated nor organized, the DX guide warns that it can be hard to understand, upgrade and maintain.[^s3] Trailhead adds that without packages, an org's metadata can simply grow unwieldy.[^s1]

## Symptoms

- Every release is a single org-wide `package.xml` or change set, and teams wait on each other to deploy.[^s2]
- Nobody can say which components a given app needs, so retiring or upgrading one feature risks breaking another.[^s3]
- Production is the de facto source of truth, not version control.[^s1]

## How to get out of it

Salesforce's answer is package-based development: organize the org's unpackaged metadata into well-defined packages, each tied to a package directory in a Salesforce DX project kept in version control.[^s1][^s3] Each package becomes a release artifact, a logical group of related code and customizations that a team can own and release on its own schedule.[^s2] Trailhead recommends adopting packaging gradually, starting with schema and components that several apps reuse.[^s1]

There is no fixed recipe; Trailhead calls the split part science and part art.[^s4] It describes three ways to slice an org: by app, by customization area, or as a shared library package that other packages depend on.[^s4] Its suggested first pass is:

1. Pick a small, self-contained set of unpackaged metadata and gather it into an unmanaged package.[^s4]
2. Retrieve it with `sf project retrieve start`, set up a DX project and Git repository, and deploy it to a scratch org with `sf project deploy start`.[^s4]
3. Create an unlocked package without a namespace (`--no-namespace`), test it, promote the version after CI and UAT, and install it in production.[^s4]

Unlocked packages can declare multi-level dependencies on other unlocked or managed packages in `sfdx-project.json`, which keeps each package small and modular.[^s3][^s4] Almost every metadata type can go into an unlocked package; the Metadata Coverage report is the reference for what is supported.[^s1]

## Gotchas

- When untangling is very hard, org-dependent unlocked packages are a stepping stone: they rely on unpackaged metadata already in the installation org instead of declaring it.[^s4]
- Metadata needed only to run a package's Apex tests can live in a separate `unpackagedMetadata` directory, but the same component can't sit in both that directory and a package directory.[^s5]
- Admins can still edit a package's components directly in production, but installing the next package version overwrites those changes, so hotfixes must flow back to source.[^s1]

## Connections

Happy soup is a failure of **application lifecycle management**, the discipline that decides how change moves from source to production.[^s2] It is the typical result of long-term **change sets** and org-wide **package.xml manifest** deployments, the mechanism through which the soup is released.[^s1][^s2] It **contrasts with** **unlocked packages**, the main remedy, built in a **Salesforce DX** project and linked through **package dependencies**.[^s3][^s4] **Unmanaged packages** are a common first container when carving metadata out, and the **Metadata Coverage report** tells you what can be packaged.[^s1][^s4] It is **related** to **org drift detection**, which matters less once version control rather than production is the source of truth.[^s1]

## Sources
[^s1]: Trailhead, "Break Up Your Metadata (Unlocked Packages for Customers)". https://trailhead.salesforce.com/content/learn/modules/unlocked-packages-for-customers/break-up-your-metadata (accessed 2026-12-29)
[^s2]: Trailhead, "Imagine a New Source of Truth (App Development with Salesforce DX)". https://trailhead.salesforce.com/content/learn/modules/sfdx_dev_model/sfdx_dev_model_neworganization (accessed 2026-12-29)
[^s3]: Salesforce Developers, "Package-Based Development Model (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.sfdx_dev.meta/sfdx_dev/sfdx_dev_unlocked_pkg_pkg_dev.htm (accessed 2026-12-29)
[^s4]: Trailhead, "Organize Your Metadata (Unlocked Packages for Customers)". https://trailhead.salesforce.com/it/content/learn/modules/unlocked-packages-for-customers/organize-your-metadata (accessed 2026-12-29)
[^s5]: Salesforce Developers, "Specify Unpackaged Metadata or Apex Access for Apex Tests (Unlocked Packages)". https://developer.salesforce.com/docs/atlas.en-us.264.0.sfdx_dev.meta/sfdx_dev/sfdx_dev_unlocked_pkg_unpackaged_md.htm (accessed 2026-12-29)
