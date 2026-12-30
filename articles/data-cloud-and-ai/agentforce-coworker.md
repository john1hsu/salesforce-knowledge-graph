---
id: kt:agentforce-coworker
type: Product
title: Agentforce Coworker
aliases: [Coworker, Salesforce AI teammate]
domain: data-cloud-and-ai
summary: >-
  Salesforce's employee-facing AI teammate that answers questions from permissioned CRM, Slack and connected-source
  context and carries out work by updating records or routing requests to other Agentforce agents, available in
  Lightning, Slack, Microsoft Teams, and desktop and mobile apps.
release: "Winter '27"
status: current
broader: [kt:agentforce]
related: [kt:agentforce-employee-agents, kt:enterprise-knowledge, kt:agentforce-in-slack, kt:agentforce-sales-coach, kt:data-360-access-policies]
relations:
  - {predicate: dependsOn, object: kt:permission-set-licenses}
  - {predicate: dependsOn, object: kt:models-api}
  - {predicate: governedBy, object: kt:slack-api-rate-limits}
  - {predicate: integratesWith, object: kt:data-cloud}
  - {predicate: configuredVia, object: kt:digital-wallet}
sources:
  - id: s1
    title: "Agentforce Coworker Benefits and Use Cases"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-benefits-and-use-cases.html
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "Set Up Agentforce Coworker"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-setup-home.html
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Agentforce Coworker Limits and Guidelines"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-limits-and-guidelines.html
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Agentforce Coworker Billing Considerations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-billing-considerations.html
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "Meet Your Users' New AI Teammate: Introducing Agentforce Coworker"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2026/meet-your-users-new-ai-teammate-introducing-agentforce-coworker
    type: official-blog
    accessed: 2026-12-30
  - id: s6
    title: "Salesforce's Agentforce Coworker Usage Soars 21x in Three Months as Enterprises Delegate Real Work to AI"
    publisher: Salesforce Newsroom
    url: https://www.salesforce.com/news/stories/agentforce-coworker-surpasses-185k-users/
    type: news
    accessed: 2026-12-30
created: 2026-12-30
---

# Agentforce Coworker

Agentforce Coworker is Salesforce's AI teammate for employees. Users ask it everyday questions and get answers drawn from connected context they are already permitted to see, and it can go further by handing the work to an existing Agentforce agent or a specialized agent the admin configures.[^s5] Salesforce positions it as a way for employees to delegate business work while staying grounded in trusted Salesforce data.[^s6]

## How it works

In Lightning, Coworker appears as a search bar, including in the Sales console, where a user types a request in plain language.[^s1] It routes each request automatically to the right Agentforce agent; Salesforce's examples include the Sales Coach agent and a Tableau analytics agent.[^s1] It can also change data: before creating or updating a record it checks the user's permissions, works out which fields to modify and validates picklist values, then shows the proposed change for the user to review. Write actions are currently limited to Salesforce CRM records.[^s1]

The answer step is a search agent that calls the Agentforce Models API and makes several model calls to build a query plan for each question.[^s3] During the beta, answers came from Salesforce CRM data and authenticated Slack workspaces; Data 360 sources were optional, and Google Drive and SharePoint needed a pilot arranged through the account executive.[^s5] By November 2026 Salesforce described Google Workspace and Microsoft 365 connections, conversation history and Skills as available now.[^s6]

Security follows the existing model. Salesforce users get answers only from records and objects they can already see, and permissions for external sources are enforced in the source system itself.[^s5] Salesforce lists source-level permissions, automatic data classification and dynamic data masking among the controls.[^s1]

## Setup and licensing

An admin needs the Agentforce Coworker Admin permission set and the Agentforce Coworker Setup permission set license. The admin then turns the feature on from Setup, optionally adds search data, turns on the end-user experience after accepting its disclaimers, and assigns users. Each user needs the Agentforce Coworker User permission set and its matching license, and removing access means removing both.[^s5] The setup guide also covers companion-org setup on Data Cloud One and setup of the standalone desktop and mobile apps.[^s2] The admin blog lists Enterprise, Unlimited and Agentforce 1 Editions, plus Salesforce Foundations.[^s5]

Billing can be seat-based (Agentforce 1 Edition or Agentforce for Sales, Service and Industries licenses) or usage-based (Flex Credits, Einstein Requests or Data Services Credits), and both can exist in one org. Usage is tracked in Digital Wallet.[^s4] With seat-based licensing, admins must assign the user-based AI permission to each user, or that user's activity consumes credits. Guest, unauthenticated and portal users are always billed by usage.[^s4] Using Data 360 as a source consumes Data 360 credits for unstructured processing, intelligent processing and querying.[^s4] In November 2026 Salesforce announced a per-user SKU at a list price of $50 per user per month.[^s6]

## Limits and gotchas (Winter '27)

The developer guide states these hard limits, which can't be adjusted:[^s3]

- Google Drive: 5,000 files per shared drive, incremental ingestion every hour, and a file size cap of 100 MB for PDFs and 4 MB for other files.[^s3]
- SharePoint: 10–15 GB per site, 5,000 files per site per ingestion, and hourly incremental ingestion; files with security labels, empty Excel files and OneNote are unsupported.[^s3]
- Slack API: 180 queries per minute sustained per user, with bursts up to 1,000; limits are counted per user.[^s3]
- Search agent (AI answers): 100 requests per minute.[^s3]

The lifecycle moved quickly during 2026. The June admin blog described Coworker as in beta for eligible orgs.[^s5] In November Salesforce reported more than 185,000 users and said Microsoft Teams, the iOS app, the Mac and Windows desktop apps and a Flex Credits free trial would reach general availability in November 2026, with a daily digest and scheduled tasks expected in December.[^s6] Check the release notes before relying on any capability listed as upcoming.[^s6]

## When to use it (and when not)

Use Coworker when employees need one place to ask questions across CRM and collaboration data and to trigger work, such as reviving a stalled opportunity, investigating a recurring support issue, or logging a call after a meeting.[^s1] Build a dedicated employee agent when a task needs its own topics, actions and instructions; Coworker can then route to that agent instead of replacing it.[^s1][^s5] Because unassigned seat-based users fall back to credit consumption, plan the license assignment before rollout.[^s4]

## Connections

Coworker sits under `kt:agentforce` and works alongside `kt:agentforce-employee-agents` and `kt:agentforce-sales-coach`, which it routes requests to.[^s1][^s5] It **depends on** `kt:permission-set-licenses` for admin and user access[^s5] and on the `kt:models-api` for its search agent.[^s3] Its Slack searches are **governed by** `kt:slack-api-rate-limits`[^s3], and it **integrates with** `kt:data-cloud` (Data 360) as an optional search source, which `kt:data-360-access-policies` can restrict.[^s4][^s5] Consumption is tracked in `kt:digital-wallet`.[^s4] `kt:enterprise-knowledge` requires Coworker to be turned on, and `kt:agentforce-in-slack` covers the broader Slack surface.[^s5]

## Sources

[^s1]: Salesforce Developers, "Agentforce Coworker Benefits and Use Cases". https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-benefits-and-use-cases.html (accessed 2026-12-30)
[^s2]: Salesforce Developers, "Set Up Agentforce Coworker". https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-a-setup-home.html (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Agentforce Coworker Limits and Guidelines". https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-limits-and-guidelines.html (accessed 2026-12-30)
[^s4]: Salesforce Developers, "Agentforce Coworker Billing Considerations". https://developer.salesforce.com/docs/data/agentforce-coworker/guide/agentforce-coworker-billing-considerations.html (accessed 2026-12-30)
[^s5]: Salesforce Admins Blog, "Meet Your Users' New AI Teammate: Introducing Agentforce Coworker". https://admin.salesforce.com/blog/2026/meet-your-users-new-ai-teammate-introducing-agentforce-coworker (accessed 2026-12-30)
[^s6]: Salesforce Newsroom, "Salesforce's Agentforce Coworker Usage Soars 21x in Three Months as Enterprises Delegate Real Work to AI". https://www.salesforce.com/news/stories/agentforce-coworker-surpasses-185k-users/ (accessed 2026-12-30)
