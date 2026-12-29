---
id: kt:long-lived-feature-branches
type: AntiPattern
title: Long-Lived Feature Branches
aliases: [long-running feature branches, long-lived branches, stale feature branches, late integration branches]
domain: devops-and-alm
summary: >-
  The anti-pattern of keeping Git feature branches open for weeks or months before merging them back, so work
  integrates late. On Salesforce, where metadata is XML and shared files such as profiles collect unrelated edits,
  it multiplies merge conflicts, hides integration problems until release time and lets branches drift from the
  orgs they deploy to. Short-lived, single-purpose branches merged at least daily are the usual remedy.
release: "Winter '27"
status: current
broader: [kt:branching-strategy, kt:application-lifecycle-management]
related: [kt:continuous-integration-for-salesforce, kt:version-control-for-salesforce, kt:feature-flags, kt:dora-metrics, kt:org-drift-detection]
relations:
  - {predicate: causes, object: kt:deployment-failures}
  - {predicate: contrastsWith, object: kt:trunk-based-development}
  - {predicate: contrastsWith, object: kt:devops-center}
sources:
  - id: s1
    title: "Collaborative Teamwork with GitHub Branching (Work with Teams in GitHub, Git and GitHub Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/work-with-teams-in-git-hub
    type: official-learning
    accessed: 2026-12-29
  - id: s2
    title: "DevOps Center for Hybrid Teams"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/09/devops-center-for-hybrid-teams
    type: official-blog
    accessed: 2026-12-29
  - id: s3
    title: "Capabilities: Trunk-based development"
    publisher: DORA
    url: https://dora.dev/capabilities/trunk-based-development/
    type: academic
    accessed: 2026-12-29
  - id: s4
    title: "[DL.SCM.2] Keep feature branches short-lived (AWS Well-Architected DevOps Guidance)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/wellarchitected/latest/devops-guidance/dl.scm.2-keep-feature-branches-short-lived.html
    type: partner
    accessed: 2026-12-29
  - id: s5
    title: "How to avoid and resolve merge conflicts in your Salesforce CI/CD pipeline"
    publisher: Gearset
    url: https://gearset.com/blog/how-to-resolve-salesforce-merge-conflicts/
    type: partner
    accessed: 2026-12-29
created: 2026-12-29
---

# Long-Lived Feature Branches

**Long-lived feature branches** are Git branches that a developer or team keeps open for weeks or months, building a feature in isolation and merging it back only when it is "done". The result is late integration: everyone else's changes keep landing on the shared branch while the feature branch drifts further away. DORA contrasts this style, where feature branches typically last days or weeks, with trunk-based development, where work is split into small batches and merged into trunk at least once a day.[^s3]

## Why it hurts more on Salesforce

Every branch eventually has to be merged and then deployed into an org, so a stale branch is both a code problem and an environment problem.[^s2] Salesforce metadata makes the merge itself harder than in ordinary code:

- Metadata is XML, which Git diffs poorly, and the Metadata API can return elements in a different order, producing conflicts with no real change.[^s5]
- Large single files such as profiles gather unrelated permission edits on neighbouring lines, so two features that never touch the same logic still collide.[^s5]
- Renamed and deleted components show up as path conflicts, which pile up the longer a branch stays apart from the shared line.[^s5]
- Declarative changes made outside source control make conflicts harder to manage; a shared repository surfaces them earlier.[^s2]

Trailhead's Git module names the root cause plainly: most problems with long-running branches come from developers not working on the latest version of each branch, which leads to needless conflicts and stale code.[^s1]

## Symptoms

The pattern shows up as large, risky pull requests at the end of a project, "merge week" before each release, and conflicts nobody can resolve without the original author. Integration problems surface at release time instead of the day they were introduced, and the code base stops being releasable on demand.[^s4] When a branch is finally merged, its metadata may also no longer match what is in the target sandbox, so the deployment fails or overwrites newer work.[^s5]

## What to do instead

- **Keep branches short and single-purpose.** Trailhead advises branches created for one function and deleted once merged.[^s1]
- **Merge at least daily.** AWS guidance recommends trunk-based development with short-lived feature branches merged into the main releasable branch at least once a day.[^s4]
- **Limit active branches.** DORA research on 2016–2017 data linked three or fewer active branches, daily merges and no code freezes to higher delivery performance.[^s3]
- **Make review fast.** DORA lists heavyweight, asynchronous code review as a pitfall, because waiting raises the chance of conflicts.[^s3]
- **Prune old branches.** Delete merged branches and enforce a retention period for branches that outlive it.[^s4]
- **Back-promote production fixes.** Push hotfixes down to lower environments so long projects stay in sync with the pipeline.[^s5]

DORA's recommended practices for getting there are working in small batches, comprehensive automated tests and builds that finish within a few minutes, so a daily merge is cheap and safe.[^s3] Smaller teams can commit straight to trunk, while larger ones use pull requests on branches that each preferably hold one contributor's work.[^s4]

## How DevOps Center fits

DevOps Center (Lifecycle Center) builds the short-lived pattern in: each work item gets its own feature branch, named after the work item ID, and promotion merges it into the first stage branch and deploys it.[^s2] Keeping work items small keeps those branches short. The pipeline's stage branches are long-lived by design, but they are integration targets, not places where features are built.[^s2]

## Connections

The anti-pattern is a failure mode of a **branching strategy** and of **application lifecycle management** generally.[^s1][^s4] It undermines **continuous integration**, which assumes frequent merges, and worsens the lead-time and change-failure measures tracked as **DORA metrics**.[^s3] It causes **deployment failures** when stale metadata meets a changed org, and widens the gaps that **org drift detection** looks for.[^s5] **Trunk-based development** is its direct opposite, and **DevOps Center** contrasts with it through one short branch per work item.[^s3][^s2] It is related to **version control for Salesforce**, the repository practice in which branch lifetime is decided.[^s1][^s4]

## Sources
[^s1]: Trailhead, "Collaborative Teamwork with GitHub Branching (Work with Teams in GitHub, Git and GitHub Basics)". https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/work-with-teams-in-git-hub (accessed 2026-12-29)
[^s2]: Salesforce Developers Blog, "DevOps Center for Hybrid Teams" (2024-09-05). https://developer.salesforce.com/blogs/2024/09/devops-center-for-hybrid-teams (accessed 2026-12-29)
[^s3]: DORA, "Capabilities: Trunk-based development". https://dora.dev/capabilities/trunk-based-development/ (accessed 2026-12-29)
[^s4]: Amazon Web Services, "[DL.SCM.2] Keep feature branches short-lived (AWS Well-Architected DevOps Guidance)". https://docs.aws.amazon.com/wellarchitected/latest/devops-guidance/dl.scm.2-keep-feature-branches-short-lived.html (accessed 2026-12-29)
[^s5]: Gearset, "How to avoid and resolve merge conflicts in your Salesforce CI/CD pipeline" (2024-06-28). https://gearset.com/blog/how-to-resolve-salesforce-merge-conflicts/ (accessed 2026-12-29)
