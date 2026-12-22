---
id: kt:semantic-layer
type: ExternalConcept
title: Semantic Layer
aliases: [semantic model layer, metrics layer, universal semantic layer, headless BI layer]
domain: data-cloud-and-ai
summary: >-
  An architecture layer that defines business meaning (metrics, dimensions, relationships, calculations) once,
  above the physical data, so BI tools and AI agents compute the same numbers; Salesforce implements it as
  Tableau Semantics in Data 360 and co-founded the Open Semantic Interchange (now Apache Ossie) to exchange
  these definitions between vendors.
release: "Winter '27"
status: current
broader: [kt:data-architecture, kt:data-governance]
related: [kt:tableau-semantics, kt:salesforce-analytics, kt:data-cloud, kt:sql]
relations:
  - {predicate: consumedBy, object: kt:agentforce}
  - {predicate: consumedBy, object: kt:tableau-next}
sources:
  - id: s1
    title: "The Agentic Future Demands an Open Semantic Layer"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/agentic-future-demands-open-semantic-layer/
    type: official-blog
    accessed: 2026-12-22
  - id: s2
    title: "Ending Semantic Drift: The First Unified Business Logic Foundation for AI and BI"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/ending-semantic-drift-unified-business-logic-foundation/
    type: official-blog
    accessed: 2026-12-22
  - id: s3
    title: "Learn the Basics of Tableau Semantics"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/tableau-semantics/learn-the-basics-of-tableau-semantics
    type: official-learning
    accessed: 2026-12-22
  - id: s4
    title: "What is the Tableau Semantics?"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/semantic-layer/guide/tableau-semantics-concepts.html
    type: official-docs
    accessed: 2026-12-22
  - id: s5
    title: "Apache Ossie (Incubating): The New Name for Open Semantic Interchange"
    publisher: Apache Ossie project
    url: https://ossie.apache.org/updates/ossie-enters-apache-incubator/
    type: community
    accessed: 2026-12-22
  - id: s6
    title: "About MetricFlow"
    publisher: dbt Labs
    url: https://docs.getdbt.com/docs/build/about-metricflow.md
    type: partner
    accessed: 2026-12-22
created: 2026-12-22
---

# Semantic Layer

A semantic layer is a layer of business definitions that sits between stored data and the tools and people who ask questions of it. Instead of each dashboard, report or script writing its own logic for "revenue" or "active customer", the layer maps raw tables and columns to governed business terms once, and every consumer queries those terms.[^s3] Salesforce describes the goal as defining business meaning once so that it is understood everywhere.[^s1] The concept is not specific to Salesforce: the dbt Semantic Layer, for example, keeps metric definitions in version-controlled YAML so that downstream tools all draw on one source.[^s6]

## What it contains

The building blocks are much the same across vendors. **Dimensions** are the attributes used to group or slice data; **measures** are numeric fields with an aggregation; **metrics** are business KPIs derived from one or more measures and tracked over time; and **relationships** say how tables join, including join keys and cardinality.[^s4][^s6] Most layers also allow calculated fields, and Salesforce adds logical views that fix several tables together with explicit join types.[^s4] At query time the layer turns a request for "metric by dimension" into SQL. dbt's MetricFlow engine, for instance, works out the join path between tables from declared entity keys, which helps it avoid fan-out and chasm joins that would double-count values.[^s6]

## Why architects care

The problem a semantic layer solves is drift: teams that define the same metric differently, such as a week that starts on Monday in one dashboard and Sunday in another, end up spending time reconciling numbers instead of acting on them.[^s1] Salesforce argues the stakes rise with AI agents, because an agent without a unified semantic foundation can hallucinate or give inconsistent answers.[^s2] Trailhead lists three benefits for Salesforce customers: unified, trusted data at scale, faster time to insight, and agents that understand business context.[^s3] In practice that means an architect who designs a data model in Data 360 should also plan where KPIs are defined, so that Tableau dashboards, Data 360 reports and Agentforce answers do not each reinvent them.

## How Salesforce applies it

On the platform the concept is implemented by **Tableau Semantics**, which Trailhead calls a semantic layer platform inside Data 360, available there and in Tableau Next.[^s3] Its semantic models are first-class Salesforce metadata with reusable definitions, exposed through authoring and query APIs.[^s4] Semantic models are private by default, and access follows the model's data space, user permissions and explicit sharing.[^s3]

Salesforce also pushes for portability between vendors. It is a co-founder of the **Open Semantic Interchange (OSI)**, launched in September 2025 with Snowflake, dbt Labs and others to define a vendor-neutral specification for exchanging semantic models.[^s1][^s2] In January 2026 Salesforce announced a v0.1 specification published on GitHub, with metrics-as-code workflows and native support for AI context such as synonyms and instructions; Tableau's stated priorities are two-way metadata exchange, carrying governance across tools, and native query logic.[^s2] In July 2026 the project was accepted into the Apache Incubator and renamed **Apache Ossie**; the YAML format for metrics, dimensions and relationships did not change, and contributors include Snowflake, Salesforce, Databricks and dbt Labs.[^s5] dbt's MetricFlow can now read Ossie documents as an alternative to dbt's native YAML, which shows how a definition could move between a warehouse-side layer and Tableau Semantics.[^s6]

## Trade-offs

A semantic layer adds a modeling step and an owner: someone has to govern definitions and approve changes, or the layer becomes another place where logic drifts.[^s1] Choosing where it lives is a design decision. A layer inside Data 360 serves Salesforce consumers natively, while a warehouse-side layer serves other tools; open interchange is meant to let organizations keep one definition across both rather than pick one.[^s1][^s2]

## Connections

The semantic layer is a pattern within `kt:data-architecture` and a tool of `kt:data-governance`, since it centralizes the definitions that governance approves.[^s1] `kt:tableau-semantics` is Salesforce's implementation, built into `kt:data-cloud` and part of `kt:salesforce-analytics`.[^s3] It is `consumedBy` `kt:tableau-next` and by `kt:agentforce`, whose agents need governed business context to answer consistently.[^s2][^s3] Engines such as MetricFlow compile semantic definitions into `kt:sql` at query time.[^s6]

## Sources

[^s1]: Salesforce, "The Agentic Future Demands an Open Semantic Layer" (2025-09-23). https://www.salesforce.com/blog/agentic-future-demands-open-semantic-layer/ (accessed 2026-12-22)
[^s2]: Salesforce, "Ending Semantic Drift: The First Unified Business Logic Foundation for AI and BI" (2026-01-27). https://www.salesforce.com/blog/ending-semantic-drift-unified-business-logic-foundation/ (accessed 2026-12-22)
[^s3]: Trailhead, "Learn the Basics of Tableau Semantics". https://trailhead.salesforce.com/content/learn/modules/tableau-semantics/learn-the-basics-of-tableau-semantics (accessed 2026-12-22)
[^s4]: Salesforce Developers, "What is the Tableau Semantics?". https://developer.salesforce.com/docs/data/semantic-layer/guide/tableau-semantics-concepts.html (accessed 2026-12-22)
[^s5]: Apache Ossie project, "Apache Ossie (Incubating): The New Name for Open Semantic Interchange" (2026-07-10). https://ossie.apache.org/updates/ossie-enters-apache-incubator/ (accessed 2026-12-22)
[^s6]: dbt Labs, "About MetricFlow". https://docs.getdbt.com/docs/build/about-metricflow.md (accessed 2026-12-22)
