---
id: kt:allornone-header
type: Feature
title: AllOrNoneHeader
aliases: [AllOrNone Header, allOrNone header, allOrNone parameter, all-or-none API behavior]
domain: integration
summary: >-
  The SOAP header (in SOAP API and Metadata API) that makes a multi-record call roll back every change if any
  record fails, instead of the default partial save; REST API offers the same behavior through the allOrNone
  parameter on sObject Collections and Composite requests.
release: "Winter '27"
status: current
broader: [kt:soap-api, kt:salesforce-apis]
related: [kt:composite-api, kt:transaction-control, kt:integration-error-handling-and-retry, kt:sforce-call-options-header, kt:apex-dml]
relations:
  - {predicate: consumedBy, object: kt:metadata-api}
  - {predicate: consumedBy, object: kt:rest-api}
sources:
  - id: s1
    title: "AllOrNoneHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_allornoneheader.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "AllOrNoneHeader (SOAP Headers, Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_allornoneheader.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "allOrNone Parameters in Composite and Collections Requests (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_composite_allornone.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s4
    title: "Create Records Using sObject Collections (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-sobjects-collections-create.html
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# AllOrNoneHeader

`AllOrNoneHeader` is a SOAP request header that changes how a multi-record write call commits. By default, Salesforce saves the records that pass and marks the rest as failed. With the header's `allOrNone` field set to `true`, any failed record causes every change in that call to be rolled back.[^s1] SOAP API has offered the header since API version 20.0, and the default value is `false`.[^s1] Metadata API has its own version of the header, and REST API exposes the same choice as an `allOrNone` request parameter.[^s2][^s3]

## Where it applies

- **SOAP API (version 20.0 and later):** `create()`, `update()`, `upsert()`, `delete()` and `undelete()`.[^s1]
- **Metadata API (version 34.0 and later):** `createMetadata()`, `updateMetadata()`, `upsertMetadata()` and `deleteMetadata()`. Without the header, these calls can save a partial set of components, the same as setting it to `false`.[^s2]
- **REST API sObject Collections:** an optional `allOrNone` parameter, default `false`, rolls back the entire request when any record fails. A create request can hold up to 200 records.[^s4]

## How it behaves

Without the header, the call returns one result per record: records without errors are committed and records with errors are reported as failed.[^s1] With the header on, the records that had no errors are also rolled back, and their error fields say they were rolled back because of errors on other records.[^s1] In Metadata API and REST collections, those rolled-back items carry the status code `ALL_OR_NONE_OPERATION_ROLLED_BACK`, while the record that actually failed keeps its own error code, such as `FIELD_INTEGRITY_EXCEPTION`.[^s2][^s4]

The SOAP guide warns that the client must still check the `success` field of each result, even with the header enabled.[^s1] The header changes what gets committed. It does not remove the need to read per-record results, log the real cause and decide on a retry.

## Composite requests: two flags that interact

A Composite request has its own `allOrNone` flag, and each sObject Collections subrequest inside it can set one too. If the outer Composite flag is `true`, it overrides the subrequests and the whole composite rolls back on any failure. If it is `false`, each subrequest follows its own value.[^s3]

The REST guide walks through all four combinations.[^s3] The tricky one is an outer `true` with an inner `false`. The inner collection response can show `"success": true` for a record that was never kept, because a failure elsewhere rolled back the whole transaction. Sibling operations report `PROCESSING_HALTED`.[^s3] Integration code that only reads the inner results can therefore record a false success.

## Gotchas

- **Batch boundaries matter.** All-or-none covers one call. A client that splits 1,000 records into five 200-record calls gets five separate transactions, so a failure in call four does not undo calls one to three.[^s1][^s4]
- **Mixed object types in REST collections** are processed in chunks, with up to 10 chunks per request. Setup-related objects can't be mixed with other object types in one create call.[^s4]
- **Order is preserved.** sObject Collections creates records in the order listed and returns results in the same order, which makes it easy to match failures back to source rows.[^s4]
- **Metadata defaults depend on version.** The partial-save default is documented for Metadata API 34.0 and later. Pin your API version so the behavior doesn't change without warning.[^s2]

## When to use it

Use all-or-none when the records in one call only make sense together. Examples are an order and its lines, a set of metadata components that reference each other, or a sync step where a partial load would leave the target inconsistent.[^s1][^s3] Keep partial save for bulk loads of independent records, where one bad row shouldn't block the rest and the integration can retry failures one at a time.[^s1] When the records span several objects with dependencies, a Composite request with an outer `allOrNone: true` gives one transaction across subrequests.[^s3]

## Connections

The header sits under `kt:soap-api`, which defines it, and under `kt:salesforce-apis` because the same all-or-none choice appears across several APIs.[^s1][^s3] It is **consumed by** `kt:metadata-api`, which has its own AllOrNoneHeader for CRUD-based metadata calls, and by `kt:rest-api`, which exposes it as the `allOrNone` parameter.[^s2][^s4] It is **related** to `kt:composite-api`, where the outer and inner flags interact;[^s3] to `kt:transaction-control` and `kt:apex-dml`, the Apex-side ways to commit or roll back a set of changes together; to `kt:integration-error-handling-and-retry`, which covers what to do with the failed results the header still returns;[^s1] and to `kt:sforce-call-options-header`, another per-call header that integration clients set.

## Sources

[^s1]: Salesforce Developers, "AllOrNoneHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_allornoneheader.htm (accessed 2026-12-25)
[^s2]: Salesforce Developers, "AllOrNoneHeader", Metadata API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_allornoneheader.htm (accessed 2026-12-25)
[^s3]: Salesforce Developers, "allOrNone Parameters in Composite and Collections Requests", REST API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_composite_allornone.htm (accessed 2026-12-25)
[^s4]: Salesforce Developers, "Create Records Using sObject Collections", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/resources-composite-sobjects-collections-create.html (accessed 2026-12-25)
