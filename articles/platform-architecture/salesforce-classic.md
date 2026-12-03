---
id: kt:salesforce-classic
type: Feature
title: Salesforce Classic
aliases: [Classic UI, Salesforce Classic UI, Classic user interface]
domain: platform-architecture
summary: >-
  Salesforce's original desktop user interface, whose pages are generated on the server and optimised for data entry
  and record keeping; it is still supported but has received no new features since Lightning Experience became the
  strategic UI, and admins migrate users off it with switching controls and adoption tooling.
release: "Winter '27"
status: current
broader: [kt:salesforce-platform]
related: [kt:lightning-usage-app, kt:visualforce, kt:lightning-experience-transition-assistant, kt:change-management-and-adoption, kt:in-app-guidance]
relations:
  - {predicate: replacedBy, object: kt:lightning-experience}
  - {predicate: contrastsWith, object: kt:lightning-experience}
  - {predicate: configuredVia, object: kt:permission-sets}
sources:
  - id: s1
    title: "Compare Lightning Experience to Salesforce Classic (Lightning Experience Performance Optimization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-performance-optimization/compare-lightning-experience-to-salesforce-classic
    type: official-learning
    accessed: 2026-12-03
  - id: s2
    title: "Get Your Bearings (Lightning Experience for Salesforce Classic Users)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/get-your-bearings
    type: official-learning
    accessed: 2026-12-03
  - id: s3
    title: "Drive Lightning Experience Adoption"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_enabling
    type: official-learning
    accessed: 2026-12-03
  - id: s4
    title: "Salesforce Classic vs. Lightning Experience Issues (Visualforce Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.pages.meta/pages/vf_dev_best_practices_known_issues_lightning.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Make the Move to Lightning Experience in 60 Days"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2019/make-the-move-to-lightning-experience-in-60-days
    type: official-blog
    accessed: 2026-12-03
  - id: s6
    title: "Salesforce Classic nearing end of life, but not dead yet"
    publisher: TechTarget
    url: https://www.techtarget.com/searchcustomerexperience/news/252461198/Salesforce-Classic-nearing-end-of-life-but-not-dead-yet
    type: news
    accessed: 2026-12-03
created: 2026-12-03
---

# Salesforce Classic

**Salesforce Classic** is the desktop user interface Salesforce shipped before Lightning Experience. Its pages are generated on the server and then rendered in the browser, and its design was optimised for entering data and keeping records rather than for guiding users toward their next action.[^s1] When Lightning Experience launched in the Winter '16 release, Salesforce stopped adding features to Classic; it has not announced an end-of-life date, and its feature-retirement policy promises customers 12 months' written notice before a feature is closed.[^s6] In practice Classic is a supported but frozen interface: every new capability lands in Lightning Experience, so the remaining work around Classic is migration.

## How it differs from Lightning Experience

The two interfaces share one org, one data model and one set of metadata; only the presentation layer differs. A Classic page arrives from the server as a whole page, whereas Lightning Experience assembles a page progressively on the device, component by component, which makes it more sensitive to browser, device and network latency.[^s1] Several navigation elements carry over between the two, including global search, Help, Setup, personal settings and the App Launcher, but favorites, global actions, notifications and the utility bar exist only in Lightning Experience.[^s2] Even the profile menu changes shape: Classic shows the user's name, Lightning Experience an avatar.[^s2]

Code that runs in both interfaces has to detect which one it is in. The Visualforce Developer Guide documents a case where a user in Classic on a mobile device is reported with the theme value `Theme4t` instead of `Theme3`, which affects `$User.UIThemeDisplayed` and `UserInfo.getUiThemeDisplayed()`; its recommended workaround is to test for the `sforce.one` JavaScript object, which is absent in Classic.[^s4]

## Switching and migration controls

- **Lightning Experience User permission.** Users stay in Classic until they hold it and Lightning Experience is set as their default interface.[^s5]
- **Switcher link.** While switching is allowed, users can move between the two interfaces with the "Switch to Lightning Experience" and "Switch to Salesforce Classic" links.[^s5][^s3]
- **Hide Option to Switch to Salesforce Classic.** This permission lands the user in Lightning Experience at next login and removes the link back to Classic.[^s3]
- **Scheduled Switcher.** It moves Lightning-enabled users out of Classic on a daily or weekly schedule, and a welcome mat greets them each time.[^s3]
- **Org-wide cut-over.** The "Make Lightning Experience your org's only experience" setting removes Classic for everyone, so no user can switch back.[^s3]

Salesforce used a similar mechanism itself: from October 2019, alongside Winter '20, users still working in Classic were switched to Lightning Experience in weekly waves, although they could still switch back at that time.[^s6]

## Measuring and finishing the move

The Lightning Usage app reports daily and monthly switches back to Classic, both in total and as unique users, and identifies the profiles and users who switch most, which tells admins where Classic still holds on.[^s3] A switch-to-Classic feedback form and in-Classic prompts such as "Try Lightning Experience Now" help collect reasons and nudge stragglers.[^s3] Typical blockers are Classic-era customisations: Salesforce's 60-day migration plan called for converting JavaScript buttons to quick actions or custom buttons and styling Visualforce pages for Lightning, using the Readiness Check and Configuration Converter that were then available in the Transition Assistant.[^s5]

## When it still matters

New orgs and new features target Lightning Experience, so Classic matters mainly to architects inheriting older orgs. Before cutting it off, inventory JavaScript buttons, Visualforce pages that assume the Classic theme, and any hard-coded URLs, then watch switch-back metrics until they reach zero.[^s3][^s5] Because Salesforce has given no retirement notice, there is no forced deadline, but every release widens the gap in features available to Classic users.[^s6][^s2]

## Connections

Classic is a user interface layer of the `kt:salesforce-platform` and is **replaced by** `kt:lightning-experience`, its successor and migration path, with which it is also commonly **contrasted** on rendering and performance.[^s1][^s6] Access to it is **configured via** `kt:permission-sets` that grant or hide the switching permissions.[^s3] The `kt:lightning-usage-app` measures how often users return to it, and the `kt:lightning-experience-transition-assistant` hosted the tooling for leaving it.[^s3][^s5] Pages built in `kt:visualforce` are where Classic and Lightning behaviour most often diverge.[^s4] Migrating users off Classic is a `kt:change-management-and-adoption` exercise, supported by prompts and welcome mats from `kt:in-app-guidance`.[^s3]

## Sources
[^s1]: Trailhead, "Compare Lightning Experience to Salesforce Classic". https://trailhead.salesforce.com/content/learn/modules/lightning-experience-performance-optimization/compare-lightning-experience-to-salesforce-classic (accessed 2026-12-03)
[^s2]: Trailhead, "Get Your Bearings". https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/get-your-bearings (accessed 2026-12-03)
[^s3]: Trailhead, "Drive Lightning Experience Adoption". https://trailhead.salesforce.com/lex_migration_rollout/lex_migration_rollout_enabling (accessed 2026-12-03)
[^s4]: Salesforce, "Salesforce Classic vs. Lightning Experience Issues", Visualforce Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.pages.meta/pages/vf_dev_best_practices_known_issues_lightning.htm (accessed 2026-12-03)
[^s5]: Salesforce Admins, "Make the Move to Lightning Experience in 60 Days" (2019). https://admin.salesforce.com/blog/2019/make-the-move-to-lightning-experience-in-60-days (accessed 2026-12-03)
[^s6]: TechTarget, "Salesforce Classic nearing end of life, but not dead yet" (2019). https://www.techtarget.com/searchcustomerexperience/news/252461198/Salesforce-Classic-nearing-end-of-life-but-not-dead-yet (accessed 2026-12-03)
