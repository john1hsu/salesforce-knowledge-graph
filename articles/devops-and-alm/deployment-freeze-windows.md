---
id: kt:deployment-freeze-windows
type: Pattern
title: Deployment Freeze Windows
aliases: [deployment freeze, change freeze, code freeze window, release moratorium, deployment blackout window, business moratorium]
domain: devops-and-alm
summary: >-
  Planned periods when a Salesforce team deploys nothing (or only approved emergency fixes) to production,
  set around Salesforce's own major-release and maintenance windows and around the business's critical
  periods, so deployments don't collide with platform upgrades, read-only maintenance or peak business activity.
release: "Winter '27"
status: concept
broader: [kt:release-management]
related: [kt:sandbox-preview, kt:patch-releases, kt:hotfix-process, kt:change-control-board, kt:cutover-plan]
relations:
  - {predicate: dependsOn, object: kt:salesforce-seasonal-releases}
  - {predicate: dependsOn, object: kt:trust-and-status-site}
  - {predicate: configuredVia, object: kt:agentforce-it-service}
  - {predicate: contrastsWith, object: kt:changes-made-directly-in-production}
sources:
  - id: s1
    title: "Slow Deployments (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_deployment_service_upgrade.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "Preferred Salesforce Maintenance Schedule"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000176208
    type: official-docs
    accessed: 2027-01-01
  - id: s3
    title: "What Admins Need to Know About Salesforce Releases"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2021/salesforce-release-overview
    type: official-blog
    accessed: 2027-01-01
  - id: s4
    title: "Get to Know Release Management (Release Management in Agentforce IT Service)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/release-management-in-agentforce-it-service/get-to-know-release-management
    type: official-learning
    accessed: 2027-01-01
  - id: s5
    title: "Explore the Release Process (Release Management in Agentforce IT Service)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/fr/content/learn/modules/release-management-in-agentforce-it-service/explore-the-release-process
    type: official-learning
    accessed: 2027-01-01
  - id: s6
    title: "Keep Your Org in Tip-Top Shape with Deployment Best Practices"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2018/09/keep-your-org-in-tip-top-shape-with-deployment-best-practices
    type: official-blog
    accessed: 2027-01-01
created: 2027-01-01
---

# Deployment Freeze Windows

A **deployment freeze window** is a stretch of time, agreed in advance, when a team ships nothing to its Salesforce production org, or only fixes that pass an emergency approval. On Salesforce two kinds of calendar drive these windows. The first is the platform's own: major upgrades, weekend maintenance and weekly patches. The second is the business's: quarter-end, peak seasons, holidays and big events. Salesforce's own guidance points at both. The Metadata API guide advises against running deployments during a service upgrade.[^s1] The Salesforce Developers blog advises against releasing near holidays or other major events, and against high-impact changes during critical hours.[^s6]

## The platform calendar

Salesforce performs major service upgrades three times a year.[^s1] These are the Spring, Summer and Winter releases, and they reach orgs on a rolling basis, so each org's date depends on its instance. The Trust and maintenance calendars on status.salesforce.com show that date for a given org.[^s3] The Preferred Maintenance Schedule lists the production release windows. For North America instances, the window runs Friday 8:00 p.m. to Saturday 2:00 a.m. Pacific time, in January or February, May or June, and September or October. The schedule is for planning only and can change at Salesforce's discretion.[^s2] During a release window, a first-party instance can be unavailable for up to five minutes. Major release upgrades on Hyperforce need no service downtime.[^s2]

Other platform events also matter for planning:

- **System maintenance**, when needed, falls on the first and third weekends of the month, and customers often have read-only access during it.[^s2]
- **Patch releases** ship weekly, usually Tuesday to Thursday, during off-peak hours and without downtime.[^s2]
- **Sandbox preview** upgrades preview sandboxes about three weeks before the production upgrade.[^s3]

Salesforce asks customers to plan their own activity outside the preferred maintenance windows for their instances. It also warns that maintenance is sometimes scheduled outside those windows.[^s2] So a freeze calendar is usually rebuilt each release, from the Trust dates for the org's actual instance.

## Why deployments and upgrades don't mix

The Metadata API guide explains what happens when a deployment runs into an upgrade. A file-based deployment can take longer than expected. After service returns, component deployment and validation restart from the beginning, while only the Apex tests that didn't run before the downtime are run.[^s1] This affects file-based deploys and retrieves, change sets, some package installs and upgrades, second-generation managed package creation, and deploys run from the Salesforce CLI or the VS Code extensions. CRUD-based metadata calls aren't affected.[^s1] For a large release with a long test run, that restart can use up the planned cutover slot.

The weeks around sandbox preview add a second risk. For a short time, preview sandboxes run the next release while production still runs the current one. Salesforce strongly recommends against deploying changes from a preview environment to a non-preview one.[^s3] Many teams either freeze promotions from preview sandboxes or keep one sandbox on the current release for release candidates.

## Business moratoriums

Some freezes come from the business, not the platform. Salesforce's release-management module for Agentforce IT Service describes an IT Service Calendar that helps release managers avoid conflicts with maintenance windows or business moratoriums.[^s4] A release record carries planned start and end dates that set the release window. In the module's example, a release manager sees that her dates overlap a business-wide moratorium and moves the release.[^s5] Outside that product, the same idea appears as general advice: release on a consistent schedule, deploy when most users are off the system, and avoid peak times.[^s6]

## Gotchas

- A moratorium blocks scheduled releases for its whole span, so a release that overlaps one has to move.[^s5] Teams therefore plan a separate, approved path for urgent fixes rather than editing production directly.[^s5]
- Release dates depend on the instance, so one date for every org can be wrong for orgs on other instances, and Salesforce can move maintenance.[^s2][^s3]
- Freezing deployments doesn't pause Salesforce's changes. Release Updates should still be reviewed before their production activation dates.[^s3]

## Connections

A freeze window sits **broader** under `kt:release-management`, which owns the release calendar.[^s5] It **depends on** `kt:salesforce-seasonal-releases` for the major upgrade dates and on `kt:trust-and-status-site` for each instance's maintenance and release windows.[^s1][^s2] It is **related** to `kt:sandbox-preview`, whose split-version period drives many pre-release freezes,[^s3] and to `kt:patch-releases`, which ship weekly without downtime and so rarely need one.[^s2] It is **related** to the `kt:change-control-board` and the `kt:cutover-plan`, which schedule releases around such windows, and to `kt:hotfix-process`, the usual exception path for urgent fixes; that approved path **contrasts with** `kt:changes-made-directly-in-production`.[^s5][^s6] In Agentforce IT Service, freezes can be **configured via** the IT Service Calendar as moratoriums.[^s4][^s5]

## Sources
[^s1]: Salesforce Developers, "Slow Deployments (Metadata API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_deployment_service_upgrade.htm (accessed 2027-01-01)
[^s2]: Salesforce Help, "Preferred Salesforce Maintenance Schedule". https://help.salesforce.com/HTViewSolution?id=000176208 (accessed 2027-01-01)
[^s3]: Salesforce Admins, "What Admins Need to Know About Salesforce Releases". https://admin.salesforce.com/blog/2021/salesforce-release-overview (accessed 2027-01-01)
[^s4]: Trailhead, "Get to Know Release Management". https://trailhead.salesforce.com/content/learn/modules/release-management-in-agentforce-it-service/get-to-know-release-management (accessed 2027-01-01)
[^s5]: Trailhead, "Explore the Release Process". https://trailhead.salesforce.com/fr/content/learn/modules/release-management-in-agentforce-it-service/explore-the-release-process (accessed 2027-01-01)
[^s6]: Salesforce Developers Blog, "Keep Your Org in Tip-Top Shape with Deployment Best Practices". https://developer.salesforce.com/blogs/2018/09/keep-your-org-in-tip-top-shape-with-deployment-best-practices (accessed 2027-01-01)
