---
id: kt:blue-green-deployments
type: Pattern
title: Blue-Green Deployments
aliases: [blue-green deployment, blue/green deployment, blue green release]
domain: devops-and-alm
summary: >-
  A release pattern that keeps two production environments, one live and one idle, deploys and tests the new version
  in the idle one, then switches traffic to it so rollback is a switch back; on the Salesforce platform it applies
  directly to Heroku apps (preboot, rolling deploys, pipeline promotion) and only by approximation to a core org.
release: "Winter '27"
status: concept
broader: [kt:release-management]
related: [kt:feature-flags, kt:rollback-plan, kt:post-deployment-smoke-testing, kt:cutover-plan]
relations:
  - {predicate: alternativeTo, object: kt:canary-releases}
  - {predicate: integratesWith, object: kt:heroku}
sources:
  - id: s1
    title: "Blue Green Deployment"
    publisher: martinfowler.com (Martin Fowler)
    url: https://www.martinfowler.com/bliki/BlueGreenDeployment.html
    type: community
    accessed: 2027-01-02
  - id: s2
    title: "Preboot"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/preboot
    type: official-docs
    accessed: 2027-01-02
  - id: s3
    title: "Rolling Deploys"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/rolling-deploys
    type: official-docs
    accessed: 2027-01-02
  - id: s4
    title: "Pipelines"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/pipelines
    type: official-docs
    accessed: 2027-01-02
  - id: s5
    title: "Create a Heroku Pipeline and Run Review Apps (Heroku Flow for Lifecycle Management)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/heroku-flow/create-a-heroku-pipeline-and-run-review-apps
    type: official-learning
    accessed: 2027-01-02
  - id: s6
    title: "Why You Should Add Custom Permissions to Your #AwesomeAdmin Tool Belt"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2021/why-you-should-add-custom-permissions-to-your-awesomeadmin-tool-belt
    type: official-blog
    accessed: 2027-01-02
created: 2027-01-02
---

# Blue-Green Deployments

A blue-green deployment keeps two production environments that are as close to identical as possible. One ("blue") serves users while the new release is installed and tested in the other ("green"); a router then sends all traffic to green, and blue sits idle as the fallback.[^s1] The main payoff is a fast rollback: if the new release misbehaves, the router is switched back to the old environment instead of redeploying the previous version.[^s1] Martin Fowler, who popularised the term in 2010, credits the name to Daniel Terhorst-North and Jez Humble.[^s1]

## How it applies on the Salesforce platform

**Heroku apps.** Heroku gives a blue-green style cut-over for web dynos. With the preboot feature enabled, new web dynos start and begin receiving traffic before the old ones are stopped, so a deploy does not take the app offline.[^s2] About three minutes after the deploy completes (or two minutes after the app's boot timeout, which defaults to one minute), routing moves to the new dynos and the old ones shut down soon after.[^s2] Preboot is turned on per app with `heroku features:enable preboot -a <app>`, and toggling it does not restart the app.[^s2]

- Preboot changes only the `web` process type; worker dynos still restart the ordinary way.[^s2]
- It is offered only on the Common Runtime for apps on standard and performance dynos; apps in Private Spaces use rolling deploys instead.[^s2]
- Rolling deploys, which Heroku describes as the Private Spaces counterpart of preboot, replace at most 25% of the existing dynos at a time.[^s3]
- Zero downtime with rolling deploys needs the app already running on at least two dynos with headroom to serve load while a quarter of them are missing.[^s3]

**Promoting an identical build.** Heroku Pipelines add the "test the exact artifact you will ship" half of the pattern. Promoting from staging to production copies the already-built slug to the downstream app without rebuilding it for the target.[^s4] The Trailhead Heroku Flow module teaches the same flow: build once, verify in staging, then click to promote the pre-compiled build to production.[^s5] Pipelines move build artifacts only; config vars, add-ons and other environment dependencies have to be managed separately on each app, and stateful builds that bake config into the slug can break when promoted.[^s4]

**Core Salesforce orgs.** A production org cannot be duplicated and swapped behind a router, so metadata deployments are not blue-green in the strict sense. Teams approximate the "deploy dark, then switch" step by shipping new behaviour behind a custom permission: Apex checks it with `FeatureManagement.checkPermission`, and validation rules, flows and formulas read it through `$Permission`, so access can be granted through a permission set after the deployment lands.[^s6] Reverting then means removing the permission-set assignment rather than rolling back metadata.[^s6]

## Limits and gotchas

- **Two versions run at once.** During a preboot release the old and new code overlap for up to three minutes, so both versions must tolerate the same database and external services.[^s2]
- **Schema changes are the hard part.** Fowler advises splitting a schema change from the app change: first ship a database refactoring that works with both versions, then the new app, then remove the old support later.[^s1] Heroku's own advice for changes that need downtime is to disable preboot, deploy, then re-enable it.[^s2]
- **Rolling deploys assume compatible data.** Heroku requires databases to be forwards- and backwards-compatible, with no schema changes, for a zero-downtime rolling deploy.[^s3]
- **Config var releases lag.** During a preboot config-var release, old dynos keep the old values until they are replaced, and scaling or formation changes are blocked while the release runs.[^s2]
- **Pipelines do not mix generations.** A Fir-generation app cannot join a pipeline that already holds a Cedar-generation app, or the reverse.[^s4]

## When to use it (and when not)

Use blue-green on Heroku apps that front or extend an org, where an outage during deploy would be visible to customers and a quick revert matters more than the cost of running two sets of dynos for a few minutes.[^s2] Note that the router switch moves all incoming requests to the new environment at once;[^s1] when a change should reach only a small slice of users first, a canary release is the closer fit. In a core org, lean on feature flags and a written rollback plan instead, because the org itself has no idle twin to switch to.[^s6]

## Connections

Blue-green is a technique within **release management** (`broader`). It is an **alternative to canary releases**: blue-green switches every request in one step.[^s1] It **integrates with Heroku**, where preboot, rolling deploys and pipeline promotion supply the pieces of the pattern.[^s2][^s4] On core orgs its switch is approximated by **feature flags** built on custom permissions,[^s6] its fallback is documented in the **rollback plan** and **cutover plan**, and the pattern's test-then-switch step pairs with **post-deployment smoke testing** of the newly live environment.[^s1]

## Sources
[^s1]: Martin Fowler, "Blue Green Deployment", martinfowler.com bliki, 1 March 2010 (updated 2015). https://www.martinfowler.com/bliki/BlueGreenDeployment.html (accessed 2027-01-02)
[^s2]: Heroku Dev Center, "Preboot". https://devcenter.heroku.com/articles/preboot (accessed 2027-01-02)
[^s3]: Heroku Dev Center, "Rolling Deploys". https://devcenter.heroku.com/articles/rolling-deploys (accessed 2027-01-02)
[^s4]: Heroku Dev Center, "Pipelines". https://devcenter.heroku.com/articles/pipelines (accessed 2027-01-02)
[^s5]: Trailhead, "Create a Heroku Pipeline and Run Review Apps" (Heroku Flow for Lifecycle Management). https://trailhead.salesforce.com/content/learn/modules/heroku-flow/create-a-heroku-pipeline-and-run-review-apps (accessed 2027-01-02)
[^s6]: Jennifer W. Lee, "Why You Should Add Custom Permissions to Your #AwesomeAdmin Tool Belt", Salesforce Admins Blog, 12 October 2021. https://admin.salesforce.com/blog/2021/why-you-should-add-custom-permissions-to-your-awesomeadmin-tool-belt (accessed 2027-01-02)
