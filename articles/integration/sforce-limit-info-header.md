---
id: kt:sforce-limit-info-header
type: Feature
title: Sforce-Limit-Info Header
aliases: [Limit Info Header, LimitInfoHeader, Sforce-Limit-Info, LimitInfo SOAP header, api-usage response header]
domain: integration
summary: >-
  The response header (Sforce-Limit-Info in REST API, LimitInfoHeader in SOAP API) that Salesforce returns with
  API calls to report how many API requests the org has used against its daily API request limit, letting an
  integration watch its consumption on every call without spending an extra request.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:integration-monitoring-and-alerting]
related: [kt:rest-api-limits-resource, kt:api-usage-notifications, kt:system-overview-page, kt:api-throttling-and-rate-limiting, kt:sforce-call-options-header]
relations:
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "Limit Info Header (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/headers-api-usage.html
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "LimitInfoHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_limitinfo.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "API Limits and Monitoring Your API Usage"
    publisher: Salesforce Developers Blog (Jeremy Westerman)
    url: https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage
    type: official-blog
    accessed: 2026-12-25
created: 2026-12-25
---

# Sforce-Limit-Info Header

The limit info header is a response header that tells an API client how much of the org's daily API request allocation has been used. In REST API it is the HTTP header `Sforce-Limit-Info`; in SOAP API it is the `LimitInfoHeader` element in the SOAP response header.[^s1][^s2] Because it rides along with responses the integration is already receiving, it is the cheapest way for a client to track its consumption: no extra call to a limits endpoint is needed.[^s1][^s3]

## What it returns

In REST, the header carries an `api-usage` value written as two numbers separated by a slash. The first is the number of API calls used and the second is the org's API limit, as in `api-usage=10018/100000`.[^s1] The REST guide also shows an example with a second value, `api-bursts=1/750`, but does not define it on that page, so don't build logic on it without testing.[^s1] The Salesforce Developers blog describes the first number as calls made in the previous 24 hours and the second as the Daily API Request Limit.[^s3]

In SOAP, the `LimitInfoHeader` holds one or more `limitInfo` entries with three fields:[^s2]

- **current** (long): how many calls of that limit type the org has already used.[^s2]
- **limit** (long): the org's limit for that limit type.[^s2]
- **type** (string): the limit type; the only documented value is `API REQUESTS`, the org's daily API usage.[^s2]

## Where it appears

REST API returns the header in the response to each request, except calls to the Versions resource at `/`.[^s1] SOAP API returns `LimitInfoHeader` on all calls except `login()`.[^s2] The REST guide notes that the values are the standard REST limits, except that calls made through Salesforce Functions drew on a separate Functions allocation.[^s1]

## How architects use it

The header suits integrations that need to slow down before they hit the wall. A middleware client can read `api-usage` after each call, compute the percentage used, and back off, queue work or switch to a bulk path when it crosses a threshold. The Daily API Request Limit is a soft limit, but once usage passes the system protection limit, calls fail with HTTP 403 and `REQUEST_LIMIT_EXCEEDED`, which can stop every integration in the org, not just the noisy one.[^s3]

The header is one of several monitoring options. The blog lists the Company Information page, the System Overview page, the limit info header and the REST Limits resource, which returns `DailyApiRequests` with `Max` and `Remaining`.[^s3] It also points to API usage notifications, which email an admin at set thresholds, and to the API Total Usage event log for finding which client consumed the calls.[^s3] A practical split: use the header for in-flight throttling inside one integration, the Limits resource for a scheduled health check, and notifications plus event logs for org-wide alerting and root cause.[^s1][^s3]

## Gotchas

- **Org-wide, not per-integration.** The numbers describe the whole org's usage, so one client seeing a high value may be suffering from another client's traffic.[^s1][^s2][^s3]
- **SOAP shows only one documented type.** `API REQUESTS` is the only `type` the SOAP guide lists; don't expect other limits there.[^s2]
- **Not on every REST endpoint.** The Versions resource response omits it, so a health check that only calls `/` sees nothing.[^s1]
- **Examples differ by source.** The REST guide and the blog show different example values and separators; parse defensively.[^s1][^s3]

## Connections

The header sits under `kt:salesforce-apis` as a cross-API response feature and under `kt:integration-monitoring-and-alerting` because it is the per-call signal of API consumption.[^s1][^s3] It is **governed by** `kt:api-request-limits`, the daily allocation whose usage it reports, and is **consumed by** `kt:rest-api` and `kt:soap-api`, which each return it.[^s1][^s2][^s3] It is **related** to `kt:rest-api-limits-resource`, `kt:api-usage-notifications` and `kt:system-overview-page`, the other monitoring options the blog lists; to `kt:api-throttling-and-rate-limiting`, the client-side pattern the header feeds; and to `kt:sforce-call-options-header`, the request-side header that labels a client so its usage can be traced.[^s3]

## Sources

[^s1]: Salesforce Developers, "Limit Info Header", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/headers-api-usage.html (accessed 2026-12-25)
[^s2]: Salesforce Developers, "LimitInfoHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_limitinfo.htm (accessed 2026-12-25)
[^s3]: Jeremy Westerman, "API Limits and Monitoring Your API Usage", Salesforce Developers Blog, 2024-11-19. https://developer.salesforce.com/blogs/2024/11/api-limits-and-monitoring-your-api-usage (accessed 2026-12-25)
