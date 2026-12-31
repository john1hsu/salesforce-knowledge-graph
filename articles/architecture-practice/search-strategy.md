---
id: kt:search-strategy
type: Concept
title: Search Strategy
aliases: [Salesforce search strategy, search solution design, enterprise search strategy for Salesforce, search architecture strategy]
domain: architecture-practice
summary: >-
  The architect's plan for how users and code find data in a Salesforce solution: which search surface or API
  serves each need (global search, SOSL, SOQL, suggested records, Federated Search), how relevance is tuned with
  synonyms and promoted terms, and how indexing delay, sharing filters and result-set truncation shape the design.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs]
related: [kt:search-layouts, kt:knowledge-base, kt:vector-search-in-data-cloud, kt:large-data-volumes, kt:experience-cloud, kt:federated-search]
relations:
  - {predicate: dependsOn, object: kt:sosl}
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
  - {predicate: alternativeTo, object: kt:soql}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Search Architecture (Best Practices for Deployments with Large Data Volumes)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-concepts-search-architecture.html
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Choose the Right Search Solution (Search Solution Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/search_solution_basics/search_solution_basics_choosing
    type: official-learning
    accessed: 2026-12-31
  - id: s3
    title: "Optimize Search Results (Search Solution Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/search_solution_basics/search_solution_basics_optimizing
    type: official-learning
    accessed: 2026-12-31
  - id: s4
    title: "Federated Search Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-intro.html
    type: official-docs
    accessed: 2026-12-31
created: 2026-12-31
---

# Search Strategy

A **search strategy** is the part of a Salesforce solution design that decides how people and programs find records. It answers which search surface or API serves each use case, how results are made relevant, which data sits outside the Salesforce search index, and what latency and volume constraints apply. Search in Salesforce runs against a text-optimized index rather than the transactional database, so it behaves differently from queries and has to be designed for on its own terms.[^s1][^s2]

## How Salesforce search works

Records must be indexed before they are searchable. Indexing servers process new and changed data asynchronously, and Salesforce says it can take about 15 minutes or more before updated text shows up in search.[^s1] A search first finds matches in the index, then narrows them by the user's access permissions, search limits and other filters; once the candidate set reaches a predetermined size the rest is discarded, and only then are the visible fields loaded from the database.[^s1] The index applies tokenization, spell correction, nicknames, lemmatization and synonym groups, and ranks by term frequency, order, uniqueness, record activity and access.[^s2]

The same engine sits behind many surfaces: global and advanced search, lookup fields and find boxes, Knowledge and suggested solutions, Web-to-Lead and Web-to-Case, and duplicate lead processing.[^s1] SOSL is the programmatic route into it, through the API or Apex.[^s1]

## Choosing the right tool

Trailhead frames the core choice as SOQL versus SOSL:[^s2]

- **SOQL** queries the database. Use it when you know the object and field, need counts or sorting, or filter number, date or checkbox fields.[^s2]
- **SOSL** queries the index. Use it when you don't know which object or field holds the term, must search several objects at once, or need a word inside a text field.[^s2]
- **Suggested records** (type-ahead) come from the REST Search Suggested Records and Search Suggested Articles resources, for custom UIs that need instant results.[^s2][^s3]
- **Federated Search** returns results from an external search engine inside Salesforce search in Classic, the console and Lightning Experience.[^s2]

A custom search experience is needed when users work in a custom UI, such as a customer-facing knowledge base or an internal product site, rather than the standard Salesforce UI.[^s2] Apex can run inline SOQL or SOSL, and REST and SOAP both expose query and search calls; REST also offers Parameterized Search, which takes parameters instead of a search string.[^s2]

## Tuning relevance and performance

Search gets expensive when it scans a lot of data or returns many rows, so the two levers are limiting what is searched and what is returned.[^s3] In SOSL that means `IN` search groups (name, email, phone, sidebar or all fields), `RETURNING` with field lists, `LIMIT` and `OFFSET`, and prefilters such as `WITH DIVISION`, `WITH DATA CATEGORY`, `WITH NETWORK` and `WITH PRICEBOOK`.[^s3]

Relevance tools are configured, not coded:

- **Synonym groups** hold two to six terms each, without special characters, and can be bulk-loaded through the Metadata API; Salesforce's standard groups are on by default.[^s3]
- **Promoted search terms** pin Knowledge articles to keywords. Each term is capped at 100 characters, an org can have up to 2,000, and overuse can hurt ranking.[^s3]

## External and unindexed content

When content lives in another repository, Federated Search sends the query through a connector to an external provider and merges the results. Those results bypass the Salesforce index, so synonyms and other index features don't apply.[^s2] The Federated Search API follows the OpenSearch specification; the connector sends an HTTPS GET with an OAuth bearer token and the user's identity, and the provider should answer in under one second, with 120 seconds as the maximum before a timeout.[^s4] Salesforce advises building a custom provider with this API only when the company has no existing search provider.[^s4]

## Designing the strategy

A practical approach is to list each search use case with its users, data sources, freshness need and volume. Route "find a known record" to SOQL or lookups, "find this term anywhere" to SOSL or global search, and outside repositories to Federated Search.[^s2][^s4] Flag any requirement that needs records searchable within seconds of an update, because the index lag can exceed 15 minutes; such cases need a SOQL-based design.[^s1][^s2] For large data volumes, prefilter and narrow search groups so the truncated result set still holds the records users expect.[^s1][^s3]

## Connections

The strategy sits under `kt:solution-design-tradeoffs`, since it weighs freshness, relevance and cost across tools.[^s2][^s3] It `dependsOn` `kt:sosl`, the programmatic entry to the index, and treats `kt:soql` as the `alternativeTo` for exact database queries.[^s1][^s2] Results are filtered by access, so it depends on the `kt:salesforce-sharing-model`.[^s1] Field display ties to `kt:search-layouts`; promoted terms and data-category filters tie to `kt:knowledge-base`; and portal search uses `WITH NETWORK` for `kt:experience-cloud`.[^s3] Truncation and index lag link it to `kt:large-data-volumes`.[^s1] `kt:federated-search` covers external repositories,[^s2][^s4] and `kt:vector-search-in-data-cloud` is a related, separate search capability in Data 360. The design is owned by the `kt:salesforce-architect`.[^s2]

## Sources

[^s1]: Salesforce Developers, "Search Architecture", Best Practices for Deployments with Large Data Volumes. https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-concepts-search-architecture.html (accessed 2026-12-31)
[^s2]: Trailhead, "Choose the Right Search Solution", Search Solution Basics. https://trailhead.salesforce.com/content/learn/modules/search_solution_basics/search_solution_basics_choosing (accessed 2026-12-31)
[^s3]: Trailhead, "Optimize Search Results", Search Solution Basics. https://trailhead.salesforce.com/content/learn/modules/search_solution_basics/search_solution_basics_optimizing (accessed 2026-12-31)
[^s4]: Salesforce Developers, "Federated Search Developer Guide". https://developer.salesforce.com/docs/platform/federated-search/guide/federated-search-intro.html (accessed 2026-12-31)
