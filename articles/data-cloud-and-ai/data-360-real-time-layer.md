---
id: kt:data-360-real-time-layer
type: Feature
title: Data 360 Real-Time Layer
aliases: [real-time layer, Data Cloud real-time layer, Sub-Second Real-Time, SSRT, Data 360 sub-second real-time, real-time features in Data 360]
domain: data-cloud-and-ai
summary: >-
  The millisecond-latency processing tier of Data 360 (formerly Data Cloud) that ingests web, mobile and streaming
  Ingestion API events into real-time data graphs and runs real-time identity resolution, calculated insights,
  segments and data actions on them, alongside the slower batch and streaming lakehouse layer.
release: "Winter '27"
status: current
broader: [kt:data-cloud]
related: [kt:streaming-insights, kt:salesforce-interactions-sdk, kt:calculated-insights, kt:data-cloud-segmentation]
relations:
  - {predicate: dependsOn, object: kt:data-graphs}
  - {predicate: dependsOn, object: kt:identity-resolution}
  - {predicate: integratesWith, object: kt:ingestion-api}
  - {predicate: enables, object: kt:data-actions}
sources:
  - id: s1
    title: "Explore Real-Time Features in Data 360"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/real-time-use-cases-in-data-cloud/explore-real-time-features-in-data-cloud
    type: official-learning
    accessed: 2026-12-08
  - id: s2
    title: "Real-Time Ingestion (Data 360 Ingestion API Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-ref/guide/c360a-real-time-ingestion-api.html
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Get to Know Data Graphs"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud/get-to-know-data-graphs-1
    type: official-learning
    accessed: 2026-12-08
  - id: s4
    title: "How to Power Customer Experiences with AI and Sub-Sec E2E Real-Time Data Sync"
    publisher: Salesforce
    url: https://www.salesforce.com/eu/blog/sub-second-real-time/
    type: official-blog
    accessed: 2026-12-08
  - id: s5
    title: "Enhancing Customer Experiences with Real-Time Identity Resolution at Salesforce"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/real-time-identity-resolution/
    type: official-blog
    accessed: 2026-12-08
created: 2026-12-08
---

# Data 360 Real-Time Layer

The **real-time layer** is the part of Data 360 (Data Cloud before its October 2025 rebrand) that processes customer
events in milliseconds rather than minutes or hours.[^s3][^s4] Salesforce markets it as *Sub-Second Real-Time*:
events from websites and mobile apps go to a beacon server and then split into two paths, a real-time layer that acts
in milliseconds and a lakehouse layer that handles batch and streaming data. The real-time results are later reprocessed
with the batch data so both views stay consistent.[^s4] Salesforce announced the capability as available to all
customers in October 2024.[^s4]

## Components

Trailhead describes six capabilities that make up the layer, each working in milliseconds:[^s1][^s4]

- **Real-time data graphs**: precalculated, continuously refreshed profiles (for example a customer 360 built on the unified individual DMO).[^s1]
- **Real-time ingestion and transforms**: events from a web or mobile app data stream or the Ingestion API, mapped to DMOs that belong to a real-time graph.[^s1][^s2]
- **Real-time identity resolution**: match rules that link an anonymous or known visitor to a unified profile during the session.[^s1][^s5]
- **Real-time calculated insights**: metrics such as lifetime value or visit history, computed over a real-time data graph.[^s1][^s4]
- **Real-time segments**: audience membership evaluated against a real-time data graph instead of a scheduled segment run.[^s1]
- **Real-time data actions**: a custom real-time Data 360 event that can start a flow in Flow Builder or another channel.[^s1][^s4]

The real-time data graph is the foundation: Trailhead states that the other real-time capabilities require one.[^s1]
A standard data graph refreshes with a delay of minutes to hours, while a real-time graph updates instantly, which
suits in-session recommendations, live monitoring, instant notifications and fraud detection.[^s3]

## How ingestion works

Real-time ingestion accepts Web SDK, Mobile SDK and server-to-server events sent through existing Ingestion API
integrations. Salesforce states that 95% of events finish end-to-end ingestion, through real-time layer activation,
in roughly 500 milliseconds under the Sub-Second Real-Time profile, with performance varying by source, network,
volume and configuration.[^s2] The data lake object that an Ingestion API stream writes to must map to a DMO that is a
member of a real-time data graph; real-time ingestion is on by default for new real-time graphs and can be turned off
from the Real-Time Consumption Limits page when creating the graph.[^s2]

Real-time identity resolution shows the payoff. In Salesforce's loyalty-card example, an SDK request carrying a device
ID and loyalty ID is transformed into Individual and Party Identification objects, matched and merged into the profile
graph in under 100 milliseconds.[^s5]

## Limits and gotchas

- **Licensing**: the Real-Time Data Graph option is available only with the purchase of the Real-Time SKU.[^s3]
- **Streaming only**: bulk Ingestion API loads are not processed in real time; only streaming ingestion is supported.[^s2]
- **Keys matter**: objects without a foreign key qualifier mapped to the real-time graph's primary DMO fall back to the standard pipeline.[^s2]
- **No real-time deletes**: data can only be appended or updated in real time; deletes, and old records on upsert, go through the standard pipeline.[^s2]
- **Billing**: usage is metered on SSRT events and API usage type, charged against the Data 360 Services card.[^s2]
- **Simpler definitions**: real-time processing is limited to simple, event-oriented definitions, so not every batch insight or rule runs in real time.[^s4]
- **Non-SDK sources lag**: data arriving outside the Web or Mobile SDK still waits on batch ingestion, hourly identity resolution and graph rebuilds, so matching can take hours.[^s5]
- **Exact matching**: real-time match rules evaluate fuzzy rules as exact matches, so batch resolution may still merge profiles that real time missed.[^s5]

## When to use it

Use the real-time layer when a decision must happen inside the customer's session: a product recommendation on the
next page view, recognising a loyalty member at a kiosk, or opening a service case the moment telemetry signals a
problem.[^s1][^s2][^s5] For minute-scale windowed aggregates, streaming insights are cheaper; for historical analytics
and large segments, the batch lakehouse layer remains the right tool.[^s3][^s4]

## Connections

- **broader** `kt:data-cloud`: the real-time layer is one processing tier of the Data 360 platform.[^s4]
- **dependsOn** `kt:data-graphs`: every real-time capability is built on a real-time data graph.[^s1]
- **dependsOn** `kt:identity-resolution`: real-time match rules extend identity resolution to in-session events.[^s5]
- **integratesWith** `kt:ingestion-api`: server-to-server events reach the layer through streaming Ingestion API calls.[^s2]
- **enables** `kt:data-actions`: real-time data actions start flows and other workflows from in-session events.[^s1]
- **related** `kt:salesforce-interactions-sdk`, `kt:streaming-insights`, `kt:calculated-insights` and `kt:data-cloud-segmentation`: the web event source and the near-real-time and batch counterparts of real-time insights and segments.[^s1][^s4]

## Sources

[^s1]: Trailhead, "Explore Real-Time Features in Data 360". https://trailhead.salesforce.com/content/learn/modules/real-time-use-cases-in-data-cloud/explore-real-time-features-in-data-cloud (accessed 2026-12-08)
[^s2]: Salesforce Developers, "Real-Time Ingestion", Data 360 Ingestion API Reference. https://developer.salesforce.com/docs/data/data-cloud-ref/guide/c360a-real-time-ingestion-api.html (accessed 2026-12-08)
[^s3]: Trailhead, "Get to Know Data Graphs". https://trailhead.salesforce.com/content/learn/modules/data-graphs-in-data-cloud/get-to-know-data-graphs-1 (accessed 2026-12-08)
[^s4]: Salesforce blog, "How to Power Customer Experiences with AI and Sub-Sec E2E Real-Time Data Sync". https://www.salesforce.com/eu/blog/sub-second-real-time/ (accessed 2026-12-08)
[^s5]: Salesforce blog, "Enhancing Customer Experiences with Real-Time Identity Resolution at Salesforce". https://www.salesforce.com/blog/real-time-identity-resolution/ (accessed 2026-12-08)
