---
id: kt:salesforce-crm-connector
type: Feature
title: Salesforce CRM Connector
aliases: [CRM connector, Data 360 CRM connector, Data Cloud Salesforce CRM connector, CRM connection, Salesforce CRM data stream]
domain: data-cloud-and-ai
summary: >-
  The native Data 360 connector that ingests objects from the home Salesforce org and other connected orgs into data
  lake objects through CRM data streams, using batch or streaming refresh and a dedicated connector permission set.
release: "Winter '27"
status: current
created: 2026-12-25
broader: [kt:data-streams, kt:data-cloud]
related: [kt:data-lake-objects, kt:data-model-objects, kt:data-cloud-one, kt:data-360-sandboxes, kt:unstructured-data-in-data-cloud]
relations:
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: dependsOn, object: kt:change-data-capture}
  - {predicate: alternativeTo, object: kt:zero-copy-data-federation}
  - {predicate: integratesWith, object: kt:data-actions}
sources:
  - id: s1
    title: "Salesforce CRM Connector"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.c360_a_salesforce_crm_connector.htm&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "Create a Salesforce CRM Data Stream"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.c360_a_create_crm_data_stream.htm&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "Salesforce CRM Permissions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=data.c360_a_enable_user_permissions_external_salesforce_org.htm&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Data Stream Schedule in Data 360"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_data_stream_schedule.htm&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s5
    title: "Data Refresh Process for Extraction"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_crm_data_refresh_process_for_extraction.htm&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s6
    title: "CRM Connector Streaming"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=data.c360_a_crm_connector_streaming.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-25
  - id: s7
    title: "Data 360 Salesforce CRM Data Stream Object and Field Availability Troubleshooting"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005299092&type=1
    type: official-docs
    accessed: 2026-12-25
  - id: s8
    title: "Data 360: Full Refresh for CRM, SFMC, WebSDK or Ingestion API Data Streams"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000389693&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-25
---

# Salesforce CRM Connector

The Salesforce CRM connector is the built-in way to bring data from Salesforce orgs (Sales, Service and industry cloud objects) into Data 360, formerly Data Cloud. It is ingest-only: the connection copies records into Data 360 and does not share data back to the connected org, apart from data actions sent to it as a target.[^s1] Each selected object becomes its own CRM data stream that lands in a data lake object (DLO), which can then be mapped to data model objects (DMOs).[^s2]

## How it works

- **Home org and other orgs.** Data 360 connects automatically to the org it is provisioned in, creating a data source and a data action target there; any other org needs a manual connection. One org can also feed several Data 360 instances through standard CRM connections.[^s1]
- **Data bundles.** An optional starter data bundle creates the streams, maps source objects to DMOs and sets DMO relationships for a business domain, such as the Service Cloud or Loyalty bundles.[^s1][^s7]
- **Stream creation.** A single creation step can select up to 30 objects, each producing one data stream. All fields are selected by default, and you can add formula fields that return a number, text or date.[^s2]
- **Deleted records.** Soft-deleted records still in the Recycle Bin (up to 15 days) can be kept by creating a Deleted Record DLO, which is only available for structured streams.[^s2]

## Refresh modes

Batch CRM streams start with a full refresh that replaces the whole destination dataset, then run incremental refreshes that pull changes made since the previous extraction began.[^s5] The schedule page lists incremental refreshes every 10 minutes, while periodic full refresh is off by default in new streams and must be turned on by setting a full refresh interval, measured in days.[^s4][^s5] Admins can trigger a full or incremental run on demand with Refresh Now, though ContentVersion streams cannot be refreshed that way.[^s5] Salesforce recommends forcing a full refresh after field changes to a stream or a large burst of deletions, so that the change appears before the next scheduled full load.[^s8]

Streaming mode reflects org changes with minimal latency instead of the 10–15 minute batch checks. Every stream still does its first full load in batch, then switches to streaming if it is eligible.[^s6] An object must support change events to stream; otherwise the stream processes in batch.[^s2] A stream also falls back to batch when it includes batch-ingested formula fields, targets a Deleted Record DLO, has a filter, or when extra users were added to the connector permission set.[^s6]

## Permissions and gotchas

- **Connector permission set.** Connecting an org creates the Data Cloud Salesforce Connector permission set for the Platform Integration User. Its object, field and system permissions decide what Data 360 can read.[^s1][^s3]
- **View All Records.** Objects need View All Records and fields need read access. View All Fields is on by default, View All Records is not, and lookup targets usually need read access even if they are not ingested.[^s3][^s7]
- **Missing objects.** Many objects stay invisible until a feature or system permission is enabled in the source org. Examples are Product2 and Pricebook2 access for OrderItem, or the Access Activities permission for activities.[^s3][^s7]
- **Renamed permission set.** Since Winter '25 the permission set's internal API name changed and new orgs grant View All Data by default, so scripts that use the old name break.[^s3]
- **Unsupported data.** Big objects cannot be ingested, and some Event fields such as Attendees are not supported.[^s1][^s2]
- **Encrypted fields.** Classic encrypted field values arrive masked unless you choose to ingest them unmasked.[^s3]
- **Field changes.** Disabling a field clears its stored data, and a re-enabled field needs a new name.[^s2]

## When to use it

Use the CRM connector when Data 360 needs a copy of Salesforce org data for identity resolution, calculated insights, segmentation or grounding agents. It is the default ingestion path for Salesforce data and is covered for FedRAMP High and DoD IL4/5 deployments.[^s1] Choose zero-copy federation instead when the data lives in an external lakehouse rather than in a Salesforce org, and use filters in data spaces knowing they limit visibility, not what is ingested.[^s2]

## Connections

- `broader`: a specialized kind of **Data Streams** inside **Data 360**.[^s2]
- `related`: lands data in **Data Lake Objects** mapped to **Data Model Objects**; **Data Cloud One** and **Data 360 Sandboxes** change how orgs connect; **Unstructured Data in Data 360** uses its Knowledge bundle.[^s2][^s7]
- `dependsOn`: **Permission Sets** control what it reads; **Change Data Capture** events drive streaming.[^s3][^s6]
- `alternativeTo`: **Zero Copy Data Federation** for data outside Salesforce.[^s1]
- `integratesWith`: **Data Actions**, which use the same connection as a target.[^s1]

## Sources

[^s1]: Salesforce Help, "Salesforce CRM Connector". https://help.salesforce.com/s/articleView?language=en_US&id=sf.c360_a_salesforce_crm_connector.htm&type=5 (accessed 2026-12-25)
[^s2]: Salesforce Help, "Create a Salesforce CRM Data Stream". https://help.salesforce.com/s/articleView?language=en_US&id=sf.c360_a_create_crm_data_stream.htm&type=5 (accessed 2026-12-25)
[^s3]: Salesforce Help, "Salesforce CRM Permissions". https://help.salesforce.com/s/articleView?id=data.c360_a_enable_user_permissions_external_salesforce_org.htm&type=5 (accessed 2026-12-25)
[^s4]: Salesforce Help, "Data Stream Schedule in Data 360". https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_data_stream_schedule.htm&type=5 (accessed 2026-12-25)
[^s5]: Salesforce Help, "Data Refresh Process for Extraction". https://help.salesforce.com/s/articleView?language=en_US&id=data.c360_a_crm_data_refresh_process_for_extraction.htm&type=5 (accessed 2026-12-25)
[^s6]: Salesforce Help, "CRM Connector Streaming". https://help.salesforce.com/s/articleView?id=data.c360_a_crm_connector_streaming.htm&language=en_US&type=5 (accessed 2026-12-25)
[^s7]: Salesforce Help, "Data 360 Salesforce CRM Data Stream Object and Field Availability Troubleshooting". https://help.salesforce.com/s/articleView?id=005299092&type=1 (accessed 2026-12-25)
[^s8]: Salesforce Help, "Data 360: Full Refresh for CRM, SFMC, WebSDK or Ingestion API Data Streams". https://help.salesforce.com/s/articleView?id=000389693&language=en_US&type=1 (accessed 2026-12-25)
