---
id: kt:reports-and-dashboards
type: Feature
title: Reports and Dashboards
aliases: [Salesforce Reports and Dashboards, Lightning Reports and Dashboards, Lightning Report Builder, Lightning Dashboard Builder, Salesforce reports]
domain: clouds-and-products
summary: >-
  The analytics tooling built into every Salesforce org: reports list, filter, group and summarize records
  through a report type, and dashboards turn saved reports into widgets whose visible data is set by a running
  user or, for dynamic dashboards, by the viewer.
release: "Winter '27"
status: current
exam_checked: 2027-01-01
broader: [kt:salesforce-analytics, kt:salesforce-platform]
related: [kt:lightning-experience, kt:lightning-usage-app, kt:experience-cloud, kt:report-types]
relations:
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
  - {predicate: dependsOn, object: kt:field-level-security}
  - {predicate: queriedWith, object: kt:reports-and-dashboards-rest-api}
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: alternativeTo, object: kt:crm-analytics}
sources:
  - id: s1
    title: "Get to Know Lightning Reports and Dashboards (Reports & Dashboards for Lightning Experience)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_overview
    type: official-learning
    accessed: 2026-12-04
  - id: s2
    title: "Format Your Report (Reports & Dashboards for Lightning Experience)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_report_formats
    type: official-learning
    accessed: 2026-12-04
  - id: s3
    title: "Visualize Your Data with the Lightning Dashboard Builder (Reports & Dashboards for Lightning Experience)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_visualizing_data
    type: official-learning
    accessed: 2026-12-04
  - id: s4
    title: "Requirements and Limitations (Salesforce Reports and Dashboards REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/sforce_analytics_rest_api_limits_limitations.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Requirements and Limitations (Apex Reference Guide, Reports namespace)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_analytics_limitations.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s6
    title: "Jen's Top Winter '27 Release Features For Admins"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2026/jens-top-winter-27-release-features-for-admins
    type: official-blog
    accessed: 2026-12-04
created: 2026-12-04
---

# Reports and Dashboards

Reports and Dashboards is the analytics feature built into the core Salesforce platform. A **report** is a set of records that meets the criteria you define: you filter it, group it and calculate on it. A **dashboard** shows key metrics on one page, and each of its widgets draws on exactly one saved source report.[^s1] It is the first layer of the wider Salesforce analytics family and the one most admins and end users touch daily.

## How it works

**Report types.** Every report starts from a report type, a template that fixes the primary object and any related objects whose fields the report can show. Standard report types exist for common objects such as Accounts, Leads and Opportunities, and admins build custom report types when the standard ones lack an object relationship or field set the business needs.[^s1]

**Formats.** The report builder offers three main formats. Tabular, the default, is a plain ordered list with one row per record. Summary adds row groupings, subtotals and charts, which makes it the usual source for dashboards. Matrix groups by both rows and columns, like a pivot table.[^s2] A tabular report can feed a dashboard only after you set a row limit on it.[^s2] Joined reports combine several report blocks, such as Accounts and Opportunities, in one view.[^s6]

**Filters.** Reports combine standard filters (such as the "Show Me" scope and a date field with a range) with field filters, and filter logic such as "1 AND 2" controls how field filters combine.[^s2]

**Folders and access.** Reports and dashboards live in folders. A folder can be private to its owner, or shared by role, permission, public group, territory or license type; it can also be public or hidden.[^s1] Folder access decides who can open a report, but the records each person sees still depend on their own sharing and field access.

**Dashboards and the running user.** The Lightning dashboard builder adds widgets (charts, gauges, metrics and tables) and dashboard filters.[^s3] Every dashboard runs as one user, and that user's security settings decide what all viewers see; a sales manager is a typical running user for a team leaderboard.[^s1] A **dynamic dashboard** instead runs as whoever is viewing it, so one dashboard can replace dozens of per-person copies. It is configured through "View Dashboard As", and viewers can optionally be allowed to switch whom they view as.[^s3]

## Limits and gotchas

- Joined reports and historical trend reports cannot serve as a dashboard widget's source report.[^s3]
- Dynamic dashboards cannot be saved in a private folder, and a fixed running user exposes that user's data to every viewer.[^s1][^s3]
- Programmatic report runs return only the first 2,000 rows and at most 100 columns, with up to 20 custom field filters per run.[^s4]
- An org can make 500 synchronous report runs per hour (no more than 20 at once) and 1,200 asynchronous run requests per hour; async results last a rolling 24 hours.[^s4]
- Dashboards can be refreshed up to 200 times per hour, and each user can subscribe to at most 5 reports.[^s4]
- The API cannot set cross filters, standard report filters or row-limit filters, and historical tracking reports are matrix-only and cannot be subscribed to.[^s4]
- In Apex, report calls are not allowed in triggers and async runs are not allowed in batch Apex.[^s5]
- Rows from a synchronous Apex report run count toward the 50,000-row SOQL governor limit; async runs do not.[^s5]
- In Apex tests, report runs ignore the SeeAllData setting, and async test runs finish only after `Test.stopTest`.[^s5]

## What's new in Winter '27

Winter '27 adds three beta features. Record previews open a report row's record in a side panel without losing the report's filters and columns. A "Common Rows Only" option for joined reports shows only records present in every block. Lightning reports and dashboards can now be embedded in LWR Experience Cloud sites through Experience Builder components.[^s6] The first and third are enabled in Reports and Dashboards Settings; Common Rows Only needs a request to Salesforce Customer Support.[^s6]

## When to use it (and when not)

Use Reports and Dashboards for operational questions about records in one org, such as pipeline, open cases or adoption, where results fit comfortably within the row and run ceilings above.[^s1][^s4] Prefer a dynamic dashboard over cloned per-user dashboards when each viewer should see only their own data.[^s3] When results would exceed those ceilings, or you need blended external data or predictions, look to a separately licensed layer such as CRM Analytics instead.

## Connections

This feature is `broader`-linked to `kt:salesforce-analytics`, the umbrella that lists it as its built-in layer, and to `kt:salesforce-platform`, the core platform it is built into.[^s1] It `dependsOn` `kt:salesforce-sharing-model` and `kt:field-level-security` because the running user's or viewer's access settings decide which data appears.[^s1][^s3] Code reaches it through `kt:reports-and-dashboards-rest-api` and the Apex Reports namespace, whose runs count against `kt:governor-limits`.[^s4][^s5] It is an `alternativeTo` `kt:crm-analytics` for heavier analysis. It is `related` to `kt:lightning-experience`, where the Lightning builders run; `kt:lightning-usage-app`, whose metric objects are reported on through custom report types; `kt:experience-cloud`, where Winter '27 can embed dashboards in LWR sites; and `kt:report-types`, the templates every report starts from.[^s1][^s6]

## Sources
[^s1]: Trailhead, "Get to Know Lightning Reports and Dashboards". https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_overview (accessed 2026-12-04)
[^s2]: Trailhead, "Format Your Report". https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_report_formats (accessed 2026-12-04)
[^s3]: Trailhead, "Visualize Your Data with the Lightning Dashboard Builder". https://trailhead.salesforce.com/content/learn/modules/lex_implementation_reports_dashboards/lex_implementation_reports_dashboards_visualizing_data (accessed 2026-12-04)
[^s4]: Salesforce Developers, "Reports and Dashboards REST API: Requirements and Limitations". https://developer.salesforce.com/docs/atlas.en-us.api_analytics.meta/api_analytics/sforce_analytics_rest_api_limits_limitations.htm (accessed 2026-12-04)
[^s5]: Salesforce Developers, "Apex Reference Guide: Reports and Dashboards Requirements and Limitations". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexref/apex_analytics_limitations.htm (accessed 2026-12-04)
[^s6]: Salesforce Admins Blog, "Jen's Top Winter '27 Release Features For Admins" (2026). https://admin.salesforce.com/blog/2026/jens-top-winter-27-release-features-for-admins (accessed 2026-12-04)
