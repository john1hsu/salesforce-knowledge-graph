---
id: kt:unified-knowledge
type: Feature
title: Unified Knowledge
aliases: [Salesforce Unified Knowledge, Unified Knowledge for Service, third-party knowledge import]
domain: data-cloud-and-ai
summary: >-
  A Service Cloud feature, built on Zoomin connectors, that imports articles from third-party knowledge systems
  such as SharePoint, Confluence and Google Docs into Lightning Knowledge as read-only content, so agents,
  customers and Einstein generative AI can search and ground answers in one knowledge base.
release: "Winter '27"
status: current
broader: [kt:knowledge-base]
related: [kt:service-cloud, kt:unstructured-data-in-data-cloud, kt:retrieval-augmented-generation-in-salesforce, kt:agentforce-data-library]
relations:
  - {predicate: dependsOn, object: kt:data-categories}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: alternativeTo, object: kt:enterprise-knowledge}
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
sources:
  - id: s1
    title: "Get Started with Unified Knowledge (Unified Knowledge Quick Look, Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/unified-knowledge-quick-look/get-started-with-unified-knowledge
    type: official-learning
    accessed: 2026-12-11
  - id: s2
    title: "Enterprise Knowledge: Centralize Search and AI Answers (Trailhead unit)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-quick-look/get-to-know-enterprise-knowledge
    type: official-learning
    accessed: 2026-12-11
  - id: s3
    title: "Salesforce Announces Unified Knowledge, Helping Service Organizations Use Third-Party Data to Power Generative AI and Self-Service Experiences"
    publisher: Salesforce Newsroom
    url: https://www.salesforce.com/news/stories/unified-knowledge-news/
    type: news
    accessed: 2026-12-11
  - id: s4
    title: "Introducing Enterprise Knowledge powered by Data Cloud"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-enterprise-knowledge-data-cloud-unstructured-data/
    type: official-blog
    accessed: 2026-12-11
created: 2026-12-11
---

# Unified Knowledge

Unified Knowledge brings articles that live outside Salesforce into Salesforce Knowledge, so service agents and customers can search internal and third-party content from one place. The same imported content also grounds Einstein for Service generative AI, bots and self-service experiences.[^s1] Salesforce announced it in May 2024 as an open beta, offered at no extra cost to orgs with Service Cloud Unlimited Edition, Einstein 1 Service Edition or the Knowledge add-on.[^s3]

## How it works

The connectors come from Zoomin, a company Salesforce partnered with to build the feature and later acquired; admins choose connectors in Salesforce Setup and never configure anything inside Zoomin itself.[^s1][^s3][^s4] Sources named in Salesforce material include Microsoft SharePoint, Atlassian Confluence, Google Docs or Google Drive, and company websites crawled through sitemaps.[^s1][^s3]

Setup follows four steps: review and prepare the third-party articles, gather credentials and attributes for each source, configure Unified Knowledge in Setup, and review the imported articles in Lightning Knowledge.[^s1] After a connector is added, an article import job is queued; the first import can take several hours or run overnight, and the Unified Knowledge Setup page shows the queue and each job's status.[^s1]

Imported content lands in Lightning Knowledge in a read-only HTML or PDF format, so authoring stays in the source system. After the initial load, connectors resynchronize every 1 to 2 hours, and sitemap sources every 12 hours.[^s1] Because the content becomes Knowledge records, existing Knowledge search, data-category visibility and channels apply to it.[^s1]

## Requirements and gotchas

- **Licensing:** the org needs the Knowledge add-on license, Knowledge User licenses, Lightning Knowledge enabled and any data categories the import maps to.[^s1]
- **Trial:** the feature is offered as a free 90-day trial; extending it beyond that goes through the Salesforce account executive.[^s1]
- **Read-only copies:** edits made in Salesforce are not the source of truth, so fix content in SharePoint, Confluence or the website and let the sync pick it up.[^s1]
- **Latency:** expect hours, not minutes, for the first import, and up to the 1–2 hour (or 12-hour sitemap) sync window for later changes to appear.[^s1]

## Unified Knowledge vs. Enterprise Knowledge

After acquiring Zoomin, Salesforce began folding its technology into the Data Cloud (Data 360) unstructured-data pipeline as Enterprise Knowledge, which chunks external content, turns it into vector embeddings and indexes it so Agentforce can retrieve the most relevant passages.[^s4] Trailhead describes Enterprise Knowledge as more than a rename of Unified Knowledge: it keeps a harmonized, indexed copy of external content in Data 360 instead of importing it as Knowledge articles, and shows it alongside native articles in a separate related list.[^s2] Enterprise Knowledge needs Data 360 and is available in Enterprise, Performance, Unlimited and Developer editions with the Knowledge add-on.[^s2] Choose Unified Knowledge when the goal is simply to surface third-party articles inside Lightning Knowledge; choose Enterprise Knowledge when the org runs Data 360 and wants vector-based retrieval for Agentforce.[^s1][^s2]

## Connections

Unified Knowledge sits under `kt:knowledge-base` because it writes its output into Lightning Knowledge, and it inherits `kt:data-categories` for visibility.[^s1] It is part of the `kt:service-cloud` knowledge story and grounds generative answers through the `kt:einstein-trust-layer`, on which Einstein for Service AI is built.[^s3] Its imported content feeds `kt:agentforce` and bots, which is retrieval-augmented generation in practice (`kt:retrieval-augmented-generation-in-salesforce`).[^s1][^s3] The Data 360 route for the same problem — ingesting external documents as `kt:unstructured-data-in-data-cloud` and exposing them through an `kt:agentforce-data-library` or `kt:enterprise-knowledge` — is the alternative to weigh against it.[^s2][^s4]

## Sources
[^s1]: Trailhead, "Get Started with Unified Knowledge". https://trailhead.salesforce.com/content/learn/modules/unified-knowledge-quick-look/get-started-with-unified-knowledge (accessed 2026-12-11)
[^s2]: Trailhead, "Enterprise Knowledge: Centralize Search and AI Answers". https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-quick-look/get-to-know-enterprise-knowledge (accessed 2026-12-11)
[^s3]: Salesforce Newsroom, "Salesforce Announces Unified Knowledge…" (May 6, 2024). https://www.salesforce.com/news/stories/unified-knowledge-news/ (accessed 2026-12-11)
[^s4]: Salesforce, "Introducing Enterprise Knowledge powered by Data Cloud" (July 25, 2025). https://www.salesforce.com/blog/salesforce-enterprise-knowledge-data-cloud-unstructured-data/ (accessed 2026-12-11)
