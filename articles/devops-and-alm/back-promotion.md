---
id: kt:back-promotion
type: Pattern
title: Back Promotion
aliases: [back-promotion, back promote, back-promoting changes, downstream sync of lower environments, back propagation]
domain: devops-and-alm
summary: >-
  The practice of moving changes that have already reached production or a higher pipeline stage back down into
  lower branches and sandboxes, so that development and test environments stay in step with production and the
  next release doesn't overwrite a fix or collide with work that has already shipped.
release: "Winter '27"
status: concept
broader: [kt:release-management]
related: [kt:hotfix-process, kt:branching-strategy, kt:metadata-merge-conflicts, kt:long-lived-feature-branches, kt:org-drift-detection, kt:devops-center]
relations:
  - {predicate: contrastsWith, object: kt:sandbox-refresh}
  - {predicate: dependsOn, object: kt:continuous-integration-for-salesforce}
sources:
  - id: s1
    title: "Salesforce DevOps with Copado: Support Collaboration with Continuous Integration"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-devops-with-copado/support-collaboration-with-continuous-integration
    type: official-learning
    accessed: 2026-12-30
  - id: s2
    title: "How Promotions Work (DevOps Center Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.devops_center_dev.meta/devops_center_dev/devops_center_dev_promotions.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Unbundled Promotions: A Deeper Look (DevOps Center Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.devops_center_dev.meta/devops_center_dev/devops_center_dev_promotions_unbundled.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "What is back promotion in Salesforce, and why your DevOps platform needs to do it well"
    publisher: Gearset
    url: https://gearset.com/blog/salesforce-back-promotion/
    type: partner
    accessed: 2026-12-30
  - id: s5
    title: "How to Sync Salesforce Environments with Back Promotions"
    publisher: Copado
    url: https://www.copado.com/resources/blog/how-to-sync-salesforce-environments-with-back-promotions
    type: partner
    accessed: 2026-12-30
created: 2026-12-30
---

# Back Promotion

Back promotion is the reverse direction of a release pipeline. Normal promotion moves work up, from developer sandboxes through integration and UAT to production; back promotion carries changes that already sit in production or a higher stage down again, into the lower sandboxes and branches.[^s4] Trailhead's Copado module describes it as automatically migrating work between developer sandboxes: once a user story lands in the integration sandbox, it can be back-promoted to the other developer sandboxes on a schedule or by hand.[^s1] The aim is that every environment keeps working against the same baseline as production.[^s5]

## Why it matters

A forward-only pipeline leaves lower environments behind. Metadata then drifts between sandboxes, production and the source of truth, and the usual causes are production hotfixes, long-running parallel projects and admins changing configuration directly in an org.[^s4] The classic failure is a hotfix that is never moved down: the next routine release ships the old version from a stale sandbox or branch and silently undoes the fix.[^s4] Trailhead makes the same point for emergency production changes, which should be logged as a user story so that back-promoting it keeps every environment in sync.[^s1]

Drift also shows up as friction in daily work. Copado lists warning signs such as changes that go missing after a promotion, unexpected merge conflicts, and "phantom" changes appearing at commit time.[^s5] A branch that has fallen far behind `main` collides with work that has already shipped, and Git flags conflicts on files the developer never meant to touch.[^s4]

## How it works

In a Git-based pipeline, each promotion merges a feature branch into the next stage's branch and deploys the result. DevOps Center, for example, creates a promote record per work item, merges each work item's branch into the target stage's branch, and runs one metadata deployment for the whole promotion; after a successful merge it rebases the feature branch.[^s3] Pipelines can promote work items individually (unbundled) or combine them into versioned change bundles that move as one unit.[^s2] DevOps Center also warns that an environment is out of sync when a merge is made outside the tool, for example directly in GitHub.[^s3]

Back promotion closes the loop. After a change reaches `main` or production, the team merges it into every long-lived branch below and deploys it to the matching sandboxes.[^s4] Tools approach this differently: Gearset's pipelines list promotions to `main` as updates waiting to be back-promoted and open pull requests to integration and UAT, while Gearset describes Copado as back-promoting one user story at a time, manually or through scheduled automation.[^s4] Copado presents back promotion as a more flexible way to sync selected changes than resetting whole environments.[^s5]

## Limits and gotchas

- **Refresh is not a substitute.** Gearset argues that refreshing sandboxes can't stand in for back promotion, partly because each sandbox type can only be refreshed after a minimum interval, so refreshes can't keep pace with frequent releases.[^s4]
- **Selective, not wholesale.** Back promotion is valued because it syncs specific changes into chosen environments rather than resetting them, which also means someone must decide which changes go where.[^s5]
- **Conflicts still need people.** Merging shipped work into a branch with unfinished changes can conflict; tools can capture sandbox work first and flag remaining conflicts, but a developer resolves them.[^s4]
- **Unmanaged changes escape it.** Changes made directly in an org, or merged outside the pipeline tool, are not tracked as promotions, so they must be captured in source control before they can be back-promoted.[^s3][^s4]

## When to use it (and when not)

Use back promotion whenever more than one environment is under active development and production can change outside the normal flow, above all after every hotfix.[^s1][^s4] Teams that integrate early and often need less of it, because long gaps between merges make each integration harder.[^s1] It complements, rather than replaces, periodic sandbox refreshes.[^s4]

## Connections

Back promotion sits **under** release management as the downstream half of each release.[^s4] It is the final step of the **hotfix process**, and it matters most under a **branching strategy** with several long-lived branches; **long-lived feature branches** are where neglecting it hurts most.[^s4] It reduces **metadata merge conflicts** and the drift that **org drift detection** looks for.[^s5] It **contrasts with** a **sandbox refresh**, which resets an environment instead of syncing selected changes.[^s4] It **depends on** **continuous integration**, since frequent merging keeps the gap small.[^s1] In **DevOps Center**, promotions move work items up the pipeline and out-of-band merges are flagged as out of sync.[^s3]

## Sources

[^s1]: Trailhead, "Salesforce DevOps with Copado: Support Collaboration with Continuous Integration". https://trailhead.salesforce.com/content/learn/modules/salesforce-devops-with-copado/support-collaboration-with-continuous-integration (accessed 2026-12-30)
[^s2]: Salesforce Developers, "How Promotions Work" (DevOps Center Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.devops_center_dev.meta/devops_center_dev/devops_center_dev_promotions.htm (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Unbundled Promotions: A Deeper Look" (DevOps Center Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.devops_center_dev.meta/devops_center_dev/devops_center_dev_promotions_unbundled.htm (accessed 2026-12-30)
[^s4]: Gearset, "What is back promotion in Salesforce, and why your DevOps platform needs to do it well" (2026-11-04). https://gearset.com/blog/salesforce-back-promotion/ (accessed 2026-12-30)
[^s5]: Copado, "How to Sync Salesforce Environments with Back Promotions" (2024-07-01). https://www.copado.com/resources/blog/how-to-sync-salesforce-environments-with-back-promotions (accessed 2026-12-30)
