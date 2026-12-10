---
id: kt:segment-intelligence
type: Feature
title: Segment Intelligence
aliases: [Cross-Channel Segment Intelligence, Cross-Channel Segment Intelligence Dashboard, Segment Intelligence dashboard]
domain: data-cloud-and-ai
summary: >-
  A Marketing Intelligence feature in Marketing Cloud Next that links Data 360 segments to campaign performance,
  using a Cross-Channel Segment Intelligence dashboard to compare how activated audiences perform across paid media
  (such as Google Ads and Meta) and owned channels (such as email and SMS).
release: "Winter '27"
status: current
broader: [kt:marketing-intelligence]
related: [kt:marketing-cloud-next, kt:data-cloud-activation, kt:calculated-insights, kt:tableau-next]
relations:
  - {predicate: dependsOn, object: kt:data-cloud-segmentation}
  - {predicate: dependsOn, object: kt:data-cloud}
  - {predicate: dependsOn, object: kt:salesforce-crm-connector}
sources:
  - id: s1
    title: "Set Up Marketing Intelligence"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=mktg.mc_mi_setup.htm&type=5
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "Dashboards in Marketing Intelligence"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=mktg.mc_mi_marketing_analytics.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "Marketing Intelligence in Marketing Cloud Next"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=mktg.mc_mi_marketing_intelligence.htm&type=5
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Visualize and Act On Your Marketing Data (AI-Powered Analytics with Marketing Intelligence)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/ai-powered-analytics-with-marketing-intelligence/visualize-and-act-on-your-marketing-data
    type: official-learning
    accessed: 2026-12-10
  - id: s5
    title: "Explore Marketing Cloud Next Use Cases (Marketing Cloud Next Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-next-basics/explore-marketing-cloud-next-use-cases
    type: official-learning
    accessed: 2026-12-10
  - id: s6
    title: "Setup Marketing Intelligence (Marketing Cloud Partner Workshops)"
    publisher: Salesforce
    url: https://partnerworkshops.salesforce.com/workshops/marketing-intelligence/setup-intelligence.html
    type: official-learning
    accessed: 2026-12-10
  - id: s7
    title: "Limits in Marketing Intelligence"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=mktg.mc_mi_limits.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-10
created: 2026-12-10
---

# Segment Intelligence

**Segment Intelligence** is a feature of Marketing Intelligence, the analytics layer of Marketing Cloud Next, that
connects Data 360 segments with campaign performance data so marketers can see which audiences actually convert.
Salesforce's partner workshop describes it as delivering audience-level performance insight across paid media
channels.[^s6] It is not a segmentation tool: segments are still built in Data 360, and Segment Intelligence measures
what happens to them after they are activated.[^s4][^s6]

## What it shows

Marketing Intelligence groups its dashboards by type of analysis: Anchor Campaign overviews, touch-based attribution,
funnel-based attribution, and Cross-Channel Segment Intelligence. The last is the only segment-focused dashboard. It
combines paid channels, with Meta and Google given as examples, and owned channels, with email and SMS given as
examples, into one view of audience performance across segments.[^s2] Trailhead describes it as showing how Data 360
segments perform once they are activated to platforms such as Google Ads or Facebook Ads, with a Segment Summary that
compares segments so teams can refine targeting.[^s4]

The dashboard sits in the Marketing Analytics tab alongside Performance Overview, Channel Analytics (click-through
rate, cost per click and cost per acquisition for Facebook and Google Ads) and the attribution dashboard.[^s4]
Salesforce positions these prebuilt dashboards, including segment intelligence, as a way to see campaign return on
investment in one place, and notes that segment performance across activations can be measured with calculated
insights.[^s5]

## How it works and setup

Marketing Intelligence runs on Data 360 and Tableau. Its Unified Marketing Intelligence Semantic Data Model joins paid
media, owned-channel engagement and CRM data in one semantic layer that the dashboards query.[^s3] Paid media data
arrives through automated connectors or data pipelines built with a predefined API connector or TotalConnect.[^s3]

Setup follows the Marketing Intelligence sequence. An admin with the Marketing Intelligence Admin permission turns on
Data 360, confirms data governance settings, turns on Tableau Next, deploys the semantic data model to a data space
(one semantic model per data space), and turns on Marketing Intelligence.[^s1] Segment Intelligence is then an optional
step under **Advanced Settings**: choose a Salesforce org and click Install. If no org is connected yet, Salesforce
points admins to the Salesforce CRM Connector first.[^s1][^s6] Marketing Intelligence setup is documented for
Developer, Enterprise, Performance and Unlimited editions.[^s1]

## Limits and gotchas

- The published Marketing Intelligence limits cover harmonization, data pipelines and Data Guardian, for example 1,000 ad accounts per pipeline; none is specific to segments.[^s7]
- Segment Intelligence only reports on audiences that were activated; an unpublished or unactivated segment has no downstream performance to show.[^s4][^s5]
- It depends on paid media and owned-channel data reaching the semantic model, so pipeline alerts on the Marketing Intelligence home page are worth watching.[^s3][^s4]
- In Government Cloud, the Google Ads and Meta Ads connectors are FedRAMP High only, which affects which paid channels can feed the dashboard.[^s3]

## When to use it

Use Segment Intelligence when the question is "which audience performed best?" rather than "which campaign or channel
performed best?". Channel Analytics and the attribution dashboards answer channel and touchpoint questions, while
Segment Intelligence compares the segments themselves across paid and owned channels, closing the loop between
segmentation and spend.[^s2][^s4] Organizations without Marketing Intelligence can still approximate segment-level
measurement with calculated insights in Data 360.[^s5]

## Connections

Segment Intelligence is a narrower feature of `kt:marketing-intelligence`, which belongs to
`kt:marketing-cloud-next`.[^s1][^s3] It **depends on** `kt:data-cloud-segmentation` for the audiences it measures and
on `kt:data-cloud` as the data platform, and it measures audiences after `kt:data-cloud-activation`.[^s4][^s5]
Installing it **depends on** a connected org through the `kt:salesforce-crm-connector`.[^s1] It is related to
`kt:calculated-insights`, the Data 360 mechanism Salesforce cites for measuring segment performance across
activations, and to `kt:tableau-next`, which Marketing Intelligence setup turns on.[^s1][^s5]

## Sources

[^s1]: Salesforce Help, "Set Up Marketing Intelligence". https://help.salesforce.com/s/articleView?language=en_US&id=mktg.mc_mi_setup.htm&type=5 (accessed 2026-12-10)
[^s2]: Salesforce Help, "Dashboards in Marketing Intelligence". https://help.salesforce.com/s/articleView?id=mktg.mc_mi_marketing_analytics.htm&language=en_US&type=5 (accessed 2026-12-10)
[^s3]: Salesforce Help, "Marketing Intelligence in Marketing Cloud Next". https://help.salesforce.com/s/articleView?language=en_US&id=mktg.mc_mi_marketing_intelligence.htm&type=5 (accessed 2026-12-10)
[^s4]: Trailhead, "Visualize and Act On Your Marketing Data". https://trailhead.salesforce.com/content/learn/modules/ai-powered-analytics-with-marketing-intelligence/visualize-and-act-on-your-marketing-data (accessed 2026-12-10)
[^s5]: Trailhead, "Explore Marketing Cloud Next Use Cases". https://trailhead.salesforce.com/content/learn/modules/marketing-cloud-next-basics/explore-marketing-cloud-next-use-cases (accessed 2026-12-10)
[^s6]: Salesforce, "Setup Marketing Intelligence (Marketing Cloud Partner Workshops)". https://partnerworkshops.salesforce.com/workshops/marketing-intelligence/setup-intelligence.html (accessed 2026-12-10)
[^s7]: Salesforce Help, "Limits in Marketing Intelligence". https://help.salesforce.com/s/articleView?id=mktg.mc_mi_limits.htm&language=en_US&type=5 (accessed 2026-12-10)
