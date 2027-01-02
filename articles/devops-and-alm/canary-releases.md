---
id: kt:canary-releases
type: Pattern
title: Canary Releases
aliases: [canary release, canary deployment, canarying, staged rollout]
domain: devops-and-alm
summary: >-
  A release pattern that rolls a new version out to a small subset of users or instances first, compares its health
  with the rest of production, and widens the rollout only if it behaves; on the Salesforce platform it shows up as
  staggered managed-package push upgrades, per-subscriber feature enablement, and Salesforce's own staged Hyperforce
  releases.
release: "Winter '27"
status: concept
broader: [kt:release-management]
related: [kt:push-upgrades, kt:feature-flags, kt:feature-management-app, kt:rollback-plan, kt:post-deployment-smoke-testing]
relations:
  - {predicate: alternativeTo, object: kt:blue-green-deployments}
  - {predicate: integratesWith, object: kt:hyperforce}
sources:
  - id: s1
    title: "Canary Release"
    publisher: martinfowler.com (Danilo Sato)
    url: https://www.martinfowler.com/bliki/CanaryRelease.html
    type: community
    accessed: 2027-01-02
  - id: s2
    title: "Chapter 16 - Canarying Releases (The Site Reliability Workbook)"
    publisher: Google SRE / O'Reilly
    url: https://sre.google/workbook/canarying-releases/
    type: textbook
    accessed: 2027-01-02
  - id: s3
    title: "Automated Software Releases at Scale: Orchestrating 250,000 Weekly Code Changes Across Hyperforce"
    publisher: Salesforce Engineering Blog
    url: https://engineering.salesforce.com/automated-software-releases-at-scale-orchestrating-250000-weekly-code-changes-across-hyperforce/
    type: official-blog
    accessed: 2027-01-02
  - id: s4
    title: "Push Upgrade Best Practices"
    publisher: Salesforce Developers (Second-Generation Managed Packaging Developer Guide)
    url: https://developer.salesforce.com/docs/platform/pkg2-dev/guide/push-upgrade-best-practices.html
    type: official-docs
    accessed: 2027-01-02
  - id: s5
    title: "Best Practices for Feature Management"
    publisher: Salesforce Developers (First-Generation Managed Packaging Developer Guide)
    url: https://developer.salesforce.com/docs/platform/pkg1-dev/guide/fma-best-practices.html
    type: official-docs
    accessed: 2027-01-02
created: 2027-01-02
---

# Canary Releases

A canary release lowers the risk of shipping a new version by rolling it out slowly to a small subset of users before everyone gets it.[^s1] The new version is first deployed to infrastructure that receives no traffic, then a few selected users are routed to it; if it behaves, more users follow until the old version can be retired.[^s1] The name comes from the canaries miners once carried underground as an early warning.[^s1] Google's SRE Workbook describes canarying as a partial, time-limited deployment plus its evaluation: the changed slice is the canary, and the rest of production serves as the control group it is measured against.[^s2]

## How it works

- **Pick the canary population.** A random sample is the simplest choice; internal users or employees, or users chosen by profile or region, are common alternatives.[^s1]
- **Keep it small.** The canary is usually a much smaller slice of production than the control; Google's worked example uses 5% and notes that a large population is not needed to catch critical failures.[^s2]
- **Compare, don't just watch.** Canarying is in effect an A/B comparison of canary against control, so metrics must be split by population.[^s2]
- **Choose a few user-facing metrics.** Google advises a small set, such as HTTP error rates and latency, and warns that noisy signals like CPU make poor canary metrics.[^s2]
- **Match duration to release pace.** A team that releases daily cannot let a canary run for a week, and Google advises one canary at a time.[^s2]
- **Roll back by rerouting.** If the canary misbehaves, users are simply routed back to the old version.[^s1]

## How it applies on the Salesforce platform

**Salesforce's own releases.** Salesforce Engineering's Managed Releases platform supports layered strategies, including canary and staggered groups, for the more than 250,000 code changes made each week across Hyperforce.[^s3] Lower-risk instances receive changes first, ordered by a risk-scoring system, and a "follow the moon" approach releases in one region off-peak and watches it at peak before expanding.[^s3] Validation gates check that services stay healthy before a change is rolled out broadly.[^s3] This is one reason customer orgs do not all see a platform change at the same moment.

**ISV push upgrades.** For managed-package partners, the documented push-upgrade guidance is a canary plan in all but name. Salesforce tells ISVs not to push to every customer at once, to push to their own test orgs first, then to customers' sandboxes with a week or more for testing, and then to small batches of production orgs, such as 50 or 100 at a time for the first few pushes.[^s4] The same page recommends customers' off-peak hours and avoiding month-, quarter- and year-end periods and Salesforce maintenance windows.[^s4] There is no cap on how many orgs one push can target, so batch size is a discipline the partner imposes.[^s4]

**Per-subscriber enablement.** The Feature Management App's LMO-to-subscriber feature parameters let a partner turn features on for individual subscriber orgs, which supports releasing code widely but exposing a feature to a chosen few first.[^s5] Salesforce advises trying the setup in a test package and test License Management Org before production, and treating those parameters as read-only in the subscriber org so values do not drift.[^s5]

**Customer orgs.** A single production org cannot route part of its traffic to a different metadata version, so internal teams approximate a canary with feature flags that expose new behaviour to a pilot group first, the same "release to internal users first" idea Fowler describes.[^s1]

## Limits and gotchas

- **Two versions run side by side.** Database changes need care; Fowler recommends parallel change so the schema supports both versions during the rollout.[^s1]
- **Installed software is harder to control.** When the upgrade runs on customer-controlled systems, the publisher has less say over when it lands.[^s1] That is why push-upgrade timing matters.[^s4]
- **Breaking changes still break.** Staggering limits blast radius but does not excuse changes, such as new validation rules, that break subscriber integrations.[^s4]
- **Canary is not A/B testing.** It can be used to run experiments, but Fowler advises keeping the two concerns separate.[^s1]

## When to use it (and when not)

Use a canary when a change should meet real traffic at low exposure before full rollout, especially for ISV upgrades across many subscriber orgs.[^s4] Use a **blue-green deployment** instead when the goal is an instant, all-at-once cutover with a fast switch back, as with Heroku preboot; Google's workbook treats blue/green as a related but distinct technique.[^s2]

## Connections

Canary releases are a technique within **release management** (`broader`) and an **alternative to blue-green deployments**.[^s2] They **integrate with Hyperforce**, where Salesforce stages its own releases.[^s3] For ISVs the pattern is carried out through staggered **push upgrades**[^s4] and per-subscriber switches in the **Feature Management App**;[^s5] customer teams use **feature flags** to expose a change to a pilot group.[^s1] A **rollback plan** defines the reroute if the canary fails,[^s1] and **post-deployment smoke testing** supplies early health signals.[^s2]

## Sources
[^s1]: Danilo Sato, "Canary Release", martinfowler.com bliki, 25 June 2014. https://www.martinfowler.com/bliki/CanaryRelease.html (accessed 2027-01-02)
[^s2]: Alec Warner and Štěpán Davidovič, "Chapter 16 - Canarying Releases", The Site Reliability Workbook (O'Reilly, 2018), Google SRE. https://sre.google/workbook/canarying-releases/ (accessed 2027-01-02)
[^s3]: Jing Vergara, "Automated Software Releases at Scale: Orchestrating 250,000 Weekly Code Changes Across Hyperforce", Salesforce Engineering Blog, 12 May 2025. https://engineering.salesforce.com/automated-software-releases-at-scale-orchestrating-250000-weekly-code-changes-across-hyperforce/ (accessed 2027-01-02)
[^s4]: Salesforce Developers, "Push Upgrade Best Practices", Second-Generation Managed Packaging Developer Guide. https://developer.salesforce.com/docs/platform/pkg2-dev/guide/push-upgrade-best-practices.html (accessed 2027-01-02)
[^s5]: Salesforce Developers, "Best Practices for Feature Management", First-Generation Managed Packaging Developer Guide. https://developer.salesforce.com/docs/platform/pkg1-dev/guide/fma-best-practices.html (accessed 2027-01-02)
