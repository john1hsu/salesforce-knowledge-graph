---
id: kt:reporting-and-analytics-strategy
type: Concept
title: Reporting and Analytics Strategy
aliases: [analytics strategy, reporting strategy, Salesforce reporting strategy, architecting for analytics]
domain: architecture-practice
summary: >-
  The architect's plan for how an organization will get reports, dashboards and insights from its Salesforce
  data: which questions must be answered, which tool layer answers each one (built-in Reports and Dashboards,
  CRM Analytics, Tableau), what data, granularity and history they need, and how the platform's reporting
  limits, security and governance shape the design from discovery onward.
release: "Winter '27"
status: concept
broader: [kt:data-architecture]
related: [kt:reports-and-dashboards, kt:crm-analytics, kt:tableau, kt:salesforce-analytics, kt:data-governance, kt:reporting-snapshots]
relations:
  - {predicate: hasPart, object: kt:tableau-blueprint}
  - {predicate: dependsOn, object: kt:large-data-volumes}
  - {predicate: governedBy, object: kt:reports-and-dashboards-rest-api-limits}
  - {predicate: consumedBy, object: kt:reports-and-dashboards-rest-api}
sources:
  - id: s1
    title: "Architecting for Analytics"
    publisher: Salesforce Architects (Medium)
    url: https://medium.com/salesforce-architects/architecting-for-analytics-dc0df1405143
    type: community
    accessed: 2026-12-24
  - id: s2
    title: "Analytics Strategy (Tableau Blueprint)"
    publisher: Tableau Help
    url: https://help.tableau.com/current/blueprint/en-us/bp_discovery_process.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "All Analytics Products"
    publisher: Salesforce
    url: https://salesforce.com/analytics/all-products
    type: official-blog
    accessed: 2026-12-24
  - id: s4
    title: "Explore CRM Analytics Benefits & Features"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-analytics-quick-look/meet-einstein-analytics
    type: official-learning
    accessed: 2026-12-24
  - id: s5
    title: "Requirements and Limitations (Apex Developer Guide, Reports and Dashboards API)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_analytics_limitations.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "CRM Analytics Limits"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewHelpDoc?id=bi_limits.htm
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Reporting and Analytics Strategy

A reporting and analytics strategy is the plan for how people will get answers from an organization's data on
Salesforce: which decisions need which metrics, which tool delivers each one, and what data model, history,
integration and governance that requires. A Salesforce Architects article argues that the common failure is
designing an org for process and operations only, and treating analytics as a later phase; it calls for
analytics to be part of the minimum viable product instead.[^s1] Tableau Blueprint frames the same idea at
enterprise scale: an analytics strategy has to cover people, process and change management, not just
technology.[^s2]

## What the strategy decides

- **Requirements first.** During discovery, agree on each metric's data source, granularity, relationships, provenance, refresh rate, and whether it needs a historical trend or a point-in-time snapshot.[^s1]
- **Mock-ups before design.** Get stakeholder sign-off on report and dashboard mock-ups before solution design, so the data model is built to produce them.[^s1]
- **External data.** Decide whether outside data should be loaded into Salesforce or combined in an analytics layer and embedded as dashboards.[^s1]
- **Use cases and roles.** Blueprint's discovery work covers business use cases and data sources, roles and responsibilities, users, data and content governance, and a cadence for measuring success.[^s2]

The Architects article illustrates the cost of skipping this: a fictional nonprofit's head of research spent
three days each quarter assembling a board report from about 20 exported reports, a symptom of incomplete,
stale, siloed or poorly governed data that pushes users back to spreadsheets.[^s1]

## Choosing the tool layer

Salesforce positions its analytics products in layers. Built-in Reports and Dashboards are available to anyone
with access to the org, but deeper exploration and prediction need more; CRM Analytics is built into Salesforce
for teams that want analytics tightly integrated with CRM; and Tableau is the end-to-end platform for a broad
range of enterprise use cases.[^s3] Trailhead describes CRM Analytics as able to bring in internal or external
data, clean it with data management tools, and add no-code AI predictions and recommendations.[^s4] The
Architects article reserves Tableau for complex analysis that standard reports can't cover.[^s1] A strategy
maps each use case to the lowest layer that meets it, because each step up adds licensing, data pipelines and
skills to maintain.

## Limits and gotchas

Programmatic reporting is bounded. Through the Reports and Dashboards API, an org can make up to 500 synchronous
and 1,200 asynchronous report runs per hour, a run returns at most the first 2,000 rows, and dashboards are
capped at 200 refreshes per hour.[^s5] Synchronous runs from Apex count toward the 50,000-row SOQL limit per
transaction, and report calls aren't allowed in Apex triggers.[^s5] CRM Analytics has its own caps: a query
returns 25,000 rows by default, queries time out after 2 minutes, and a dashboard can hold at most 20
components.[^s6] Designs that rely on exporting large report extracts or chaining many API runs should move
that workload to an analytics layer or a data platform instead.

## Connections

The strategy is a part of `kt:data-architecture`, because the data model, history and integration choices set
what can be reported.[^s1] It chooses among `kt:reports-and-dashboards`, `kt:crm-analytics` and `kt:tableau`,
the layers of `kt:salesforce-analytics`.[^s3][^s4] `kt:tableau-blueprint` is its Tableau-specific planning
method, and both lean on `kt:data-governance`.[^s2] Trend requirements may call for `kt:reporting-snapshots`.[^s1]
It **depends on** `kt:large-data-volumes` design when reports must scan big objects, and programmatic reporting
through the `kt:reports-and-dashboards-rest-api` is **governed by** that API's run and row limits.[^s5]

## Sources

[^s1]: Salesforce Architects (Medium), "Architecting for Analytics". https://medium.com/salesforce-architects/architecting-for-analytics-dc0df1405143 (accessed 2026-12-24)
[^s2]: Tableau Help, "Analytics Strategy (Tableau Blueprint)". https://help.tableau.com/current/blueprint/en-us/bp_discovery_process.htm (accessed 2026-12-24)
[^s3]: Salesforce, "All Analytics Products". https://salesforce.com/analytics/all-products (accessed 2026-12-24)
[^s4]: Trailhead, "Explore CRM Analytics Benefits & Features". https://trailhead.salesforce.com/content/learn/modules/einstein-analytics-quick-look/meet-einstein-analytics (accessed 2026-12-24)
[^s5]: Salesforce Developers, "Requirements and Limitations (Apex Developer Guide, Reports and Dashboards API)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_analytics_limitations.htm (accessed 2026-12-24)
[^s6]: Salesforce Help, "CRM Analytics Limits". https://help.salesforce.com/HTViewHelpDoc?id=bi_limits.htm (accessed 2026-12-24)
