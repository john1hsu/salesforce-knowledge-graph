---
id: kt:query-more-results
type: Feature
title: Query More Results
aliases: [queryMore(), queryMore, nextRecordsUrl, Query More Results resource, QueryAll More Results, query locator paging, QueryLocator]
domain: integration
summary: >-
  The paging mechanism of Salesforce's synchronous query APIs: when a SOQL result holds more records than one
  batch, the response carries a query locator (nextRecordsUrl in REST API, QueryLocator in SOAP API) that the
  client passes to the Query More Results resource or the queryMore() call to fetch the next batch until done is true.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:soql]
related: [kt:external-objects, kt:sforce-query-options-header, kt:apex-cursors, kt:soql-query-limits, kt:api-request-limits, kt:bulk-api-2]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "Query More Results (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-query-more-results.html
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "queryMore() (Core Calls, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-querymore.html
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "QueryAll More Results (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-queryall-more-results.html
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Execute a SOQL Query (REST API Developer Guide examples)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/dome-query.html
    type: official-docs
    accessed: 2026-12-25
  - id: s5
    title: "QueryLocator (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/object_ref/sforce_api_calls_query_querylocator.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s6
    title: "Salesforce Developer Limits and Allocations Quick Reference (PDF)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/264/latest/en-us/sfdc/pdf/salesforce_app_limits_cheatsheet.pdf
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Query More Results

A synchronous SOQL query through the Salesforce APIs does not always return its whole result in one response. When more records remain, the platform keeps a server-side cursor and hands the client a **query locator** that points at the next batch.[^s5] In REST API the locator arrives inside `nextRecordsUrl` and is fetched through the Query More Results resource; in SOAP API it is the `queryLocator` field of `QueryResult`, passed to the `queryMore()` call.[^s1][^s2] Every integration that reads more than a few thousand records synchronously depends on handling this loop correctly.

## How it works

**REST.** The first request is a GET to `/services/data/vXX.X/query/?q=<SOQL>`. The response holds `done`, `totalSize` and `records`; when only part of the result came back, `done` is `false` and the end of the response carries a `nextRecordsUrl` such as `/services/data/v68.0/query/01gD0000002HU6KIAW-2000`.[^s4] The client sends a plain GET to that URL, with no parameters, and repeats until `done` is `true`.[^s4][^s1] The resource's URI is `/services/data/vXX.X/query/queryLocator`, it supports JSON and XML, and it uses the same bearer-token authorization as any REST call.[^s1]

**QueryAll.** A `queryAll` request, which also returns deleted and archived matches, pages through the QueryAll More Results resource at `/services/data/vXX.X/queryAll/queryLocator`, available from REST API version 29.0.[^s3] Its `nextRecordsUrl` contains `query` rather than `queryAll`, and the guide says either path works with the same locator; the remaining batches still include the deleted records that matched the first request.[^s3]

**SOAP.** The client calls `query()`, processes `getRecords()`, and while `isDone()` is false calls `queryMore(getQueryLocator())`.[^s2] The locator is described as an 18-character string with the prefix `0r8`, and an invalid one raises `InvalidQueryLocatorFault`.[^s2][^s5] Each `queryMore()` call resets the server-side cursor and returns a newly generated locator, and the QueryLocator page says to use each value only once.[^s2][^s5]

## Limits and gotchas

- **Batch size.** `query()` and `queryMore()` return up to 2,000 records per batch; the Sforce-Query-Options or QueryOptions header can lower that, never raise it.[^s2][^s1][^s6]
- **Cursor lifetime.** The limits quick reference says cursors and their results, including nested-query results, are available for 2 days, and there is no limit on open cursors.[^s6]
- **Old cursor limits are gone.** The same reference says these limits changed with API version 56.0; before that a user could hold 10 cursors and the oldest expired after 15 minutes idle.[^s6] Older middleware docs and forum answers still repeat the 15-minute rule.
- **Not every query pages.** `queryMore()` can't be used with a `GROUP BY` query, and a query locator can't be used with queries on a custom metadata type.[^s2][^s5]
- **External objects.** For external objects, each `queryMore()` is a callout to the external system, only the primary object is supported (no subqueries), and data that changes between calls can yield unexpected results.[^s2]
- **Query time.** REST and SOAP calls time out after 10 minutes except query calls, which follow the SOQL runtime limit of 32 minutes in total: 2 minutes to execute and 30 to process results.[^s6]
- **Loop on done, not on totalSize.** Because a batch can be smaller than requested, keep following locators until `done` is `true` instead of computing a page count from `totalSize`.[^s4][^s6]

## When to use it (and when not)

Paging with query locators suits interactive or near-real-time reads, where each page is one more API request against the org's allocation and the 32-minute query runtime still applies.[^s1][^s6] Because no batch can exceed 2,000 records, a full extract of a large object turns into many sequential round trips; that is the point at which an architect should weigh Bulk API 2.0, which the limits reference covers under the same cursor rules.[^s2][^s6] Clients should also store only the latest locator, since each one is single-use.[^s5]

## Connections

Query More Results sits under `kt:salesforce-apis` and `kt:soql`, as the way SOQL results are returned in pieces.[^s1][^s2] It is **consumed by** `kt:rest-api` (Query and QueryAll More Results resources) and `kt:soap-api` (`queryMore()`).[^s1][^s3][^s2] It is **related** to `kt:external-objects`, because paging a query on them makes each page a callout to the external system.[^s2] It is also related to `kt:sforce-query-options-header`, which sets the batch size; to `kt:soql-query-limits` and `kt:api-request-limits`, which bound runtime and the cost of each page; to `kt:apex-cursors`, the in-Apex counterpart; and to `kt:bulk-api-2`, the alternative for large extracts.[^s6][^s1]

## Sources

[^s1]: Salesforce Developers, "Query More Results", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/resources-query-more-results.html (accessed 2026-12-25)
[^s2]: Salesforce Developers, "queryMore()", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-querymore.html (accessed 2026-12-25)
[^s3]: Salesforce Developers, "QueryAll More Results", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/resources-queryall-more-results.html (accessed 2026-12-25)
[^s4]: Salesforce Developers, "Execute a SOQL Query", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/dome-query.html (accessed 2026-12-25)
[^s5]: Salesforce Developers, "QueryLocator", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/object_ref/sforce_api_calls_query_querylocator.htm (accessed 2026-12-25)
[^s6]: Salesforce, "Salesforce Developer Limits and Allocations Quick Reference". https://resources.docs.salesforce.com/264/latest/en-us/sfdc/pdf/salesforce_app_limits_cheatsheet.pdf (accessed 2026-12-25)
