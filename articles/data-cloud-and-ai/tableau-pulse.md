---
id: kt:tableau-pulse
type: Feature
title: Tableau Pulse
aliases: [Pulse metrics, Tableau Pulse metrics]
domain: data-cloud-and-ai
summary: >-
  Tableau Cloud's metrics layer: Creators publish metric definitions on published data sources, users follow
  filtered metrics, and an insights engine sends personalised digests by email, Slack or Microsoft Teams, with
  optional AI summaries through the Einstein Trust Layer.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-semantics, kt:tableau-next, kt:crm-analytics, kt:salesforce-analytics]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: integratesWith, object: kt:slack-platform}
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
  - {predicate: hasPart, object: kt:tableau-agent}
sources:
  - id: s1
    title: "About Tableau Pulse"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/pulse_about.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "Create Metrics with Tableau Pulse"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/pulse_create_metrics.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Set Up Your Site for Tableau Pulse"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-gb/pulse_set_up.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "Work with AI-Powered Insights (Business Metrics Insights with Tableau Pulse)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/business-metrics-insights-with-tableau-pulse/work-with-ai-powered-insights
    type: official-learning
    accessed: 2026-12-21
  - id: s5
    title: "Learn How to Get Data Insights for Your Business (Business Metrics Insights with Tableau Pulse)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/business-metrics-insights-with-tableau-pulse/learn-how-to-get-data-insights-for-your-business
    type: official-learning
    accessed: 2026-12-21
created: 2026-12-21
---

# Tableau Pulse

Tableau Pulse is the metrics and insights experience of Tableau Cloud. Instead of asking business users to open dashboards, it lets them follow individual metrics and pushes personalised insights about those metrics to them in email, Slack and Microsoft Teams digests. From a digest a user can open the metric's detail page on Tableau Cloud or in Tableau Mobile for guided analysis of what drove a change.[^s1][^s5] Tableau documents Pulse as a Tableau Cloud feature.[^s1]

## How it works

**Metric definitions and metrics.** A Creator builds a *metric definition* on a published data source. The definition is the single source of truth: it holds the measure and its aggregation, the time dimension, the comparison period, the filters viewers may adjust, number format, goals, and whether a rising value is favourable, unfavourable or neutral.[^s2] Users never follow a definition directly. They follow *metrics*, and each change of filter or time option on a definition creates a new metric; the first metric has no filters.[^s2] Definition-level filters (for example, excluding returned orders from net sales) apply to every metric and cannot be changed by viewers.[^s2]

**Insights.** An insights engine scans each followed metric and answers questions such as how it changed since the last period or the same period last year, how it is trending, which factors drive it, whether the value is unusually high or low, whether the trend recently shifted, and which records are outliers.[^s4] The first 20 adjustable filter fields also act as insight dimensions; fields beyond 20 still filter but are not used for insights or breakdowns.[^s2] Correlated-metric insights consider up to five candidate definitions and appear only when the correlation coefficient is 0.7 or greater.[^s2] Users can drill into suggested questions, which answer with auto-generated visualisations, or type a free-text question.[^s4]

**Digests and delivery.** Admins choose which channels (email, Slack, Teams) are allowed and set the digest schedule. The schedule sets when generation starts, not when mail arrives; Tableau warns that generation and sending can take more than an hour.[^s3] Metrics can also be embedded in web pages through the Embedding API.[^s2]

## AI and trust

Detecting insights is statistical, not generative: Tableau states that AI in Tableau plays no part in identifying the insights.[^s3] Generative AI is used for optional layers, each off by default and separate from the deployment switch: metric insight summaries, better semantic matching for Ask questions, and Tableau Agent in Pulse.[^s3] These run through the Einstein Trust Layer, Pulse does not train models on site data, and checks stop summaries from altering numbers.[^s3][^s4] Enhanced Q&A (Discover) has been renamed Tableau Agent in Pulse; it is a Tableau+ capability and needs a Salesforce org connected to Tableau Cloud with Einstein generative AI set up.[^s3] When a user follows two or more metrics and AI is on, the digest opens with a summary of the most significant changes.[^s4]

## Limits and gotchas

- The Pulse site setting is off by default; it can be limited to a group, but that group restriction does not apply to API and embedded callers.[^s3]
- Only Creator, Site Administrator Explorer and Explorer (can publish) roles can create definitions, and they also need the Create Metric Definitions capability on the data source.[^s2][^s3]
- Viewing a metric needs Connect and View on the published data source; row-level security on that source is respected, but project permissions do not govern metrics.[^s3]
- Pulse never prompts for database sign-in, so the data source needs embedded or saved credentials, SSO, or no sign-in.[^s3]
- Deleting a definition deletes all its metrics, and removing a field used by a definition breaks its metrics until the definition is edited.[^s2][^s3]
- A definition allows up to 5 links, 10 tags and 20 dimension links, with up to 3 dimensions inserted per link URL.[^s2]
- Legacy Tableau Metrics were retired on Tableau Cloud in February 2024 and do not carry over to Pulse.[^s3]
- The standalone Pulse for Salesforce app is listed as no longer for sale; a Pulse Lightning web component remains.[^s1]

## When to use it

Use Pulse when the audience needs a few governed KPIs pushed into the tools they already use, with automatic explanations of change. Use dashboards in Tableau, or CRM Analytics inside Salesforce, when users need open-ended visual exploration rather than followed metrics.[^s1][^s5]

## Connections

Pulse is `partOf` and sits under `kt:tableau`, within the wider `kt:salesforce-analytics` family.[^s1] It `integratesWith` `kt:slack-platform` for digests and sharing, and `dependsOn` `kt:einstein-trust-layer` for its generative summaries.[^s3][^s5] Its Q&A layer is `kt:tableau-agent` in Pulse.[^s3] It is related to `kt:tableau-semantics` and `kt:tableau-next`, the Salesforce-native semantic and analytics layers, and to `kt:crm-analytics` as an in-CRM alternative for analysis.[^s1]

## Sources

[^s1]: Tableau (Salesforce), "About Tableau Pulse". https://help.tableau.com/current/online/en-us/pulse_about.htm (accessed 2026-12-21)
[^s2]: Tableau (Salesforce), "Create Metrics with Tableau Pulse". https://help.tableau.com/current/online/en-us/pulse_create_metrics.htm (accessed 2026-12-21)
[^s3]: Tableau (Salesforce), "Set Up Your Site for Tableau Pulse". https://help.tableau.com/current/online/en-gb/pulse_set_up.htm (accessed 2026-12-21)
[^s4]: Trailhead, "Work with AI-Powered Insights". https://trailhead.salesforce.com/content/learn/modules/business-metrics-insights-with-tableau-pulse/work-with-ai-powered-insights (accessed 2026-12-21)
[^s5]: Trailhead, "Learn How to Get Data Insights for Your Business". https://trailhead.salesforce.com/content/learn/modules/business-metrics-insights-with-tableau-pulse/learn-how-to-get-data-insights-for-your-business (accessed 2026-12-21)
