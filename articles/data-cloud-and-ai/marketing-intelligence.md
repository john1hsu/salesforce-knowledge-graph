---
id: kt:marketing-intelligence
type: Product
title: Marketing Intelligence
aliases: [Marketing Intelligence in Marketing Cloud Next, Marketing Cloud Next Marketing Intelligence, MI (Marketing Cloud Next)]
domain: data-cloud-and-ai
summary: >-
  The agentic marketing analytics layer of Marketing Cloud Next, built natively on the Salesforce Platform, that
  ingests paid, owned and CRM data through Data 360 pipelines into a prebuilt marketing semantic model and presents
  performance, attribution and AI recommendations in embedded Tableau Next dashboards.
release: "Winter '27"
status: current
broader: [kt:marketing-cloud-next]
related: [kt:segment-intelligence, kt:campaign-influence, kt:agentforce]
relations:
  - {predicate: dependsOn, object: kt:data-cloud}
  - {predicate: dependsOn, object: kt:tableau-next}
  - {predicate: dependsOn, object: kt:tableau-semantics}
  - {predicate: dependsOn, object: kt:data-streams}
  - {predicate: integratesWith, object: kt:data-spaces}
  - {predicate: contrastsWith, object: kt:marketing-cloud-intelligence}
sources:
  - id: s1
    title: "Set Up Marketing Intelligence for Data-Driven Decisions (AI-Powered Analytics with Marketing Intelligence)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/ai-powered-analytics-with-marketing-intelligence/set-up-marketing-intelligence
    type: official-learning
    accessed: 2027-01-01
  - id: s2
    title: "Connect Your Data for Powerful Marketing Insights (AI-Powered Analytics with Marketing Intelligence)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/ai-powered-analytics-with-marketing-intelligence/connect-your-data-to-marketing-intelligence
    type: official-learning
    accessed: 2027-01-01
  - id: s3
    title: "Unlocking the Power of Marketing Intelligence (Marketing Intelligence in Marketing Cloud Next: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/marketing-intelligence-quick-look/explore-marketing-intelligence
    type: official-learning
    accessed: 2027-01-01
  - id: s4
    title: "Marketing Intelligence Integrations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-mi-integrations.html
    type: official-docs
    accessed: 2027-01-01
  - id: s5
    title: "MC Intelligence Reports Connector"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-mci-reports.html
    type: official-docs
    accessed: 2027-01-01
  - id: s6
    title: "Set Up MC Intelligence Reports for MI"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-set-up-mci-reports-for-mi.html
    type: official-docs
    accessed: 2027-01-01
  - id: s7
    title: "Marketing Analytics Tools"
    publisher: Salesforce
    url: https://www.salesforce.com/marketing/analytics/intelligence/
    type: news
    accessed: 2027-01-01
created: 2027-01-01
---

# Marketing Intelligence

**Marketing Intelligence** (MI) is the analytics and business intelligence layer of Marketing Cloud Next. Trailhead
calls it an agentic marketing analytics solution that brings media platform, CRM and analytics data together.[^s1]
It gives marketers one view of cross-channel performance and spend, with prebuilt dashboards, AI campaign summaries,
goal tracking and single-touch attribution.[^s3] Architecturally it is not a separate SaaS tool: it combines Data
360, Agentforce, Einstein AI and Tableau Next on the Salesforce Platform, and Trailhead states that it runs on
Tableau Next and its semantic layer.[^s1]

## How it works

Data reaches MI through **Data Pipelines** managed from the app's Data Management tab.[^s2] Trailhead describes four
stages: data streams ingest raw data into data lake objects (DLOs), transforms clean it, the result is mapped to
data model objects (DMOs), and those DMOs define the Marketing Intelligence Semantic Model.[^s2] There are three
entry points:

- **Prebuilt API connectors** for paid and analytics platforms; the developer docs list connectors such as Google, Meta Ads, LinkedIn, TikTok Ads, The Trade Desk and YouTube, mapped automatically to the MI data model.[^s4]
- **TotalConnect**, a universal connector for flat files that auto-maps CSV columns to the data model, with an option to automate retrieval from cloud storage such as Amazon S3.[^s2][^s3]
- **MC Intelligence Reports**, a GA batch connector that pulls report data from Marketing Cloud Intelligence through an API service account, then maps it to the semantic model in a deployed pipeline.[^s5][^s6]

Automapping matches field names exactly or fuzzily, resolves synonyms (for example "Spend" to "Media Spend") and
applies templates for delivery, conversion-tag and web-analytics data.[^s2] Attribution is configured separately:
an admin picks a data space, a CRM connection, a lookback window and a first-touch or last-touch model, maps leads
and opportunities, deploys the model, and embeds the Web SDK code on a website conversion event.[^s1]

## Setup and access

Setup runs from the Marketing Intelligence page in Setup. Prerequisites are Data 360 (with Data Governance settings
allowing all Marketing Intelligence objects) and Tableau Next; installation then adds the Tableau Next workspace and
required data spaces before MI is enabled.[^s1] Advanced settings cover business type and industry for benchmarks,
the Einstein LLM Gateway for AI summaries and enrichment, campaign attribution, and Segment Intelligence.[^s1]
Access is role-based: Trailhead names Admin, Data Specialist and Marketing Manager roles, each combining MI
permission sets with matching Data 360, Tableau Next and (for admins) Agentforce permission sets.[^s1]

## Limits and gotchas

- TotalConnect accepts CSV uploads of at most 10 MB, and not every pipeline supports automated retrieval.[^s2]
- Pipelines fail validation on a missing date field, an unmapped primary key such as campaignId, or a missing MediaBuyId, which links campaign data.[^s2]
- MC Intelligence Reports must be CSV with a date field, plus a currency field when they include cost, and the connector is not available in Government Cloud.[^s5][^s6]
- Attribution is single-touch only (first or last touch), so multi-touch needs another tool.[^s1]
- The Feature Manager tab lists Goals, Patterns, Agentforce (including the Paid Media Optimization Agent) and Connectors as beta features that can be toggled.[^s1]

## When to use it (and when not)

MI suits organizations already on Marketing Cloud Next and Data 360 that want paid-media and owned-channel
performance next to CRM outcomes without building their own marketing data model.[^s3] Salesforce positions
Marketing Cloud Intelligence (formerly Datorama) as a separate, enterprise-scale platform for more complex
multi-source analytics; MI is the platform-native option, and the two can be bridged with the MCI Reports
connector.[^s7][^s5] It also requires enabling Data 360 and Tableau Next first, so it is a poor fit for an org
that does not plan to adopt them.[^s1]

## Connections

MI is part of `kt:marketing-cloud-next` and **depends on** `kt:data-cloud` (its pipelines use `kt:data-streams` into
DLOs and DMOs), `kt:tableau-next` and `kt:tableau-semantics`, which supply its dashboards and semantic model.[^s1][^s2]
It **integrates with** `kt:data-spaces`, which scope both setup and attribution models.[^s1] `kt:segment-intelligence`
is one of its features, enabled in Advanced Settings, and `kt:agentforce` powers the Paid Media Optimization
Agent.[^s1][^s3] Its attribution overlaps with CRM-side `kt:campaign-influence`, and it **contrasts with**
`kt:marketing-cloud-intelligence`, the separate Datorama-based analytics platform.[^s7]

## Sources

[^s1]: Trailhead, "Set Up Marketing Intelligence for Data-Driven Decisions". https://trailhead.salesforce.com/content/learn/modules/ai-powered-analytics-with-marketing-intelligence/set-up-marketing-intelligence (accessed 2027-01-01)
[^s2]: Trailhead, "Connect Your Data for Powerful Marketing Insights". https://trailhead.salesforce.com/content/learn/modules/ai-powered-analytics-with-marketing-intelligence/connect-your-data-to-marketing-intelligence (accessed 2027-01-01)
[^s3]: Trailhead, "Unlocking the Power of Marketing Intelligence". https://trailhead.salesforce.com/content/learn/modules/marketing-intelligence-quick-look/explore-marketing-intelligence (accessed 2027-01-01)
[^s4]: Salesforce Developers, "Marketing Intelligence Integrations". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-mi-integrations.html (accessed 2027-01-01)
[^s5]: Salesforce Developers, "MC Intelligence Reports Connector". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-mci-reports.html (accessed 2027-01-01)
[^s6]: Salesforce Developers, "Set Up MC Intelligence Reports for MI". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-set-up-mci-reports-for-mi.html (accessed 2027-01-01)
[^s7]: Salesforce, "Marketing Analytics Tools". https://www.salesforce.com/marketing/analytics/intelligence/ (accessed 2027-01-01)
