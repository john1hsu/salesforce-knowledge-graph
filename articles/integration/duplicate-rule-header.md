---
id: kt:duplicate-rule-header
type: Feature
title: Duplicate Rule Header
aliases: [Sforce-Duplicate-Rule-Header, DuplicateRuleHeader, DuplicateRuleHeader SOAP header, DMLOptions.DuplicateRuleHeader]
domain: integration
summary: >-
  The request option (Sforce-Duplicate-Rule-Header in REST API, DuplicateRuleHeader in SOAP API,
  Database.DMLOptions.DuplicateRuleHeader in Apex) that decides how active duplicate rules treat an API or Apex write:
  whether an alert-level duplicate may still be saved, whether full duplicate record details come back, and whose
  sharing rules the duplicate check uses.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:duplicate-management]
related: [kt:sforce-auto-assign-header, kt:allornone-header, kt:idempotent-integration-design, kt:lead-conversion, kt:apex-dml]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "Duplicate Rule Header (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/headers-duplicaterules.html
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "DuplicateRuleHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_duplicateruleheader.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "DMLOptions.DuplicateRuleHeader Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_Database_DMLOptions_DuplicateRuleHeader.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "DuplicateResult (Core Data Types, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_duplicateresult.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "findDuplicates() (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/workdotcom_dev/sforce_api_calls_findduplicates.htm
    type: official-docs
    accessed: 2026-12-26
created: 2026-12-26
---

# Duplicate Rule Header

The duplicate rule header controls how an org's active duplicate rules treat records written through the API or Apex. In REST API it is the HTTP header `Sforce-Duplicate-Rule-Header`; in SOAP API it is the `DuplicateRuleHeader` SOAP header; and in Apex it is the `DuplicateRuleHeader` property of `Database.DMLOptions`.[^s1][^s2][^s3] It matters to integration architects because duplicate rules that only warn a user in the UI can block an integration's save outright, and this header is how a caller tells Salesforce to accept those alerts.[^s1][^s2]

## REST: Sforce-Duplicate-Rule-Header

The REST header is available in API version 52.0 and later.[^s1] Its value is a list of `field=value` pairs separated by semicolons, for example `allowSave=true; includeRecordDetails=true; runAsCurrentUser=true`.[^s1] All three fields are Boolean and default to `false`, and the options apply when records are created, updated and upserted.[^s1]

- **allowSave**: when a duplicate rule's action is set to Alert, `true` acknowledges the alert and saves the duplicate, while `false` blocks the save.[^s1]
- **includeRecordDetails**: `true` returns all fields of each duplicate that was found; `false` returns only its record ID.[^s1]
- **runAsCurrentUser**: `true` evaluates the duplicate rule with the current user's sharing rules; `false` uses system sharing.[^s1]

## SOAP: DuplicateRuleHeader

The SOAP header applies to the `create()`, `update()` and `upsert()` calls and carries the same three Boolean fields.[^s2] Its `allowSave` field bypasses alerts and saves duplicates only when the rule's Alert option is enabled, and `includeRecordDetails` switches between full field values and bare IDs for the duplicates found.[^s2] For `runAsCurrentUser`, the SOAP guide says that `false` uses the sharing rules declared on the class, and that with none declared the check runs in system context.[^s2] Its Java sample builds the header, sets the three flags and attaches it to the binding before the call.[^s2]

When a save is blocked, each failed result carries a `DuplicateError` whose `DuplicateResult` names the rule that fired (`duplicateRule`), states whether saving is allowed (`allowSave`), gives the admin-written warning (`errorMessage`) and lists the matched records in `matchResults`.[^s4] An integration should read these fields and log or route the match instead of retrying blindly.[^s4]

## Apex: DMLOptions.DuplicateRuleHeader

Apex exposes two of the fields, `allowSave` and `runAsCurrentUser`, on `Database.DMLOptions.DuplicateRuleHeader`; it has no `includeRecordDetails` property.[^s3] A typical use is setting `allowSave = true` in a `DMLOptions` instance passed to `Database.insert` so an Account flagged as a duplicate still saves.[^s3] The Apex reference recommends `runAsCurrentUser = true` when checking for duplicates during lead conversion, so users aren't shown duplicates they can't access.[^s3] Unlike the SOAP wording, the Apex reference says code with no sharing declaration runs in user mode here, so the current user's sharing is enforced.[^s3]

## Checking without saving: findDuplicates()

The header also governs `findDuplicates()`, a SOAP call that applies an object's duplicate rules to up to 50 sObjects of one type and returns one result per input, in order, without saving anything.[^s5] Sending more than 50 inputs raises a `LIMIT_EXCEEDED` fault.[^s5] For this call, `includeRecordDetails = true` returns the fields in the target object's primary compact layout rather than just IDs.[^s5] That makes it useful for a pre-check step in a sync, where the middleware asks whether a record would match before choosing to create, update or merge.[^s5]

## Gotchas and when to use it

Because every field defaults to `false`, a REST integration that never sends the header is blocked by any Alert-level rule, and it receives only IDs of the matched records.[^s1][^s4] Set `allowSave=true` only when the source system is the system of record and duplicates will be cleaned up later; otherwise keep it `false` and treat the `DuplicateError` as a business exception.[^s1][^s4] A rule whose action is Block still blocks, since `allowSave` acts only on Alert.[^s1][^s2] Prefer an external-ID upsert to stop the integration itself creating copies, and use the header to decide what happens when the duplicate came from elsewhere.[^s1][^s5]

## Connections

The header sits under `kt:salesforce-apis` as one of the cross-API request options and under `kt:duplicate-management` because it is the API-side switch for duplicate and matching rules.[^s1][^s2] It is **consumed by** `kt:rest-api` as `Sforce-Duplicate-Rule-Header` and by `kt:soap-api` as `DuplicateRuleHeader`, and its Apex form sits in `kt:apex-dml` through `Database.DMLOptions`.[^s1][^s2][^s3] It is **related** to the sibling headers `kt:sforce-auto-assign-header` and `kt:allornone-header`, to `kt:idempotent-integration-design`, which keeps retries from creating copies, and to `kt:lead-conversion`, where the Apex reference advises running the check as the current user.[^s3]

## Sources

[^s1]: Salesforce Developers, "Duplicate Rule Header", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/headers-duplicaterules.html (accessed 2026-12-26)
[^s2]: Salesforce Developers, "DuplicateRuleHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_duplicateruleheader.htm (accessed 2026-12-26)
[^s3]: Salesforce Developers, "DMLOptions.DuplicateRuleHeader Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_Database_DMLOptions_DuplicateRuleHeader.htm (accessed 2026-12-26)
[^s4]: Salesforce Developers, "DuplicateResult", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_duplicateresult.htm (accessed 2026-12-26)
[^s5]: Salesforce Developers, "findDuplicates()", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/workdotcom_dev/sforce_api_calls_findduplicates.htm (accessed 2026-12-26)
