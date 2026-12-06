---
id: kt:amazon-appflow
type: Product
title: Amazon AppFlow
aliases: [AWS AppFlow, AppFlow, Amazon AppFlow Salesforce connector, Amazon AppFlow Embedded Login App]
domain: integration
summary: >-
  Amazon Web Services' fully managed, no-code integration service that moves data between SaaS applications and AWS
  services in flows run on demand, on a schedule or on events. Its Salesforce connector reads and writes Salesforce
  records (choosing REST API or Bulk API 2.0 by volume) and subscribes to Change Data Capture and platform events.
release: "Winter '27"
status: current
broader: [kt:data-integration, kt:batch-data-synchronization]
related: [kt:mulesoft-composer, kt:salesforce-private-connect, kt:refresh-token-policies]
relations:
  - {predicate: dependsOn, object: kt:connected-apps}
  - {predicate: dependsOn, object: kt:bulk-api-2}
  - {predicate: integratesWith, object: kt:change-data-capture}
  - {predicate: integratesWith, object: kt:amazon-eventbridge}
  - {predicate: alternativeTo, object: kt:event-relay}
sources:
  - id: s1
    title: "Get Started with Amazon AppFlow (Trailhead module: Amazon AppFlow)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/amazon-appflow/get-started-with-amazon-appflow
    type: official-learning
    accessed: 2026-12-06
  - id: s2
    title: "Set Up a Simple Flow (Trailhead module: Amazon AppFlow)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/amazon-appflow/set-up-a-simple-flow
    type: official-learning
    accessed: 2026-12-06
  - id: s3
    title: "Salesforce connector for Amazon AppFlow (Amazon AppFlow User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/appflow/latest/userguide/salesforce.html
    type: partner
    accessed: 2026-12-06
  - id: s4
    title: "What is Amazon AppFlow? (Amazon AppFlow User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/appflow/latest/userguide/what-is-appflow.html
    type: partner
    accessed: 2026-12-06
  - id: s5
    title: "Amazon AppFlow FAQs"
    publisher: Amazon Web Services
    url: https://aws.amazon.com/appflow/faqs/
    type: partner
    accessed: 2026-12-06
created: 2026-12-06
---

# Amazon AppFlow

Amazon AppFlow is an AWS service for exchanging data between SaaS applications such as Salesforce and AWS services such as Amazon S3 and Amazon Redshift, without writing integration code.[^s4] Trailhead's Amazon AppFlow module, produced with AWS, presents it as a two-way bridge: it can land Salesforce data in AWS and also create Salesforce records from data sitting in an S3 bucket.[^s1] Flows are built in the AppFlow console or through its API, CLI or AWS CloudFormation templates.[^s1]

## How it works

A **flow** pairs a source connection with a destination and runs on demand, on a schedule, or when an event occurs, such as a new record being created in Salesforce.[^s4][^s5] For Salesforce as a source, you pick either specific objects (custom objects included) or Salesforce events; scheduled flows can transfer only new data by watching a date field such as Created Date or Last Modified Date.[^s2] Event-triggered flows subscribe to Change Data Capture events and platform events, so Change Data Capture must be enabled in the org for that pattern.[^s3][^s1]

Between source and destination, a flow can map fields manually or from a CSV upload, apply formulas that mask, truncate or concatenate fields, drop records through per-field validations, and filter records (for example by Created Date).[^s2] For S3 destinations, advanced settings choose JSON, CSV or Parquet output, file naming and aggregation.[^s2]

The connector works in both directions. When Salesforce is the destination, the "destination record preference" chooses insert (the default), update by Salesforce record ID, upsert on an external ID field, or delete from a file of record IDs; deleted records go to the Recycle Bin.[^s3] Updating through an external ID needs upsert, because a plain update does not accept one.[^s3]

### API selection

Under **Salesforce API preference**, the default *Automatic* setting decides per run by volume.[^s3] As a source it uses REST API below 1,000,000 records and Bulk API 2.0 at or above that; as a destination the switch point is 1,000 records.[^s3] *Standard* forces REST API, which can time out on very large datasets, and *Bulk* forces Bulk API 2.0.[^s3] Because the API can change between runs, output formatting such as dates and nulls can differ, and Bulk API 2.0 runs cannot transfer compound fields.[^s3]

## Authentication and org setup

- **Authorization code grant**: you sign in and click Allow; AWS installs its managed "Amazon AppFlow Embedded Login App" connected app in the org.[^s3][^s2]
- **JWT grant**: you supply a pre-built JWT and must use your own connected app, with the AppFlow callback URL, required secret and api, refresh_token and openid scopes.[^s3]
- **API access**: the org needs API access, which is on by default in Enterprise, Unlimited, Developer and Performance editions.[^s3][^s1]
- **Refresh token policy**: set the app to "Refresh token is valid until revoked", or flows fail once the token expires.[^s1][^s3]
- **IP restrictions**: if the org enforces login IP ranges, the AWS ranges AppFlow uses must be allowed.[^s3]

## Limits and gotchas

- A Salesforce source run imports at most 15 GB, which AWS estimates at about 7.5 million records; split larger loads into filtered flows.[^s3]
- Schedule-triggered flows can run at most once per minute.[^s3]
- New Salesforce fields are picked up automatically only when the destination is Amazon S3.[^s3]
- Data is encrypted in transit and at rest with an AWS managed KMS key by default, or a customer managed key.[^s3][^s5]
- AppFlow is a paid AWS service charged for each flow execution and for data transferred, which is why Trailhead does not have you build a flow in a playground.[^s1][^s2]

Private connectivity is optional. With Salesforce Private Connect, AppFlow uses AWS PrivateLink so traffic stays on AWS infrastructure; this needs the Manage Metadata and Manage External Connections permissions and is offered only in specific AWS Regions.[^s3][^s1]

## When to use it (and when not)

AppFlow suits admins and analysts who want nightly backups of Salesforce contacts and cases to S3, opportunity feeds into Redshift for analytics, or enriched results written back to Salesforce, without running middleware.[^s1][^s4] Its strength is scheduled and bulk record movement with light field-level transformation; it scales to millions of Salesforce records in one flow.[^s5][^s2] The AWS FAQ separately explains when AWS Glue, DataSync or EventBridge fit better than AppFlow, so check it before forcing complex pipelines or pure event routing through a flow.[^s5] On the Salesforce side, the graph's other routes into AWS and beyond are Event Relay for streaming the event bus to EventBridge and MuleSoft for multi-system orchestration.

## Connections

Amazon AppFlow is a managed form of `kt:data-integration`, most often used for `kt:batch-data-synchronization` of Salesforce records into AWS.[^s4] It **depends on** `kt:connected-apps` for OAuth access and on `kt:bulk-api-2` for large transfers, and its token handling ties it to `kt:refresh-token-policies`.[^s3] It **integrates with** `kt:change-data-capture` for event-triggered flows and with `kt:amazon-eventbridge` as a destination.[^s3] It is an **alternative to** `kt:event-relay` for getting Salesforce data into AWS, and is related to `kt:salesforce-private-connect`, which keeps its traffic private, and to `kt:mulesoft-composer`, Salesforce's own no-code integration tool.[^s1][^s3]

## Sources
[^s1]: Salesforce Trailhead, "Get Started with Amazon AppFlow". https://trailhead.salesforce.com/content/learn/modules/amazon-appflow/get-started-with-amazon-appflow (accessed 2026-12-06)
[^s2]: Salesforce Trailhead, "Set Up a Simple Flow". https://trailhead.salesforce.com/content/learn/modules/amazon-appflow/set-up-a-simple-flow (accessed 2026-12-06)
[^s3]: Amazon Web Services, "Salesforce connector for Amazon AppFlow". https://docs.aws.amazon.com/appflow/latest/userguide/salesforce.html (accessed 2026-12-06)
[^s4]: Amazon Web Services, "What is Amazon AppFlow?". https://docs.aws.amazon.com/appflow/latest/userguide/what-is-appflow.html (accessed 2026-12-06)
[^s5]: Amazon Web Services, "Amazon AppFlow FAQs". https://aws.amazon.com/appflow/faqs/ (accessed 2026-12-06)
