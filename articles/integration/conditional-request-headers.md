---
id: kt:conditional-request-headers
type: Feature
title: Conditional Request Headers
aliases: [REST API conditional requests, If-Match header, If-None-Match header, If-Modified-Since header, If-Unmodified-Since header, ETag conditional requests]
domain: integration
summary: >-
  The four HTTP precondition headers (If-Match, If-None-Match, If-Modified-Since, If-Unmodified-Since) that the
  Salesforce REST API honors so a client can skip unchanged data or refuse to overwrite a record that changed.
  ETag-based checks work only on Account records through sObject Rows; date-based checks also cover sObject
  Describe, Describe Global and Invocable Actions. If-Range and DELETE are not supported.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:record-locking, kt:polling-for-data-changes, kt:idempotent-integration-design, kt:mru-header, kt:invocable-actions-api]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: dependsOn, object: kt:http-semantics-rfc-9110}
sources:
  - id: s1
    title: "Conditional Request Headers (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-conditional-requests.html
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "Headers (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/headers.html
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "Update Records Using sObject Rows (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-sobject-retrieve-patch.html
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "Get Records Using sObject Rows (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_sobject_retrieve_get.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "RFC 9110: HTTP Semantics"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc9110.txt
    type: standards-body
    accessed: 2026-12-26
created: 2026-12-26
---

# Conditional Request Headers

**Conditional request headers** let a REST API client attach a precondition to a request: "only do this if the record still looks the way I last saw it" or "only send this if it changed." Salesforce lists them as one entry among the standard REST API headers, next to the Call Options, Duplicate Rule and MRU headers.[^s2] The REST API follows the HTTP/1.1 rules for these headers, with a few documented exceptions.[^s1]

## The four headers

Salesforce groups the headers by how they decide whether data changed.[^s1]

- **If-Match** (strong, ETag-based): takes a list of ETags; if none matches the record's current ETag, the call fails with 412 Precondition Failed and is not processed.[^s1]
- **If-None-Match** (strong, ETag-based): the inverse; a match returns 304 Not Modified on GET or HEAD and 412 on PATCH.[^s1]
- **If-Modified-Since** (weak, date-based): the request is processed only if the data changed after the given time; otherwise the API returns 304.[^s1]
- **If-Unmodified-Since** (weak, date-based): the request is processed only if the data has not changed since the given time; otherwise the API returns 412.[^s1]

Salesforce notes that date-based (weak) validation cannot guarantee two versions are identical, only that one was not modified after a timestamp.[^s1] Dates use the HTTP-date form, which the sObject Rows reference gives as `EEE, dd MMM yyyy HH:mm:ss z`, for example `Tue, 10 Aug 2015 00:00:00 GMT`.[^s1][^s3]

## Where each header works

Coverage is narrow, and that is the main gotcha. The API returns an **ETag** response header (a hash of the content) only when you access a record through the sObject Rows resource, and only for **Account** records, so If-Match and If-None-Match have an effect only on Accounts.[^s1][^s3] The GET and PATCH pages for sObject Rows both repeat that restriction.[^s3][^s4] The date-based headers reach further: they apply to sObject Rows, sObject Describe, Describe Global and Invocable Actions.[^s1]

Salesforce departs from HTTP/1.1 in three ways. An invalid value in If-Match, If-None-Match or If-Unmodified-Since on a PATCH or POST returns 400 Bad Request; If-Range is not supported; and DELETE requests are not supported.[^s1] The sObject Rows reference pages describe the date headers as filtering which records are returned rather than naming the 304 and 412 codes, so test the exact response your client receives before coding against a status.[^s3][^s4]

## How the HTTP standard defines them

RFC 9110, the IETF HTTP Semantics standard (June 2022), now holds the conditional-request rules that used to live in RFC 7232.[^s5] It says If-Match uses strong ETag comparison and If-None-Match uses weak comparison. It also says If-Modified-Since applies only to GET and HEAD, and is ignored when If-None-Match is present.[^s5] The standard presents ETags as the tool for preventing the "lost update" problem, where two clients each overwrite the other's change.[^s5]

## When to use them

- **Optimistic concurrency on Accounts:** read the Account, keep its ETag, and send it in If-Match on the PATCH; a 412 tells the integration that someone else changed the record, so it re-reads instead of overwriting.[^s1][^s3]
- **Cheap metadata caching:** send If-Modified-Since on sObject Describe or Describe Global calls so a client that caches schema gets a 304 when nothing changed.[^s1]
- **Other objects:** ETags are unavailable, so compare `LastModifiedDate` or `SystemModstamp` yourself, or use If-Unmodified-Since and accept the weaker, timestamp-level guarantee.[^s1]

## Connections

- **broader → Salesforce APIs** (`kt:salesforce-apis`): one of the request-header options of the platform's APIs.[^s2]
- **consumedBy → REST API** (`kt:rest-api`): the headers are a REST API feature; SOAP API has no equivalent here.[^s1]
- **dependsOn → HTTP Semantics (RFC 9110)** (`kt:http-semantics-rfc-9110`): Salesforce implements the HTTP precondition rules, with documented exceptions.[^s1][^s5]
- **related → Record Locking** (`kt:record-locking`): If-Match detects a conflicting write at request time.[^s1]
- **related → Polling for Data Changes** and **Idempotent Integration Design**: date and ETag checks help pollers and retries.[^s1]
- **related → MRU Header** and **Invocable Actions API**: sibling REST header, and one of the resources that honors the date-based headers.[^s1][^s2]

## Sources

[^s1]: Salesforce Developers, "Conditional Request Headers", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-conditional-requests.html (accessed 2026-12-26)
[^s2]: Salesforce Developers, "Headers", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/headers.html (accessed 2026-12-26)
[^s3]: Salesforce Developers, "Update Records Using sObject Rows", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/resources-sobject-retrieve-patch.html (accessed 2026-12-26)
[^s4]: Salesforce Developers, "Get Records Using sObject Rows", REST API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_sobject_retrieve_get.htm (accessed 2026-12-26)
[^s5]: IETF, R. Fielding, M. Nottingham, J. Reschke (eds.), "RFC 9110: HTTP Semantics", June 2022. https://www.rfc-editor.org/rfc/rfc9110.txt (accessed 2026-12-26)
