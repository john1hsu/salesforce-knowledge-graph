---
id: kt:sales-engagement
type: Product
title: Sales Engagement
aliases: [High Velocity Sales, HVS, Sales Cadences, Salesforce Sales Engagement]
domain: clouds-and-products
summary: >-
  Sales Cloud add-on for structured outreach: managers build cadences (multi-step playbooks of emails, calls, texts and
  custom steps), reps work the resulting tasks from a Work Queue or To Do List, and dashboards track cadence performance.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:einstein-conversation-insights, kt:email-templates, kt:lead-conversion, kt:einstein-lead-scoring]
relations:
  - {predicate: partOf, object: kt:sales-cloud}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: integratesWith, object: kt:einstein-activity-capture}
  - {predicate: integratesWith, object: kt:autolaunched-flow}
  - {predicate: integratesWith, object: kt:screen-flow}
  - {predicate: integratesWith, object: kt:crm-analytics}
sources:
  - id: s1
    title: "Get to Know Standard Cadences (Standard Cadences for Sales Engagement)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/standard-cadences-for-sales-engagement/get-to-know-standard-cadences
    type: official-learning
    accessed: 2026-12-03
  - id: s2
    title: "Manage Cadences for Your Organization (Standard Cadences for Sales Engagement)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/standard-cadences-for-sales-engagement/manage-cadences-for-your-organization
    type: official-learning
    accessed: 2026-12-03
  - id: s3
    title: "Improve Cadence Strategy with Advanced Options (Standard Cadences for Sales Engagement)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/standard-cadences-for-sales-engagement/improve-cadence-strategy-with-advanced-options
    type: official-learning
    accessed: 2026-12-03
  - id: s4
    title: "Get to Know the Console and Cadences (Sales Engagement Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/high-velocity-sales/get-to-know-the-console-and-cadences
    type: official-learning
    accessed: 2026-12-03
  - id: s5
    title: "Explore the Workspace (Sales Engagement for Sales Reps)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/high-velocity-sales-for-sales-reps/explore-the-workspace
    type: official-learning
    accessed: 2026-12-03
created: 2026-12-03
---

# Sales Engagement

Sales Engagement is the Sales Cloud capability for running repeatable, measured outreach to prospects and customers. Its core object is the **cadence**: a drag-and-drop playbook that strings together steps such as emails, calls, meetings and text messages into a planned, scheduled sequence. Once a cadence is active, leads, contacts and person accounts can be enrolled as targets, and reps carry out each step as it comes due.[^s1] Typical uses include prospecting, lead qualification, event follow-up, onboarding and renewals.[^s1] The Trailhead modules for the product still live under `high-velocity-sales` URLs, which is why many practitioners know it by its earlier name.[^s4][^s5]

## Licensing and permissions

Sales Engagement is included in Performance and Unlimited Editions and is a paid add-on in Professional and Enterprise Editions, as well as for Service Cloud and Lightning Platform orgs.[^s1] Access is granted through three permissions: Sales Engagement Cadence Creator (build and edit standard cadences), Sales Engagement Quick Cadence Creator (build and edit single-step quick cadences), and Sales Engagement Basic User (work targets through cadences).[^s1] Two roles appear on every enrollment: the **cadence target** (the lead, contact or person account receiving outreach) and the **target assignee** (the rep working it), which need not be the record owner.[^s1][^s2]

## How it works

- **Standard vs. quick cadences.** Standard cadences are multi-step and saved to Public Cadences; quick cadences have one step and land in the creator's private folder.[^s1]
- **Branching.** A cadence can fork on prospect behavior: if an intro email is opened, the target moves to a positive track of follow-ups; if not, a different template goes out later.[^s4]
- **Rep workspace.** The console is built on the Lightning Sales Console and combines the Work Queue, the lead record, a Sales Engagements component and Einstein lead scores.[^s4] The Work Queue has Sales Cadences, My Feed and My List tabs and only appears in Split View.[^s5]
- **To Do List.** Opened from the utility bar, it holds tasks from both quick and standard cadences, and reps can change the target assignee from it.[^s2][^s4]
- **Automated actions.** If-this-then-that rules add, remove, pause or resume targets when fields change, for example removing a lead whose status becomes unqualified.[^s2][^s4]

## Configuration options

Cadence settings sit under Sales Engagement Settings in Setup. User Cadence Assignment Availability lets reps limit assigned work to set days and hours, while Skip Weekends moves weekend call, email and custom steps to Monday; the two cannot be on at the same time.[^s3] Email steps send through Gmail or Outlook and listen for replies, with Einstein Activity Capture syncing email and events, and the Cadence Builder 2.0 Automated Email step supports A/B tests across up to three template variants.[^s3] With the native LinkedIn Sales Navigator integration enabled, managers can add InMail and connection-request steps.[^s3] After-step autolaunched flows (such as updating a lead path or opportunity stage) run when a rep completes a step, and screen flows can be launched from the To Do List; building them needs the Manage Flow permission.[^s3]

## Limits and gotchas

Targets can be added one at a time from a record or in bulk from list views or reports, with bulk selection capped at 200 records at a time.[^s2] A report used to enroll targets must start from a Lead, Contact or Account object and cannot be a grouped or matrix report.[^s2] Email open, reply and click tracking depends on how the company's email is set up, so engagement metrics vary by org.[^s2]

## Measuring results

The Sales Engagement Sample Dashboard covers cadence performance, pipeline generation, rep adoption, target engagement and asset performance, and the Email Template Engagement Report compares templates.[^s2] Orgs with CRM Analytics also get a Lead Performance dashboard showing leads touched, time to first touch, touches per lead and conversions, filterable by rep, cadence and date.[^s2]

## When to use it

Sales Engagement suits inside-sales and SDR teams that work high volumes of leads and want consistent, auditable follow-up inside Salesforce. Teams that only need occasional reminders can rely on plain tasks and email templates; marketing-led nurture to large audiences belongs in a marketing automation product rather than rep-worked cadences.[^s1][^s4]

## Connections

Sales Engagement is part of `kt:sales-cloud` and is **depends on** `kt:permission-sets` for its access permissions.[^s1] It reuses `kt:email-templates` for cadence emails, relies on `kt:einstein-activity-capture` for email sync, and extends steps with `kt:autolaunched-flow` and `kt:screen-flow`.[^s3] Automated actions often react to `kt:lead-conversion`, reps see `kt:einstein-lead-scoring` in the console, and `kt:crm-analytics` supplies lead-performance dashboards.[^s2][^s4] Call recordings and coaching from `kt:einstein-conversation-insights` complement cadence call steps.

## Sources
[^s1]: Trailhead, "Get to Know Standard Cadences". https://trailhead.salesforce.com/content/learn/modules/standard-cadences-for-sales-engagement/get-to-know-standard-cadences (accessed 2026-12-03)
[^s2]: Trailhead, "Manage Cadences for Your Organization". https://trailhead.salesforce.com/content/learn/modules/standard-cadences-for-sales-engagement/manage-cadences-for-your-organization (accessed 2026-12-03)
[^s3]: Trailhead, "Improve Cadence Strategy with Advanced Options". https://trailhead.salesforce.com/content/learn/modules/standard-cadences-for-sales-engagement/improve-cadence-strategy-with-advanced-options (accessed 2026-12-03)
[^s4]: Trailhead, "Get to Know the Console and Cadences". https://trailhead.salesforce.com/content/learn/modules/high-velocity-sales/get-to-know-the-console-and-cadences (accessed 2026-12-03)
[^s5]: Trailhead, "Explore the Workspace". https://trailhead.salesforce.com/content/learn/modules/high-velocity-sales-for-sales-reps/explore-the-workspace (accessed 2026-12-03)
