---
id: kt:allow-field-truncation-header
type: Feature
title: AllowFieldTruncationHeader
aliases: [Allow Field Truncation Header, AllowFieldTruncationHeader SOAP header, allowFieldTruncation, STRING_TOO_LONG truncation]
domain: integration
summary: >-
  The SOAP API header that switches too-long string values back to silent truncation instead of failing with
  STRING_TOO_LONG. Its one boolean field, allowFieldTruncation, defaults to false and affects string-like field types
  (string, textarea, email, phone, picklist, multipicklist, encryptedstring) on create, update, upsert, merge,
  convertLead, process, undelete and executeanonymous. It has no effect in API 14.0 and earlier, where truncation was
  the default. Apex offers the same switch through Database.DMLOptions.allowFieldTruncation.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:allornone-header, kt:duplicate-rule-header, kt:email-header, kt:ajax-toolkit, kt:text-and-long-text-area-fields, kt:integration-error-handling-and-retry]
relations:
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: consumedBy, object: kt:apex-dml}
sources:
  - id: s1
    title: "AllowFieldTruncationHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_allowfieldtruncation.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s2
    title: "SOAP Headers (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/soap_headers.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s3
    title: "DMLOptions Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_database_dmloptions.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s4
    title: "Setting DML Options (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_dml_database_dmloptions.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "SOAP Header Options with the AJAX Toolkit (AJAX Toolkit Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.ajax.meta/ajax/sforce_api_ajax_headers.htm
    type: official-docs
    accessed: 2026-12-27
created: 2026-12-27
---

# AllowFieldTruncationHeader

`AllowFieldTruncationHeader` is a SOAP API request header that controls what happens when a client writes a string longer than the target field allows.[^s1] The SOAP Headers index describes it as setting truncation behavior for some field types in API version 15.0 and later, and lists it beside headers such as `AllOrNoneHeader`, `DuplicateRuleHeader` and `EmailHeader`.[^s2] It matters to integration architects because it decides whether bad-length data fails loudly or is cut down without notice.[^s1]

## How it works

Starting with API version 15.0, a value that is too long for certain fields makes the operation fail with the fault code `STRING_TOO_LONG`. Before 15.0, Salesforce truncated the value instead. The header lets a client ask for the old truncation behavior.[^s1]

The header has one field, `allowFieldTruncation`, a boolean. It defaults to false, which keeps the 15.0+ behavior of failing. Set to true, it truncates long values, as API 14.0 and earlier did. The header has no effect in versions 14.0 and earlier.[^s1]

The guide lists the affected data types as string, textarea, email, phone, picklist, multipicklist, encryptedstring, and anyType when it stands for one of those.[^s1] It applies to the `create()`, `update()`, `upsert()`, `merge()`, `convertLead()`, `process()` and `undelete()` calls, and to Apex `executeanonymous()`.[^s1] The guide's Java sample builds a 256-character account name for a 255-character field: the first `create()` fails, and after `setAllowFieldTruncationHeader(true)` the retry succeeds.[^s1]

## The Apex equivalent

Apex exposes the same switch as the `allowFieldTruncation` Boolean property of `Database.DMLOptions`.[^s3] For Apex saved at 15.0 or later, a too-long string makes the operation fail with an error message; setting the property to true truncates instead, matching the pre-15.0 behavior.[^s3][^s4] `DMLOptions` exists only for Apex saved against API 15.0 or later. You pass it through an sObject's `setOptions` method or to `Database.insert` and `Database.update`, along with options such as `assignmentRuleHeader`, `duplicateRuleHeader`, `emailHeader`, `localeOptions` and `optAllOrNone`.[^s4]

## Gotchas and when to use it

- Truncation hides data loss: the record saves with a shortened value and no error, so a reconciliation report will not flag it. Prefer the default failure for master data.[^s1]
- Use it where a shortened value is acceptable and a failed load is worse, such as free-text notes or descriptions from a legacy system.[^s1][^s4]
- It covers picklist, multipicklist, email and phone too, not only plain text, so an oversized multi-select value can be cut mid-list.[^s1]
- The AJAX Toolkit says all SOAP header options are supported, but its option list does not name this header, so test it before relying on it there.[^s5]
- With the header off, treat `STRING_TOO_LONG` as a data-quality error, not a transient one: retrying the same payload will fail again.[^s1]

## Connections

The header sits under `kt:salesforce-apis` and is **consumed by** `kt:soap-api`, where it rides in the request envelope.[^s2] It is also **consumed by** `kt:apex-dml` through `Database.DMLOptions.allowFieldTruncation`.[^s3][^s4] It is **related** to `kt:allornone-header`, `kt:duplicate-rule-header` and `kt:email-header`, sibling headers that also change how DML behaves and have matching `DMLOptions` properties.[^s2][^s4] It is related to `kt:text-and-long-text-area-fields`, the field types whose length limits trigger `STRING_TOO_LONG`, and to `kt:integration-error-handling-and-retry`, which should classify that fault as non-retryable. It is related to `kt:ajax-toolkit`, whose header list omits it.[^s1][^s5]

## Sources

[^s1]: Salesforce Developers, "AllowFieldTruncationHeader", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_allowfieldtruncation.htm (accessed 2026-12-27)
[^s2]: Salesforce Developers, "SOAP Headers", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/soap_headers.htm (accessed 2026-12-27)
[^s3]: Salesforce Developers, "DMLOptions Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_database_dmloptions.htm (accessed 2026-12-27)
[^s4]: Salesforce Developers, "Setting DML Options", Apex Developer Guide (Winter '27, API version 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_dml_database_dmloptions.htm (accessed 2026-12-27)
[^s5]: Salesforce Developers, "SOAP Header Options with the AJAX Toolkit", AJAX Toolkit Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.ajax.meta/ajax/sforce_api_ajax_headers.htm (accessed 2026-12-27)
