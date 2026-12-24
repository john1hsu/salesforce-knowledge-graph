---
id: kt:integration-payload-size-limits
type: Limit
title: Integration Payload Size Limits
aliases: [payload size limits, callout size limit, message size limits, request and response size limits]
domain: integration
summary: >-
  The size ceilings that apply to data moving in and out of Salesforce: the 6 MB / 12 MB Apex callout and
  Apex REST request-response cap (which also counts against heap), the 1 MB Continuation response cap, the
  1 MB platform event message cap, Bulk API file and record caps, and the 16,384-byte URI-plus-headers cap on
  REST calls. Choosing an integration channel often comes down to which of these a payload fits.
release: "Winter '27"
status: current
broader: [kt:governor-limits]
related: [kt:apex-heap-size-limit, kt:apex-callouts, kt:bulk-api-2, kt:platform-event-allocations, kt:apex-rest-services, kt:api-request-limits]
relations:
  - {predicate: consumedBy, object: kt:apex-continuations}
  - {predicate: contrastsWith, object: kt:composite-api-limits}
sources:
  - id: s1
    title: "Execution Governors and Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-gov-limits.html
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "Introduction to Apex REST (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-rest-intro.html
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Asynchronous Callout Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-continuation-limits.html
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "Common Platform Event Allocations (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-common.html
    type: official-docs
    accessed: 2026-12-24
  - id: s5
    title: "Bulk API and Bulk API 2.0 Limits and Allocations (Salesforce Developer Limits and Allocations Quick Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-bulkapi.html
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "API Request Limits and Allocations (Salesforce Developer Limits and Allocations Quick Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Integration Payload Size Limits

Most Salesforce integration limits count things: calls per day, callouts per transaction, events per hour. Payload size limits instead cap how many bytes a single message, request or file may carry. They differ by channel, and they are hard ceilings: a payload over the limit fails, so the channel has to be chosen with the largest realistic message in mind, not the average one.[^s1][^s4][^s5]

## The ceilings by channel

Figures below were checked against the Winter '27 (API version 68.0) developer documentation.

- **Apex HTTP and web service callouts:** a callout request or response may be at most 6 MB in synchronous Apex or 12 MB in asynchronous Apex.[^s1]
- **Inbound Apex REST:** a custom Apex REST service has the same cap, 6 MB synchronous or 12 MB asynchronous per request or response.[^s2]
- **Continuations:** an asynchronous callout made through a Continuation may return at most 1 MB per HTTP response, and a POST form is also capped at 1 MB.[^s3]
- **Platform events:** a published event message may be at most 1 MB; objects with hundreds of fields or many long text fields can hit it.[^s4]
- **Bulk API 2.0 ingest:** each job accepts up to 150 MB of base64-encoded CSV, so Salesforce advises keeping raw data at or below 100 MB.[^s5]
- **Bulk API (1.0) ingest:** each batch is capped at 10 MB, 10,000 records and 10,000,000 characters of data.[^s5]
- **Record and field size in both Bulk APIs:** a record may hold at most 5,000 fields and 400,000 characters, and a field at most 131,072 characters.[^s5]
- **REST URI and headers:** the combined URI and headers of a REST call may not exceed 16,384 bytes; larger requests can fail with HTTP 431 or 414.[^s6]

## Gotchas

**Callout bytes count against heap.** The callout size limit is not the only ceiling in play: request and response bodies also count toward the transaction's heap, which is 10 MB synchronous and 25 MB asynchronous. A 6 MB response that is then deserialized into objects can push a synchronous transaction past its heap limit, and a heap overrun throws an uncatchable `System.LimitException`.[^s1] Designs that parse large responses should run asynchronously and avoid keeping both the raw string and the parsed structure alive at once.

**Continuations trade size for concurrency.** A Continuation frees the user-facing request while a slow service responds, but its 1 MB response cap is far below the regular callout cap. It suits slow, small responses, not bulk downloads.[^s3]

**Base64 inflates file payloads.** Encoding binary or CSV content as base64 grows it by roughly half, which is why the Bulk API 2.0 guidance sets the practical raw limit at 100 MB instead of 150 MB.[^s5] The same arithmetic applies to any file sent inside a JSON body to an Apex callout or Apex REST service.

**Fat event payloads fail at publish time.** Publishing an event over 1 MB returns an error to the publisher rather than truncating the message.[^s4] A common remedy is to publish a thin event that carries a record ID, and let subscribers fetch the full data through an API.

**GET requests hit a different wall.** Because the 16,384-byte cap covers the URI, long query strings or ID lists in a GET fail long before body size matters. Browsers and load balancers may impose lower limits still, so Salesforce recommends keeping public URIs near 2,000 characters.[^s6]

## Choosing a channel by size

Salesforce suggests Bulk API 2.0 for data operations of more than 2,000 records, and bulkified synchronous REST or SOAP calls (such as Composite) below that.[^s5] In practice that gives a rough ladder: small notifications fit platform events; individual records and documents up to a few megabytes fit REST, SOAP and Apex callouts; large record sets go through the Bulk APIs; and very large files are better handed off by reference (a URL or file ID) than pushed through a synchronous call.[^s1][^s4][^s5]

## Connections

These limits are part of the platform's **governor limits** (broader), since the callout and heap caps sit in the Apex execution limits.[^s1] Callout bytes count toward the **Apex heap size limit**, and the 6 MB / 12 MB cap applies to both outbound **Apex callouts** and inbound **Apex REST services**.[^s1][^s2] **Bulk API 2.0** is the high-volume channel when payloads outgrow those caps, and the 1 MB event cap sits alongside the publish and delivery quotas in **platform event allocations**.[^s4][^s5] Byte limits complement the call-count **API request limits**, and they **contrast with Composite API limits**, which cap how many subrequests or records fit in a request rather than how many bytes.[^s6] **Apex Continuations** consume a much smaller response cap of their own, a frequent surprise.[^s3]

## Sources

[^s1]: Salesforce Developers, "Execution Governors and Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-gov-limits.html (accessed 2026-12-24)
[^s2]: Salesforce Developers, "Introduction to Apex REST (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-rest-intro.html (accessed 2026-12-24)
[^s3]: Salesforce Developers, "Asynchronous Callout Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-continuation-limits.html (accessed 2026-12-24)
[^s4]: Salesforce Developers, "Common Platform Event Allocations (Platform Events Developer Guide)". https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-limits-common.html (accessed 2026-12-24)
[^s5]: Salesforce Developers, "Bulk API and Bulk API 2.0 Limits and Allocations". https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-bulkapi.html (accessed 2026-12-24)
[^s6]: Salesforce Developers, "API Request Limits and Allocations". https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-api.html (accessed 2026-12-24)
