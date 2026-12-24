---
id: kt:api-total-usage-event-type
type: Feature
title: API Total Usage Event Type
aliases: [ApiTotalUsage, API Total Usage, API Total Usage event log file, ApiTotalUsageEventLog, API Total Usage Event Log]
domain: integration
summary: >-
  The Event Monitoring event type (ApiTotalUsage) that logs each SOAP, REST and Bulk API request to an org with its
  API family, resource, client, connected app, user, status code and whether it counted against the API limit;
  its daily log file for the previous 24 hours is free in every org, and an ApiTotalUsageEventLog object exposes
  the same data to SOQL from API version 61.0.
release: "Winter '27"
status: current
broader: [kt:integration-monitoring-and-alerting, kt:event-monitoring]
related: [kt:api-request-limits, kt:connected-apps, kt:salesforce-apis]
relations:
  - {predicate: partOf, object: kt:event-monitoring}
  - {predicate: contrastsWith, object: kt:api-usage-notifications}
  - {predicate: contrastsWith, object: kt:rest-api-limits-resource}
sources:
  - id: s1
    title: "API Total Usage (EventLogFile Supported Event Types, Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/eventlogfile-supported-event-types/object-eventlogfile-apitotalusage.html
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "ApiTotalUsageEventLog (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_apitotalusageeventlog.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Access and Use Your Event Log Files (Event Log Files: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/event-log-files-quick-look/access-and-use-your-event-log-files
    type: official-learning
    accessed: 2026-12-24
  - id: s4
    title: "API Limits and Monitoring Your API Usage"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage
    type: official-blog
    accessed: 2026-12-24
created: 2026-12-24
---

# API Total Usage Event Type

API Total Usage (event type `ApiTotalUsage`) is an Event Monitoring event type that records details of Platform SOAP API, Platform REST API and Bulk API requests made to an org.[^s1] Where most API monitoring tools in Salesforce report a running count against the daily allocation, this event type logs individual requests, so it is the tool for answering "which app, user or client is making these calls?"[^s4] It is one of the few event types that every Enterprise, Unlimited and Performance Edition org gets at no extra cost, alongside Login, Logout and a handful of others.[^s3]

## What each event records

Each event describes one request. The event log file schema includes:[^s1]

- **Client category and name**: a category such as LIGHTNING_UI, EXTERNAL_APPLICATION, SALESFORCE or AGENTFORCE_AGENT, plus a client name that can come from the `Sforce-Call-Options` header.[^s1]
- **API family, resource and version**: the family (REST, SOAP, Bulk, ApexREST and others), the method or REST path called, and the API version used.[^s1]
- **Who and from where**: the connected app ID and name, the user ID and username, and the client IP address.[^s1]
- **Outcome**: the HTTP method, HTTP status code, the object accessed, and a Boolean showing whether the call counted against the API limit.[^s1]
- **Correlation**: a request ID that is shared by all events from the same transaction.[^s1]

The request ID matters because one REST call can produce both an API Total Usage event and a REST API event, and the ID ties them together.[^s4] The blog post from the Salesforce API product team highlights the connected app ID, client name, user ID, client IP and request ID as the fields that identify where traffic comes from.[^s4]

## How to get the data

Without an Event Monitoring license, an org can view daily API Total Usage log files covering the previous 24 hours.[^s4] Trailhead summarises the standard tier as daily CSV files kept for 24 hours, while the Event Monitoring add-on adds hourly files and retention of up to one year across more than 50 event types.[^s3] Files can be downloaded as CSV from the Event Log File Browser in Setup, or queried through the `EventLogFile` object with SOQL filtered on `EventType`.[^s3][^s4]

From API version 61.0 the same information is also available as an event log object, `ApiTotalUsageEventLog`, that supports `query()` and `describeSObjects()`.[^s2] Its fields include ApiFamily, ApiResource, ClientName, ConnectedAppIdentifier, IsApiLimitCounted, StatusCode, Timestamp and UserIdentifier, and reading it needs the View Event Log Object Data permission.[^s2] Trailhead notes that event log objects can be queried with SOQL and that their data arrives within 25 to 45 minutes, faster than the daily file.[^s3]

## When to use it and gotchas

- **Use it to find the caller, not the count.** API Usage Notifications, the `/limits` REST resource, the `Sforce-Limit-Info` header and System Overview all report aggregate usage; only API Total Usage shows individual requests.[^s4]
- **Short free window.** Without Event Monitoring the daily file covers only the previous 24 hours, so download or ingest it every day if you need history.[^s4][^s3]
- **Hunting old API versions.** Because each event carries the API version, the log helps find integrations still calling versions that are due for retirement.[^s1][^s4]
- **Free list can change.** Trailhead warns that the set of event types included at no extra cost may change between releases.[^s3]

A practical pattern is to pair an API Usage Notification as the alarm with an API Total Usage query as the investigation: when the alert fires, group the log by connected app or client name to find the integration that is consuming the allocation.[^s4]

## Connections

The event type is **part of** `kt:event-monitoring`, the logging framework whose log files and event log objects deliver it, and it sits under `kt:integration-monitoring-and-alerting` as the per-request evidence behind integration health checks.[^s3][^s4] It **contrasts with** `kt:api-usage-notifications` and `kt:rest-api-limits-resource`, which report aggregate usage against the daily allocation rather than individual calls.[^s4] It is **related** to `kt:api-request-limits`, because its IsApiLimitCounted field shows which requests consume that allocation, to `kt:connected-apps`, whose IDs and names it records for each call, and to `kt:salesforce-apis`, since it spans the SOAP, REST and Bulk API families.[^s1][^s2]

## Sources

[^s1]: Salesforce Developers, "API Total Usage", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/platform/object-reference/references/eventlogfile-supported-event-types/object-eventlogfile-apitotalusage.html (accessed 2026-12-24)
[^s2]: Salesforce Developers, "ApiTotalUsageEventLog", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_apitotalusageeventlog.htm (accessed 2026-12-24)
[^s3]: Trailhead, "Access and Use Your Event Log Files". https://trailhead.salesforce.com/content/learn/modules/event-log-files-quick-look/access-and-use-your-event-log-files (accessed 2026-12-24)
[^s4]: Salesforce Developers Blog, "API Limits and Monitoring Your API Usage" (Jeremy Westerman, 2024-11-19). https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage (accessed 2026-12-24)
