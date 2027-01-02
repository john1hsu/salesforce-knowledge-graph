---
id: kt:master-data-management-strategy
type: Concept
title: Master Data Management Strategy
aliases: [MDM strategy, master data management, MDM, golden record strategy, MDM implementation style]
domain: architecture-practice
summary: >-
  The architectural plan for creating and governing one authoritative version (the golden record) of core business
  entities such as customers and products across Salesforce and other systems: which system owns each entity, which
  MDM implementation style to use, and how matching, stewardship and distribution work.
release: "Winter '27"
status: concept
broader: [kt:data-architecture, kt:data-governance]
related: [kt:identity-resolution, kt:duplicate-management, kt:data-stewardship, kt:customer-360, kt:data-quality, kt:informatica-mdm]
relations:
  - {predicate: alternativeTo, object: kt:identity-resolution}
  - {predicate: dependsOn, object: kt:data-stewardship}
  - {predicate: consumedBy, object: kt:data-cloud}
  - {predicate: dependsOn, object: kt:integration-patterns}
  - {predicate: dependsOn, object: kt:change-data-capture}
sources:
  - id: s1
    title: "Get Started with Master Data Management (Informatica Cloud Master Data Management Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics/get-started-with-master-data-management
    type: official-learning
    accessed: 2027-01-02
  - id: s2
    title: "Discover Master Data Management Capabilities (Informatica Cloud Master Data Management Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics/discover-master-data-management-capabilities
    type: official-learning
    accessed: 2027-01-02
  - id: s3
    title: "Compare Customer Profile Unification Approaches (Customer Context and Profile Unification Fundamentals)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/ja/content/learn/modules/customer-context-and-profile-unification-fundamentals/compare-customer-profile-unification-approaches
    type: official-learning
    accessed: 2027-01-02
  - id: s4
    title: "MDM Implementation: Styles, Steps & Best Practices"
    publisher: Informatica (from Salesforce)
    url: https://www.informatica.com/resources/articles/mdm-implementation.html
    type: partner
    accessed: 2027-01-02
  - id: s5
    title: "MDM Integration Architecture: Patterns & Best Practices"
    publisher: Informatica (from Salesforce)
    url: https://www.informatica.com/resources/articles/mdm-integration-architecture.html
    type: partner
    accessed: 2027-01-02
created: 2027-01-02
---

# Master Data Management Strategy

Master data is the shared core data a business runs on: the "nouns" such as customers, products, employees and suppliers, as opposed to transactional data like a single sale or support case.[^s1] Master data management (MDM) is the discipline and technology that builds an authoritative view of that data by consolidating, cleansing and matching it, producing a **golden record**: the most complete version of each entity.[^s1] An MDM *strategy* is the architect's plan for doing this across Salesforce and the rest of the landscape. It decides which system owns each entity, which implementation style to use, and how quality, stewardship and distribution are governed over time.[^s4]

## Why it matters on Salesforce

The same customer often lives in the CRM, a billing platform and a marketing database at once, and the copies drift. Trailhead's example shows a CRM with 84,000 active customers while billing shows 91,000. Duplicates, silos, inconsistent values and regulatory risk follow.[^s1] Trailhead frames MDM as an ongoing, governed process covering ingestion, quality management and distribution, not a one-off cleanup.[^s1]

## How a golden record is built

Trailhead's MDM unit describes four stages: bring data together through connectors (real time or scheduled batch), cleanse and standardize it, match and merge it (exact matches plus probabilistic scores that two records are the same entity), and enrich it with reference data such as postal address validation.[^s2] Data stewards review and approve changes through rule-assigned tasks with a full audit history. Machine-learning matches that carry high stakes go to a steward instead of merging automatically.[^s2] Hierarchy management keeps alternate views per domain, such as a financial hierarchy and a sales-territory hierarchy, without changing the underlying master records.[^s2] The golden record then reaches consumers through REST APIs, event-driven updates that keep Agentforce and connected apps in sync, batch connectors, and publishing to analytics platforms such as Data 360.[^s2]

## Implementation styles

The core strategic choice is where the golden record lives and who may author it:[^s4][^s5]

- **Registry**: the hub holds only IDs and match keys and builds a virtual view. Source systems stay the system of record. It is cheap and fast, but quality gains are limited.[^s4][^s5]
- **Consolidation**: the hub stores cleansed golden records, fed one way, usually by scheduled ETL, for analytics and reporting. Sources are not updated, so they can drift.[^s4][^s5]
- **Coexistence**: golden records are published back to sources, and either side may author changes. This needs bi-directional sync, conflict resolution and clear data-ownership rules.[^s4][^s5]
- **Centralized (transactional)**: the hub is the only system of record and system of entry. It gives the strongest governance but is the most disruptive and costly option.[^s4][^s5]

Informatica advises starting with the simplest style that meets governance needs and notes that most organizations move from registry or consolidation toward coexistence or centralized over time, often mixing styles by domain.[^s4][^s5] Its guidance also identifies governance design as the phase where most MDM programs fail.[^s4]

## MDM vs. other unification approaches

Trailhead compares three options for unifying customer profiles.[^s3] Duplicate management and match/merge tools work inside one system and keep one surviving record. They suit a single-org duplicate problem, but a bad merge can lose data.[^s3] Data 360 identity resolution links records into a unified profile with matching rules and leaves each source's data in place. It suits many sources where history must be kept, but it needs profiling and normalization first.[^s3] An MDM platform builds a centralized golden record used as the source of truth across systems. It suits enterprise-wide governance but is more complex to run and requires the organization to be ready to staff a stewardship model.[^s3]

## Gotchas

- Pick a system of record per entity and attribute before building integrations. Otherwise coexistence-style sync conflicts cannot be resolved.[^s5]
- Budget for stewardship. Matching without human review and audit trails erodes trust in the golden record.[^s2][^s3]
- Consolidation-only hubs leave operational systems such as Salesforce uncorrected, so users keep seeing duplicates.[^s4]

## Connections

MDM strategy is a part of [[data-architecture]] and [[data-governance]], and it depends on [[data-stewardship]] for review and approval.[^s2] It is an alternative to [[identity-resolution]] in Data 360, which links records instead of mastering them, and it goes beyond in-org [[duplicate-management]].[^s3] Golden records are consumed by Data 360 ([[data-cloud]]) and are distributed through [[integration-patterns]] such as APIs, events and [[change-data-capture]].[^s2][^s5] Informatica MDM ([[informatica-mdm]]) is the MDM product, now branded "from Salesforce", that Trailhead teaches.[^s1][^s4]

## Sources

[^s1]: Salesforce Trailhead, "Get Started with Master Data Management". https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics/get-started-with-master-data-management (accessed 2027-01-02)
[^s2]: Salesforce Trailhead, "Discover Master Data Management Capabilities". https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics/discover-master-data-management-capabilities (accessed 2027-01-02)
[^s3]: Salesforce Trailhead, "Compare Customer Profile Unification Approaches". https://trailhead.salesforce.com/ja/content/learn/modules/customer-context-and-profile-unification-fundamentals/compare-customer-profile-unification-approaches (accessed 2027-01-02)
[^s4]: Informatica (from Salesforce), "MDM Implementation: Styles, Steps & Best Practices". https://www.informatica.com/resources/articles/mdm-implementation.html (accessed 2027-01-02)
[^s5]: Informatica (from Salesforce), "MDM Integration Architecture: Patterns & Best Practices". https://www.informatica.com/resources/articles/mdm-integration-architecture.html (accessed 2027-01-02)
