---
id: kt:salesforce-archive
type: Product
title: Salesforce Archive
aliases: [Archive for Salesforce, Salesforce data archiving solution]
domain: platform-architecture
summary: >-
  Salesforce's native, policy-driven data archiving product that moves inactive records, files and attachments out of
  a production org into separate secure storage, while keeping them searchable, viewable and restorable from inside
  Salesforce and subject to retention, purge and legal-hold rules.
release: "Winter '27"
status: current
broader: [kt:data-governance, kt:large-data-volumes]
related: [kt:archiving-strategy, kt:data-and-file-storage-allocations, kt:big-objects, kt:privacy-center]
relations:
  - {predicate: contrastsWith, object: kt:backup-and-recover}
  - {predicate: alternativeTo, object: kt:big-objects}
  - {predicate: mitigates, object: kt:large-data-volumes}
  - {predicate: implements, object: kt:archiving-strategy}
  - {predicate: dependsOn, object: kt:general-data-protection-regulation}
sources:
  - id: s1
    title: "Understanding Data Archiving with Archive Solution (Archive Basics: Get Started with Archive)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/archive-basics/get-started-with-archive
    type: official-learning
    accessed: 2026-12-12
  - id: s2
    title: "Data Optimization and Archiving Strategies in Salesforce (Archive Basics: Optimize Data with Archive)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/archive-basics/optimize-data-with-archive
    type: official-learning
    accessed: 2026-12-12
  - id: s3
    title: "Data Archiving Solutions | Salesforce Archive"
    publisher: Salesforce
    url: https://www.salesforce.com/platform/data-archiving-solutions/
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "What Is Data Archiving? (Guide to Data Archiving)"
    publisher: Salesforce
    url: https://www.salesforce.com/platform/data-archiving-solutions/guide/?bc=OTH
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# Salesforce Archive

Salesforce Archive (often just "Archive") is Salesforce's own archiving product. It takes historical records that are no longer worked on but still have to be kept for compliance, audit or reference, and moves them out of the production org into external, encrypted storage.[^s1] The goal is twofold: cut the org's data and file storage footprint and cost, and speed up queries and reports by shrinking the live data set.[^s3] Salesforce positions it as its native archiving option, alongside do-it-yourself approaches such as Big Objects, Flow or Apex jobs and third-party AppExchange tools.[^s4]

## How it works

Admins build **archive policies**. A policy names the objects to archive and the selection criteria, typically record age or status, such as cases closed more than two years ago or opportunities that are closed or lost; custom criteria are also allowed.[^s2] Policies run automatically on a frequency the admin chooses, ideally off-peak, and Archive runs several jobs in parallel; Trailhead says it can archive tens of millions of records a day.[^s2] Each policy can sweep out inactive records together with their files and attachments.[^s1]

Relationships are preserved. Master-detail children are archived with their parent automatically, while lookup children must be added to the policy configuration explicitly.[^s2] Archived data is stored outside the production org in Archive's own secure store, so it no longer counts against the org's storage.[^s2]

Archived data stays reachable. Users with the right permissions see archived records and files in the context of live records through a Lightning web component (Archive widgets shown as related lists), and can search the archive in plain text.[^s1][^s2] Where the admin allows it, privileged users can **unarchive** records back into production one at a time or in bulk.[^s3] A **Storage Analyzer** dashboard shows which objects consume the most storage and how usage has trended, which helps size policies and forecast growth.[^s2]

## Retention, purge and legal hold

Every archive policy carries a retention period; when it expires, Archive removes the data from the archive automatically.[^s2] The Trailhead unit says retention can extend for up to 99 years.[^s1] **Purge policies** override those retention dates and are used for erasure requests such as GDPR's right to be forgotten; purged data cannot be recovered.[^s2] In the other direction, **legal hold** freezes records involved in active litigation so retention rules don't delete them.[^s3] Together these let one tool serve both data minimization and preservation duties under regimes such as GDPR, CCPA and HIPAA.[^s1][^s2]

## Limits and gotchas

- Lookup-related children are not archived unless you add them to the policy; only master-detail children follow the parent automatically.[^s2]
- Purging is irreversible, so purge policies need tighter review than archive policies.[^s2]
- Grant view and unarchive rights on a least-privilege basis; the Archive widgets control who can do each.[^s2]
- Archive is a separately priced product; Salesforce says pricing depends on each customer's archiving needs.[^s3]
- Archiving is not backup. Backups copy the whole org for disaster recovery, while archives move rarely used data to low-cost storage; Salesforce recommends using both.[^s2][^s4]

## When to use it (and when not)

Archive fits orgs approaching storage allocations or suffering large-data-volume slowdowns, and teams with regulated retention or erasure obligations that want policy-based automation rather than custom code.[^s1][^s3] If the need is simply to keep a high volume of read-only structured history inside the platform, Big Objects or a custom Flow or Apex job may be enough; if the need is recovery from data loss or corruption, use Backup & Recover instead.[^s4]

## Connections

Salesforce Archive is a concrete product that **implements** an archiving strategy, the architectural decision about what data to move out of an org and when.[^s2] It **mitigates** large data volumes and eases pressure on data and file storage allocations by removing inactive rows from production.[^s3] It **contrasts with** Backup & Recover, which protects the whole org rather than offloading history, and is an **alternative to** Big Objects for long-term retention.[^s4] Its purge and legal-hold features **depend on** privacy rules such as the GDPR and sit beside Privacy Center in Salesforce's data-governance tooling.[^s2][^s3]

## Sources
[^s1]: Trailhead, "Understanding Data Archiving with Archive Solution". https://trailhead.salesforce.com/content/learn/modules/archive-basics/get-started-with-archive (accessed 2026-12-12)
[^s2]: Trailhead, "Data Optimization and Archiving Strategies in Salesforce". https://trailhead.salesforce.com/content/learn/modules/archive-basics/optimize-data-with-archive (accessed 2026-12-12)
[^s3]: Salesforce, "Data Archiving Solutions | Salesforce Archive". https://www.salesforce.com/platform/data-archiving-solutions/ (accessed 2026-12-12)
[^s4]: Salesforce, "What Is Data Archiving? (Guide to Data Archiving)". https://www.salesforce.com/platform/data-archiving-solutions/guide/?bc=OTH (accessed 2026-12-12)
