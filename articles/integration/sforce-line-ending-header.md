---
id: kt:sforce-line-ending-header
type: Feature
title: Sforce-Line-Ending Header
aliases: [Line Ending Header, Sforce-Line-Ending, Bulk API line ending, lineEnding job property]
domain: integration
summary: >-
  A Bulk API request header, with the matching lineEnding job property in Bulk API 2.0, that tells Salesforce whether
  uploaded CSV data uses LF or CRLF line endings, so rows and multi-line text values are parsed correctly.
release: "Winter '27"
status: current
broader: [kt:bulk-api-2, kt:bulk-api-1]
related: [kt:sforce-disable-batch-retry-header, kt:sforce-call-options-header, kt:sforce-enable-pkchunking-header, kt:text-and-long-text-area-fields, kt:integration-error-handling-and-retry]
relations:
  - {predicate: consumedBy, object: kt:bulk-api-2}
  - {predicate: consumedBy, object: kt:bulk-api-1}
sources:
  - id: s1
    title: "Line Ending Header (Bulk API) — Bulk API 2.0 and Bulk API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api/async_api_headers_line_ending.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s2
    title: "Line Ending Header (Bulk API 2.0) — Bulk API 2.0 and Bulk API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api/bulk_api_2_0_line_ending_header.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "Create a Job (Bulk API 2.0) — Bulk API 2.0 and Bulk API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/create-job.html
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "Headers (Bulk API 2.0) — Bulk API 2.0 and Bulk API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/bulk-api-2-0-headers-intro.html
    type: official-docs
    accessed: 2026-12-29
  - id: s5
    title: "Prepare CSV Files (Bulk API 2.0) — Bulk API 2.0 and Bulk API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api_bulk_v2/datafiles_prepare_csv.htm
    type: official-docs
    accessed: 2026-12-29
created: 2026-12-29
---

# Sforce-Line-Ending Header

`Sforce-Line-Ending` is a custom HTTP header in Salesforce's Bulk APIs that states how line endings are formatted in uploaded data. It takes one of two values: `LF` (linefeed, 0x0A) or `CRLF` (carriage return followed by linefeed, 0x0D0A).[^s2] Bulk API 2.0 lists it as one of four custom headers, next to `Sforce-Call-Options`, `Warning` and `Content-Type`.[^s4] It is a small setting, but a mismatch between the declared and actual line ending is a classic cause of CSV loads that parse badly.[^s2][^s5]

## How it works

In **Bulk API 2.0**, the same choice is expressed as the optional `lineEnding` property in the JSON body sent to `POST /services/data/vXX.X/jobs/ingest` (API 41.0 and later). It marks the end of each data row in the job's CSV, accepts `LF` or `CRLF`, and defaults to `LF` when omitted; the job response echoes the value back.[^s3] The developer guide's line-ending page shows this as a job-creation body containing `"lineEnding" : "LF"`, and says the value must match the line ending used to create the CSV file.[^s2]

In **Bulk API (1.0)**, the header is sent when creating a bulk upload job, for example `Sforce-Line-Ending: CRLF`. There, the guide says it affects only fields of type Text Area and Text Area (Long), which are the fields whose values can themselves contain line breaks.[^s1]

Choosing the right value depends on how the file was produced. Unix-style systems write LF and Windows writes CRLF, but Salesforce warns that a text editor's own line-ending setting may override the operating system's default, so the file, not the OS, decides.[^s2][^s5]

## Limits and gotchas

- Only two values exist, `LF` and `CRLF`; there is no option for old Mac-style CR-only files, which must be converted before upload.[^s2][^s3]
- Because Bulk API 2.0 defaults to `LF`, a CSV exported on Windows with CRLF endings needs `lineEnding` set to `CRLF` explicitly when the job is created.[^s3][^s5]
- Field values that contain delimiters or line breaks must be wrapped in double quotes, regardless of the line-ending setting.[^s5]
- Bulk API 2.0 does not trim field values, so stray whitespace next to a closing quote produces a row error rather than being cleaned up.[^s5]
- The setting sits beside other CSV format rules: UTF-8 encoding, one object per job, a header row up to 32,000 characters, and a `columnDelimiter` that defaults to comma.[^s5]

## When to use it

Set the line ending whenever a pipeline creates Bulk API jobs from files it does not fully control, such as exports from spreadsheets, ERP extracts or files assembled on Windows hosts. Declaring the ending explicitly, instead of relying on the `LF` default, makes the job definition self-documenting and avoids load failures that look like data errors.[^s3][^s5] For Bulk API 1.0 jobs, the header matters most when Text Area or Long Text Area values carry embedded line breaks.[^s1] A more robust alternative is to normalize every file to LF in the integration layer before upload, then keep the default.[^s2][^s5]

## Connections

The header is **consumed by** both `kt:bulk-api-2`, where it maps to the `lineEnding` job property, and `kt:bulk-api-1`, where it is set on upload job creation, and it sits **broader** under both.[^s1][^s3] It is **related** to its sibling headers `kt:sforce-call-options-header`, listed beside it in the Bulk API 2.0 headers reference,[^s4] and `kt:sforce-disable-batch-retry-header` and `kt:sforce-enable-pkchunking-header` in the Bulk API 1.0 header set.[^s1] It is related to `kt:text-and-long-text-area-fields`, the field types whose multi-line values it affects in Bulk API 1.0,[^s1] and to `kt:integration-error-handling-and-retry`, because a wrong line ending surfaces as row failures that a client must detect and resubmit.[^s5]

## Sources

[^s1]: Salesforce Developers, "Line Ending Header" (Bulk API), Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api/async_api_headers_line_ending.htm (accessed 2026-12-29)
[^s2]: Salesforce Developers, "Line Ending Header" (Bulk API 2.0), Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api/bulk_api_2_0_line_ending_header.htm (accessed 2026-12-29)
[^s3]: Salesforce Developers, "Create a Job", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/create-job.html (accessed 2026-12-29)
[^s4]: Salesforce Developers, "Headers", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/bulk-api-2-0-headers-intro.html (accessed 2026-12-29)
[^s5]: Salesforce Developers, "Prepare CSV Files", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_asynch.meta/api_bulk_v2/datafiles_prepare_csv.htm (accessed 2026-12-29)
