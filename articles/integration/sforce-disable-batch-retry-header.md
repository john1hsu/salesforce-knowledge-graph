---
id: kt:sforce-disable-batch-retry-header
type: Feature
title: Sforce-Disable-Batch-Retry Header
aliases: [Batch Retry Header, Sforce-Disable-Batch-Retry, disable batch retry]
domain: integration
summary: >-
  A Bulk API (1.0) request header that, when set to TRUE on a job, stops Salesforce from automatically retrying
  unfinished batches, so batches that keep timing out fail quickly instead of being re-queued many times.
release: "Winter '27"
status: current
broader: [kt:bulk-api-1]
related: [kt:integration-error-handling-and-retry, kt:record-locking, kt:sforce-enable-pkchunking-header, kt:sforce-line-ending-header, kt:idempotent-integration-design]
relations:
  - {predicate: consumedBy, object: kt:bulk-api-1}
  - {predicate: governedBy, object: kt:bulk-api-allocations}
sources:
  - id: s1
    title: "Batch Retry Header (Bulk API 2.0 and Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api/async_api_headers_disable_batch_retry.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Headers (Bulk API 2.0 and Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/async-api-headers.html
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "Bulk API and Bulk API 2.0 Limits and Allocations (Salesforce Developer Limits and Allocations Quick Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-bulkapi.html
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "General Guidelines for Data Loads (Bulk API 2.0 and Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-planning-guidelines.html
    type: official-docs
    accessed: 2026-12-28
  - id: s5
    title: "BatchInfo (Bulk API 2.0 and Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-reference-batchinfo.html
    type: official-docs
    accessed: 2026-12-28
  - id: s6
    title: "Work with Batches (Bulk API 2.0 and Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-batches-intro.html
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# Sforce-Disable-Batch-Retry Header

`Sforce-Disable-Batch-Retry` is a custom HTTP request header for Bulk API (1.0) jobs. It turns off Salesforce's automatic retries of unfinished batches in a job, so that batches that keep timing out don't keep consuming processing time.[^s1] The developer guide lists it among the Bulk API headers, next to the Content Type, Line Ending, Warning and Sforce Call Options headers.[^s2] Bulk API 2.0 doesn't expose batches at all, which is why the header belongs to the 1.0 batch model.[^s6]

## How it works

By default, Bulk API 1.0 re-queues a batch that can't finish. The header page says unfinished batches are retried "the standard number of times": 15 for bulk queries and 10 for bulk uploads.[^s1] Setting `Sforce-Disable-Batch-Retry: TRUE` on the job means unfinished batches aren't retried; `FALSE`, the default when the header is left out, keeps the standard retries.[^s1]

Retries matter because of how batches run. Each batch is processed independently and not necessarily in order, and in the default parallel mode batches compete for record locks.[^s6][^s4] When a record stays locked for more than a few seconds, it is marked failed; if more than 100 records in one batch hit lock problems, the rest of the batch goes back into the queue. Records that already failed aren't retried and must be resubmitted in a separate batch.[^s4] A batch that keeps failing this way is reprocessed up to 10 times before Salesforce marks it permanently failed.[^s4]

When a batch ends as `Failed`, its `BatchInfo` record carries a `stateMessage` that explains why, and that message may be truncated.[^s5] Salesforce's advice is to fix the known errors and resubmit the batch.[^s5]

## Limits and gotchas

- The limits reference gives a 5-minute batch retry time for Bulk API 1.0. A batch that takes too long times out and returns an error; the fix is a smaller batch.[^s3]
- For bulk queries, the limits reference counts 30 attempts at 5 minutes each, with 2 minutes to process the query. After that, the error is "Tried more than thirty times", or `QUERY_TIMEOUT` past 2 minutes.[^s3]
- The retry counts don't match across Salesforce pages: the header page says 15 query retries, while the limits reference says 30 query attempts. Treat the exact count as an internal detail, not a contract.[^s1][^s3]
- Disabling retries doesn't fix the cause. Batches that time out still fail; they just fail sooner, so the client must split them and resubmit.[^s1][^s6]
- Salesforce suggests starting at 5,000 records per batch and shrinking batches that take more than 5 minutes; a batch can hold at most 10,000 records.[^s6][^s3]
- A `Completed` or `Failed` batch can still contain records that saved, so a resubmission must be safe to repeat.[^s6][^s5]

## When to use it

Use the header when a job has batches that time out over and over, for example heavy triggers or lock contention on a large load. Failing fast gives the client control: it can read `stateMessage`, split the batch and resubmit, instead of waiting through many automatic retries.[^s1][^s5][^s6] Leave it off for normal loads, because the built-in retries often clear short-lived lock conflicts without any work by the client.[^s4] For lock-heavy work, such as changing record ownership or user roles, Salesforce recommends serial mode in a separate job, which reduces contention instead of just stopping retries.[^s4]

## Connections

The header sits under `kt:bulk-api-1`, the API that **consumes** it, and is **governed by** `kt:bulk-api-allocations`, whose batch timeout and retry limits it interacts with.[^s1][^s3] It is **related** to `kt:integration-error-handling-and-retry`, because turning off platform retries moves retry logic into the client;[^s1] to `kt:record-locking`, the most common reason batches are re-queued;[^s4] to `kt:idempotent-integration-design`, because resubmitted batches may repeat records that already saved;[^s6] and to the sibling Bulk API headers `kt:sforce-enable-pkchunking-header` and `kt:sforce-line-ending-header`.[^s2]

## Sources

[^s1]: Salesforce Developers, "Batch Retry Header", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api/async_api_headers_disable_batch_retry.htm (accessed 2026-12-28)
[^s2]: Salesforce Developers, "Headers", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/async-api-headers.html (accessed 2026-12-28)
[^s3]: Salesforce Developers, "Bulk API and Bulk API 2.0 Limits and Allocations", Salesforce Developer Limits and Allocations Quick Reference. https://developer.salesforce.com/docs/platform/salesforce-app-limits-cheatsheet/guide/salesforce-app-limits-platform-bulkapi.html (accessed 2026-12-28)
[^s4]: Salesforce Developers, "General Guidelines for Data Loads", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-planning-guidelines.html (accessed 2026-12-28)
[^s5]: Salesforce Developers, "BatchInfo", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-reference-batchinfo.html (accessed 2026-12-28)
[^s6]: Salesforce Developers, "Work with Batches", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/asynch-api-batches-intro.html (accessed 2026-12-28)
