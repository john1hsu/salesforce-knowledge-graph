---
id: kt:postgresql
type: Product
title: PostgreSQL
aliases: [Postgres, Postgres95, POSTGRES]
domain: integration
summary: >-
  The open-source object-relational database system that descends from UC Berkeley's POSTGRES project; in the
  Salesforce ecosystem it is the engine behind Heroku Postgres and a source that Data 360 (Data Cloud) can ingest
  through its PostgreSQL connectors.
release: "Winter '27"
status: current
broader: [kt:relational-database]
related: [kt:heroku-postgres, kt:data-streams, kt:data-lake-objects, kt:zero-copy-data-federation]
relations:
  - {predicate: queriedWith, object: kt:sql}
  - {predicate: consumedBy, object: kt:heroku-postgres}
  - {predicate: integratesWith, object: kt:data-cloud}
sources:
  - id: s1
    title: "About PostgreSQL"
    publisher: The PostgreSQL Global Development Group
    url: https://www.postgresql.org/about/
    type: partner
    accessed: 2026-12-12
  - id: s2
    title: "What Is PostgreSQL? (PostgreSQL 19 Documentation)"
    publisher: The PostgreSQL Global Development Group
    url: https://www.postgresql.org/docs/current/intro-whatis.html
    type: partner
    accessed: 2026-12-12
  - id: s3
    title: "A Brief History of PostgreSQL (PostgreSQL 19 Documentation)"
    publisher: The PostgreSQL Global Development Group
    url: https://www.postgresql.org/docs/current/history.html
    type: partner
    accessed: 2026-12-12
  - id: s4
    title: "Heroku Postgres Version Support"
    publisher: Heroku Dev Center
    url: https://devcenter.heroku.com/articles/heroku-postgres-version-support
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "PostgreSQL Connectors (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-postgresql-connector.html
    type: official-docs
    accessed: 2026-12-12
  - id: s6
    title: "Set Up a PostgreSQL Connection (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-set-up-postgresql-connection.html
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# PostgreSQL

PostgreSQL is an open-source object-relational database system that uses and extends SQL, and it has been ACID-compliant since 2001.[^s1] It is released under a liberal license that allows use, modification and distribution for private, commercial or academic purposes.[^s2] For Salesforce practitioners it matters for two reasons: it is the engine Heroku runs as its managed database service, and it is one of the external databases Data 360 (formerly Data Cloud) can pull data from.[^s4][^s5]

## Origins

The code descends from the POSTGRES project at the University of California, Berkeley, led by Professor Michael Stonebraker, with implementation starting in 1986.[^s3] After the Berkeley project ended at version 4.2, Andrew Yu and Jolly Chen added an SQL interpreter in 1994 and released the result as Postgres95; by 1996 it was renamed PostgreSQL and numbering restarted at 6.0. "Postgres" remains an accepted name for the project.[^s3] The current documentation covers PostgreSQL 19, released on November 19, 2026, with versions 15 through 19 listed as supported.[^s1][^s2]

## How it works

PostgreSQL supports complex queries, foreign keys, triggers, updatable views, transactional integrity and multiversion concurrency control (MVCC).[^s2] Users can extend it with their own data types, functions, operators, aggregates, index methods and procedural languages.[^s2] The project highlights a broad type system (including JSON/JSONB, arrays, ranges, UUID and XML), several index types such as B-tree, GIN, GiST and BRIN, table partitioning and parallel query, plus write-ahead logging with streaming and logical replication and point-in-time recovery.[^s1] Security features include SCRAM-SHA-256, LDAP, certificate and OAuth 2.0 authentication, and column- and row-level security; foreign data wrappers and extensions such as PostGIS broaden what a single database can reach.[^s1]

## PostgreSQL on Heroku

Heroku Postgres tracks upstream major versions but on a shorter clock: Heroku supports each major version for three years, while the PostgreSQL project supports one for five.[^s4] As of the October 2026 Dev Center page, Postgres 18 is the default; 16 and 17 are available; 15 is being deprecated with end-of-life on February 28, 2027; and 13 and 14 are already deprecated.[^s4] When a new major version ships, Heroku deprecates the third-previous one. Three months after deprecation, new databases can't be created on it; at five months, forced upgrades are scheduled; and at six months, access is restricted.[^s4] Minor versions are applied automatically on Standard-tier and higher plans, so teams plan for major upgrades roughly every three years.[^s4]

## PostgreSQL as a Data 360 source

Data 360 offers PostgreSQL connectors that ingest tables from a PostgreSQL database and map them to data model objects. Listed sources include AWS RDS, AWS Aurora and Azure PostgreSQL.[^s5] The page lists both batch and Zero Copy connection methods. It describes batch ingestion as generally available and Zero Copy federation as beta, although its heading still carries a Beta label.[^s5] The connector isn't available in Government Cloud.[^s5]

Setting up a connection requires the System Administrator profile or the Data Cloud Architect permission set. The admin enters a connection URL, schema, database, and a username and password; only basic authentication is offered, and the schema limits what the connection user can see.[^s6] Salesforce advises reviewing its IP addresses first so the database accepts the connection. Data streams are created after the connection tests and saves.[^s6]

## Limits and gotchas

- Plan Heroku Postgres major upgrades well before end-of-life, because forced upgrades follow the deprecation schedule.[^s4]
- Data 360 PostgreSQL connections support basic authentication only, so use a dedicated, least-privilege database user scoped by schema.[^s6]
- Treat Zero Copy federation from PostgreSQL as beta until the connector page drops the label, and don't plan it for Government Cloud orgs.[^s5]

## Connections

PostgreSQL is a **relational database** queried with **SQL**, and it is the engine **consumed by** `kt:heroku-postgres`, whose version policy follows the upstream releases on a three-year cycle.[^s2][^s4] It **integrates with** `kt:data-cloud` through the PostgreSQL connectors, which feed `kt:data-streams` that land in `kt:data-lake-objects`.[^s5][^s6] Its beta Zero Copy method relates it to `kt:zero-copy-data-federation`, the option that queries data in place rather than copying it into Data 360.[^s5]

## Sources

[^s1]: The PostgreSQL Global Development Group, "About PostgreSQL". https://www.postgresql.org/about/ (accessed 2026-12-12)
[^s2]: The PostgreSQL Global Development Group, "What Is PostgreSQL?" (PostgreSQL 19 Documentation). https://www.postgresql.org/docs/current/intro-whatis.html (accessed 2026-12-12)
[^s3]: The PostgreSQL Global Development Group, "A Brief History of PostgreSQL" (PostgreSQL 19 Documentation). https://www.postgresql.org/docs/current/history.html (accessed 2026-12-12)
[^s4]: Heroku Dev Center, "Heroku Postgres Version Support". https://devcenter.heroku.com/articles/heroku-postgres-version-support (accessed 2026-12-12)
[^s5]: Salesforce Developers, "PostgreSQL Connectors" (Data 360 Integration Guide). https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-postgresql-connector.html (accessed 2026-12-12)
[^s6]: Salesforce Developers, "Set Up a PostgreSQL Connection" (Data 360 Integration Guide). https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-set-up-postgresql-connection.html (accessed 2026-12-12)
