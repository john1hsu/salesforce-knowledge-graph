---
id: kt:heroku-postgres
type: Product
title: Heroku Postgres
aliases: [heroku-postgresql add-on, Heroku PostgreSQL]
domain: integration
summary: >-
  Heroku's managed PostgreSQL database service, attached to apps as the heroku-postgresql add-on, offered in
  Essential, Advanced and classic Standard, Premium, Private and Shield tiers with continuous protection, followers,
  rollback and high availability on higher tiers; it is the database Heroku Connect syncs Salesforce data into.
release: "Winter '27"
status: current
broader: [kt:heroku]
related: [kt:data-integration, kt:postgresql]
relations:
  - {predicate: partOf, object: kt:heroku}
  - {predicate: consumedBy, object: kt:heroku-connect}
  - {predicate: integratesWith, object: kt:salesforce-connect}
  - {predicate: queriedWith, object: kt:sql}
sources:
  - id: s1
    title: "Choosing the Right Heroku Postgres Plan"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.Heroku.com/articles/heroku-postgres-plans
    type: official-docs
    accessed: 2026-12-09
  - id: s2
    title: "Heroku Postgres Rollback"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/heroku-postgres-rollback
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "Heroku Postgres Follower Databases"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/fast-database-changeovers
    type: official-docs
    accessed: 2026-12-09
  - id: s4
    title: "High Availability on Heroku Postgres"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/heroku-postgres-ha
    type: official-docs
    accessed: 2026-12-09
  - id: s5
    title: "Heroku Postgres Data Safety and Continuous Protection"
    publisher: Heroku Dev Center (Salesforce)
    url: https://devcenter.heroku.com/articles/heroku-postgres-data-safety-and-continuous-protection
    type: official-docs
    accessed: 2026-12-09
  - id: s6
    title: "Integrate Salesforce with Heroku via Heroku Connect"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce_heroku_integration/integrating_with_heroku_connect
    type: official-learning
    accessed: 2026-12-09
created: 2026-12-09
---

# Heroku Postgres

Heroku Postgres is the managed PostgreSQL service of the Heroku platform. An app gets a database by provisioning the `heroku-postgresql` add-on, and the connection string is exposed as a config var such as `DATABASE_URL`, which Heroku rewrites automatically if the underlying server changes.[^s1][^s4] Every tier includes continuous protection, encryption at rest, SSL connections, extensions, Dataclips and a Dashboard UI, and the service currently runs PostgreSQL 16, 17 and 18.[^s1] For Salesforce practitioners it matters mainly as the landing zone for CRM data: Heroku Connect replicates Salesforce objects into Postgres tables that apps query with ordinary SQL.[^s6]

## Plan tiers

Heroku groups plans into six tiers, each with a different downtime tolerance per 30-day month.[^s1]

- **Essential** (essential-0/1/2): 1 GB, 10 GB or 32 GB of storage, 20–40 connections, 99.5% expected uptime, no fork, follow, rollback or HA.[^s1]
- **Standard** (classic): 64 GB to 8 TB, 200–500 connections, fork and follow, up to 4 days of rollback, but no HA.[^s1]
- **Premium, Private and Shield** (classic): add HA and a 7-day rollback window; Private and Shield are for Heroku Teams and Enterprise customers, with Shield aimed at compliance workloads.[^s1]
- **Advanced**: instance pools from 4 GB RAM / 2 vCPU up to 1536 GB / 192 vCPU, 100 GB storage included and up to 100 TB, HA on the leader pool by default, 7-day rollback, but no PGBackups support.[^s1]

Essential databases also lack Postgres logs, Expensive Queries and extra credentials, and they receive unannounced maintenance and automatic version upgrades, so they suit development and small apps rather than production integrations.[^s1]

## How data protection works

Continuous protection relies on physical backups: immutable disk snapshots, rate-limited base backups and write-ahead log (WAL) files that are pushed to Amazon S3 in the database's region as soon as Postgres produces them.[^s5] Forks and followers are built by replaying a snapshot or base backup plus WAL, and that same mechanism powers rollback.[^s5] Optional daily logical backups via PGBackups are available on classic tiers.[^s1]

**Rollback** never modifies the primary. Instead it provisions a new database at a chosen timestamp (`--to`) or interval (`--by`) inside the plan's window; you then promote it and remove the old add-on. Preparation can take minutes to hours, and seconds in the target time are ignored.[^s2]

**Followers** are read-only replicas streamed asynchronously from the leader, used for read scaling, reporting, hot standby and plan or version changeovers. They cannot be chained, can be at most four plans smaller than the leader, and Heroku advises staying under ten per leader. `pg:unfollow` turns a follower into an independent writable fork and cannot be undone.[^s3]

**High availability** on classic Premium, Private and Shield keeps a hidden standby in another availability zone. Heroku fails over only after confirming two minutes of unavailability from several locations, and skips failover if the standby is more than 10 WAL segments behind, capping loss at the smaller of 160 MB or 10 minutes. Out-of-memory and connection exhaustion do not trigger failover.[^s4] On Advanced, HA failover typically completes in under 30 seconds with no expected data loss.[^s4]

## Gotchas

- Heroku never promotes a follower on its own; on Standard, failing over to a follower is a manual migration that should start with maintenance mode.[^s3]
- After an HA failover the cache starts cold, sequences can skip values, and external clients that hard-code credentials must be updated.[^s4]
- Physical backups restore only to Postgres with the same architecture, major version and build options.[^s5]
- A follower more than 64 WAL segments behind triggers an email, and long-running transactions are terminated if lag persists for an hour.[^s3]

## When to use it

Choose Heroku Postgres when a Heroku app needs a relational store close to its dynos, especially for consumer-facing apps that read Salesforce data at high volume. Trailhead's examples are a public product catalog served from synced tables and write-back of customer actions into a custom Salesforce object.[^s6] Because repeated reads hit Postgres instead of Salesforce, the org sees only one read per changed record.[^s6]

## Connections

Heroku Postgres is **part of** `kt:heroku`, its parent platform, and is a hosted form of the open-source `kt:postgresql` database **queried with** `kt:sql`.[^s1] It is **consumed by** `kt:heroku-connect`, which authorizes to Salesforce over OAuth and syncs mapped objects one-way or bidirectionally into its tables.[^s6] It **integrates with** `kt:salesforce-connect`, which can proxy Postgres data back into Salesforce on demand, the reverse direction of Connect's replication.[^s6] It is **related** to `kt:data-integration`: syncing CRM data into Postgres trades real-time access for fast, low-latency SQL reads next to the app.[^s6]

## Sources
[^s1]: Heroku Dev Center, "Choosing the Right Heroku Postgres Plan". https://devcenter.Heroku.com/articles/heroku-postgres-plans (accessed 2026-12-09)
[^s2]: Heroku Dev Center, "Heroku Postgres Rollback". https://devcenter.heroku.com/articles/heroku-postgres-rollback (accessed 2026-12-09)
[^s3]: Heroku Dev Center, "Heroku Postgres Follower Databases". https://devcenter.heroku.com/articles/fast-database-changeovers (accessed 2026-12-09)
[^s4]: Heroku Dev Center, "High Availability on Heroku Postgres". https://devcenter.heroku.com/articles/heroku-postgres-ha (accessed 2026-12-09)
[^s5]: Heroku Dev Center, "Heroku Postgres Data Safety and Continuous Protection". https://devcenter.heroku.com/articles/heroku-postgres-data-safety-and-continuous-protection (accessed 2026-12-09)
[^s6]: Trailhead, "Integrate Salesforce with Heroku via Heroku Connect". https://trailhead.salesforce.com/content/learn/modules/salesforce_heroku_integration/integrating_with_heroku_connect (accessed 2026-12-09)
