---
id: kt:org-consolidation
type: Concept
title: Org Consolidation
aliases: [Salesforce org merge, org merge, merging Salesforce orgs, multi-org consolidation, org rationalization]
domain: architecture-practice
summary: >-
  The program of collapsing two or more production Salesforce orgs into one, usually after an acquisition or a
  change in org strategy: choosing the surviving org, reconciling metadata, data models and security, migrating
  data in dependency order, and retiring the source orgs.
release: "Winter '27"
status: concept
broader: [kt:org-strategy, kt:enterprise-architecture]
related: [kt:data-migration-strategy, kt:cutover-plan, kt:data-reconciliation, kt:salesforce-center-of-excellence, kt:technical-debt-in-salesforce]
relations:
  - {predicate: dependsOn, object: kt:external-id-fields}
  - {predicate: dependsOn, object: kt:metadata-api}
  - {predicate: mitigates, object: kt:record-locking}
  - {predicate: dependsOn, object: kt:duplicate-management}
  - {predicate: contrastsWith, object: kt:data-residency}
sources:
  - id: s1
    title: "Complex B2B Implementations: Manage Multiple Salesforce Orgs"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/complex-b2b-implementations/manage-multiple-salesforce-orgs
    type: official-learning
    accessed: 2027-01-01
  - id: s2
    title: "Enterprise Architecture: Single-org versus Multi-org Strategy"
    publisher: Salesforce Developers Blog (Greg Cook)
    url: https://developer.salesforce.com/blogs/2014/10/enterprise-architecture-multi-org-strategy
    type: official-blog
    accessed: 2027-01-01
  - id: s3
    title: "Best Practices with Any Data Loader (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/best-practices-with-any-data-loader.html
    type: official-docs
    accessed: 2027-01-01
  - id: s4
    title: "Extreme Force.com Data Loading, Part 4: Sequencing Load Operations"
    publisher: Salesforce Developers Blog (Bud Vieira)
    url: https://developer.salesforce.com/blogs/engineering/2013/06/extreme-force-com-data-loading-part-4-sequencing-load-operations
    type: official-blog
    accessed: 2027-01-01
  - id: s5
    title: "Salesforce org merge checklist: how to prepare and migrate"
    publisher: Gearset (Holly White)
    url: https://gearset.com/blog/prepare-for-a-salesforce-org-merge-with-these-best-practices/
    type: partner
    accessed: 2027-01-01
  - id: s6
    title: "Managing Complexity in Your Enterprise Implementations"
    publisher: Salesforce Developers Blog (Greg Cook)
    url: https://developer.salesforce.com/blogs/2014/12/managing-complexity-enterprise-implementations
    type: official-blog
    accessed: 2027-01-01
created: 2027-01-01
---

# Org Consolidation

Org consolidation (often called an **org merge**) is the work of moving two or more production Salesforce orgs into a single org and retiring the rest. The usual trigger is growth by acquisition: Trailhead's multi-org unit notes that acquired companies often already run Salesforce for customer, financial and forecasting processes, and asks how an architect can consolidate their data while keeping disruption low.[^s1] Where **org strategy** is the decision about how many orgs a company should run, consolidation is the program that carries out a decision to run fewer.[^s2]

## Why consolidate, and why not

Salesforce's enterprise architecture guidance ties org count to the operating model. Companies whose business units share customers and processes (high "unification") should keep as few orgs as possible, while diversified businesses will probably always need several.[^s2] A single org also makes a Customer 360 view or global case management simpler; multiple orgs can meet those needs, but with more integration and cost.[^s2] Each extra org adds licenses for users who need access to several orgs, third-party licenses, integration work and environment management.[^s2] Vendor guidance adds one source of truth, less duplicated maintenance and less technical debt as common motives.[^s5]

The same sources warn that consolidation is not always right. Merging different business processes and data models into one org is usually very complicated, and each added line of business raises the complexity of naming standards, the security model, Apex code and the data model.[^s2] Regulated data may call for a separate "walled-garden" org, and each org brings its own governor and API limits.[^s2] Teams should also weigh uncertain ROI, downtime risk, differing compliance regimes, an org already near its storage or governor limits, and release pipelines that don't fit together.[^s5] A slower backlog in a shared org is not, by itself, a reason to split. The suggested remedies are a Center of Excellence, delegated administration and chargeback.[^s2]

## How a consolidation runs

**Pick the surviving org.** Teams either keep one existing org as the master or start a new org. Either way, they move only the metadata and data still needed and check that the target has the features and add-ons each business unit relies on.[^s5]

**Reconcile metadata before data.** Gearset's checklist says to start with metadata before moving any data.[^s5] It suggests deploying in stages: data model first, then Apex, then pages and layouts, then permissions and security, and finally flows, reports and templates. Deploying every difference at once tends to produce a wave of validation failures.[^s5] Overlapping users, profiles and permission sets also have to be merged into one security model.[^s5]

**Migrate data in dependency order.** The Salesforce data-loading guidance applies directly. List the objects to move, find dependencies from required lookups (for example users, then accounts, then opportunities), and store each source record's ID in a custom legacy-ID field. Marking that field as an External ID indexes it and helps rebuild relationships.[^s3] Master-detail children can't load before their parents.[^s4] Suspend insert-time automation such as triggers and workflow during the load.[^s4] Group child records by parent to cut lock contention, and defer sharing calculations until the data is in.[^s4] Test a single record first, then the full load.[^s3]

**Validate and retire.** Compare record counts, spot-check records, and report on data that didn't migrate.[^s3] Audit every integration that points at a source org, because cutting that connection can break it. Take a backup, plan the downtime window, run regression tests, and then freeze and document the retired org.[^s5]

## Governance afterwards

A merged org concentrates many teams in one place. Salesforce's enterprise guidance gives a Center of Excellence the job of deciding which org a project belongs in. It also says several lines of business can share an org when each has delegated administration, and that only production support should hold full admin rights.[^s6] Without that discipline, the complexity that drove the merge simply moves into the new org.[^s2][^s6]

## Connections

Org consolidation is a narrower case of **org strategy** (`kt:org-strategy`) and sits within **enterprise architecture** (`kt:enterprise-architecture`).[^s2] Its data work applies **data migration strategy** (`kt:data-migration-strategy`). It **depends on** **external ID fields** (`kt:external-id-fields`) to keep relationships intact.[^s3] Careful load sequencing **mitigates** **record locking** (`kt:record-locking`).[^s4] Merging customer records from several orgs **depends on** **duplicate management** (`kt:duplicate-management`), and metadata moves through the **Metadata API** (`kt:metadata-api`).[^s5] The go-live follows a **cutover plan** (`kt:cutover-plan`) and ends with **data reconciliation** (`kt:data-reconciliation`).[^s3][^s5] It **contrasts with** **data residency** (`kt:data-residency`) requirements, which can force data to stay in separate orgs.[^s2][^s5] A **Salesforce Center of Excellence** (`kt:salesforce-center-of-excellence`) governs the merged org.[^s6] Consolidation is often a chance to pay down **technical debt** (`kt:technical-debt-in-salesforce`).[^s5]

## Sources

[^s1]: Trailhead, "Complex B2B Implementations: Manage Multiple Salesforce Orgs". https://trailhead.salesforce.com/content/learn/modules/complex-b2b-implementations/manage-multiple-salesforce-orgs (accessed 2027-01-01)
[^s2]: Greg Cook, "Enterprise Architecture: Single-org versus Multi-org Strategy", Salesforce Developers Blog, 2014. https://developer.salesforce.com/blogs/2014/10/enterprise-architecture-multi-org-strategy (accessed 2027-01-01)
[^s3]: Salesforce Developers, "Best Practices with Any Data Loader" (SOAP API Developer Guide). https://developer.salesforce.com/docs/platform/api/guide/best-practices-with-any-data-loader.html (accessed 2027-01-01)
[^s4]: Bud Vieira, "Extreme Force.com Data Loading, Part 4: Sequencing Load Operations", Salesforce Developers Blog, 2013. https://developer.salesforce.com/blogs/engineering/2013/06/extreme-force-com-data-loading-part-4-sequencing-load-operations (accessed 2027-01-01)
[^s5]: Holly White, "Salesforce org merge checklist: how to prepare and migrate", Gearset, 2024. https://gearset.com/blog/prepare-for-a-salesforce-org-merge-with-these-best-practices/ (accessed 2027-01-01)
[^s6]: Greg Cook, "Managing Complexity in Your Enterprise Implementations", Salesforce Developers Blog, 2014. https://developer.salesforce.com/blogs/2014/12/managing-complexity-enterprise-implementations (accessed 2027-01-01)
