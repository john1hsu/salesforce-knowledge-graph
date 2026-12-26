---
id: kt:mru-header
type: Feature
title: MRU Header
aliases: [Sforce-Mru, Sforce-Mru header, MruHeader, MruHeader SOAP header, updateMru, Most Recently Used header]
domain: integration
summary: >-
  The request option (Sforce-Mru in REST API, MruHeader in SOAP API) whose single updateMru flag decides whether
  an API call adds the touched record to the user's Recent Items (most recently used) list. SOAP calls skip the
  update unless the header asks for it; REST record calls default to updating it, and Salesforce advises turning
  it off for integration users.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:duplicate-rule-header, kt:sforce-auto-assign-header, kt:shared-integration-user, kt:soql, kt:recently-viewed-records]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "MRU Header (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/headers-mru.html
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "MruHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_mruheader.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "FOR VIEW and FOR REFERENCE (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-select-for-view-for-reference.html
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "RecentlyViewed (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_recentlyviewed.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "Working with Recently Viewed Information (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/using-resources-working-with-recently-viewed.html
    type: official-docs
    accessed: 2026-12-26
created: 2026-12-26
---

# MRU Header

The MRU (most recently used) header controls whether an API call adds the record it touches to the running user's Recent Items list. In REST API it is the HTTP header `Sforce-Mru`; in SOAP API it is the `MruHeader` SOAP header. Both carry one Boolean field, `updateMru`.[^s1][^s2] It matters to integration architects because Recent Items updates are user-facing bookkeeping that cost performance, and an integration that writes thousands of records has no use for them.[^s1][^s2]

## REST: Sforce-Mru

The REST header is available in API version 60.0 and later, and is sent as `Sforce-Mru: updateMru=true` or `updateMru=false`.[^s1] It applies to the sObject Basic Information resource for POST requests, sObject Rows, sObject Rows by External ID, and sObject Relationships.[^s1] The REST guide gives a default of `true` for these resources, and notes that the default may change.[^s1] REST calls that query records through SOQL are the exception: they never update the MRU list, so their value is always `false`.[^s1] Even with `true`, the list is updated only if the user doesn't have the No MRU Updates setting enabled in Setup.[^s1] For performance, Salesforce recommends `updateMru=false` for integration-only users.[^s1]

## SOAP: MruHeader

The SOAP behavior runs the other way. Since API version 7.0, `create()`, `update()` and `upsert()` don't touch the Recent Items list unless the call carries this header with `updateMru` set to `true`.[^s2] The header applies to `create()`, `merge()`, `query()`, `retrieve()`, `update()` and `upsert()`.[^s2] For reads it fires only on single results: a `retrieve()` that returns one row sets the MRU to that ID, and so does a `query()` that returns one row with the Id field selected.[^s2] The SOAP guide warns that updating Recent Items this way may hurt performance, and its Java sample switches the header on before creating an Account.[^s2]

## Recent Items, LastViewedDate and RecentlyViewed

The MRU header is the write-side switch for one user-experience signal; reading or setting "recently viewed" state goes through other tools. The `RecentlyViewed` object, available since API version 25.0, holds a mixed list of the current user's recently viewed records, recently referenced records and (from 29.0) list views.[^s4] A record counts as viewed when its detail page is shown, not when it appears in a list, and the object supports `describeSObjects()`, `query()` and `update()`.[^s4] Its data is truncated periodically to 200 records and 200 list views and kept for 90 days.[^s4]

The REST guide recommends SOQL, not the MRU header, for marking records as recently viewed, because SOQL sets the viewed date and time correctly.[^s5] A query ending in `FOR VIEW` updates `LastViewedDate` and adds a RecentlyViewed entry, while `FOR REFERENCE` updates `LastReferencedDate` on each record returned, which suits custom pages and mobile apps.[^s3] Use either clause only when the user will actually see the records, or usage data is updated wrongly.[^s3]

## Gotchas and when to use it

Because the REST and SOAP defaults differ, the same integration can behave differently after a port from SOAP to REST: a SOAP job that never touched Recent Items starts updating them over REST unless it sends `updateMru=false`.[^s1][^s2] Set the header to `false` on every REST write from a shared or API-only integration user; nobody browses that user's Recent Items, so the update is wasted work.[^s1] Set it to `true` only when the call acts for a real person in a custom UI who expects to see the record in Recent Items, and prefer `FOR VIEW` when the record is being shown rather than written.[^s1][^s3] An admin setting can still suppress the update, so a `true` header is a request, not a guarantee.[^s1]

## Connections

The header sits under `kt:salesforce-apis` as one of the cross-API request options, and it is **consumed by** `kt:rest-api` as `Sforce-Mru` and by `kt:soap-api` as `MruHeader`.[^s1][^s2] It is **related** to the sibling headers `kt:duplicate-rule-header` and `kt:sforce-auto-assign-header`; to `kt:shared-integration-user`, the kind of API-only user for which Salesforce advises turning MRU updates off; to `kt:soql`, whose `FOR VIEW` and `FOR REFERENCE` clauses are the recommended way to mark records as viewed; and to `kt:recently-viewed-records`, the user-facing list and `RecentlyViewed` object it feeds.[^s1][^s3][^s4]

## Sources

[^s1]: Salesforce Developers, "MRU Header", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/headers-mru.html (accessed 2026-12-26)
[^s2]: Salesforce Developers, "MruHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_mruheader.htm (accessed 2026-12-26)
[^s3]: Salesforce Developers, "FOR VIEW and FOR REFERENCE", SOQL and SOSL Reference. https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-select-for-view-for-reference.html (accessed 2026-12-26)
[^s4]: Salesforce Developers, "RecentlyViewed", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_recentlyviewed.htm (accessed 2026-12-26)
[^s5]: Salesforce Developers, "Working with Recently Viewed Information", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/using-resources-working-with-recently-viewed.html (accessed 2026-12-26)
