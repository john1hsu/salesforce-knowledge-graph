---
id: kt:amazon-s3
type: Product
title: Amazon S3
aliases: [Amazon Simple Storage Service, AWS S3, S3 bucket, Amazon S3 Storage Connector]
domain: integration
summary: >-
  Amazon Web Services' object storage service, which keeps data as objects in buckets; in the Salesforce ecosystem it
  is a common landing zone for file-based integration, read by the Data 360 (Data Cloud) Amazon S3 connector for
  structured and unstructured data and written to by activations, AppFlow and AWS Clean Rooms.
release: "Winter '27"
status: current
broader: [kt:cloud-computing]
related: [kt:data-streams, kt:data-lake-objects, kt:unstructured-data-in-data-cloud, kt:batch-data-synchronization, kt:data-cloud-activation]
relations:
  - {predicate: consumedBy, object: kt:data-cloud}
  - {predicate: consumedBy, object: kt:amazon-appflow}
  - {predicate: consumedBy, object: kt:aws-clean-rooms}
  - {predicate: integratesWith, object: kt:aws-lambda}
  - {predicate: dependsOn, object: kt:openid-connect}
sources:
  - id: s1
    title: "What is Amazon S3? (Amazon S3 User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/AmazonS3/latest/dev/Introduction.html
    type: partner
    accessed: 2026-12-27
  - id: s2
    title: "Amazon S3 Storage Connector (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-cloud-storage-connector.html
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "Configure Amazon S3 Bucket Policies and Permissions (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-awss3-bucket-policies.html
    type: official-docs
    accessed: 2026-12-27
  - id: s4
    title: "Create an Unstructured Data Connection from Amazon S3 (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-awss3-udlo.html
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "Use Identity Provider–Based Authentication for S3 Connectors (Data 360 Integration Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-awss3-connector-idp-settings.html
    type: official-docs
    accessed: 2026-12-27
  - id: s6
    title: "How to Use the Amazon S3 Storage Connector in Data Cloud"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/10/how-to-use-the-amazon-s3-storage-connector-in-data-cloud
    type: official-blog
    accessed: 2026-12-27
created: 2026-12-27
---

# Amazon S3

Amazon Simple Storage Service (S3) is AWS's object storage service. It stores any amount of data as **objects** (the data plus its metadata) inside **buckets**, and each object is found by its **key**, a name that is unique within its bucket.[^s1] Versioning is optional; when it is on, a key plus a version ID identifies one object.[^s1] For Salesforce architects, S3 matters less as storage than as a meeting point: it is the place where files are handed between Salesforce and the AWS side of an integration, most visibly through the Data 360 (formerly Data Cloud) Amazon S3 connector.[^s2][^s6]

## How S3 works

AWS now offers several bucket types: general purpose, directory, table and vector buckets. General purpose bucket names are global, and a bucket cannot move to another Region after it is created.[^s1] Storage classes trade cost against access speed. They run from S3 Express One Zone and S3 Standard through Standard-IA, One Zone-IA and Intelligent-Tiering to the three Glacier archive classes.[^s1] Reads are strongly consistent after a PUT or DELETE in every Region, overwrites included, while bucket configuration changes are only eventually consistent.[^s1] Buckets and objects start private, Block Public Access is on by default, and ACLs are off by default, so access is normally granted through IAM policies, bucket policies (capped at 20 KB) or access points.[^s1]

## S3 in Data 360

The Amazon S3 storage connector ingests data from a bucket directory into Data 360 and keeps pulling new data sets from that directory on a schedule.[^s2] The Salesforce Developers blog describes it as a batch job that reads CSV and Parquet files, can run anywhere from hourly to monthly, and is available in every org by default. A data stream is defined by bucket, directory, file type and a file name that may use a `*` wildcard.[^s6] Activations can also write files back to a bucket, which is why the permission set differs by direction.[^s3]

For unstructured content such as documents, an **unstructured data lake object** reads every folder and subfolder under a directory (up to five directories per object), maps to an unstructured data model object, and can get a search index by default.[^s4] To keep the object current, a Salesforce-supplied installer script deploys an AWS Lambda function and a Secrets Manager secret that tell a Salesforce connected app when files are added, changed or deleted.[^s4] That connected app uses JWT OAuth with a certificate and the `api`, `refresh_token` and `cdp_ingest_api` scopes.[^s4]

## Access and security

- Ingestion needs `s3:GetBucketLocation`, `s3:GetObject` and `s3:ListBucket`; activation also needs `s3:PutObject` and `s3:DeleteObject`.[^s3]
- Grant the Data 360 principal through a bucket policy or an IAM identity policy, not both; a bucket in another AWS account must name the external principal explicitly.[^s3]
- Buckets encrypted with SSE-KMS also need a key policy allowing `kms:Decrypt` and `kms:GenerateDataKey`, scoped to S3 in that Region.[^s3]
- A VPC endpoint `Deny` can restrict the bucket, but a too-broad deny can lock out administrators until the root account restores access.[^s3]

Authentication can use an IAM user's access key and secret, as the blog walks through.[^s6] The alternative avoids long-lived keys: register the org's My Domain URL (plus `/services/connectors`) as an OpenID Connect identity provider in IAM, then let Data 360 assume a role through `sts:AssumeRoleWithWebIdentity`, guarded by an External ID.[^s5] Identity provider–based authentication currently works only for structured data, not unstructured data lake objects.[^s4][^s5]

## When to use it

S3 suits high-volume, file-based exchange where latency of an hour or more is acceptable and the data already lives in AWS.[^s6][^s1] For record-level, near-real-time sync, API or event integrations fit better. The file notification pipeline exists because a schedule alone is too slow for keeping unstructured content fresh.[^s4]

## Connections

S3 sits under `kt:cloud-computing` as AWS's storage layer.[^s1] It is **consumed by** `kt:data-cloud`, whose `kt:data-streams` and `kt:data-lake-objects` read from it and whose `kt:data-cloud-activation` can write to it.[^s2][^s3] It also feeds `kt:unstructured-data-in-data-cloud` and is a classic `kt:batch-data-synchronization` landing zone.[^s4][^s6] It is **consumed by** `kt:amazon-appflow` and `kt:aws-clean-rooms`, which both store or read data in buckets, and it **integrates with** `kt:aws-lambda`, which runs the file notification pipeline.[^s4] Keyless access **depends on** `kt:openid-connect` federation between the org and AWS IAM.[^s5]

## Sources

[^s1]: Amazon Web Services, "What is Amazon S3?" (Amazon S3 User Guide). https://docs.aws.amazon.com/AmazonS3/latest/dev/Introduction.html (accessed 2026-12-27)
[^s2]: Salesforce Developers, "Amazon S3 Storage Connector". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-cloud-storage-connector.html (accessed 2026-12-27)
[^s3]: Salesforce Developers, "Configure Amazon S3 Bucket Policies and Permissions". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-awss3-bucket-policies.html (accessed 2026-12-27)
[^s4]: Salesforce Developers, "Create an Unstructured Data Connection from Amazon S3". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-awss3-udlo.html (accessed 2026-12-27)
[^s5]: Salesforce Developers, "Use Identity Provider–Based Authentication for S3 Connectors". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-awss3-connector-idp-settings.html (accessed 2026-12-27)
[^s6]: Danielle Larregui, "How to Use the Amazon S3 Storage Connector in Data Cloud", Salesforce Developers Blog, 2023-10-26. https://developer.salesforce.com/blogs/2023/10/how-to-use-the-amazon-s3-storage-connector-in-data-cloud (accessed 2026-12-27)
