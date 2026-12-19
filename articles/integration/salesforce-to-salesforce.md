---
id: kt:salesforce-to-salesforce
type: Feature
title: Salesforce to Salesforce
aliases: [S2S, Salesforce-to-Salesforce, PartnerNetworkConnection]
domain: integration
summary: >-
  A legacy declarative feature that shares records between two Salesforce orgs through an invitation-based
  connection, where one org publishes objects and fields and the other subscribes and maps them; Salesforce is
  retiring it with the Spring '27 release.
release: "Winter '27"
status: deprecated
broader: [kt:data-integration]
related: [kt:batch-data-synchronization, kt:experience-cloud, kt:change-data-capture, kt:integration-patterns]
relations:
  - {predicate: replacedBy, object: kt:salesforce-connect}
  - {predicate: replacedBy, object: kt:partner-connect}
  - {predicate: alternativeTo, object: kt:mulesoft-for-flow-integration}
  - {predicate: alternativeTo, object: kt:data-cloud-one}
  - {predicate: alternativeTo, object: kt:platform-events}
sources:
  - id: s1
    title: "Replace Salesforce to Salesforce Before Its Spring '27 Retirement"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-to-salesforce-replacement-architecture/
    type: official-blog
    accessed: 2026-12-19
  - id: s2
    title: "PartnerNetworkConnection — Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_partnernetworkconnection.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "PartnerNetworkRecordConnection — Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_partnernetworkrecordconnection.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "Sync to a Secondary Salesforce Organization (Spring '17)"
    publisher: Salesforce Help
    url: https://resources.docs.salesforce.com/206/latest/en-us/sfdc/pdf/organization_sync.pdf
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# Salesforce to Salesforce

Salesforce to Salesforce (S2S) is a point-and-click feature for sharing records between two separate Salesforce orgs, typically a company and a business partner. Salesforce describes it as a declarative feature that shares records between two orgs, and it has announced that S2S will be retired with the Spring '27 release, so any org still using it needs a different integration strategy before its instance is upgraded.[^s1] In Winter '27 the feature still runs, which is why this node is marked deprecated rather than retired.

## How it works

An S2S relationship starts with a connection. One org sends an invitation, the other accepts, and the two orgs then trust each other; changes from the partner arrive in the receiving org under a special Connection User rather than a named person.[^s1] Each connection is stored as a `PartnerNetworkConnection` record, which the API reference defines as a Salesforce to Salesforce connection between organizations. The object is only available when the feature has been enabled in the org.[^s2]

Once connected, the publishing org chooses which objects and fields to publish, and the subscribing org subscribes and maps them to its own fields. Sync can run in both directions. Sends are queued and processed asynchronously; Salesforce retries failures and records errors in the connection's history.[^s1]

Individual records are shared by "forwarding" them to a connection. Through the API, you forward a record by creating a `PartnerNetworkRecordConnection` that names the local record and the connection. You can also name a parent record when sharing a child, list related child records to send with a parent, and choose whether open or closed tasks travel with it.[^s3] Deleting that record-connection stops sharing the record.[^s3]

S2S also underpinned Organization Sync, a replication pattern in which a secondary org mirrors a primary org so users can keep working during maintenance. That setup used a connection of type Replication between orgs of the same edition.[^s4] Its documented limits show the general shape of S2S data sharing. Formula and roll-up summary fields cannot be published, and auto-number and rich text area fields are not synced. Triggers, processes and workflows are not copied to the other org either.[^s4]

## Limits and gotchas

- **Retirement deadline.** Check the instance's Spring '27 upgrade date on Salesforce Trust and finish the production cutover several weeks before it.[^s1]
- **No parallel running.** Salesforce warns against running S2S and its replacement side by side, because doing so is likely to create duplicate records.[^s1]
- **Record-level opt-in.** Records sync only after they are forwarded (or bulk-synced in replication mode), so data quietly diverges if users forget to forward records.[^s3][^s4]
- **Field coverage gaps.** Computed fields such as formulas and roll-up summaries cannot be published, so the subscriber must recalculate them.[^s4]
- **Automation does not travel.** Triggers, processes and workflows stay in their own org and are not duplicated by the sync.[^s4]

## When to use it (and when not)

New work should not use S2S. Salesforce's replacement guidance splits by scenario.[^s1]

- **Partner collaboration:** Experience Cloud with private external access, Partner Cloud, Partner Connect (beta), or MuleSoft replication.[^s1]
- **Live read access without copying:** the Salesforce Connect cross-org adapter, which needs an add-on license and suits on-demand, small-volume reads.[^s1]
- **Shared customer data:** Data Cloud One with companion orgs, or data sharing between Data 360 instances.[^s1]
- **Editable copies in each org:** MuleSoft for Flow, the Anypoint Platform, or a custom build on Change Data Capture, platform events, REST and Bulk API 2.0.[^s1]

Partner Connect has narrow coverage. As of Winter '27 it supports accounts, contacts, leads, opportunities and cases, and it does not support formula, multiselect or most lookup fields.[^s1]

## Connections

S2S is a form of **data integration** that copies records on a schedule. That makes it a cousin of **batch data synchronization** rather than virtualization.[^s1] Its successors are typed as `replacedBy` edges. **Salesforce Connect** covers live cross-org reads, and **Partner Connect** covers partner record exchange.[^s1] **MuleSoft for Flow**, **Data Cloud One** and **platform events** with **Change Data Capture** are alternative architectures, depending on whether each org needs its own editable copy.[^s1] For partner portals, **Experience Cloud** with private sharing often removes the need for a second org at all.[^s1] Choosing among these is an application of the broader **integration patterns**.[^s1]

## Sources
[^s1]: Salesforce, "Replace Salesforce to Salesforce Before Its Spring '27 Retirement" (Nov 20, 2026). https://www.salesforce.com/blog/salesforce-to-salesforce-replacement-architecture/ (accessed 2026-12-19)
[^s2]: Salesforce Developers, "PartnerNetworkConnection". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_partnernetworkconnection.htm (accessed 2026-12-19)
[^s3]: Salesforce Developers, "PartnerNetworkRecordConnection". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_partnernetworkrecordconnection.htm (accessed 2026-12-19)
[^s4]: Salesforce Help, "Sync to a Secondary Salesforce Organization" (Spring '17). https://resources.docs.salesforce.com/206/latest/en-us/sfdc/pdf/organization_sync.pdf (accessed 2026-12-19)
