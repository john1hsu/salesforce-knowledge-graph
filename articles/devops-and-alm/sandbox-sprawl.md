---
id: kt:sandbox-sprawl
type: AntiPattern
title: Sandbox Sprawl
aliases: [too many sandboxes, unmanaged sandboxes, orphaned sandboxes, abandoned sandboxes]
domain: devops-and-alm
summary: >-
  The anti-pattern of letting an org's sandbox estate grow without a plan: sandboxes created for one project or
  person and never retired, nobody sure who owns them, and most of them drifting away from production. It wastes
  paid sandbox licenses, makes test results unreliable and hides which environment is the real integration point.
  The remedy is the fewest sandboxes each pipeline stage needs, clear ownership, scheduled refreshes and deletion of
  sandboxes that no longer serve a stage.
release: "Winter '27"
status: current
broader: [kt:environment-strategy, kt:application-lifecycle-management]
related: [kt:sandbox-types, kt:sandbox-refresh, kt:org-drift-detection, kt:data-mask-and-seed, kt:sandbox-preview]
relations:
  - {predicate: contrastsWith, object: kt:scratch-orgs}
  - {predicate: configuredVia, object: kt:salesforce-cli}
  - {predicate: configuredVia, object: kt:tooling-api}
sources:
  - id: s1
    title: "Create, Clone, or Refresh a Sandbox (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-create-clone-sandboxes.html
    type: official-docs
    accessed: 2026-12-29
  - id: s2
    title: "SandboxInfo (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-sandboxinfo.html
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "Sandbox Pricing"
    publisher: Salesforce
    url: https://www.salesforce.com/platform/sandboxes-environments/pricing/
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "Use Sandboxes to Manage Change (Nonprofit Success Pack Health and Optimization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/nonprofit-success-pack-maintenance/use-sandboxes-to-manage-change
    type: official-learning
    accessed: 2026-12-29
  - id: s5
    title: "A super solid Salesforce Sandbox strategy"
    publisher: Salto
    url: https://www.salto.io/blog/salesforce-configuration/salesforce-sandbox-strategy
    type: partner
    accessed: 2026-12-29
  - id: s6
    title: "Salesforce DevOps Center Tips: Environment Management"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforce-devops-center-tips-environment-management/
    type: community
    accessed: 2026-12-29
created: 2026-12-29
---

# Sandbox Sprawl

**Sandbox sprawl** is what happens when an org's sandboxes multiply without an environment plan. A sandbox is spun up for a project, a contractor or a quick experiment, and nobody retires it afterwards. Over time the estate fills with environments that no one owns, that have not been refreshed in months and that no longer resemble production. Salto's sandbox guidance states the opposite principle: use the least sandbox each stage of the pipeline needs.[^s5]

## Why it costs more than it looks

Sandboxes are not free capacity. Salesforce's pricing page lists Developer sandboxes as included with CRM licenses, while Developer Pro, Partial Copy and Full Copy sandboxes are priced as a share of net spend (5%, 20% and 30%), subject to change.[^s3] Creating one with the Salesforce CLI requires a production org with an available sandbox license, so idle sandboxes can block a team that needs a new one.[^s1] Deleting the sandbox's SandboxInfo record deletes the sandbox and frees its license.[^s2]

Each type also has a refresh interval: 1 day for Developer and Developer Pro, 5 days for Partial Copy and 29 days for Full Copy.[^s3] A large sandbox that someone forgot about can't simply be reset on demand, and a Full sandbox refresh may take days or weeks.[^s5]

## Symptoms

- Shared developer sandboxes cluttered with test automations nobody remembers building, so real metadata is hard to tell from scaffolding.[^s5]
- Lower environments that no longer match production, so tests pass in a sandbox and fail on release, or late-found problems become expensive to fix.[^s5]
- Teams asking for "one more" Partial Copy or Full sandbox for training when sample data in a Developer sandbox would do.[^s4]

## How to avoid it

- **Map sandboxes to stages.** A common pattern is one Developer sandbox per developer, a shared integration sandbox and a Full sandbox for QA or UAT; team size and metadata complexity should set the count.[^s5]
- **Pick the smallest type that fits.** Trailhead advises Partial Copy or Full sandboxes only when real data matters, and sample data in Developer or Developer Pro sandboxes otherwise.[^s4]
- **Plan release-preview sandboxes on purpose.** Keep at least one sandbox on the preview for the whole preview window instead of creating ad hoc ones each release.[^s4]
- **Inventory regularly.** SandboxInfo records can be queried through the Tooling API and show each sandbox's name, license type and description.[^s2]
- **Delete what no stage needs.** `sf org delete sandbox` removes a sandbox from the CLI, run against a login to the production org that holds the license.[^s1]
- **Use disposable orgs for short tasks.** Scratch orgs can be set up for a single team, task or project and use less storage than a Developer sandbox.[^s6]

Refresh discipline matters as much as count. Salto recommends promoting changes so lower environments stay matched to production, with continuous integration into a shared sandbox to stop developer sandboxes drifting.[^s5] Seeding data after each refresh keeps a smaller estate useful, since Developer and Developer Pro sandboxes start without production data.[^s6]

## Connections

Sandbox sprawl is a failure of **environment strategy** and, more broadly, of **application lifecycle management**, which decide how many environments exist and why.[^s5][^s6] It is related to **sandbox types**, whose cost, storage and refresh limits make excess sandboxes expensive, and to **sandbox refresh**, the routine that keeps the estate current.[^s3] Neglected sandboxes widen the gaps that **org drift detection** looks for, and **Data Mask & Seed**-style seeding is what makes a lean set of sandboxes usable after each refresh.[^s5][^s6] **Sandbox preview** planning is one place where sprawl often starts.[^s4] It contrasts with **scratch orgs**, which are short-lived by design.[^s6] The estate is managed through the **Salesforce CLI** and the **Tooling API**'s SandboxInfo object.[^s1][^s2]

## Sources
[^s1]: Salesforce Developers, "Create, Clone, or Refresh a Sandbox (Salesforce DX Developer Guide)". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-dev-create-clone-sandboxes.html (accessed 2026-12-29)
[^s2]: Salesforce Developers, "SandboxInfo (Tooling API Developer Guide)". https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-sandboxinfo.html (accessed 2026-12-29)
[^s3]: Salesforce, "Sandbox Pricing". https://www.salesforce.com/platform/sandboxes-environments/pricing/ (accessed 2026-12-29)
[^s4]: Trailhead, "Use Sandboxes to Manage Change (Nonprofit Success Pack Health and Optimization)". https://trailhead.salesforce.com/content/learn/modules/nonprofit-success-pack-maintenance/use-sandboxes-to-manage-change (accessed 2026-12-29)
[^s5]: Salto, "A super solid Salesforce Sandbox strategy" (2022-02-23). https://www.salto.io/blog/salesforce-configuration/salesforce-sandbox-strategy (accessed 2026-12-29)
[^s6]: Salesforce Ben, "Salesforce DevOps Center Tips: Environment Management" (updated 2024-11-11). https://www.salesforceben.com/salesforce-devops-center-tips-environment-management/ (accessed 2026-12-29)
