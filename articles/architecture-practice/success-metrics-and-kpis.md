---
id: kt:success-metrics-and-kpis
type: Concept
title: Success Metrics and KPIs
aliases: [success metrics, key performance indicators, KPIs, KPI, performance measures, adoption metrics]
domain: architecture-practice
summary: >-
  The quantified measures a Salesforce programme or team agrees up front to judge whether it is succeeding, from
  early adoption signals such as login and record-creation rates to business outcomes such as win rate, conversion
  and retention, each with a definition, a baseline and a target.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:v2mom, kt:minimum-viable-product, kt:change-management-and-adoption, kt:reports-and-dashboards]
relations:
  - {predicate: enables, object: kt:benefits-realization}
  - {predicate: contrastsWith, object: kt:objectives-and-key-results}
sources:
  - id: s1
    title: "Effective Metrics for Measuring Salesforce Usage"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/user-adoption-metrics/measure-salesforce-usage
    type: official-learning
    accessed: 2026-12-06
  - id: s2
    title: "Measuring Business Outcomes with Salesforce Dashboards"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/user-adoption-metrics/track-business-outcomes
    type: official-learning
    accessed: 2026-12-06
  - id: s3
    title: "Set Sales Performance Goals"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sales-performance-strategies/set-sales-performance-goals
    type: official-learning
    accessed: 2026-12-06
  - id: s4
    title: "Choosing the Right FABRIC: A Framework for Performance Information"
    publisher: HM Treasury, Cabinet Office, National Audit Office, Audit Commission and Office for National Statistics
    url: https://www.nao.org.uk/wp-content/uploads/2013/02/fabric.pdf
    type: government
    accessed: 2026-12-06
  - id: s5
    title: "Performance Measure Guide"
    publisher: Washington State Office of Financial Management
    url: https://ofm.wa.gov/sites/default/files/public/budget/instructions/other/PMGuide.pdf
    type: government
    accessed: 2026-12-06
created: 2026-12-06
---

# Success Metrics and KPIs

Success metrics are the numbers a programme agrees to watch to decide whether it is working; key performance indicators (KPIs) are the handful of those metrics that leadership tracks most closely. Washington State's performance guide defines a performance measure as a quantifiable expression of the amount, cost or result of an activity, and recommends setting each one against a known baseline and an explicit target.[^s5] Salesforce's own guidance starts from the other end: decide which business questions matter, then choose the metrics and dashboards that answer them.[^s2] In a Salesforce programme, agreeing these measures before build starts is what lets a team say after go-live whether the investment paid off, rather than arguing from anecdotes.

## Types of measure

Public-sector frameworks separate measures by where they sit in the chain from effort to result. The Washington guide distinguishes input measures (resources such as money and staff hours), output measures (units delivered), process measures (cycle time, backlog, error rate) and outcome measures (the ultimate benefit, also called results), with efficiency measures relating inputs to outputs or outcomes.[^s5] The UK government's FABRIC framework uses the same input, output and outcome vocabulary and distinguishes a target, a specific level of performance aimed for, from a standard, the minimum acceptable level.[^s4]

Trailhead maps this onto CRM work in two layers:

- **Adoption metrics** are the early indicators: login rate over the last seven days, who is not logging in, and records created or updated in the last 30 days.[^s1]
- **Data quality metrics** check that what users enter is usable, such as completeness of key optional fields or opportunities with close dates in the past.[^s1]
- **Business outcome metrics** answer leadership's questions, for example win/loss ratio, pipeline by owner, lead conversion by source, or accounts with no activity in 90 days.[^s2]

For sales teams, Trailhead separates **activity measures** (calls, emails, meetings, onsite visits) from **outcome measures** tied to money (revenue, attainment against quota, new logos, conversion, retention and churn), and treats quota as typically the main KPI.[^s3]

## Writing good measures

FABRIC sets out properties for a whole performance information system: focused on the organisation's aims, appropriate to its users, balanced across significant areas of work, robust to organisational change, integrated with business planning, and cost-effective.[^s4] For individual measures it asks that each be relevant, avoid perverse incentives, be attributable to the team's actions, well-defined, timely, reliable, comparable over time and verifiable.[^s4] The Washington guide lists similar traits drawn from GASB, including relevant, understandable, timely, comparable, reliable and cost-effective.[^s5]

Two practical cautions follow. First, keep the set small: the Washington guide observes that managing more than 10–15 measures at once at any one level is difficult.[^s5] Second, pair volume measures with quality measures. Trailhead's sales example shows that counting emails sent says little unless the team also measures whether those emails produce meetings and deals.[^s3]

## Baselines, targets and cadence

The Washington guide's target-setting steps start by establishing current performance, using the average or median of past results as the baseline, then comparing it with ideal levels drawn from customers, regulators or benchmarks, and finally setting an achievable target with a timeframe that the available resources can support.[^s5] In Salesforce terms, that means capturing pre-launch numbers from the legacy system or a sample period before cutover, because a KPI introduced after go-live has nothing to be compared against.

Trailhead recommends reviewing adoption metrics at least once a month and building dashboards around the usage pattern the organisation wants to see; it points to AgentExchange dashboard packs for adoption, data quality, CRM and service metrics, installed and tailored in a sandbox or Developer Edition org before production.[^s1][^s2] For sales KPIs it advises revisiting activity targets as the year goes on but changing revenue and attainment goals less often, typically at quarterly business reviews, and warns that constantly raising goals erodes morale.[^s3] Satisfaction is measured alongside the numbers, usually through surveys or formal business process reviews.[^s1]

## Connections

Success metrics sit under `kt:salesforce-governance` because agreeing what success means, and who reviews it, is a governance decision; FABRIC explicitly asks that performance information be integrated with business planning rather than bolted on.[^s4] They **enable** `kt:benefits-realization`, which baselines and tracks these same measures until the promised benefits are delivered.[^s5][^s2] They are the Measures of a `kt:v2mom` and the success criteria of a `kt:minimum-viable-product`, and adoption metrics are the evidence base for `kt:change-management-and-adoption`.[^s1] In the org they are delivered through `kt:reports-and-dashboards`.[^s2] They **contrast with** `kt:objectives-and-key-results`, a separate goal-setting framework: a KPI as described here is a standing measure tracked continuously against a baseline and a target.[^s5]

## Sources
[^s1]: Trailhead, "Effective Metrics for Measuring Salesforce Usage". https://trailhead.salesforce.com/content/learn/modules/user-adoption-metrics/measure-salesforce-usage (accessed 2026-12-06)
[^s2]: Trailhead, "Measuring Business Outcomes with Salesforce Dashboards". https://trailhead.salesforce.com/content/learn/modules/user-adoption-metrics/track-business-outcomes (accessed 2026-12-06)
[^s3]: Trailhead, "Set Sales Performance Goals". https://trailhead.salesforce.com/content/learn/modules/sales-performance-strategies/set-sales-performance-goals (accessed 2026-12-06)
[^s4]: HM Treasury et al., "Choosing the Right FABRIC: A Framework for Performance Information". https://www.nao.org.uk/wp-content/uploads/2013/02/fabric.pdf (accessed 2026-12-06)
[^s5]: Washington State Office of Financial Management, "Performance Measure Guide". https://ofm.wa.gov/sites/default/files/public/budget/instructions/other/PMGuide.pdf (accessed 2026-12-06)
