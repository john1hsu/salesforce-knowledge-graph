---
id: kt:enterprise-knowledge
type: Feature
title: Enterprise Knowledge
aliases: [Salesforce Enterprise Knowledge, Enterprise Knowledge component, Enterprise Knowledge Articles]
domain: data-cloud-and-ai
summary: >-
  A Service Cloud feature that extends Lightning Knowledge with external content ingested, harmonized and
  vector-indexed in Data 360, so reps get one search across Salesforce and third-party sources and Agentforce can
  generate grounded answers from both.
release: "Winter '27"
status: current
broader: [kt:knowledge-base, kt:unstructured-data-in-data-cloud]
related: [kt:vector-search-in-data-cloud, kt:retrieval-augmented-generation-in-salesforce, kt:service-cloud, kt:data-streams]
relations:
  - {predicate: dependsOn, object: kt:data-cloud}
  - {predicate: alternativeTo, object: kt:unified-knowledge}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: consumedBy, object: kt:agentforce-data-library}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
  - {predicate: dependsOn, object: kt:agentforce-coworker}
sources:
  - id: s1
    title: "Enterprise Knowledge: Centralize Search and AI Answers (Get to Know Enterprise Knowledge)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-quick-look/get-to-know-enterprise-knowledge
    type: official-learning
    accessed: 2026-12-28
  - id: s2
    title: "Enable Enterprise Knowledge for Unified Support Search (Get Started with Enterprise Knowledge)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-setup/get-started-with-enterprise-knowledge
    type: official-learning
    accessed: 2026-12-28
  - id: s3
    title: "Harmonize External Content into One Unified Schema (Harmonize Content with Data 360)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-setup/harmonize-content-with-data-360
    type: official-learning
    accessed: 2026-12-28
  - id: s4
    title: "Configure Search Index and Custom Query for Knowledge"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-setup/set-up-search-index-and-query-configuration
    type: official-learning
    accessed: 2026-12-28
  - id: s5
    title: "Add Enterprise Knowledge to the Case Lightning Page"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-setup/add-enterprise-knowledge-to-the-case-page
    type: official-learning
    accessed: 2026-12-28
  - id: s6
    title: "Introducing Enterprise Knowledge powered by Data Cloud"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-enterprise-knowledge-data-cloud-unstructured-data/
    type: official-blog
    accessed: 2026-12-28
created: 2026-12-28
---

# Enterprise Knowledge

Enterprise Knowledge extends Salesforce Knowledge so that native Knowledge articles and external content ingested through Data 360 can be searched together.[^s1][^s2] A service rep searches once from a case or other record and sees results from every connected source, with a Standard Knowledge Articles list and an Enterprise Knowledge Articles list side by side; Agentforce can also generate answers from that external content.[^s1][^s5] Salesforce introduced it in July 2025 as the first milestone of folding the technology of Zoomin, which it acquired, into the Data Cloud (now Data 360) unstructured-data pipeline.[^s6] Trailhead lists the feature as generally available.[^s1]

## How it works

External content stays in its source system, which remains the source of truth; Data 360 keeps a harmonized, indexed copy.[^s1] Ingestion uses Data 360 connectors, which Trailhead says can sync from 20 third-party systems, with data streams landing records in data lake objects and unstructured data lake objects referencing files such as PDFs, HTML, text and audio in external blob stores.[^s3] Salesforce's launch post named Zendesk, Google Drive and SharePoint connectors, plus sitemap and web crawler connectors, and said changes and deletions in the source sync back to Data Cloud.[^s6]

Harmonization maps every source into one unified schema, and default layouts decide which fields show and in what order. A setup checkbox can create the data stream and search index with system defaults, and admins verify the result in Data Explorer before starting harmonization.[^s3] Data 360 then splits content into chunks and turns each chunk into a vector embedding, so passages with similar meaning sit close together; chunk data model objects hold the chunks and index data model objects reference the embeddings.[^s4][^s6]

For reps, an admin makes the harmonized content searchable under Query Configurations, which Trailhead says can take about 30 minutes to process, then builds a custom query configuration in Search Manager on the Lightning Knowledge Component channel.[^s4] The Enterprise Knowledge component is placed on the Case record page in Lightning App Builder and pointed at that configuration; on cases it searches automatically from Subject and Description, while other record pages need a typed keyword.[^s5] Reps can preview and attach results, but Enterprise Knowledge articles are read-only in Salesforce.[^s1]

## Requirements and gotchas

- **Edition and license:** Lightning Experience in Enterprise, Performance, Unlimited or Developer Edition with the Knowledge add-on license.[^s1]
- **Prerequisites:** Lightning Knowledge enabled, Agentforce Coworker turned on, and the Amazon Bedrock models integration with Einstein, because enriched indexing runs on Bedrock.[^s2]
- **Consumption:** Agentforce Coworker affects credit use for Data 360, Agentforce Conversations and Flex Credits, and Agentforce Answers in the component is a paid feature.[^s2][^s5]
- **Channel change:** the Custom Experiences search channel is no longer supported, so move existing configurations to the Lightning Knowledge Component channel.[^s4]
- **Agents need no query config:** for Agentforce, use the Agentforce Data Library over the harmonized objects instead of a Search Manager configuration.[^s4]
- **Pop-out limits:** the popped-out component keeps the search state but can't Attach or Insert into Email.[^s5]
- **Access control:** access to external content follows RBAC/ABAC, Data Cloud policies and the source system's own rules.[^s1]

Turning on "Show Article Suggestions on Page Load" loads suggestions when the case opens and feeds them to Agentforce as context; without it, reps must ask a question before they get an Agentforce answer.[^s5] Trailhead also notes that external content is used to generate answers inside the org, not to train global models.[^s1]

## When to use it (and when not)

If all knowledge already lives in Salesforce, Lightning Knowledge alone is enough.[^s1] Enterprise Knowledge fits orgs whose answers are spread across wikis, drives and help sites and that run Data 360 and Agentforce; Trailhead stresses that it is more than a rename of Unified Knowledge, with Data 360 behind it for better performance and search.[^s1] Weigh the Data 360 and credit costs against the simpler Unified Knowledge import, which copies third-party articles into Lightning Knowledge.[^s1][^s2]

## Connections

Enterprise Knowledge sits under `kt:knowledge-base`, which it extends, and under `kt:unstructured-data-in-data-cloud`, whose chunk-and-embed pipeline it uses; it **depends on** `kt:data-cloud` and on `kt:agentforce-coworker`.[^s1][^s2][^s4] Content arrives through `kt:data-streams` and is retrieved via `kt:vector-search-in-data-cloud`, the pattern described as `kt:retrieval-augmented-generation-in-salesforce`.[^s3][^s4][^s6] It is an **alternative to** `kt:unified-knowledge`, **integrates with** `kt:agentforce`, is **consumed by** the `kt:agentforce-data-library` for agents, and is **configured via** `kt:lightning-app-builder` on `kt:service-cloud` case pages.[^s1][^s4][^s5]

## Sources
[^s1]: Trailhead, "Get to Know Enterprise Knowledge". https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-quick-look/get-to-know-enterprise-knowledge (accessed 2026-12-28)
[^s2]: Trailhead, "Get Started with Enterprise Knowledge". https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-setup/get-started-with-enterprise-knowledge (accessed 2026-12-28)
[^s3]: Trailhead, "Harmonize Content with Data 360". https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-setup/harmonize-content-with-data-360 (accessed 2026-12-28)
[^s4]: Trailhead, "Configure Search Index and Custom Query for Knowledge". https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-setup/set-up-search-index-and-query-configuration (accessed 2026-12-28)
[^s5]: Trailhead, "Add Enterprise Knowledge to the Case Lightning Page". https://trailhead.salesforce.com/content/learn/modules/enterprise-knowledge-setup/add-enterprise-knowledge-to-the-case-page (accessed 2026-12-28)
[^s6]: Salesforce (Hannan Saltzman), "Introducing Enterprise Knowledge powered by Data Cloud" (July 25, 2025). https://www.salesforce.com/blog/salesforce-enterprise-knowledge-data-cloud-unstructured-data/ (accessed 2026-12-28)
