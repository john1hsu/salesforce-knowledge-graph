---
id: kt:org-drift-detection
type: Pattern
title: Org Drift Detection
aliases: [configuration drift detection, metadata drift detection, org drift, environment drift, out-of-band change detection]
domain: devops-and-alm
summary: >-
  The practice of finding where an org's metadata and Setup configuration have diverged from source control or from
  the other orgs in the pipeline, using source tracking previews in orgs that support it, explicit retrieve-and-compare
  for orgs that don't (production, Partial Copy and Full sandboxes), and the Setup Audit Trail to see who changed what.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management, kt:release-management]
related: [kt:version-control-for-salesforce, kt:devops-center, kt:environment-strategy, kt:sandbox-refresh]
relations:
  - {predicate: mitigates, object: kt:changes-made-directly-in-production}
  - {predicate: dependsOn, object: kt:source-tracking}
  - {predicate: dependsOn, object: kt:setup-audit-trail}
  - {predicate: configuredVia, object: kt:salesforce-cli}
sources:
  - id: s1
    title: "Operational Excellence (Well-Architected Framework)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/well-architected/guide/operational-excellence.html
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Track Changes Between Your Project and Org (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking.html
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "Manage Source Tracking for Your org (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking-which-orgs.html
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "project retrieve preview (Salesforce CLI Command Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_retrieve_preview.html
    type: official-docs
    accessed: 2026-12-28
  - id: s5
    title: "How DevOps Center Keeps Track of User Changes (DevOps Center Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.devops_center_dev.meta/devops_center_dev/devops_center_dev_workitem.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s6
    title: "SetupAuditTrail (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_setupaudittrail.htm
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# Org Drift Detection

**Org drift** is the gap that opens when an org's metadata and Setup configuration stop matching what source control
(or the next org in the pipeline) says they should be, typically because someone changed the org through Setup instead
of through a deployment. **Drift detection** is the practice of surfacing those differences on a schedule rather than
discovering them when a deployment overwrites them. Salesforce's Well-Architected guidance frames the fix as keeping
configuration in version control, which it says significantly reduces configuration drift, and codifying environments
so that differences between them "surface as visible diffs rather than silent divergence."[^s1]

## How it works on the platform

The right detection method depends on whether the org supports **source tracking**. Source tracking records changes
between a local Salesforce DX project and an org, flags conflicts, and lives only in the local environment; it has no
direct effect on the org itself.[^s2] It is always available in scratch orgs and in Developer and Developer Pro
sandboxes when the related production org has it enabled, but not in Developer Edition orgs, production, Partial Copy
or Full sandboxes; `sf org enable tracking` returns an error for an org that can't track, such as a Full sandbox.[^s3]

- **Tracked orgs (scratch, Developer, Developer Pro):** `sf project retrieve preview` lists the components a retrieve would bring down or delete, current conflicts with local files, and files skipped by `.forceignore`; `--concise` shows only the changes.[^s4]
- **Untracked orgs (production, Partial Copy, Full):** the same preview runs, but potential conflicts appear only when the org allows source tracking, so it cannot flag collisions there.[^s4] Without tracking, CLI commands don't check for conflicts and you must name what to work on with `--source-dir` or `--metadata`.[^s2]
- **Who and when:** the `SetupAuditTrail` object records changes admins made in Setup for at least the last 180 days and supports `query()`, `retrieve()` and `count()`, with fields such as Action, Section and Display that can be filtered and sorted in SOQL.[^s6]

For production and full-copy orgs, then, drift detection is an explicit comparison: retrieve a scoped set of metadata
into a working copy of the main branch and review the diff, which turns hidden divergence into a reviewable change, as
the Well-Architected guidance recommends.[^s1][^s2] Pair the diff with a Setup Audit Trail query to attribute each
difference to a person and a time, so the change can be either back-ported into source control or reverted.[^s6]

## DevOps Center

DevOps Center builds on the same mechanism for development environments: when a user is connected to a development
environment it tracks the changes they make there, using source tracking under the hood, mirroring the data into its
own Source Member Reference records and accumulating Remote Change records per component.[^s5] It is also notified when
someone commits to a feature branch outside its UI, for example from VS Code, so changes made through other tools still
show up.[^s5] Because this relies on source tracking, it covers trackable development orgs, not production.[^s3][^s5]

## Gotchas and practice

- Setup Audit Trail keeps at least 180 days of history; the Well-Architected guidance advises exporting entries if you need longer retention for investigations.[^s1][^s6]
- Opting out with `--no-track-source` changes only local configuration, and logging out and back in turns tracking on again by default, so a missing preview result can be a local setting rather than a clean org.[^s3]
- Files listed in `.forceignore` drop out of previews, which can hide real drift; DevOps Center work items can likewise lose remote changes after `.forceignore` edits on a feature branch.[^s4][^s5]
- Refreshing developer sandboxes and scratch orgs often keeps their configuration synchronized with production, which shrinks how much drift can build up between checks.[^s1]

## Connections

Drift detection **mitigates** `kt:changes-made-directly-in-production`: it doesn't stop direct changes, but it makes
them visible so they can be reconciled.[^s1] It **depends on** `kt:source-tracking` for tracked orgs and on
`kt:setup-audit-trail` for attribution, and it is **configured via** `kt:salesforce-cli` preview and retrieve
commands.[^s2][^s4][^s6] It sits under `kt:application-lifecycle-management` and `kt:release-management` as a control
that keeps `kt:version-control-for-salesforce` the source of truth.[^s1] `kt:devops-center` applies the same tracking to
development environments, while `kt:environment-strategy` and `kt:sandbox-refresh` decide how many orgs can drift and
how often they are reset to production.[^s1][^s5]

## Sources

[^s1]: Salesforce Architects, "Operational Excellence". https://architect.salesforce.com/docs/architect/well-architected/guide/operational-excellence.html (accessed 2026-12-28)
[^s2]: Salesforce Developers, "Track Changes Between Your Project and Org". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking.html (accessed 2026-12-28)
[^s3]: Salesforce Developers, "Manage Source Tracking for Your org". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-source-tracking-which-orgs.html (accessed 2026-12-28)
[^s4]: Salesforce Developers, "project retrieve preview". https://developer.salesforce.com/docs/platform/salesforce-cli-reference/guide/cli_reference_project_retrieve_preview.html (accessed 2026-12-28)
[^s5]: Salesforce Developers, "How DevOps Center Keeps Track of User Changes". https://developer.salesforce.com/docs/atlas.en-us.devops_center_dev.meta/devops_center_dev/devops_center_dev_workitem.htm (accessed 2026-12-28)
[^s6]: Salesforce Developers, "SetupAuditTrail". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_setupaudittrail.htm (accessed 2026-12-28)
