---
id: kt:aws-clean-rooms
type: Product
title: AWS Clean Rooms
aliases: [Amazon Clean Rooms, AWS Clean Rooms collaboration, Bring Your Own Clean Room, BYOCR]
domain: data-cloud-and-ai
summary: >-
  Amazon Web Services' managed data clean room service, in which AWS accounts join a collaboration and analyze
  each other's tables in place under owner-set analysis rules; Data 360 Clean Rooms integrates with it natively so
  a partner whose data lives in AWS can collaborate with a Data 360 org without moving that data.
release: "Winter '27"
status: current
broader: [kt:data-clean-room, kt:cloud-computing]
related: [kt:zero-copy-data-federation, kt:digital-wallet, kt:differential-privacy]
relations:
  - {predicate: integratesWith, object: kt:data-360-clean-rooms}
  - {predicate: dependsOn, object: kt:amazon-s3}
sources:
  - id: s1
    title: "What is AWS Clean Rooms? (AWS Clean Rooms User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/clean-rooms/latest/userguide/what-is.html
    type: partner
    accessed: 2026-12-27
  - id: s2
    title: "Analysis rules in AWS Clean Rooms (AWS Clean Rooms User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/clean-rooms/latest/userguide/analysis-rules.html
    type: partner
    accessed: 2026-12-27
  - id: s3
    title: "AWS Clean Rooms Glossary (AWS Clean Rooms User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/clean-rooms/latest/userguide/glossary.html
    type: partner
    accessed: 2026-12-27
  - id: s4
    title: "Learn about Data 360 Clean Rooms"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005225176&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "Data 360 Clean Rooms (Salesforce Architects, Fundamentals)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/fundamentals/guide/data360-cleanrooms
    type: official-docs
    accessed: 2026-12-27
  - id: s6
    title: "The New Era of Data Collaboration: Introducing Salesforce Data 360 Clean Rooms"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/introducing-data360-clean-rooms/
    type: official-blog
    accessed: 2026-12-27
created: 2026-12-27
---

# AWS Clean Rooms

AWS Clean Rooms is Amazon Web Services' managed service for analyzing combined datasets with partners while no
party reveals its underlying records to the others.[^s1] For a Salesforce architect it matters because Data 360
Clean Rooms interoperates with it natively: when a partner keeps its data in AWS, the two sides can collaborate
without migrating that data into Salesforce-managed storage.[^s5][^s4] Salesforce markets this cross-cloud option
as "Bring Your Own Clean Room".[^s6]

## How it works

Work happens inside a **collaboration**, a secure logical boundary that one AWS account creates and others join;
joining creates a **membership** resource for that account.[^s3][^s1] Each collaboration allows only one member who
can run queries and only one member who can receive results, and the creator decides which member pays for query
or job compute.[^s3][^s1] Members bring **configured tables** (references to AWS Glue Data Catalog tables, for
example over data in Amazon S3), configured ML models, or ID namespaces for entity resolution.[^s3][^s1] Analysis
can be SQL queries, PySpark jobs, entity resolution in ID mapping tables, or lookalike modeling with AWS Clean
Rooms ML.[^s1] Data is not copied into the service: queries read it from its original location, which can also be
Athena views, a Snowflake warehouse or Databricks tables shared through Delta Sharing.[^s1]

Each data owner protects its table with an **analysis rule**; a configured table without one can join a
collaboration but cannot be queried.[^s2] There are three owner-selectable rule types:[^s2]

- **Aggregation**: COUNT, SUM and AVG statistics over optional dimensions, with inner joins only, for segment analysis and attribution.[^s2]
- **List**: row-level lists of the overlap between tables, for enrichment and segment building, with no scalar functions.[^s2]
- **Custom**: any analysis that the owner reviewed in advance as an analysis template, or that comes from an allowed query creator.[^s2][^s3]

When a query touches several tables, the service enforces the most restrictive controls among them.[^s2] Further
controls include minimum aggregation thresholds, disallowed output columns, differential privacy on custom rules,
analysis logs, and Cryptographic Computing for Clean Rooms, which keeps data encrypted while queries run.[^s2][^s1]

## Using it with Data 360

Data 360 supports two kinds of clean room collaboration: between two Data 360 orgs, and cross-cloud with AWS
Clean Rooms when one or more parties store their data in AWS.[^s4] In the Data 360 flow the provider (often a
publisher) defines a use case template, catalogs its S3 data in AWS Glue, and names an S3 location for results;
the consumer (often an advertiser) installs the template package or allow-lists the provider, maps its data and
creates the collaboration.[^s4] Personal data is hashed with SHA256 before it enters, and aggregate results need a
minimum of 1,000 unique records.[^s4] The architect guide describes queries being pushed down to the source, with
only aggregated results crossing platforms.[^s5]

## Gotchas and design notes

- **Residency.** Multi-cloud collaborations must check that the AWS and Data 360 regions line up with data-residency rules.[^s5]
- **Cost lands in two places.** AWS bills compute to the member the collaboration creator names as payer, while Data 360 work consumes credits, so plan Digital Wallet monitoring.[^s1][^s5]
- **External warehouses add charges.** A provider reading from Snowflake can pay egress and compute each time a query runs.[^s1]
- **Single querier.** The one-querier, one-recipient rule shapes who plays which role, so settle it before building templates.[^s3]
- **Roadmap items.** The architect guide lists broader cross-clean-room compatibility as future work, so confirm what is GA before committing.[^s5]

Choose the AWS route when the partner already runs on AWS and won't move data; choose an org-to-org Data 360
collaboration when both parties are Data 360 customers.[^s4][^s5]

## Connections

AWS Clean Rooms is a product implementation of the general **data clean room** pattern and an AWS cloud service
(`broader`).[^s1] It **integrates with** `kt:data-360-clean-rooms`, the Salesforce feature that hosts the
cross-cloud collaboration.[^s4] It **depends on** `kt:amazon-s3`, where members store the data behind their
configured tables.[^s1] It is related to `kt:zero-copy-data-federation`, the in-place access model both platforms
follow; to `kt:differential-privacy`, one of its custom-rule controls; and to `kt:digital-wallet`, where the Data
360 side of the cost shows up.[^s5][^s2]

## Sources
[^s1]: Amazon Web Services, "What is AWS Clean Rooms?". https://docs.aws.amazon.com/clean-rooms/latest/userguide/what-is.html (accessed 2026-12-27)
[^s2]: Amazon Web Services, "Analysis rules in AWS Clean Rooms". https://docs.aws.amazon.com/clean-rooms/latest/userguide/analysis-rules.html (accessed 2026-12-27)
[^s3]: Amazon Web Services, "AWS Clean Rooms Glossary". https://docs.aws.amazon.com/clean-rooms/latest/userguide/glossary.html (accessed 2026-12-27)
[^s4]: Salesforce Help, "Learn about Data 360 Clean Rooms". https://help.salesforce.com/s/articleView?id=005225176&language=en_US&type=1 (accessed 2026-12-27)
[^s5]: Salesforce Architects, "Data 360 Clean Rooms". https://architect.salesforce.com/docs/architect/fundamentals/guide/data360-cleanrooms (accessed 2026-12-27)
[^s6]: Salesforce, "The New Era of Data Collaboration: Introducing Salesforce Data 360 Clean Rooms". https://www.salesforce.com/blog/introducing-data360-clean-rooms/ (accessed 2026-12-27)
