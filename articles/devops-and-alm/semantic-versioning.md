---
id: kt:semantic-versioning
type: ExternalConcept
title: Semantic Versioning
aliases: [SemVer, semantic version numbers, MAJOR.MINOR.PATCH versioning]
domain: devops-and-alm
summary: >-
  A general version-numbering convention (MAJOR.MINOR.PATCH) in which each part signals what kind of change a release
  makes to a declared public API; on the Salesforce side it is mandatory for Anypoint Exchange assets and is the model
  behind the major.minor.patch.build numbers of second-generation managed packages.
release: "Winter '27"
status: concept
broader: [kt:release-management]
related: [kt:package-versioning-and-ancestry, kt:second-generation-managed-packages, kt:version-control-for-salesforce]
relations:
  - {predicate: consumedBy, object: kt:anypoint-exchange}
  - {predicate: contrastsWith, object: kt:api-version-lifecycle}
sources:
  - id: s1
    title: "Semantic Versioning 2.0.0"
    publisher: semver.org (Tom Preston-Werner)
    url: https://semver.org/
    type: community
    accessed: 2026-12-28
  - id: s2
    title: "Guidance for Package Version Numbering (Second-Generation Managed Packaging Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-version-guidance.html
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "Patch Versions for Second-Generation Managed Packages"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev-dev2gp-create-patch-version.html
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "Asset Versions (Anypoint Exchange)"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/exchange/asset-versions
    type: official-docs
    accessed: 2026-12-28
  - id: s5
    title: "Manage Versions (Anypoint Exchange)"
    publisher: MuleSoft Documentation
    url: https://docs.mulesoft.com/exchange/manage-versions
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# Semantic Versioning

Semantic Versioning (SemVer) is a public convention for version numbers of the form MAJOR.MINOR.PATCH. A MAJOR bump signals an incompatible change to the public API, a MINOR bump adds functionality without breaking callers, and a PATCH bump ships backward-compatible bug fixes.[^s1] The specification, originally written by GitHub co-founder Tom Preston-Werner, is now at version 2.0.0.[^s1] It is not a Salesforce standard, but Salesforce architects meet it directly in two places: MuleSoft Anypoint Exchange, which requires it for asset versions, and second-generation managed packaging, whose numbers follow the same pattern with an extra build segment.[^s4][^s2]

## Core rules

- A project using SemVer must declare a public API, in code or in documentation; the version number only means something relative to that API.[^s1]
- Bumping MINOR resets PATCH to 0, and bumping MAJOR resets both MINOR and PATCH to 0.[^s1]
- Major version zero (0.y.z) is for initial development: anything may change and the API is not stable. Version 1.0.0 defines the public API.[^s1]
- A released version's contents must never change; any fix, however small, needs a new version number.[^s1]
- Pre-release labels follow a hyphen (1.0.0-alpha.1) and rank below the normal release; build metadata follows a plus sign and is ignored when ordering versions.[^s1]
- To remove a feature, first deprecate it in a minor release, then remove it in a later major release.[^s1]
- A leading "v" (as in git tags such as v1.2.3) is a common prefix, not part of the semantic version itself.[^s1]

## On Salesforce: managed package numbers

Second-generation managed package versions carry a MAJOR.MINOR.PATCH.BUILD number set by the `versionNumber` attribute in `sfdx-project.json`, plus a platform-assigned `04t` subscriber package version ID.[^s2] The `NEXT` keyword in the build slot (for example `2.2.0.NEXT`) makes each build unique, and once a MAJOR.MINOR.PATCH combination is promoted no further builds with it can be created, which matches SemVer's rule that released versions are immutable.[^s2] Salesforce does not itself cite SemVer and leaves the meaning of major versus minor largely to the developer, so a team that wants SemVer semantics has to adopt them as its own policy.[^s2]

Patch versions are where the platform enforces SemVer-like discipline. A patch (any version with a non-zero patch number) is meant for small fixes so subscribers on an older line can take a fix without moving to a new major version.[^s3] A patch cannot add or delete package components, change API and dynamic Apex access, deprecate Apex, add global or virtual modifiers, or add features, settings, dependencies or web services.[^s3] Its ancestor must be a managed-released version with the same major and minor numbers, patch versioning must be enabled through Partner Support, and it is only available to packages that have passed security review.[^s3]

## On Salesforce: Anypoint Exchange

Anypoint Exchange asset versions follow the SemVer model of major, minor and patch.[^s4] For API assets the asset version and the consumer-facing API version must agree when a new version is added: minor and patch updates keep the API version, while a major bump requires a new API version too.[^s4] Exchange's `nextAvailableVersion` endpoint takes MAJOR, MINOR or PATCH to compute the next number, and a soft-deleted version's coordinates stay reserved, so republishing that exact number fails unless GAV reuse is enabled and the version is hard-deleted.[^s4] Versions move through development, stable and deprecated lifecycle states, and a version with dependent assets can't be deleted until those dependencies are removed.[^s5]

## Gotchas

- SemVer is a promise about the public API, so on Salesforce the "API" of a managed package is effectively its global Apex, exposed components and settings; the patch restrictions above show what Salesforce treats as breaking or feature-level change.[^s3]
- Because Salesforce leaves major/minor meaning to the developer, write the team's versioning policy down alongside the release process.[^s2]

## Connections

Semantic Versioning sits under **release management** (`kt:release-management`), as the convention that tells consumers what a release changes.[^s1] It is **related** to `kt:package-versioning-and-ancestry` and `kt:second-generation-managed-packages`, whose MAJOR.MINOR.PATCH.BUILD numbers and patch rules follow its pattern,[^s2][^s3] and to `kt:version-control-for-salesforce`, where release tags commonly carry semantic versions with a "v" prefix.[^s1] It is **consumed by** `kt:anypoint-exchange`, which requires it for asset versions,[^s4] and it **contrasts with** `kt:api-version-lifecycle`, Salesforce's sequential, release-bound numbering for its own APIs.

## Sources

[^s1]: [Semantic Versioning 2.0.0](https://semver.org/) — semver.org.
[^s2]: [Guidance for Package Version Numbering](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/dev2gp-version-guidance.html) — Salesforce Developers.
[^s3]: [Patch Versions for Second-Generation Managed Packages](https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev-dev2gp-create-patch-version.html) — Salesforce Developers.
[^s4]: [Asset Versions](https://docs.mulesoft.com/exchange/asset-versions) — MuleSoft Documentation.
[^s5]: [Manage Versions](https://docs.mulesoft.com/exchange/manage-versions) — MuleSoft Documentation.
