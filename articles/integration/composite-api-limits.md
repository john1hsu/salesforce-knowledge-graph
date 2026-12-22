---
id: kt:composite-api-limits
type: Limit
title: Composite API Limits
aliases: [composite resource limits, Composite Graph limits, sObject Collections limits, Composite Batch limits]
domain: integration
summary: >-
  The ceilings that apply to the Salesforce REST API composite resources: subrequest caps for Composite and
  Composite Batch, record, chunk and URL-length caps for sObject Collections, graph, node and failure caps for
  Composite Graph, and how each resource is metered against the org's 24-hour API allocation and its
  concurrent long-running request limit.
release: "Winter '27"
status: current
broader: [kt:composite-api, kt:api-request-limits]
related: [kt:rest-api, kt:bulk-api-2, kt:rest-api-limits-resource, kt:governor-limits]
relations:
  - {predicate: contrastsWith, object: kt:bulk-api-allocations}
  - {predicate: consumedBy, object: kt:rest-api}
sources:
  - id: s1
    title: "Send Multiple Requests Using Composite (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-composite-post.html
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "Composite Batch (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-batch.html
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Composite Graph Limits (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-graph-limits.html
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Update Records Using sObject Collections (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-sobjects-collections-update.html
    type: official-docs
    accessed: 2026-12-22
  - id: s5
    title: "Get Records Using sObject Collections (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.api_rest.meta/api_rest/resources_composite_sobjects_collections_retrieve.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s6
    title: "API Request Limits and Allocations (Salesforce Developer Limits and Allocations Quick Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html
    type: official-docs
    accessed: 2026-12-22
created: 2026-12-22
---

# Composite API Limits

The composite resources of the REST API exist to save round trips, but each one has its own hard ceilings, and they differ in how they are billed against the org's API allocation. Designing an integration around composite calls means knowing three things per resource: how much work fits in one request, whether the request counts as one API call or many, and what happens to committed work when a part fails.[^s1][^s2][^s6]

## The ceilings, resource by resource

Figures below were checked against the REST API Developer Guide during the Winter '27 release.

- **Composite:** a call holds at most 25 subrequests, and only 5 of those may be sObject Collections or query operations (Query and QueryAll).[^s1]
- **Composite Batch:** also capped at 25 subrequests. A batch still running after 10 minutes times out, and its remaining subrequests never run.[^s2]
- **Composite Graph:** 75 graphs per payload, 500 nodes per graph, a graph depth of 15, and 15 distinct node kinds per payload (nodes differ by API version, HTTP method or object type).[^s3]
- **Composite Graph failures:** after 14 graph failures in one request, the rest are not processed and report `PROCESSING_HALTED`.[^s3]
- **sObject Collections (create and update):** up to 200 records per request, split into chunks by object type, with no more than 10 chunks per request.[^s4]
- **sObject Collections (get):** there is no fixed ID count, but roughly 800 IDs push the URL past its length limit and return HTTP 414.[^s5]

One size rule sits beneath all of these: the combined URI and headers of any REST call may not exceed 16,384 bytes, which is why GET-style collection retrievals hit a wall long before body-based operations do.[^s5][^s6]

## How each resource is metered

Metering is the limit most often misunderstood. A Composite request counts as one call against the org's 24-hour API allocation, however many subrequests it carries.[^s1] Composite Batch is different: every subrequest counts against rate limits, so a full batch of 25 costs the same allocation as 25 separate calls and only saves latency.[^s2]

The 24-hour allocation itself is org-wide, not per user. For Enterprise Edition it is a base of 100,000 calls plus a per-license amount (1,000 per Salesforce license) plus any purchased add-ons.[^s6] Composite requests are also subject to the concurrent long-running request limit, which applies to calls lasting 20 seconds or more: 25 at a time in production and sandbox orgs, 5 in Developer Edition and trial orgs. For a composite call, the timeout covers the whole request, not each subrequest.[^s6] A long chain of dependent subrequests can therefore turn one cheap call into a long-running one that competes for those 25 slots.

## Failure behaviour that shapes the limits

The caps interact with rollback rules. In Composite, `allOrNone` decides whether one failure rolls back the whole request or only the subrequests that depend on it.[^s1] Composite Batch is never transactional: earlier subrequests stay committed when a later one fails.[^s2] sObject Collections default `allOrNone` to false; when set to true, every record is rolled back and reported with `ALL_OR_NONE_OPERATION_ROLLED_BACK`. A Collections call embedded in a Composite request can also be affected by the outer request's `allOrNone`.[^s4]

## Design guidance

Prefer Composite over Composite Batch when API allocation is tight, because only Composite collapses its subrequests into one metered call.[^s1][^s2] Order mixed-type Collections payloads by object type so the 10-chunk cap is not wasted on interleaved records.[^s4] Split large ID retrievals across several requests, or use a query, rather than building one very long GET URL.[^s5] Watch total duration as well as call count, since long composite requests draw on the concurrent long-running pool.[^s6] When volumes exceed what 200-record collections or 500-node graphs can carry, the synchronous composite resources are the wrong tool and an asynchronous bulk load fits better.[^s3][^s4]

## Connections

These limits belong to the **Composite API** and are a specialised slice of the org's **API request limits** (both broader).[^s1][^s6] They are enforced on calls to the **REST API**, and current consumption can be read from the **REST API Limits resource**. They **contrast with Bulk API allocations**, which meter asynchronous loads by batch and record rather than by request.[^s6] Work done inside each subrequest, such as triggers and flows, still runs under the platform's **governor limits**, and **Bulk API 2.0** is the alternative when payloads outgrow these caps.

## Sources

[^s1]: Salesforce Developers, "Send Multiple Requests Using Composite". https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-composite-post.html (accessed 2026-12-22)
[^s2]: Salesforce Developers, "Composite Batch". https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-batch.html (accessed 2026-12-22)
[^s3]: Salesforce Developers, "Composite Graph Limits". https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-graph-limits.html (accessed 2026-12-22)
[^s4]: Salesforce Developers, "Update Records Using sObject Collections". https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-sobjects-collections-update.html (accessed 2026-12-22)
[^s5]: Salesforce Developers, "Get Records Using sObject Collections". https://developer.salesforce.com/docs/atlas.en-us.264.0.api_rest.meta/api_rest/resources_composite_sobjects_collections_retrieve.htm (accessed 2026-12-22)
[^s6]: Salesforce Developers, "API Request Limits and Allocations". https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html (accessed 2026-12-22)
