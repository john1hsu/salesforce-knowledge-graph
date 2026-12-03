---
id: kt:lightning-usage-app
type: Tool
title: Lightning Usage App
aliases: [Lightning Usage, Lightning Experience Usage App, Lightning usage metrics]
domain: platform-architecture
summary: >-
  A free, built-in Lightning Experience app that shows how an org uses Lightning Experience and the Salesforce
  mobile app: active users, switches back to Salesforce Classic, most-viewed pages, browsers, and aggregated page and
  browser performance, backed by Lightning usage metric objects that admins can report on or query.
release: "Winter '27"
status: current
broader: [kt:lightning-experience]
related: [kt:lightning-experience-performance, kt:change-management-and-adoption, kt:salesforce-mobile-app, kt:salesforce-optimizer, kt:in-app-guidance]
relations:
  - {predicate: queriedWith, object: kt:rest-api}
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:reports-and-dashboards}
  - {predicate: contrastsWith, object: kt:event-monitoring}
  - {predicate: contrastsWith, object: kt:salesforce-classic}
sources:
  - id: s1
    title: "Drive Lightning Experience Adoption"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_enabling
    type: official-learning
    accessed: 2026-12-03
  - id: s2
    title: "Measure Lightning Experience Performance and Experienced Page Time (EPT)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-performance-optimization/measure-lightning-experience-performance-and-experience-page-time-ept
    type: official-learning
    accessed: 2026-12-03
  - id: s3
    title: "Lightning Usage by Page (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/object_reference/resources_lightning_usagebypagemetrics.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Lightning Usage by App Type (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_lightning_usagebyapptypemetrics.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Get Lightning Experience Adoption Insights with the Lightning Usage App"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2018/lightning-usage-app
    type: official-blog
    accessed: 2026-12-03
  - id: s6
    title: "Use Custom Report Types to Analyze Lightning Usage"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2018/use-custom-report-types-to-analyze-lightning-usage
    type: official-blog
    accessed: 2026-12-03
created: 2026-12-03
---

# Lightning Usage App

The Lightning Usage App is a built-in app that tracks how an org adopts and uses Lightning Experience, so admins can watch a rollout's progress with data rather than anecdote.[^s5] Salesforce introduced it in 2018 as a free tool for all customers, available from inside Lightning Experience.[^s5] It is one of the main instruments for the Optimize phase of a Lightning Experience transition, where admins compare adoption against the baseline they captured at the start and decide which user group to move next.[^s1]

## What it shows

The app is found only in Lightning Experience: open the App Launcher, search for "Lightning Usage", and choose a tab in the **Activity** or **Usage** sections on the left.[^s1] Trailhead lists these metrics:

- **Active users**: daily and monthly active users of Lightning Experience and the Salesforce mobile app.[^s1]
- **Switches to Classic**: daily and monthly switch counts, both total switches and unique users who switched.[^s1]
- **Top switchers**: the profiles and users that switch back to Salesforce Classic most often.[^s1]
- **Pages and browsers**: the most-viewed Lightning pages and the browsers used to reach Lightning Experience and the mobile app.[^s1]
- **Licenses**: counts of active user, feature and permission set licenses.[^s1]

The app also gives an aggregated view of performance. The **Page** view in the Activity section graphs how quickly pages load, and the **Browser** view shows how the choice of browser affects Experienced Page Time (EPT); Trailhead's example notes pages opened in the mobile app loading faster than in desktop browsers.[^s2]

## The data underneath

Each view is backed by a metrics object that admins can use in custom report types when the canned views don't answer a question.[^s6] The objects include `LightningUsageByAppTypeMetrics` (users on Lightning Experience vs. mobile), `LightningUsageByPageMetrics` and `LightningUsageByFlexiPageMetrics` (most-viewed standard and custom pages), `LightningUsageByBrowserMetrics`, `LightningToggleMetrics` (each use of the switcher) and `LightningExitByPageMetrics` (the page a user was on when leaving for Classic).[^s6] Adding User lookup fields such as Profile and Role to the report type turns these into "who is struggling, and where" reports; the report type must be set to Deployed before users can build reports on it.[^s6]

The same objects are exposed through the REST API from version 44.0 as read-only (GET) sObject resources that can also be queried with SOQL.[^s3][^s4] `LightningUsageByAppTypeMetrics` carries the app experience, metrics date and user, and Salesforce's sample query counts distinct users per profile over the last 30 days.[^s4] `LightningUsageByPageMetrics` stores, per page and user, a total count, the sum of valid EPT values and buckets for loads under 3 s, 3–5 s, 5–8 s, 8–10 s and over 10 s.[^s3]

## Limits and gotchas

- **Daily aggregation**: page metrics come from a daily job over the day's logs, so they are not real time and may not match raw Event Monitoring counts.[^s3]
- **EPT filtering**: only EPT values from 150 ms to 90,000 ms count as valid; out-of-range loads are recorded with an EPT of zero.[^s3]
- **Aggregate, not per page view**: to time one specific page, Trailhead recommends the EPT counter in the Lightning header instead.[^s2]
- **No reasons**: switch counts show that users leave, not why; pair them with the feedback form shown when users switch back to Classic.[^s1]

## When to use it (and when not)

Use the app for rollout tracking and executive summaries: adoption trends, switch-back hot spots by profile, and which pages deserve tuning.[^s1] To force the move instead of measuring it, Salesforce offers the Scheduled Switcher, the "Hide Option to Switch to Salesforce Classic" permission and the Transition Assistant step that makes Lightning the org's only experience.[^s1] For per-view forensic detail, the Lightning Page View event type in Event Monitoring records each page view with its EPT but requires Event Monitoring access, part of Salesforce Shield.[^s2] For cluttered pages, Salesforce Optimizer finds unused fields and layouts that slow Lightning pages down.[^s1]

## Connections

The app is a tool of **Lightning Experience** (`kt:lightning-experience`) and measures its adoption across desktop and the **Salesforce mobile app** (`kt:salesforce-mobile-app`), with switches back to **Salesforce Classic** (`kt:salesforce-classic`) as its key contrast metric.[^s1] Its Page and Browser views are one of the four ways to measure **Lightning Experience performance** (`kt:lightning-experience-performance`), alongside **Event Monitoring** (`kt:event-monitoring`), whose per-event logs contrast with the app's daily aggregates.[^s2][^s3] Its metric objects feed **Reports and Dashboards** (`kt:reports-and-dashboards`) through custom report types and are queried with **SOQL** (`kt:soql`) over the **REST API** (`kt:rest-api`).[^s6][^s4] In practice it supports **change management and adoption** (`kt:change-management-and-adoption`) work, together with **Salesforce Optimizer** (`kt:salesforce-optimizer`) and in-app prompts and welcome mats from **in-app guidance** (`kt:in-app-guidance`).[^s1]

## Sources

[^s1]: Trailhead, "Drive Lightning Experience Adoption". https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_enabling (accessed 2026-12-03)
[^s2]: Trailhead, "Measure Lightning Experience Performance and Experienced Page Time (EPT)". https://trailhead.salesforce.com/content/learn/modules/lightning-experience-performance-optimization/measure-lightning-experience-performance-and-experience-page-time-ept (accessed 2026-12-03)
[^s3]: Salesforce Developers, "Lightning Usage by Page", REST API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/object_reference/resources_lightning_usagebypagemetrics.htm (accessed 2026-12-03)
[^s4]: Salesforce Developers, "Lightning Usage by App Type", REST API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_lightning_usagebyapptypemetrics.htm (accessed 2026-12-03)
[^s5]: Salesforce Admins Blog, "Get Lightning Experience Adoption Insights with the Lightning Usage App" (2018). https://admin.salesforce.com/blog/2018/lightning-usage-app (accessed 2026-12-03)
[^s6]: Salesforce Admins Blog, "Use Custom Report Types to Analyze Lightning Usage" (2018). https://admin.salesforce.com/blog/2018/use-custom-report-types-to-analyze-lightning-usage (accessed 2026-12-03)
