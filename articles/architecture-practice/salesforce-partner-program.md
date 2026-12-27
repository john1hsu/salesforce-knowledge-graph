---
id: kt:salesforce-partner-program
type: Concept
title: Salesforce Partner Program
aliases: [Salesforce Consulting Partner Program, Salesforce Partner Program tiers, Partner Navigator program]
domain: architecture-practice
summary: >-
  Salesforce's programme for the consulting and AgentExchange (ISV) firms that implement, extend and resell its
  products; it sets partner tiers, recognises expertise and funds incentives, and in FY27 cut the consulting track
  to two tiers (Summit and Select) and replaced 170 Navigator distinctions with 28 Competencies.
release: "Winter '27"
status: current
broader: [kt:salesforce-ecosystem]
related: [kt:agentexchange, kt:salesforce-certification-program, kt:trailblazer-community, kt:salesforce-mvp-program]
relations:
  - {predicate: hasPart, object: kt:salesforce-partner-community}
  - {predicate: hasPart, object: kt:partner-learning-camp}
  - {predicate: hasPart, object: kt:partner-business-org}
  - {predicate: dependsOn, object: kt:salesforce-certification-program}
  - {predicate: enables, object: kt:agentexchange}
sources:
  - id: s1
    title: "Become a Salesforce Partner: Program Insights (Salesforce Partner Community module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_learn
    type: official-learning
    accessed: 2026-12-27
  - id: s2
    title: "Rewarding Value Through the New Salesforce Partner Program"
    publisher: Salesforce Newsroom
    url: https://www.salesforce.com/news/stories/rewarding-value-through-new-salesforce-partner-program/
    type: official-blog
    accessed: 2026-12-27
  - id: s3
    title: "FY27 Salesforce Consulting Partner Program: Built to Lead in the Agentic Era"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/partners/readiness/fy27-consulting-partner-program-brochure.pdf
    type: official-learning
    accessed: 2026-12-27
  - id: s4
    title: "FY26 Salesforce Partner Program Introduction"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/partners/readiness/partner-program-launch-introduction.pdf
    type: official-learning
    accessed: 2026-12-27
  - id: s5
    title: "Salesforce Massively Overhauls Partner Program"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforce-massively-overhauls-partner-program/
    type: news
    accessed: 2026-12-27
created: 2026-12-27
---

# Salesforce Partner Program

The **Salesforce Partner Program** is the framework under which outside firms build businesses on Salesforce.
Trailhead describes two main ways to join: as an **AgentExchange (ISV) partner**, which builds, publishes and
supports solutions on AgentExchange, or as a **consulting partner**, which trains a team, builds a practice and
markets its services.[^s1] Joining gives a firm a standard partner agreement, access to the gated Partner Community
and the option of an AgentExchange listing.[^s1] Salesforce leans on this channel heavily: its March 2026
announcement said partners lead 70% of Agentforce implementations.[^s2]

## How the programme worked up to FY26

In the FY26 programme, Salesforce ran four tracks and four tiers: **Base, Ridge, Crest and Summit**, with Summit
open only to consulting and AppExchange ISV partners.[^s4] A partner's tier came from its **Trailblazer Score**,
measured on a scorecard with four pillars: Customer Success, Innovation, Growth and Impact.[^s4] Expertise was shown
through **Partner Navigator** distinctions; FY26 added "Implementation Expert" and "Cloud Expert" distinctions,
including one for Agentforce, and set new minimum programme requirements.[^s4] Benefits fell into five groups:
engagement, learning, financial incentives, marketing and product.[^s4]

## What changed in FY27

On March 2, 2026, Salesforce announced a reworked **consulting track** for its FY27 fiscal year.[^s2] The main
changes:

- **Two tiers.** The four tiers collapse into **Summit**, for top partners aligned to strategic growth, and **Select**, for proven delivery partners meeting set performance standards.[^s3][^s5]
- **Competencies replace Navigator.** 170 legacy distinctions become 28 Competencies, each measured by certifications, completed projects and customer satisfaction (CSAT).[^s2][^s3]
- **Two recognition levels.** Each Competency is held at **Accredited** (demonstrated capability) or **Expert** (scaled delivery excellence).[^s3][^s5]
- **Lifecycle incentives.** Rewards for partner-sourced leads, pre-sales funding (Sales Investing in Partners) and post-sale Catalyst funding for agent activation and consumption.[^s2][^s3]
- **More enablement.** Salesforce cited 2–6x more certification vouchers, partner dashboards, bulk project upload, and larger demo and internal-use orgs.[^s2][^s3]

Salesforce framed the incentive spend around a $1 billion goal, though its newsroom post and the FY27 brochure
describe that figure with different measures, so quote it with care.[^s2][^s3]

## Limits and gotchas

- **Thresholds are not public.** Neither Salesforce's FY27 pages nor press coverage give numeric criteria for Select or Summit.[^s3][^s5]
- **Old names linger.** Base, Ridge, Crest, Trailblazer Score and Navigator appear in FY26 material and older partner profiles, not in FY27 consulting material.[^s3][^s4]
- **Track scope.** The FY27 overhaul was announced for the consulting track; check AgentExchange ISV rules separately.[^s2][^s5]
- **Fiscal years.** Programme years follow Salesforce's fiscal year, not the calendar or the seasonal release names.[^s2][^s4]

## Why it matters to an architect

When a customer picks an implementation partner, programme status is a quick signal. Under FY27 the more useful
signal is the Competency, because it is tied to certifications, delivered projects and CSAT in a specific area
rather than to overall volume.[^s2][^s3] For architects inside partner firms, the programme turns personal
certifications into firm-level standing, which is why certification counts and voucher supply matter to practice
leads.[^s2][^s3]

## Connections

The programme **has as parts** the gated Salesforce Partner Community (`kt:salesforce-partner-community`), where
partners sign in; Partner Learning Camp (`kt:partner-learning-camp`), its partner-only learning site; and the
Partner Business Org (`kt:partner-business-org`) given to member firms.[^s1][^s4] It **depends on** the Salesforce
Certification Program (`kt:salesforce-certification-program`), because certifications feed Competencies.[^s3]
It **enables** AgentExchange (`kt:agentexchange`) listings for ISV and consulting partners.[^s1] It sits within the
wider Salesforce ecosystem (`kt:salesforce-ecosystem`), beside the open Trailblazer Community
(`kt:trailblazer-community`) and the individual-focused MVP programme (`kt:salesforce-mvp-program`).[^s1][^s3]

## Sources
[^s1]: Trailhead, "Become a Salesforce Partner: Program Insights". https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_learn (accessed 2026-12-27)
[^s2]: Salesforce Newsroom, "Rewarding Value Through the New Salesforce Partner Program" (March 2, 2026). https://www.salesforce.com/news/stories/rewarding-value-through-new-salesforce-partner-program/ (accessed 2026-12-27)
[^s3]: Salesforce, "FY27 Salesforce Consulting Partner Program". https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/partners/readiness/fy27-consulting-partner-program-brochure.pdf (accessed 2026-12-27)
[^s4]: Salesforce, "FY26 Salesforce Partner Program Introduction". https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/partners/readiness/partner-program-launch-introduction.pdf (accessed 2026-12-27)
[^s5]: Salesforce Ben, "Salesforce Massively Overhauls Partner Program" (March 3, 2026). https://www.salesforceben.com/salesforce-massively-overhauls-partner-program/ (accessed 2026-12-27)
