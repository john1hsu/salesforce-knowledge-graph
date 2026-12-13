---
id: kt:salesforce-spiff
type: Product
title: Salesforce Spiff
aliases: [Spiff, Spiff for Sales, Salesforce Incentive Compensation Management, Spiff Designer]
domain: clouds-and-products
summary: >-
  Salesforce's incentive compensation management (ICM) product, acquired with Spiff in 2024 and now part of
  Sales Cloud, that models commission plans, calculates payouts from CRM and other system data, and gives
  sellers, managers and finance teams real-time statements, estimates and dispute tickets.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:opportunity-splits, kt:collaborative-forecasts, kt:sales-planning, kt:visualforce, kt:salesforce-pricing]
relations:
  - {predicate: partOf, object: kt:sales-cloud}
  - {predicate: acquiredBy, object: kt:salesforce-inc}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: integratesWith, object: kt:slack-platform}
sources:
  - id: s1
    title: "Get to Know Salesforce Spiff (Salesforce Spiff Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-spiff-basics/get-to-know-salesforce-spiff
    type: official-learning
    accessed: 2026-12-13
  - id: s2
    title: "Explore the Plans Page (Salesforce Spiff Plans)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-spiff-plans/explore-the-plans-page
    type: official-learning
    accessed: 2026-12-13
  - id: s3
    title: "Streamline Commission Management (Commission Management with Salesforce Spiff)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/commission-management-with-salesforce-spiff/streamline-commission-management
    type: official-learning
    accessed: 2026-12-13
  - id: s4
    title: "Salesforce Signs Definitive Agreement to Acquire Spiff"
    publisher: Salesforce Newsroom
    url: https://www.salesforce.com/news/stories/salesforce-signs-definitive-agreement-to-acquire-spiff/?bc=OTH
    type: news
    accessed: 2026-12-13
  - id: s5
    title: "Salesforce Spiff | Incentive Compensation Management Software"
    publisher: Salesforce
    url: https://www.salesforce.com/sales/incentive-compensation-management/
    type: news
    accessed: 2026-12-13
created: 2026-12-13
---

# Salesforce Spiff

**Salesforce Spiff** is Salesforce's incentive compensation management (ICM) product. It automates commission calculations and shows sellers what they have earned as deals move, instead of leaving reps to wait for a spreadsheet-driven payout at period end.[^s1] Salesforce markets it under the Incentive Compensation Management category and describes it as natively connected to Salesforce.[^s5] The product name is easy to confuse with the generic sales term SPIFF (a Sales Performance Incentive Fund, a short-term bonus for a specific behaviour); the product handles full commission plans, not just one-off incentives.[^s5]

## History

Spiff began as an independent company that sold through AppExchange and was a Salesforce Ventures portfolio company; Salesforce said more than 70% of Spiff's customers already used Sales Cloud as their CRM.[^s4] Salesforce announced a definitive agreement to acquire Spiff on February 1, 2024, without disclosing the price, and an editor's note on the announcement records that the deal closed and the Spiff team joined Sales Cloud to strengthen sales performance management.[^s4]

## How it works

- **Data connections.** Spiff acts as the system of record for commissions and pulls data from CRM, ERP, HCM, payroll and other source systems; connections can be added or changed as the business evolves.[^s3]
- **Salesforce data.** Data tied to commission plans is imported from Salesforce automatically, and opportunity data feeds plan fields used in calculations.[^s3][^s5]
- **Spiff Designer.** Plans and payout rules are built in a low-code, spreadsheet-like designer with testing and version control, starting from pre-built commission models.[^s3]
- **Plans and rules.** Each plan has assigned users with effective dates, payout rules with their own payout formulas, and plan- or user-level custom fields such as on-target earnings.[^s2]
- **Plan mechanics.** Plans can use accelerators, tiers, triggers and exceptions, and recalculate automatically when deals or plans change.[^s5]
- **Rollups.** A manager's commission can be calculated on the sum of the team's closed revenue.[^s3]

Sellers see statements they can drill into down to the deals behind each payout, and the **Commission Estimator** shows expected earnings while a rep builds opportunities and quotes in Salesforce.[^s1][^s5] Real-time commission views are available in the Spiff app or in a Visualforce page inside Salesforce.[^s3] Disputes are handled as **tickets**: any team member can raise one against a statement or deal, admins can assign and track all open tickets, and comments and email notifications keep both sides informed.[^s3]

## Governance and finance

Spiff records what changed in a plan, why, and who approved it, and keeps historical statements, which supports audits.[^s5] **Commission Expensing** produces expense reports for commission accounting under ASC 606 and IFRS 15.[^s3] Permissioning and approval tools control who can see which compensation data.[^s1] Salesforce's product page lists list pricing of USD 75 per user per month, billed annually, and notes the figure is informational, so confirm current pricing before planning.[^s5]

## When to use it (and when not)

Use Spiff when commission logic has outgrown spreadsheets: many plans, mid-period changes, manager rollups, or finance needing an audit trail.[^s1][^s3] Because Salesforce data flows in automatically, it suits Sales Cloud orgs that want reps to see pay impact while working opportunities.[^s5] For simpler needs, such as crediting team members for revenue in forecasts, native Opportunity Splits and Collaborative Forecasts may be enough; Spiff adds the pay calculation, statements and disputes on top.[^s3]

## Connections

Spiff is **part of** `kt:sales-cloud`, where its team landed after the acquisition, and it was **acquired by** `kt:salesforce-inc` in 2024.[^s4] It **integrates with** `kt:agentforce`, which Salesforce positions for AI-driven plan automation and insights for managers, and with `kt:slack-platform`, one of the tools its compensation data can be extended into.[^s5] Opportunity data feeds its calculations, which makes it a neighbour of `kt:opportunity-splits`, Sales Cloud's native way to credit team members on a deal, and its commission views can surface through `kt:visualforce`.[^s3][^s5] It sits alongside `kt:collaborative-forecasts` and `kt:sales-planning` in the sales performance management toolset, and its per-user licensing relates to `kt:salesforce-pricing`.[^s4][^s5]

## Sources

[^s1]: Trailhead, "Get to Know Salesforce Spiff (Salesforce Spiff Basics)". https://trailhead.salesforce.com/content/learn/modules/salesforce-spiff-basics/get-to-know-salesforce-spiff (accessed 2026-12-13)
[^s2]: Trailhead, "Explore the Plans Page (Salesforce Spiff Plans)". https://trailhead.salesforce.com/content/learn/modules/salesforce-spiff-plans/explore-the-plans-page (accessed 2026-12-13)
[^s3]: Trailhead, "Streamline Commission Management (Commission Management with Salesforce Spiff)". https://trailhead.salesforce.com/content/learn/modules/commission-management-with-salesforce-spiff/streamline-commission-management (accessed 2026-12-13)
[^s4]: Salesforce Newsroom, "Salesforce Signs Definitive Agreement to Acquire Spiff". https://www.salesforce.com/news/stories/salesforce-signs-definitive-agreement-to-acquire-spiff/?bc=OTH (accessed 2026-12-13)
[^s5]: Salesforce, "Salesforce Spiff | Incentive Compensation Management Software". https://www.salesforce.com/sales/incentive-compensation-management/ (accessed 2026-12-13)
