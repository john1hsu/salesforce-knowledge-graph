---
id: kt:informatica-intelligent-data-management-cloud
type: Product
title: Informatica Intelligent Data Management Cloud
aliases: [IDMC, Informatica IDMC, Informatica Intelligent Cloud Services, IICS, Informatica Cloud]
domain: integration
summary: >-
  Informatica's cloud data management platform, part of Salesforce since November 2025, that bundles data
  integration and ingestion, application integration, data quality, catalog and governance, MDM and a data marketplace
  around the CLAIRE AI engine, and feeds governed data into Data 360 and Agentforce through native connectors.
release: "Winter '27"
status: current
broader: [kt:middleware-selection, kt:data-governance]
related: [kt:informatica-mdm, kt:data-quality, kt:bulk-api-2, kt:connected-apps, kt:ingestion-api, kt:change-data-capture]
relations:
  - {predicate: acquiredBy, object: kt:salesforce-inc}
  - {predicate: hasPart, object: kt:informatica-mdm}
  - {predicate: integratesWith, object: kt:data-cloud}
  - {predicate: integratesWith, object: kt:mulesoft-anypoint-platform}
  - {predicate: consumedBy, object: kt:agentforce}
  - {predicate: dependsOn, object: kt:connected-apps}
sources:
  - id: s1
    title: "Explore Intelligent Data Management Cloud (Informatica Intelligent Data Management Cloud Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/informatica-intelligent-data-management-cloud-basics/explore-intelligent-data-management-cloud
    type: official-learning
    accessed: 2027-01-02
  - id: s2
    title: "Solve Business Challenges with Intelligent Data Management Cloud Services"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/informatica-intelligent-data-management-cloud-basics/solve-business-challenges-with-intelligent-data-management-cloud-services
    type: official-learning
    accessed: 2027-01-02
  - id: s3
    title: "Understand the Foundations of AI-Driven Data Management (Informatica CLAIRE AI Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/informatica-claire-ai-basics/understand-the-foundations-of-ai-driven-data-management
    type: official-learning
    accessed: 2027-01-02
  - id: s4
    title: "Get to Know Informatica (Informatica: Quick Look)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/quick-look-informatica/get-to-know-informatica-ql
    type: official-learning
    accessed: 2027-01-02
  - id: s5
    title: "Salesforce Completes Acquisition of Informatica"
    publisher: Salesforce
    url: https://www.salesforce.com/news/press-releases/2025/11/18/salesforce-completes-acquisition-of-informatica/
    type: news
    accessed: 2027-01-02
  - id: s6
    title: "Informatica Connector for Salesforce Data 360: Providing Trusted Context for Agentic Enterprise"
    publisher: Informatica (from Salesforce)
    url: https://www.informatica.com/blogs/informatica-connector-for-salesforce-data-360-providing-trusted-context-for-agentic-enterprise.html
    type: partner
    accessed: 2027-01-02
  - id: s7
    title: "Enabling Bulk API ingestion mode (Salesforce Data 360 Connector)"
    publisher: Informatica Online Help
    url: https://onlinehelp.informatica.com/iics/prod/cdi/en/cloud-data-integration-salesforce-data-360-connector/Enabling_Bulk_API_ingestion_mode.html
    type: partner
    accessed: 2027-01-02
  - id: s8
    title: "Troubleshooting a bulk job (Salesforce Connector)"
    publisher: Informatica Documentation
    url: https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/salesforce-connector/troubleshooting/troubleshooting-a-bulk-job.html
    type: partner
    accessed: 2027-01-02
created: 2027-01-02
---

# Informatica Intelligent Data Management Cloud

Informatica Intelligent Data Management Cloud (IDMC) is Informatica's cloud platform for pulling scattered
on-premises, cloud and application data together so it can be governed, found and used.[^s1] Salesforce completed
its acquisition of Informatica on 18 November 2025, taking on its catalog, integration, governance, quality, privacy,
metadata and MDM services and positioning them as the data foundation for Data 360 and Agentforce.[^s5] Trailhead
presents IDMC as one platform rather than a set of point tools, with data flowing into Data 360 without custom
pipelines.[^s4]

## What is in the platform

Trailhead describes IDMC as serverless and cloud-native, scaling up and down on demand, with low-code tooling,
multi-cloud and hybrid support, and security features such as masking.[^s1] Its main services are:[^s1][^s2]

- **Data Integration**, a no-code pipeline builder with a large library of prebuilt connectors to warehouses such as Snowflake and Databricks.[^s2]
- **Cloud Data Ingestion and Replication (CDIR)**, a high-speed service that uses change data capture to keep databases, files, streams and apps in sync.[^s2]
- **Application Integration**, for event-driven connections between cloud services, on-premises systems and APIs.[^s2]
- **Data Quality**, which fixes typos and duplicates, applies custom cleansing rules and verifies addresses against postal data.[^s2]
- **Cloud Data Governance and Catalog (CDGC)**, which scans sources, keeps a business glossary, traces lineage and scores data quality.[^s2]
- **Master Data Management** with Customer 360, Product 360, Supplier 360 and Reference 360 applications (see `kt:informatica-mdm`).[^s2]
- **Data Marketplace**, a self-service shop for curated data products with request and approval workflows.[^s2]

At the centre sits **CLAIRE**, the AI engine behind IDMC.[^s3] It catalogs and maps data automatically, spots PII,
generates mappings and SQL from a plain-English description, profiles all the data for anomalies, and matches
identities such as "Jon Doe" and "Jonathan Doe" into one golden record.[^s3] CLAIRE GPT adds a chat interface for
discovery and pipeline building, and CLAIRE Copilot automates routine tasks such as quality monitoring.[^s2][^s3]

## How it connects to Salesforce

IDMC reaches Salesforce through connectors. The native **Salesforce Data 360 connector** talks to Data 360's REST
interface: you create a connected app in Salesforce and enter its consumer key and secret in Informatica, and the
connection then uses OAuth over SSL to read, write and transform Data 360 data.[^s6] Informatica pitches it for
loading on-premises, cloud, IoT and streaming data into Data 360, including streaming transactional updates.[^s6]
For large loads, the connector's Bulk API ingestion mode is switched on per Secure Agent by setting
`INFA_DTM_STAGING_ENABLED_CONNECTORS` to the connector's plugin ID, 645402, under the Data Integration Server service.[^s7]

The separate **Salesforce connector** for CRM objects supports Salesforce's Bulk API and Bulk API 2.0; Informatica notes
that Bulk API 2.0 can be slower for reads and writes.[^s8] By default, unfinished bulk batches are retried 15 times for
queries and 10 times for uploads, controlled by a Secure Agent JVM option.[^s8]

## Limits and gotchas

- **Two runtimes to manage.** Connector settings such as Bulk API ingestion live on the Secure Agent, so a platform admin must change agent configuration before a mapping can use them.[^s7][^s8]
- **It runs outside the org.** IDMC pipelines consume Salesforce API calls and authenticate through a connected app, so plan integration users and API limits as for any middleware.[^s6][^s8]
- **Keep a human in the loop.** CLAIRE automates mapping and matching, but Trailhead frames its output as recommendations for people to review.[^s3]

## When to use it (and when not)

Choose IDMC when the job is data-centric: bulk and CDC replication, cleansing, cataloging, lineage and mastering data
from many systems before it reaches Data 360 or agents.[^s2][^s5] For API-led application integration and
orchestration, Salesforce pairs it with MuleSoft, describing the two together as an end-to-end integration
offering.[^s5] For simple loads from one source, Data 360's own connectors and the Ingestion API may be enough.[^s4][^s6]

## Connections

IDMC was `acquiredBy` `kt:salesforce-inc` and `hasPart` `kt:informatica-mdm`, whose golden records it builds with its
quality and integration services.[^s2][^s5] It `integratesWith` `kt:data-cloud` through the Data 360 connector, which
`dependsOn` `kt:connected-apps` for OAuth, and it is `consumedBy` `kt:agentforce` as a trusted data source.[^s5][^s6]
It `integratesWith` `kt:mulesoft-anypoint-platform`, splitting data integration from API management.[^s5] It sits
under `kt:middleware-selection` as a middleware option and under `kt:data-governance` through CDGC, and it relates to
`kt:data-quality`, `kt:bulk-api-2`, `kt:ingestion-api` and `kt:change-data-capture`.[^s2][^s8]

## Sources

[^s1]: Salesforce Trailhead, "Explore Intelligent Data Management Cloud". https://trailhead.salesforce.com/content/learn/modules/informatica-intelligent-data-management-cloud-basics/explore-intelligent-data-management-cloud (accessed 2027-01-02)
[^s2]: Salesforce Trailhead, "Solve Business Challenges with Intelligent Data Management Cloud Services". https://trailhead.salesforce.com/content/learn/modules/informatica-intelligent-data-management-cloud-basics/solve-business-challenges-with-intelligent-data-management-cloud-services (accessed 2027-01-02)
[^s3]: Salesforce Trailhead, "Understand the Foundations of AI-Driven Data Management". https://trailhead.salesforce.com/content/learn/modules/informatica-claire-ai-basics/understand-the-foundations-of-ai-driven-data-management (accessed 2027-01-02)
[^s4]: Salesforce Trailhead, "Get to Know Informatica". https://trailhead.salesforce.com/content/learn/modules/quick-look-informatica/get-to-know-informatica-ql (accessed 2027-01-02)
[^s5]: Salesforce, "Salesforce Completes Acquisition of Informatica" (press release, 18 November 2025). https://www.salesforce.com/news/press-releases/2025/11/18/salesforce-completes-acquisition-of-informatica/ (accessed 2027-01-02)
[^s6]: Informatica (from Salesforce), "Informatica Connector for Salesforce Data 360: Providing Trusted Context for Agentic Enterprise" (16 June 2026). https://www.informatica.com/blogs/informatica-connector-for-salesforce-data-360-providing-trusted-context-for-agentic-enterprise.html (accessed 2027-01-02)
[^s7]: Informatica Online Help, "Enabling Bulk API ingestion mode". https://onlinehelp.informatica.com/iics/prod/cdi/en/cloud-data-integration-salesforce-data-360-connector/Enabling_Bulk_API_ingestion_mode.html (accessed 2027-01-02)
[^s8]: Informatica Documentation, "Troubleshooting a bulk job". https://docs.informatica.com/integration-cloud/data-integration-connectors/current-version/salesforce-connector/troubleshooting/troubleshooting-a-bulk-job.html (accessed 2027-01-02)
