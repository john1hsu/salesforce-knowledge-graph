---
id: kt:sql
type: Language
title: SQL
aliases: [Structured Query Language, SEQUEL, ISO/IEC 9075, ANSI SQL]
domain: development
summary: >-
  The standardized, declarative language for defining, querying and changing data in relational databases; in the
  Salesforce ecosystem it is the language of Heroku Postgres and Data 360 SQL, and the model that SOQL deliberately
  departs from.
release: "Winter '27"
status: concept
broader: [kt:relational-database]
related: [kt:soql, kt:postgresql, kt:heroku-postgres, kt:data-360-query-editor]
relations:
  - {predicate: contrastsWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:data-360-query-api}
  - {predicate: consumedBy, object: kt:heroku-postgres}
sources:
  - id: s1
    title: "ISO/IEC 9075-1:2023 Information technology — Database languages — SQL — Part 1: Framework (SQL/Framework), preview"
    publisher: ISO/IEC (via ANSI Webstore)
    url: https://webstore.ansi.org/preview-pages/ISO/preview_ISO+IEC+9075-1-2023.pdf
    type: standards-body
    accessed: 2026-12-12
  - id: s2
    title: "SEQUEL: A Structured English Query Language (SIGFIDET 1974)"
    publisher: IBM Research / ACM
    url: https://research.ibm.com/publications/sequel-a-struciured-english-query-language
    type: peer-reviewed
    accessed: 2026-12-12
  - id: s3
    title: "What is Structured Query Language (SQL)?"
    publisher: IBM Think
    url: https://www.ibm.com/think/topics/structured-query-language
    type: partner
    accessed: 2026-12-12
  - id: s4
    title: "SQL (Structured Query Language) — Research Starters"
    publisher: EBSCO Information Services
    url: https://www.ebsco.com/research-starters/computer-science/sql-structured-query-language
    type: academic
    accessed: 2026-12-12
  - id: s5
    title: "Move from SQL to SOQL"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/database_basics_dotnet/sql_to_soql
    type: official-learning
    accessed: 2026-12-12
  - id: s6
    title: "Data 360 SQL Query APIs (Data 360 Query Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/dc-sql-query-apis.html
    type: official-docs
    accessed: 2026-12-12
  - id: s7
    title: "Data 360 SQL and Tableau Hyper API (Data 360 SQL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/data-cloud-sql-context.html
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# SQL

SQL (Structured Query Language) is a domain-specific, standardized language for working with relational database management systems, and it is declarative: a query states what data is wanted, not the steps to fetch it.[^s3] Salesforce practitioners meet it in three places: as the background many developers bring to SOQL, as the language of PostgreSQL databases on Heroku, and as Data 360 SQL for querying data in Data 360 (formerly Data Cloud).[^s5][^s6][^s7]

## Origins and standardization

SQL began at IBM as SEQUEL. Donald Chamberlin and Raymond Boyce presented it at the 1974 ACM SIGMOD workshop (SIGFIDET) as a data manipulation sublanguage for relational databases, built from English keyword templates and aimed at both programmers and occasional users.[^s2] Their paper describes table operations equivalent in power to first-order predicate calculus but without bound variables or quantifiers.[^s2] The name was later shortened to SQL; the language became commercially available in 1979, and was standardized by ANSI in 1986 and by ISO in 1987.[^s3] A reference overview likewise dates its development to IBM in 1974 and notes it soon became one of the most popular query languages.[^s4]

Today the standard is the multi-part ISO/IEC 9075 series; Part 1 (SQL/Framework) reached its sixth edition in June 2023.[^s1] Its parts include Foundation, Call-Level Interface, Persistent Stored Modules, Management of External Data, XML-related specifications, multidimensional arrays and, newest, Property Graph Queries (SQL/PGQ).[^s1] Vendors add their own dialects, such as T-SQL and PL/SQL, while keeping the core ANSI commands.[^s3]

## How it works

SQL statements fall into families: data definition (DDL) such as CREATE, ALTER and DROP TABLE; data manipulation (DML) such as INSERT and UPDATE; data query with SELECT; data control with GRANT and REVOKE; and transaction control with COMMIT and ROLLBACK.[^s3] A database processes each statement by parsing, validating, optimizing and then executing it, and programs can embed SQL, call SQL modules or use a call-level interface.[^s4]

## SQL versus SOQL

Salesforce frames SOQL as similar to SQL but purpose-built for the platform, and its Trailhead module lists the differences a SQL developer must unlearn.[^s5]

- SOQL only reads data with SELECT; inserts, updates and deletes go through DML operations instead.[^s5]
- There is no `SELECT *`; you name fields or use `FIELDS(ALL)`, which returns only fields the user can access.[^s5]
- There is no JOIN clause; relationship queries use dot notation up to parents and nested subqueries down to children.[^s5]
- There is no `AS` keyword; aliases work only in aggregate queries with GROUP BY.[^s5]

The module also notes that SOQL lacks some advanced features of the SQL SELECT statement, and attributes the wildcard ban to the multi-tenant environment.[^s5]

## SQL in Data 360

Data 360 has its own SQL syntax that supports joins, subqueries, window functions and aggregations, with extensions specific to Data 360 objects.[^s6] The same Data 360 SQL serves both the Data 360 Query API and the Tableau Hyper API.[^s7] Queries can run through REST endpoints, natively from Apex, from integrated tools such as the Query Editor, DBeaver and Tableau, and through language libraries, with asynchronous execution and pagination for large result sets.[^s6]

## When to use it (and when not)

Use standard SQL against relational stores you control, such as Heroku Postgres, and Data 360 SQL for analytical queries over Data 360 objects.[^s6] For records in the core Salesforce database, use SOQL instead: SQL habits such as wildcards and explicit joins don't carry over.[^s5]

## Connections

SQL is a language for **relational databases** (`kt:relational-database`), its broader concept.[^s3] It **contrasts with** `kt:soql`, which borrows SQL's SELECT syntax but drops writes, wildcards and joins.[^s5] It is **consumed by** `kt:data-360-query-api` through Data 360 SQL, which the `kt:data-360-query-editor` also runs.[^s6][^s7] It is the query language of `kt:postgresql` and so of `kt:heroku-postgres`, which embody the standard's relational model.[^s1][^s3]

## Sources

[^s1]: ISO/IEC, "ISO/IEC 9075-1:2023 Information technology — Database languages — SQL — Part 1: Framework (SQL/Framework)", preview. https://webstore.ansi.org/preview-pages/ISO/preview_ISO+IEC+9075-1-2023.pdf (accessed 2026-12-12)
[^s2]: D. D. Chamberlin and R. F. Boyce, "SEQUEL: A Structured English Query Language", SIGFIDET 1974, IBM Research. https://research.ibm.com/publications/sequel-a-struciured-english-query-language (accessed 2026-12-12)
[^s3]: IBM Think, "What is Structured Query Language (SQL)?". https://www.ibm.com/think/topics/structured-query-language (accessed 2026-12-12)
[^s4]: EBSCO Research Starters, "SQL (Structured Query Language)". https://www.ebsco.com/research-starters/computer-science/sql-structured-query-language (accessed 2026-12-12)
[^s5]: Salesforce Trailhead, "Move from SQL to SOQL". https://trailhead.salesforce.com/content/learn/modules/database_basics_dotnet/sql_to_soql (accessed 2026-12-12)
[^s6]: Salesforce Developers, "Data 360 SQL Query APIs" (Data 360 Query Guide). https://developer.salesforce.com/docs/data/data-cloud-query-guide/guide/dc-sql-query-apis.html (accessed 2026-12-12)
[^s7]: Salesforce Developers, "Data 360 SQL and Tableau Hyper API" (Data 360 SQL Reference). https://developer.salesforce.com/docs/data/data-cloud-query-guide/references/dc-sql-reference/data-cloud-sql-context.html (accessed 2026-12-12)
