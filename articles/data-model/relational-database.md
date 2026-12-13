---
id: kt:relational-database
type: ExternalConcept
title: Relational Database
aliases: [relational model, RDBMS, relational database management system]
domain: data-model
summary: >-
  A database that organizes data as related tables (relations) of rows and columns, linked by primary and foreign
  keys and queried declaratively with SQL; the model, introduced by E. F. Codd in 1970, underlies the Salesforce
  object model and the shared multitenant database beneath it.
release: "Winter '27"
status: concept
broader: [kt:computer-science]
related: [kt:object-relationships, kt:custom-objects, kt:multitenancy, kt:heroku-postgres, kt:skinny-tables]
relations:
  - {predicate: queriedWith, object: kt:sql}
  - {predicate: consumedBy, object: kt:postgresql}
  - {predicate: consumedBy, object: kt:metadata-driven-architecture}
  - {predicate: contrastsWith, object: kt:soql}
sources:
  - id: s1
    title: "A Relational Model of Data for Large Shared Data Banks (Communications of the ACM 13(6), June 1970)"
    publisher: E. F. Codd, IBM Research / ACM (course copy, University of Michigan)
    url: https://web.eecs.umich.edu/~michjc/eecs584/Papers/codd_1970.pdf
    type: peer-reviewed
    accessed: 2026-12-13
  - id: s2
    title: "The relational database"
    publisher: IBM
    url: https://www.ibm.com/history/relational-database
    type: partner
    accessed: 2026-12-13
  - id: s3
    title: "Database Basics and Types: Relational vs Non-relational (Understand the Basics of Databases)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/big-data-strategy/understand-the-basics-of-databases
    type: official-learning
    accessed: 2026-12-13
  - id: s4
    title: "Platform Multitenant Architecture"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/fundamentals/platform-multitenant-architecture
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Optimize Customer Data with Standard and Custom Objects"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/en/data_modeling/objects_intro
    type: official-learning
    accessed: 2026-12-13
  - id: s6
    title: "Multitenancy and Metadata Overview (Best Practices for Deployments with Large Data Volumes)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-concepts-multitenancy-and-metadata.html
    type: official-docs
    accessed: 2026-12-13
created: 2026-12-13
---

# Relational Database

A relational database stores data in multiple related tables instead of one large structure: each table holds rows (records) and columns (attributes), and tables are tied together by keys.[^s3] Parent tables carry primary keys, child tables point back to them with foreign keys, and the data is read and changed with SQL.[^s3] For Salesforce practitioners the model matters twice over: the object model you design in Setup is explained in relational terms, and the platform itself runs on a shared relational database that it uses in an unusual, metadata-driven way.[^s4][^s5]

## Origins

The model comes from E. F. Codd's paper "A Relational Model of Data for Large Shared Data Banks", published in Communications of the ACM in June 1970 while he worked at IBM's San Jose research laboratory.[^s1][^s2] Codd defined a relation as a set of n-tuples drawn from n domains, and argued that users and programs should be unaffected when the internal representation of the data changes, an idea now called data independence.[^s1] The paper also named the **primary key** (a domain or combination of domains that uniquely identifies each tuple), described what is now called a foreign key (values that match the primary key of another relation), and introduced a normal form that removes nested, non-simple domains.[^s1]

IBM's System R project, begun in 1973, turned the theory into a working system; Donald Chamberlin and Raymond Boyce developed SQL there, and Patricia Selinger built a cost-based query optimizer.[^s2] Relational Software, later renamed Oracle, shipped the first commercially available relational database in 1977, IBM's DB2 followed in 1983, and Codd received the ACM Turing Award in 1981.[^s2]

## Key properties

- **Normalized structure.** Data is split across related tables to avoid repetition, unlike denormalized non-relational stores.[^s3]
- **Declarative access.** Relational data is queried with SQL, while many non-relational stores offer limited SQL or none.[^s3]
- **ACID transactions.** Transactions are atomic, consistent, isolated and durable; relational systems favor consistency over availability, whereas NoSQL stores described by BASE favor availability.[^s3]

Trailhead dates relational databases to the 1970s and contrasts them with the four non-relational families: key-value, column-oriented, document and graph.[^s3]

## Relational thinking in Salesforce

Salesforce teaches its data model by analogy: objects are database tables, fields are columns and records are rows, with standard objects such as Account and Contact alongside custom objects whose API names end in `__c`.[^s5]

Under the hood the analogy stops being literal. The platform uses a single shared multitenant database with one schema, and creating a custom object does not create an actual table.[^s4] Object and field definitions are metadata in a Universal Data Dictionary (tables such as MT_Objects and MT_Fields), and every tenant's records live in a large MT_Data table of variable-length "flex columns", partitioned by OrgID.[^s4] Because native indexes on flex columns are impractical, the platform copies values into pivot tables such as MT_Indexes and MT_Relationships, and its optimizer uses tenant-, group- and user-level statistics to choose a query plan.[^s4] The large-data-volume guide describes these few large tables as heap storage from which the engine materializes "virtual tables" at runtime.[^s6]

## Gotchas for practitioners

Traditional relational tuning skills only partly transfer. Because the platform generates the SQL behind most operations, you cannot hand-tune it, and tuning based on your org's schema may not affect the underlying structures as expected.[^s6] Instead, performance depends on the platform's own mechanisms, such as its index pivot tables and its statistics-driven optimizer, so design queries and data to work with them.[^s4][^s6] Developers coming from SQL should also expect SOQL's object-relationship syntax in place of explicit joins.[^s5]

## Connections

The relational database is a core idea of **computer science** (`kt:computer-science`), its broader concept.[^s1] It is **queried with** `kt:sql`, the language System R produced, and it **contrasts with** `kt:soql`, which keeps relational SELECT syntax but traverses object relationships instead.[^s2][^s5] `kt:postgresql`, and therefore `kt:heroku-postgres`, is a relational database in the classic sense.[^s3] The Salesforce `kt:metadata-driven-architecture` and `kt:multitenancy` consume a relational database but layer virtual tables on top of it, so platform-specific performance features such as `kt:skinny-tables` stand in for classic schema tuning.[^s4][^s6] At the design level, `kt:custom-objects` and `kt:object-relationships` are where relational modeling ideas such as tables and foreign keys show up for admins.[^s5]

## Sources

[^s1]: E. F. Codd, "A Relational Model of Data for Large Shared Data Banks", Communications of the ACM 13(6), June 1970. https://web.eecs.umich.edu/~michjc/eecs584/Papers/codd_1970.pdf (accessed 2026-12-13)
[^s2]: IBM, "The relational database". https://www.ibm.com/history/relational-database (accessed 2026-12-13)
[^s3]: Salesforce Trailhead, "Understand the Basics of Databases" (Big Data Strategy). https://trailhead.salesforce.com/content/learn/modules/big-data-strategy/understand-the-basics-of-databases (accessed 2026-12-13)
[^s4]: Salesforce Architects, "Platform Multitenant Architecture". https://architect.salesforce.com/fundamentals/platform-multitenant-architecture (accessed 2026-12-13)
[^s5]: Salesforce Trailhead, "Optimize Customer Data with Standard and Custom Objects". https://trailhead.salesforce.com/en/data_modeling/objects_intro (accessed 2026-12-13)
[^s6]: Salesforce Developers, "Multitenancy and Metadata Overview", Best Practices for Deployments with Large Data Volumes. https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-concepts-multitenancy-and-metadata.html (accessed 2026-12-13)
