---
id: kt:informatica-mdm
type: Product
title: Informatica MDM
aliases: [Informatica MDM SaaS, Informatica Master Data Management SaaS, Informatica Cloud MDM, Intelligent Multidomain MDM SaaS, Informatica Multidomain MDM]
domain: data-model
summary: >-
  Informatica's cloud-native, multidomain master data management service on the Intelligent Data Management Cloud
  (IDMC), which cleanses, matches, merges and enriches records from many systems into governed golden records; part
  of Salesforce since its 2025 acquisition of Informatica and positioned to feed Data 360 and Agentforce.
release: "Winter '27"
status: current
broader: [kt:master-data-management-strategy, kt:informatica-intelligent-data-management-cloud]
related: [kt:duplicate-management, kt:merge-records, kt:data-stewardship, kt:data-quality, kt:customer-360]
relations:
  - {predicate: acquiredBy, object: kt:salesforce-inc}
  - {predicate: alternativeTo, object: kt:identity-resolution}
  - {predicate: integratesWith, object: kt:data-cloud}
  - {predicate: consumedBy, object: kt:agentforce}
  - {predicate: integratesWith, object: kt:mulesoft-anypoint-platform}
sources:
  - id: s1
    title: "Explore Master Data Management (Informatica Cloud Master Data Management Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics/explore-master-data-management
    type: official-learning
    accessed: 2027-01-02
  - id: s2
    title: "Discover Master Data Management Capabilities (Informatica Cloud Master Data Management Basics)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics/discover-master-data-management-capabilities
    type: official-learning
    accessed: 2027-01-02
  - id: s3
    title: "Resolve Data Conflicts with Merge and Unmerge (Informatica Cloud MDM Match, Merge, and Survivorship)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/match-merge-and-survivorship/resolve-data-conflicts-with-merge-and-unmerge
    type: official-learning
    accessed: 2027-01-02
  - id: s4
    title: "Salesforce Completes Acquisition of Informatica"
    publisher: Salesforce
    url: https://www.salesforce.com/news/press-releases/2025/11/18/salesforce-completes-acquisition-of-informatica/
    type: news
    accessed: 2027-01-02
  - id: s5
    title: "Powering Digital Business with Intelligent Multidomain Master Data Management SaaS"
    publisher: Informatica (from Salesforce)
    url: https://www.informatica.com/products/master-data-management/multidomain-mdm
    type: partner
    accessed: 2027-01-02
  - id: s6
    title: "Informatica Cloud Master Data Management Basics (module overview)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics
    type: official-learning
    accessed: 2027-01-02
created: 2027-01-02
---

# Informatica MDM

Informatica MDM (taught on Trailhead as Informatica MDM SaaS) is a cloud-native master data management service that
runs as a native component of Informatica's Intelligent Data Management Cloud (IDMC).[^s1][^s6] Its job is to
consolidate, cleanse, match and enrich records from many source systems into a trusted golden record for each
customer, product, supplier or other business entity.[^s2] Salesforce completed its acquisition of Informatica on
18 November 2025 and brought Informatica's MDM, data quality, integration, catalog and governance services onto the
Salesforce platform.[^s4]

## How it works

Unlike tools that master a single domain, the service manages several domains at once: Trailhead names customers,
products, suppliers, employees, locations, reference data and financial data.[^s1] Packaged "360" applications sit on
top: Customer 360 covers individuals, business accounts, households and their relationships; Product 360 covers
product definitions, attributes, hierarchies and lifecycle stages; Supplier 360 covers supplier records, contract
details and risk profiles.[^s1] Because it lives inside IDMC, IDMC Data Quality rules run within MDM and IDMC Data
Integration pipelines load it, so Trailhead stresses it is not a standalone point solution.[^s1]

Trailhead describes golden-record creation in four stages:[^s2]

1. **Bring data together** from source systems with prebuilt connectors, in real time or batch.[^s2]
2. **Check and improve quality** with cleansing rules, including validation against postal reference data.[^s2]
3. **Match and merge** using exact and probabilistic matching, with ML match scores for candidate duplicates.[^s2]
4. **Enrich** records with postal and external reference data before publishing them.[^s2]

Around that pipeline the service adds stewardship workflows with rule-based task assignment and audit history,
hierarchy management with alternate hierarchies (for example financial or sales-territory views), and relationship
management.[^s2] Informatica's product write-up adds that its declarative match rules can be complemented by trained
AI match models, and that its hierarchies can be balanced, unbalanced, ragged or recursive.[^s5]

## Survivorship, merge and unmerge

When records match, survivorship decides which value wins for each attribute. In the Supplier 360 walkthrough the
order is: survivorship rules (such as Decay, Maximum or Minimum), then source-system ranking where trust scores
differ, then the source's last-updated date, then the last-updated record in the hub, then the latest created
record.[^s3] Records meeting the configured match criteria are merged automatically; a steward's manual merge creates
a new master and reruns survivorship over all its source records, and can be applied at once or sent as a proposal
for approval depending on role.[^s3] A manual value override beats every survivorship rule.[^s3] Unmerge splits
source records back into separate masters, and by default those records are kept out of automatic remerging.[^s3]

## Limits and gotchas

- **Human in the loop.** Trailhead advises keeping a person in the loop when IDMC AI features match data; uncertain duplicates go to stewards rather than being merged automatically.[^s1][^s2]
- **Separate platform.** MDM runs on IDMC, not inside a Salesforce org, so org-level tools like duplicate rules and record merge still govern data entered in CRM.[^s1][^s3]
- **Product naming is in flux.** Informatica's own material uses several names (Multidomain MDM SaaS, Intelligent MDM), so check the current name when reading older documentation.[^s5][^s6]

## When to use it (and when not)

Use it when an enterprise needs governed golden records shared across many systems, not only Salesforce, with
stewardship, hierarchies and survivorship rules.[^s1][^s2] For duplicate prevention inside one org,
`kt:duplicate-management` and `kt:merge-records` are lighter; for linking profiles for marketing and analytics without
mastering them, Data 360 `kt:identity-resolution` is the usual alternative.[^s2][^s4]

## Connections

Informatica MDM is a concrete product for the approach described in `kt:master-data-management-strategy`, and it is
part of `kt:informatica-intelligent-data-management-cloud`.[^s1][^s6] It was `acquiredBy` `kt:salesforce-inc`, which
says Informatica will strengthen Data 360 (`kt:data-cloud`), combine with `kt:mulesoft-anypoint-platform` for
end-to-end integration, and give `kt:agentforce` agents a trusted data foundation.[^s4] Trailhead shows golden records
reaching Agentforce through event-driven updates and Data 360 for analytics.[^s2] It relies on `kt:data-stewardship`
and `kt:data-quality` practices, and its Customer 360 application overlaps the ground covered by
`kt:customer-360`.[^s1][^s2]

## Sources

[^s1]: Salesforce Trailhead, "Explore Master Data Management". https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics/explore-master-data-management (accessed 2027-01-02)
[^s2]: Salesforce Trailhead, "Discover Master Data Management Capabilities". https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics/discover-master-data-management-capabilities (accessed 2027-01-02)
[^s3]: Salesforce Trailhead, "Resolve Data Conflicts with Merge and Unmerge". https://trailhead.salesforce.com/content/learn/modules/match-merge-and-survivorship/resolve-data-conflicts-with-merge-and-unmerge (accessed 2027-01-02)
[^s4]: Salesforce, "Salesforce Completes Acquisition of Informatica" (press release, 18 November 2025). https://www.salesforce.com/news/press-releases/2025/11/18/salesforce-completes-acquisition-of-informatica/ (accessed 2027-01-02)
[^s5]: Informatica (from Salesforce), "Powering Digital Business with Intelligent Multidomain Master Data Management SaaS". https://www.informatica.com/products/master-data-management/multidomain-mdm (accessed 2027-01-02)
[^s6]: Salesforce Trailhead, "Informatica Cloud Master Data Management Basics". https://trailhead.salesforce.com/content/learn/modules/informatica-cloud-master-data-management-basics (accessed 2027-01-02)
