---
id: kt:developer-edition
type: Product
title: Developer Edition
aliases: [Salesforce Developer Edition, Developer Edition org, DE org, dev org, free developer org]
domain: devops-and-alm
summary: >-
  Salesforce's free, standalone org that anyone can sign up for to learn, build and test on the platform; it does not
  expire while it is used, ships with Agentforce and Data 360, can host a Dev Hub with small allocations, but holds no
  production metadata or data and has tight storage limits.
release: "Winter '27"
exam_checked: 2026-12-28
status: current
broader: [kt:environment-strategy]
related: [kt:trailhead, kt:agentforce-vibes-ide, kt:salesforce-hosted-mcp-servers, kt:partner-business-org]
relations:
  - {predicate: alternativeTo, object: kt:sandbox-types}
  - {predicate: alternativeTo, object: kt:scratch-orgs}
  - {predicate: enables, object: kt:dev-hub}
  - {predicate: governedBy, object: kt:scratch-org-allocations}
  - {predicate: hasPart, object: kt:agentforce}
  - {predicate: hasPart, object: kt:data-cloud}
sources:
  - id: s1
    title: "Explore Available Developer Environments (Get Started with Developer Environments for Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/environments-for-developers/explore-available-developer-environments
    type: official-learning
    accessed: 2026-12-07
  - id: s2
    title: "Introducing the New Salesforce Developer Edition, Now with Agentforce and Data Cloud"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/03/introducing-the-new-salesforce-developer-edition-now-with-agentforce-and-data-cloud.html
    type: official-blog
    accessed: 2026-12-07
  - id: s3
    title: "New in Salesforce Developer Edition: Agentforce Vibes IDE, Claude 4.5, MCP"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/04/new-developer-edition-agentforce-vibes-claude-mcp
    type: official-blog
    accessed: 2026-12-07
  - id: s4
    title: "Select and Enable a Dev Hub Org (Salesforce DX Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-setup-enable-devhub.html
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Step One: Sign up for Salesforce Developer Edition (Connect REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/connect-rest-api/guide/quickstart_dev_org
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# Developer Edition

**Developer Edition** (often shortened to a *DE org* or *dev org*) is Salesforce's free org for learning, building and testing on the platform. Anyone can sign up and create one, and apart from small restrictions such as data maximums, Trailhead describes it as a full version of the Salesforce CRM.[^s1] Unlike a sandbox, it is not copied from a production org: it starts empty, with no production metadata and no production data, which makes it a standalone place to try features before buying them or to build proofs of concept.[^s1] Salesforce's API guides use it as the default environment for working through their examples.[^s5]

## How it works

Signing up happens at developer.salesforce.com/signup: fill in the form, activate the account from the emailed link, and log in.[^s1][^s5] Trailhead's module also points to a Developer Dashboard where you can create further orgs by choosing a name, type and edition.[^s1] There is no fixed lifetime: Trailhead says there is no time limit on Developer orgs, and Salesforce's announcement posts say the environment does not expire as long as you keep using it and log in regularly.[^s1][^s2][^s3] Features available in an org can depend on when it was created, so Trailhead suggests spinning up a new one if yours is old.[^s1]

In March 2025 Salesforce relaunched Developer Edition with **Agentforce** and **Data Cloud** (now Data 360) included, so developers can build AI agents, ground them in harmonized data and build simple segments on sample data without a paid org.[^s2][^s3] At TDX in April 2026 Salesforce added the **Agentforce Vibes IDE**, Agentforce Vibes with Claude Sonnet 4.5 as the default model, and **Salesforce Hosted MCP Servers** to every Developer Edition at no cost, rolling out gradually to existing orgs.[^s3]

A Developer Edition org can also act as a **Dev Hub**, the org that creates and owns scratch orgs and second-generation package versions. Dev Hub is available in Developer, Enterprise, Performance and Unlimited Editions, is switched on in Setup by a System Administrator, and cannot be disabled once enabled.[^s4]

## Limits and gotchas

- **Storage.** Trailhead's environment comparison lists a 250 MB data limit for Developer Edition orgs, against 200 MB for Developer sandboxes and scratch orgs; the older Connect REST API quickstart still gives a 5 MB data storage maximum, so check the org's own storage page.[^s1][^s5]
- **Inactivity.** The org lives only while it is used; the Dev Hub guide warns that Developer Edition orgs can expire due to inactivity.[^s2][^s4]
- **Dev Hub allocations.** With a Developer Edition or trial org as Dev Hub you can create up to six scratch orgs and package versions per day, with at most three scratch orgs active.[^s4]
- **Package ownership.** Package versions belong to their Dev Hub, so if a Developer Edition Dev Hub expires you lose access to them; Salesforce recommends an active production org for unlocked packages and the Partner Business Org for ISV and OEM partners.[^s4]
- **No sandboxes.** Sandboxes can only be created from production, so neither a Developer org nor a Trailhead Playground can create one.[^s1]
- **AI allowances.** The April 2026 post set Agentforce Vibes usage at 110 requests and 1.5 million tokens per month, refreshed monthly through May 31, 2026, then a single one-time allocation with no further refresh.[^s3]

## When to use it (and when not)

Use Developer Edition for self-paced learning, experiments, demos and proofs of concept that need no customer data, and for trying new features such as Agentforce before a purchase.[^s1][^s2] For work that must mirror production, use a **sandbox**, which copies production metadata and, for some types, data.[^s1] For source-driven team development, prefer **scratch orgs**: disposable, fully configurable orgs created with Salesforce CLI from a Dev Hub and kept for at most 30 days.[^s1] A **Trailhead Playground** is essentially a Developer org with packages installed plus Trailhead features such as badge syncing, and it stays usable as long as you launch it now and then.[^s1]

## Connections

Developer Edition sits within an org's **environment strategy** as the free, production-independent option, an **alternative to** both **sandbox types** and **scratch orgs**, which Trailhead compares side by side.[^s1] It **enables** a **Dev Hub**, and when used that way it is **governed by** small **scratch org allocations**; partners are pointed instead to the **Partner Business Org**.[^s4] It **includes** **Agentforce** and **Data Cloud**, and is **related** to the **Agentforce Vibes IDE** and **Salesforce Hosted MCP Servers** added in 2026.[^s2][^s3] It is also the base of the **Trailhead** Playground used for hands-on learning.[^s1]

## Sources

[^s1]: Trailhead, "Explore Available Developer Environments". https://trailhead.salesforce.com/content/learn/modules/environments-for-developers/explore-available-developer-environments (accessed 2026-12-07)
[^s2]: Salesforce Developers Blog, "Introducing the New Salesforce Developer Edition, Now with Agentforce and Data Cloud" (2025-03-05). https://developer.salesforce.com/blogs/2025/03/introducing-the-new-salesforce-developer-edition-now-with-agentforce-and-data-cloud.html (accessed 2026-12-07)
[^s3]: Salesforce Developers Blog, "New in Salesforce Developer Edition: Agentforce Vibes IDE, Claude 4.5, MCP" (2026-04-15). https://developer.salesforce.com/blogs/2026/04/new-developer-edition-agentforce-vibes-claude-mcp (accessed 2026-12-07)
[^s4]: Salesforce Developers, "Select and Enable a Dev Hub Org". https://developer.salesforce.com/docs/platform/sfdx-dev/guide/sfdx-setup-enable-devhub.html (accessed 2026-12-07)
[^s5]: Salesforce Developers, "Step One: Sign up for Salesforce Developer Edition". https://developer.salesforce.com/docs/platform/connect-rest-api/guide/quickstart_dev_org (accessed 2026-12-07)
