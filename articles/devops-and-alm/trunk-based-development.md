---
id: kt:trunk-based-development
type: Pattern
title: Trunk-Based Development
aliases: [trunk-based branching, trunk branching strategy, mainline development, TBD branching model]
domain: devops-and-alm
summary: >-
  A source-control branching pattern in which developers merge small batches into a single shared branch (trunk or
  main) at least daily, keeping few, hours-long branches and no code freezes. On Salesforce it pairs Git with scratch
  orgs or sandboxes, automated validation on every merge and a main branch kept ready to deploy or package.
release: "Winter '27"
status: concept
broader: [kt:branching-strategy, kt:application-lifecycle-management]
related: [kt:continuous-integration-for-salesforce, kt:version-control-for-salesforce, kt:scratch-orgs, kt:feature-flags, kt:dora-metrics]
relations:
  - {predicate: contrastsWith, object: kt:long-lived-feature-branches}
  - {predicate: mitigates, object: kt:long-lived-feature-branches}
  - {predicate: enables, object: kt:continuous-integration-for-salesforce}
  - {predicate: contrastsWith, object: kt:devops-center}
sources:
  - id: s1
    title: "Capabilities: Trunk-based development"
    publisher: DORA
    url: https://dora.dev/capabilities/trunk-based-development/
    type: academic
    accessed: 2026-12-29
  - id: s2
    title: "Advantages and disadvantages of the Trunk strategy (Choosing a Git branching approach)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/advantages-and-disadvantages-of-the-trunk-strategy.html
    type: partner
    accessed: 2026-12-29
  - id: s3
    title: "Branches in a Trunk strategy (Choosing a Git branching approach)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/branches-in-a-trunk-strategy.html
    type: partner
    accessed: 2026-12-29
  - id: s4
    title: "CumulusCI Flow (CumulusCI documentation)"
    publisher: Salesforce.org
    url: https://cumulusci.readthedocs.io/en/stable/cumulusci-flow.html
    type: official-docs
    accessed: 2026-12-29
  - id: s5
    title: "Collaborative Teamwork with GitHub Branching (Work with Teams in GitHub, Git and GitHub Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/work-with-teams-in-git-hub
    type: official-learning
    accessed: 2026-12-29
  - id: s6
    title: "DevOps Center for Hybrid Teams"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/09/devops-center-for-hybrid-teams
    type: official-blog
    accessed: 2026-12-29
created: 2026-12-29
---

# Trunk-Based Development

**Trunk-based development** is a branching pattern in which every developer integrates small batches of work into one shared branch, called trunk, main or mainline, at least once a day and often several times a day. Any branches that do exist are short: DORA says they typically live no more than a few hours.[^s1] The pattern is the opposite of long-running feature or release branches that integrate late, and DORA treats it as a required practice for continuous integration.[^s1]

## How it works

DORA's research-based guidance gives three working rules: keep three or fewer active branches, merge into trunk at least daily, and have no code freezes or separate integration phases.[^s1] Because everyone builds on the latest trunk, the safety net moves to automation: fast tests run on every commit, the team keeps the build green, and code review is fast and preferably synchronous so a pull request doesn't sit waiting for days.[^s1] When a team releases several times a day, it doesn't need release branches at all; otherwise fixes can be cherry-picked into a release.[^s1]

AWS's description of a trunk model uses only a protected `main` branch that always represents production code, plus short-lived feature branches merged back through a merge request. There is no dedicated hotfix branch; hotfixes travel through a feature branch like any other change.[^s3]

## Applying it on Salesforce

Trailhead's Git and GitHub module gives the platform-side version of the advice: branches should be short-lived, created for one purpose and deleted after merging, and complex branching workflows are often overcomplicated, so it recommends the simpler GitHub flow with one agreed main branch.[^s5]

CumulusCI Flow, Salesforce.org's documented workflow for package projects, is close to trunk-based development. Main is the only permanent branch, `feature/` branches merge into it after review and passing builds, and the goal is to keep main always ready to release. Every commit to main uploads a beta package version and runs Apex tests in a fresh scratch org, and main is auto-merged back into open feature branches so they are re-tested against the latest trunk.[^s4] The same page also shows the pattern's limit for managed packages: because release managers check releases by hand, it says true continuous delivery isn't an option, and it allows long-lived release branches for large releases a few times a year.[^s4]

DevOps Center works differently. Each work item gets its own feature branch named after the item, created when work starts, and each pipeline stage is tied to its own branch in the repository; a pull request moves the work item from its feature branch into the first stage's branch, and changes are promoted stage by stage from there.[^s6] Pro-code developers can still work from the CLI and IDEs against the same repository.[^s6]

## Trade-offs and gotchas

- **Best fit.** AWS rates the trunk strategy best for smaller, mature teams with good communication and rolling releases, and a poor fit for large, fragmented teams or big scheduled releases.[^s2]
- **Benefits.** Faster feedback, fewer merge conflicts, easier code reviews, simpler branching and direct support for CI/CD are the advantages AWS lists.[^s2]
- **Costs.** Limited isolation for unfinished work, more pressure on automated testing, less control over what ships and a need for a strong team culture are the drawbacks AWS lists.[^s2]
- **Pitfalls DORA names.** Heavyweight or asynchronous code review and committing without running automated tests first are the common ways teams fail at it.[^s1]
- **Measure it.** DORA suggests tracking active branch count, code freeze periods, merge frequency and review approval time.[^s1]

## Connections

Trunk-based development is one choice within a **branching strategy** and a practice of **application lifecycle management**.[^s1][^s5] It is the remedy for **long-lived feature branches**, the anti-pattern of integrating late, and it enables **continuous integration for Salesforce** by making daily, automatically tested merges the norm.[^s1][^s4] It relies on **version control for Salesforce** and on disposable **scratch orgs** for clean test runs, as CumulusCI Flow shows.[^s4] It contrasts with **DevOps Center**'s branch-per-stage pipeline.[^s6] DORA, the research program behind **DORA metrics**, publishes it as one of its capabilities with its own measures (branch count, freezes, merge frequency, review time).[^s1] Daily merges of unfinished work are also why it sits next to **feature flags** in this graph: both concern shipping code that isn't yet switched on.

## Sources

[^s1]: DORA, "Capabilities: Trunk-based development". https://dora.dev/capabilities/trunk-based-development/ (accessed 2026-12-29)
[^s2]: Amazon Web Services, "Advantages and disadvantages of the Trunk strategy". https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/advantages-and-disadvantages-of-the-trunk-strategy.html (accessed 2026-12-29)
[^s3]: Amazon Web Services, "Branches in a Trunk strategy". https://docs.aws.amazon.com/prescriptive-guidance/latest/choosing-git-branch-approach/branches-in-a-trunk-strategy.html (accessed 2026-12-29)
[^s4]: Salesforce.org, "CumulusCI Flow". https://cumulusci.readthedocs.io/en/stable/cumulusci-flow.html (accessed 2026-12-29)
[^s5]: Trailhead, "Collaborative Teamwork with GitHub Branching". https://trailhead.salesforce.com/content/learn/modules/git-and-git-hub-basics/work-with-teams-in-git-hub (accessed 2026-12-29)
[^s6]: Salesforce Developers Blog, "DevOps Center for Hybrid Teams". https://developer.salesforce.com/blogs/2024/09/devops-center-for-hybrid-teams (accessed 2026-12-29)
