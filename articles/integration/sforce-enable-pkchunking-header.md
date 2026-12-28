---
id: kt:sforce-enable-pkchunking-header
type: Feature
title: Sforce-Enable-PKChunking Header
aliases: [PK Chunking, PK chunking header, primary key chunking, Sforce-Enable-PKChunking]
domain: integration
summary: >-
  The Bulk API request header that tells Salesforce to split a bulk query into record-ID ranges, each run as its own
  batch (default 100,000 and maximum 250,000 records per chunk), so very large extracts avoid full scans and timeouts.
release: "Winter '27"
status: current
broader: [kt:bulk-api-1, kt:large-data-volumes]
related: [kt:sforce-query-options-header, kt:query-optimizer-selectivity, kt:record-id-formats, kt:field-history-tracking, kt:custom-indexes]
relations:
  - {predicate: governedBy, object: kt:bulk-api-allocations}
  - {predicate: consumedBy, object: kt:bulk-api-1}
sources:
  - id: s1
    title: "PK Chunking (Bulk API 2.0 and Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/async-api-headers-enable-pk-chunking.html
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Walk Through a Bulk Query Sample Using PK Chunking (Bulk API 2.0 and Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api/asynch_api_code_curl_walkthrough_pk_chunking.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "Perform Data Deletes and Extracts (Large Data Volumes module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/large-data-volumes/perform-data-deletes-and-extracts
    type: official-learning
    accessed: 2026-12-28
  - id: s4
    title: "Use PK Chunking to Extract Large Data Sets from Salesforce"
    publisher: Salesforce Developers Blog (Bud Vieira)
    url: https://developer.salesforce.com/blogs/engineering/2015/03/use-pk-chunking-extract-large-data-sets-salesforce
    type: official-blog
    accessed: 2026-12-28
  - id: s5
    title: "Data Chunking Techniques for Massive Orgs"
    publisher: Salesforce Developers Blog (Daniel Peter, guest post)
    url: https://developer.salesforce.com/blogs/2015/11/pk-chunking-techniques-massive-orgs
    type: official-blog
    accessed: 2026-12-28
created: 2026-12-28
---

# Sforce-Enable-PKChunking Header

`Sforce-Enable-PKChunking` is a request header for Bulk API (1.0) query jobs. When it is set, Salesforce splits one bulk query into a series of smaller queries, each bounded by a range of record IDs (the primary key), and runs each range as its own batch.[^s1] The feature was introduced in Spring '15 to make extracts of tens or hundreds of millions of records practical.[^s4] Because record IDs are always indexed, each chunk can use the ID index even when the query's own filter is not selective enough for the query optimizer, which would otherwise risk a full table scan or a failed query.[^s4]

## How it works

The client creates a query job with the header, then adds a batch that holds the SOQL statement.[^s2] Salesforce produces the chunk batches itself. When chunking succeeds, the original batch shows the state `NOT_PROCESSED` and the query actually runs in the generated batches; if chunking fails, the original batch shows `FAILED`, though chunk batches that were already queued still run.[^s1] The client lists the job's batches, fetches each batch's result IDs, downloads each result set separately, and finally closes the job.[^s2]

The header accepts these values, separated by semicolons:[^s1]

- **`TRUE`** turns chunking on with the default chunk size from the first record ID; **`FALSE`** (the default when the header is absent) turns it off.[^s1]
- **`chunkSize`** sets records per chunk: the default is 100,000 and the maximum is 250,000.[^s1][^s3]
- **`parent`** names the parent object for sharing and history tables, such as `parent=Case` for CaseHistory or `parent=Account` for AccountShare.[^s1][^s4]
- **`startRow`** gives a 15- or 18-character ID as the lower boundary of the first chunk, used to restart a job that failed partway through.[^s1]

The developer guide's walkthrough suggests a small value such as `chunkSize=1000` when testing against a small table.[^s2]

## Limits and gotchas

- **Every chunk is a batch.** Each generated batch counts toward the org's daily Bulk API batch allocation, so a 50-million-row extract at 100,000 per chunk spends about 500 batches.[^s1][^s3]
- **Some clauses switch it off.** Filtering on any field with "id" in its name, `ORDER BY`, or `LIMIT` effectively disables chunking, and it works only with plain `WHERE` conditions, not subqueries.[^s1]
- **Chunks are ranges, not counts.** With a filter or soft-deleted rows, a chunk can return fewer records than `chunkSize`, and other factors can make it return more.[^s1][^s4]
- **Small chunks waste batches.** The guide recommends chunk sizes of 100,000 to 250,000, because smaller chunks can create empty batches.[^s1]
- **Object support is listed.** Many standard objects and all custom objects are supported; sharing and history tables work as long as their parent object is supported.[^s1][^s3]

## When to use it

Salesforce recommends enabling PK chunking for tables with more than 10 million records, or whenever a bulk query keeps timing out.[^s1][^s3] It is built for full extracts of very large objects, where a single query over the whole table would scan too many rows or time out.[^s3][^s4] For extracts that must run in Apex or outside Bulk API, a community post on the Salesforce Developers Blog describes do-it-yourself chunking with query locators or computed ID ranges, but calls it a last resort and warns about per-query timeouts and the concurrent long-running Apex limit.[^s5] For ordinary paging of synchronous query results, the separate `Sforce-Query-Options` header sets the batch size instead.[^s1]

## Connections

The header sits under `kt:bulk-api-1`, the API that consumes it, and under `kt:large-data-volumes`, the design problem it addresses.[^s1][^s3] It is **governed by** `kt:bulk-api-allocations` because each chunk is a counted batch.[^s1] It is **related** to `kt:query-optimizer-selectivity`, since ID ranges give the optimizer a selective index when the filter does not;[^s4] to `kt:record-id-formats`, because `startRow` takes 15- or 18-character IDs;[^s1] to `kt:field-history-tracking`, whose history tables need the `parent` option;[^s1] to `kt:custom-indexes`, the other lever for selective large queries;[^s4] and to `kt:sforce-query-options-header`, the synchronous-API header for result batch size.[^s1]

## Sources

[^s1]: Salesforce Developers, "PK Chunking", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/async-api-headers-enable-pk-chunking.html (accessed 2026-12-28)
[^s2]: Salesforce Developers, "Walk Through a Bulk Query Sample Using PK Chunking", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api/asynch_api_code_curl_walkthrough_pk_chunking.htm (accessed 2026-12-28)
[^s3]: Trailhead, "Perform Data Deletes and Extracts", Large Data Volumes module. https://trailhead.salesforce.com/content/learn/modules/large-data-volumes/perform-data-deletes-and-extracts (accessed 2026-12-28)
[^s4]: Bud Vieira, "Use PK Chunking to Extract Large Data Sets from Salesforce", Salesforce Developers Blog, 2015-03-23. https://developer.salesforce.com/blogs/engineering/2015/03/use-pk-chunking-extract-large-data-sets-salesforce (accessed 2026-12-28)
[^s5]: Daniel Peter, "Data Chunking Techniques for Massive Orgs", Salesforce Developers Blog, 2015-11-16. https://developer.salesforce.com/blogs/2015/11/pk-chunking-techniques-massive-orgs (accessed 2026-12-28)
