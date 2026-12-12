---
id: kt:pre-release-orgs
type: Concept
title: Pre-Release Orgs
aliases: [pre-release org, prerelease org, pre-release Developer Edition org, pre-release trial org, pre-release trial Dev Hub]
domain: devops-and-alm
summary: >-
  Stand-alone Developer Edition style orgs that Salesforce opens for sign-up a couple of weeks before sandbox preview
  each season, running a very early build of the next release so teams can explore new features before any sandbox or
  production org is upgraded; not built for scale and without support SLAs.
release: "Winter '27"
status: current
broader: [kt:salesforce-seasonal-releases, kt:environment-strategy]
related: [kt:sandbox-preview, kt:developer-edition, kt:scratch-orgs, kt:release-management, kt:release-updates]
relations:
  - {predicate: partOf, object: kt:salesforce-seasonal-releases}
  - {predicate: alternativeTo, object: kt:sandbox-preview}
  - {predicate: dependsOn, object: kt:hyperforce}
  - {predicate: enables, object: kt:dev-hub}
sources:
  - id: s1
    title: "Admin Release Countdown: Get Ready for Winter '27"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2026/admin-winter-27-release-countdown
    type: official-blog
    accessed: 2026-12-12
  - id: s2
    title: "Select the Salesforce Release for a Scratch Org (Salesforce DX Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-scratch-orgs-version-selection.html
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Save These Dates: Summer '24 Sandbox Preview"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/key-dates-summer-sandbox-preview/?bc=OTH
    type: official-blog
    accessed: 2026-12-12
  - id: s4
    title: "The Pre-Release Sign-Up is LIVE"
    publisher: Trailblazer Community (Release Readiness Trailblazers group)
    url: https://trailhead.salesforce.com/trailblazer-community/feed/0D5KX00000PYkd7
    type: community
    accessed: 2026-12-12
created: 2026-12-12
---

# Pre-Release Orgs

A **pre-release org** is a stand-alone Developer Edition environment that Salesforce opens for sign-up ahead of each seasonal release, already running the upcoming release's features. For Winter '27 the Admins Blog countdown put pre-release sign-up on August 13, 2026, describing it as a Developer Edition environment full of the new release's features, where people can learn and build before the release reaches their own orgs.[^s1] Admins who had a pre-release org for the previous season (Summer '26) could simply log back into it rather than signing up again.[^s1]

## Where it sits in the release cycle

The pre-release org is the earliest hands-on step in a season. In the Winter '27 countdown, sign-up (August 13) came before the release notes (August 19), the sandbox refresh cutoff for preview (August 27, before 5 p.m. PT), the start of sandbox preview (August 28) and the production release weekends of September 4, October 2 and October 9.[^s1] The Salesforce DX guide defines pre-release as a very early build of the latest version, available before the Salesforce Preview window in which sandboxes and scratch orgs get the release.[^s2] Earlier seasons follow the same pattern: for Summer '24 the prerelease sign-up opened on April 18, 2024, about three weeks before sandboxes were upgraded on May 10.[^s3] For Summer '25, a Salesforce post in the Release Readiness Trailblazers group announced the sign-up on April 17, 2025, with separate standard and partner sign-up forms.[^s4]

## Limits and gotchas

- **Not production-grade.** Salesforce says a pre-release build is not built to handle scale and carries no Support service-level agreements.[^s2]
- **Stand-alone.** It is a separate environment, not a copy of your org, so testing your own customizations belongs in a preview sandbox.[^s1]
- **Scratch orgs need a pre-release Dev Hub.** Preview scratch orgs work from your normal Dev Hub, but a pre-release scratch org can only be created from a pre-release trial Dev Hub org, subject to availability.[^s2]
- **Infrastructure changes.** From Summer '24, new pre-release orgs were created on a Hyperforce environment.[^s3]
- **Editions vary.** The Summer '25 announcement listed Enterprise, Developer and Professional editions for sign-up, so check each season's form for what is offered.[^s4]

## When to use it vs. alternatives

Use a pre-release org to read along with the release notes, try new setup screens and features, and plan training or enablement before any of your orgs change.[^s1] For regression testing of your own configuration, use **sandbox preview**, where a sandbox on a preview instance gets the release with your metadata in place.[^s1][^s2] For automated builds, a scratch org with `"release": "preview"` (or the `--release` flag) gives the next release during the preview window without any special Dev Hub.[^s2]

## Connections

Pre-release orgs are **part of** `kt:salesforce-seasonal-releases`, the first milestone in each season's countdown, and belong to the wider `kt:environment-strategy` as a throwaway exploration environment.[^s1] They are an **alternative to** `kt:sandbox-preview` for early access, earlier but without your configuration, and they are a variant of `kt:developer-edition`.[^s1][^s2] They **depend on** `kt:hyperforce`, where Salesforce has hosted new pre-release orgs since Summer '24.[^s3] A pre-release trial org can act as a `kt:dev-hub`, the only route to pre-release `kt:scratch-orgs`.[^s2] Findings from a pre-release org feed `kt:release-management` and planning for `kt:release-updates`.[^s1]

## Sources

[^s1]: Salesforce Admins Blog, "Admin Release Countdown: Get Ready for Winter '27". https://admin.salesforce.com/blog/2026/admin-winter-27-release-countdown (accessed 2026-12-12)
[^s2]: Salesforce, "Select the Salesforce Release for a Scratch Org", Salesforce DX Developer Guide. https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-scratch-orgs-version-selection.html (accessed 2026-12-12)
[^s3]: Salesforce, "Save These Dates: Summer '24 Sandbox Preview". https://www.salesforce.com/blog/key-dates-summer-sandbox-preview/?bc=OTH (accessed 2026-12-12)
[^s4]: Trailblazer Community, "The Pre-Release Sign-Up is LIVE". https://trailhead.salesforce.com/trailblazer-community/feed/0D5KX00000PYkd7 (accessed 2026-12-12)
