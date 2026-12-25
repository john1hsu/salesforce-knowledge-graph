---
id: kt:sforce-query-options-header
type: Feature
title: Sforce-Query-Options Header
aliases: [Query Options Header, QueryOptions header, QueryOptions SOAP header, Sforce-Query-Options, query batch size header]
domain: integration
summary: >-
  The request header (Sforce-Query-Options in REST API, QueryOptions in SOAP API) that sets the preferred number of
  records returned per batch of a SOQL query result, from a minimum of 200 to a default and maximum of 2,000, with
  later batches fetched through a query locator.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:soql]
related: [kt:sforce-call-options-header, kt:text-and-long-text-area-fields, kt:integration-payload-size-limits, kt:api-request-limits]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "Query Options Header (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/headers-queryoptions.html
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "QueryOptions (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_queryoptions.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "Change the Batch Size in Queries (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/api/sforce_api_calls_soql_changing_batch_size.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Query (REST API Developer Guide reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-query.html
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Sforce-Query-Options Header

The query options header is an optional request header that tells Salesforce how many records an API client would like in each batch of a SOQL query result. In REST API it is the HTTP header `Sforce-Query-Options`; in SOAP API it is the `QueryOptions` SOAP header.[^s1][^s2] Both carry a single setting, `batchSize`. It does not change which records a query returns or how many in total; it only changes how the result is split into pages, which affects round trips, response size and client memory.[^s1][^s2][^s4]

## How it works

A synchronous query returns up to 2,000 records at a time. If more remain, the response carries the first batch, `done` set to `false`, and a query locator; the client then asks for the next batch until `done` is `true`.[^s4] In REST the locator comes back as `nextRecordsUrl`, which the client calls through the Query More Results resource; in SOAP the equivalent call is `queryMore()`.[^s4][^s2]

The header changes the batch size used for this paging:

- **REST:** send `Sforce-Query-Options: batchSize=1000` with a request to the Query resource, the only resource the guide names for it.[^s1]
- **SOAP:** set `batchSize` (an int) in the `QueryOptions` header on `query()` and `queryMore()`; the guide also lists `retrieve()` among the associated calls.[^s2]
- **Client libraries:** the SOQL reference shows the Java WSC call `setQueryOptions(250)` and the C# pattern of setting `batchSize` along with `batchSizeSpecified`.[^s3]

## Limits

The REST and SOAP guides give the same range: the default is 2,000, the minimum is 200, and the maximum is 2,000.[^s1][^s2] So the header can only make batches smaller than the default, never larger; a client that wants more than 2,000 records per call needs Bulk API rather than a bigger batch size.[^s1][^s4]

If a SOQL statement selects two or more custom long text fields, the batch size can't be greater than 200 records, a rule the SOQL reference says exists to avoid very large SOAP messages.[^s3]

## Gotchas

- **The value is a preference, not a promise.** Both guides warn that the actual batch size may differ from the one requested, and the platform adjusts it for performance based on record size and complexity.[^s1][^s2][^s3]
- **Child rows count toward the batch.** In relationship queries, each parent row can bring back several child records, and those children count toward the batch size, so fewer parent rows may arrive per batch.[^s1]
- **Always loop on `done`, not on a count.** Because a batch can hold fewer records than requested, client code should keep following `nextRecordsUrl` or calling `queryMore()` until `done` is `true`, rather than computing how many pages to expect from `totalSize`.[^s4][^s2]
- **Smaller is not free.** A lower batch size means more Query More calls to read the same result, and each is another API request against the org's allocation.[^s4][^s1]

## When to use it

Lower the batch size when a client processes rows in a memory-constrained or time-limited step (a middleware flow, a mobile client, a serverless function) and large pages would cause timeouts or memory pressure, or when queries select wide records. Leave it at the default for bulk reads where round trips matter more, and move to Bulk API 2.0 when the result set is large enough that synchronous paging becomes the bottleneck.[^s1][^s3][^s4]

## Connections

The header sits under `kt:salesforce-apis` as a cross-API request option and under `kt:soql`, because it governs how SOQL query results are paged back to the caller.[^s1][^s3] It is **consumed by** `kt:rest-api` (Query resource) and `kt:soap-api` (`query()`, `queryMore()`), each of which documents it.[^s1][^s2] It is **related** to its sibling header `kt:sforce-call-options-header`, which uses the same `Sforce-` naming in REST; to `kt:text-and-long-text-area-fields`, because selecting several long text fields caps batches at 200; to `kt:integration-payload-size-limits`, since batch size is one lever on response size; and to `kt:api-request-limits`, because smaller batches mean more paging calls.[^s3][^s4]

## Sources

[^s1]: Salesforce Developers, "Query Options Header", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/headers-queryoptions.html (accessed 2026-12-25)
[^s2]: Salesforce Developers, "QueryOptions", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_queryoptions.htm (accessed 2026-12-25)
[^s3]: Salesforce Developers, "Change the Batch Size in Queries", SOQL and SOSL Reference. https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/api/sforce_api_calls_soql_changing_batch_size.htm (accessed 2026-12-25)
[^s4]: Salesforce Developers, "Query", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/resources-query.html (accessed 2026-12-25)
