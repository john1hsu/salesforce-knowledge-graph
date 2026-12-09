---
id: kt:data-360-sandboxes
type: Feature
title: Data 360 Sandboxes
aliases: [Data 360 sandbox, Data Cloud sandboxes, Data Cloud in sandbox environments, Data 360 in sandboxes]
domain: data-cloud-and-ai
summary: >-
  Support for running Data 360 (formerly Data Cloud) inside Salesforce sandboxes, where the sandbox receives a copy of
  the production org's Data 360 configuration but none of its Data 360 data, so teams can build and test before promoting.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:sandbox-types]
related: [kt:data-kits, kt:data-streams, kt:calculated-insights, kt:identity-resolution, kt:data-cloud-segmentation, kt:digital-wallet]
relations:
  - {predicate: dependsOn, object: kt:data-cloud-one}
  - {predicate: consumedBy, object: kt:devops-center}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:application-lifecycle-management}
sources:
  - id: s1
    title: "How to Set Up Your Data 360 Sandbox for Success (Data 360 Sandboxes)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-360-sandboxes/set-up-your-data-360-sandbox
    type: official-learning
    accessed: 2026-12-09
  - id: s2
    title: "Refresh and Synchronize Your Data 360 Sandbox Effectively (Data 360 Sandboxes, Japanese edition)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/ja/content/learn/modules/data-360-sandboxes/refresh-and-synchronize-your-data-360-sandbox
    type: official-learning
    accessed: 2026-12-09
  - id: s3
    title: "Data Cloud in Sandbox Environments Is Now GA"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/01/data-cloud-in-sandbox-environments
    type: official-blog
    accessed: 2026-12-09
created: 2026-12-09
---

# Data 360 Sandboxes

**Data 360 sandboxes** let a team run Data 360 (renamed from Data Cloud on October 14, 2025) inside an ordinary
Salesforce sandbox, so data streams, mappings, identity rules, insights and segments can be built and tested away from
production.[^s1] Salesforce announced general availability of Data Cloud in sandboxes in January 2025 and stated that all
Data Cloud features are fully functional there.[^s3] Data 360 is supported in every standard sandbox type: Developer,
Developer Pro, Partial Copy and Full. The tiers differ in how much core CRM data they hold, but Data 360 behaves the same
in each once provisioned.[^s1]

## How it works

Data 360 must already be provisioned in the production org before the sandbox is created.[^s1] The sandbox is created
from production Setup like any other; the admin then logs in to it, opens Data Cloud Setup and clicks Get Started, and
configures permission sets, time zone, data stream naming and retention settings.[^s1] Trailhead describes enablement as
typically taking 15 to 30 minutes, followed by another 30 to 60 minutes for basic settings to arrive from production;
the GA announcement simply says setup takes a few minutes.[^s1][^s3] Sandboxes created before August 1, 2024 need a
refresh before Data Cloud can be provisioned in them, and provisioning for an org is arranged through the account
executive.[^s3]

What the sandbox receives is configuration, not data:

- Data streams, data model objects, calculated insights and segments are replicated, but they contain no records.[^s1]
- Calculated insight definitions are copied as metadata; their output data is not.[^s1]
- Identity resolution rules are copied, yet unified profiles are not and must be rebuilt by running identity resolution.[^s1][^s2]
- Connections are replicated without their authorization, so they show as Inactive until someone reauthenticates them.[^s3]
- Partial Copy and Full sandboxes still replicate core CRM data automatically, which can then be ingested.[^s3]

## Refresh and synchronization

A sandbox that is never refreshed drifts from production, and a segment tested against old identity rules can then
fail after deployment.[^s2] Refreshing pulls the current Data 360 configuration (data streams, calculated insights,
segments) from the source org but no data, and it overwrites work done in the sandbox, so Trailhead advises backing up
sandbox metadata in a DevOps data kit first.[^s2] Refreshing a CRM sandbox that feeds Data 360 changes its org ID and
disconnects it, so the recommended preparation is to back up the CRM stream configuration in a data kit, delete streams
sourced from that org, and disconnect it in the Salesforce CRM connector before refreshing.[^s2]

After a refresh the checklist is: recreate permission sets, reconnect the CRM sandbox, reinstall the data kit and
redeploy streams, reauthenticate external connectors such as Marketing Cloud Engagement, and manually trigger the first
identity resolution run.[^s2] A sandbox acting as a Data Cloud One companion org is disconnected from its home Data 360
org by a refresh, and the link must be re-established.[^s2]

## Limits and gotchas

- Using a Data 360 sandbox consumes credits from the production org, so sandbox ingestion and processing are not free.[^s1]
- Sandboxes aren't available in a Trailhead Playground, so hands-on practice needs a real org with Data 360 provisioned.[^s1]
- Inherited configuration can leave orphaned data streams or stale mappings; run a metadata clean-up after creation.[^s1]
- Credentials never travel with the sandbox; S3, Azure and other external connectors must be reauthenticated.[^s1][^s3]

## When to use it (and when not)

Use a Data 360 sandbox for any change whose effect on unified profiles, segment counts or activations should be
proven before production: new data streams, revised identity rule sets or new calculated insights.[^s2][^s3] A
Developer sandbox suits proofs of concept, while a Full sandbox comes closest to production for end-to-end testing.[^s1]
Because no Data 360 data is copied, realistic test volumes must be ingested deliberately, and that ingestion costs
credits.[^s1]

## Connections

A Data 360 sandbox is a specialization of both `kt:data-cloud` and the standard `kt:sandbox-types`. It copies the
configuration of `kt:data-streams`, `kt:calculated-insights`, `kt:identity-resolution` rules and
`kt:data-cloud-segmentation` segments without their data.[^s1] `kt:data-kits` are the main vehicle for backing up
and promoting that configuration; promotion can also use change sets, the Salesforce CLI, the `kt:metadata-api` and
`kt:devops-center`, placing these sandboxes inside the wider `kt:application-lifecycle-management` flow.[^s3]
Sandbox usage draws on the production org's credits, which ties it to credit tracking in the `kt:digital-wallet`.[^s1] In
`kt:data-cloud-one` setups the sandbox can be a companion org whose connection must be verified and restored after
refreshes.[^s1][^s2]

## Sources
[^s1]: Trailhead, "How to Set Up Your Data 360 Sandbox for Success". https://trailhead.salesforce.com/content/learn/modules/data-360-sandboxes/set-up-your-data-360-sandbox (accessed 2026-12-09)
[^s2]: Trailhead, "Refresh and Synchronize Your Data 360 Sandbox Effectively" (Japanese edition). https://trailhead.salesforce.com/ja/content/learn/modules/data-360-sandboxes/refresh-and-synchronize-your-data-360-sandbox (accessed 2026-12-09)
[^s3]: Salesforce Developers Blog, "Data Cloud in Sandbox Environments Is Now GA" (2025-01-30). https://developer.salesforce.com/blogs/2025/01/data-cloud-in-sandbox-environments (accessed 2026-12-09)
