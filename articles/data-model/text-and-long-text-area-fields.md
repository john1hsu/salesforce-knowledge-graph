---
id: kt:text-and-long-text-area-fields
type: Feature
title: Text and Long Text Area Fields
aliases: [long text area field, LongTextArea, textarea field type, plain text custom field]
domain: data-model
summary: >-
  The plain-text custom field data types on the Salesforce platform: Text (single line, up to 255 characters), Text Area
  (multi-line, up to 255 characters) and Text Area (Long) (multi-line, 256 to 131,072 characters, default 32,768), which
  differ sharply in whether they can be filtered in SOQL, shown in full in reports and used on every object.
release: "Winter '27"
status: current
broader: [kt:custom-fields]
related: [kt:rich-text-area-fields, kt:email-phone-and-url-fields, kt:field-type-conversion, kt:classic-encryption, kt:reports-and-dashboards]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: dependsOn, object: kt:shield-platform-encryption}
sources:
  - id: s1
    title: "Custom Field Types"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.custom_field_types.htm&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Field Types — Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/field_types.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "WHERE — SOQL and SOSL Reference"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/api/sforce_api_calls_soql_select_conditionexpression.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "How to Resize Long Text Area Fields in Salesforce Using Mozilla Firefox or Google Chrome"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385903&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Change the Data Type of a Custom Field"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=customize_fieldtype.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s6
    title: "Create Custom Fields — Build an App to Track Your Trailblazer Journey"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/build-an-app-to-track-your-trailblazer-journey/create-trailblazer-journey-custom-fields
    type: official-learning
    accessed: 2026-12-05
created: 2026-12-05
---

# Text and Long Text Area Fields

Salesforce offers three plain-text custom field data types. **Text** holds a single line, and the admin sets a maximum
length of up to 255 characters. **Text Area** lets users enter up to 255 characters shown on separate lines, much like
a standard Description field. **Text Area (Long)** stores up to 131,072 characters across multiple lines.[^s1] None of
them stores formatting; formatted HTML content belongs in a Rich Text Area field instead.[^s1]

## How it works

**Text** is the default choice for short identifiers, codes and names, and it is the only one of the three that the
Help article lists for an encrypted text field when an org uses Shield Platform Encryption.[^s1] **Text Area** is a
short multi-line box for addresses or brief notes, still capped at 255 characters.[^s1]

**Text Area (Long)** defaults to 32,768 characters, and the admin can set any length from 256 up to 131,072.[^s1] Each
press of Enter inserts a line break and a return character, and both count toward the limit, so heavily formatted
plain text consumes the allowance faster than its visible length suggests.[^s1] Admins also choose how many lines are
visible on the page; Trailhead's Notes-field exercise, for example, sets three visible lines.[^s6] When content
overflows, a scrollbar appears, and in Firefox and Chrome users can drag the corner handle to enlarge the box.[^s4]

In the API, long multi-line fields are surfaced as the `textarea` type, described as text that may exceed 4,000 bytes,
and its `filterable` property is false.[^s2] Since API version 15.0, sending a value longer than the field fails with
`STRING_TOO_LONG` rather than being silently truncated, unless the caller sets `AllowFieldTruncationHeader`.[^s2]

## Limits and gotchas

- **No WHERE clause.** SOQL accepts any field in a condition except long text area, encrypted and base64 fields.[^s3]
- **Filter in code instead.** The object reference says to filter textarea values while processing query results.[^s2]
- **Reports truncate.** For custom long text fields, reports display only the first 255 characters on screen.[^s1]
- **Not on every object.** Text Area (Long) is unavailable for activities and for products on opportunities.[^s1]
- **Line breaks count.** Every Enter adds two characters toward the 131,072-character cap.[^s1]
- **Oversized writes fail.** From API 15.0, too-long values return `STRING_TOO_LONG` instead of truncating.[^s2]
- **Search strings are capped too.** Literal strings in a SOQL WHERE clause can't exceed 4,000 characters.[^s3]

## When to use it (and when not)

Use **Text** for anything users or integrations will filter, sort, match or report on, because it stays fully
queryable.[^s1][^s3] Use **Text Area** when a short value needs line breaks but must stay within 255 characters.[^s1]
Reach for **Text Area (Long)** only for genuinely free-form narrative such as notes or descriptions, as Trailhead does
for a resource-notes field, and accept that such values cannot drive SOQL filters or full-length report columns.[^s6][^s1][^s3]
The length can be set anywhere from 256 to 131,072 characters, so size it to the real need rather than accepting the 32,768 default.[^s1]
A field can later be switched to another type from the object's field settings using Change Field Type, and Help
cites Text to Text Area (Long) as a typical example.[^s5] If formatting, links or images are required, choose a Rich
Text Area field; if the value is an email, phone number or URL, the dedicated contact-point types add validation.[^s1]

## Connections

These types are the plain-text members of **custom fields**, alongside **rich text area fields** and the contact-point
**email, phone and URL fields**.[^s1] Moving between them is governed by **field type conversion**.[^s5] They are read
with **SOQL**, but the long variant cannot appear in a WHERE condition, which pushes filtering into Apex or into
the client.[^s3][^s2] Values arrive through the **SOAP API** and other APIs, where length is enforced with
`STRING_TOO_LONG`.[^s2] Text and Text Area (Long) can be protected with **Shield Platform Encryption**, while the
separate Text (Encrypted) type, limited to 175 characters, uses **classic encryption**.[^s1] Long values display
truncated in **reports and dashboards**.[^s1]

## Sources
[^s1]: Salesforce Help, "Custom Field Types". https://help.salesforce.com/s/articleView?language=en_US&id=platform.custom_field_types.htm&type=5 (accessed 2026-12-05)
[^s2]: Salesforce Developers, "Field Types — Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/field_types.htm (accessed 2026-12-05)
[^s3]: Salesforce Developers, "WHERE — SOQL and SOSL Reference". https://developer.salesforce.com/docs/atlas.en-us.soql_sosl.meta/api/sforce_api_calls_soql_select_conditionexpression.htm (accessed 2026-12-05)
[^s4]: Salesforce Help, "How to Resize Long Text Area Fields in Salesforce Using Mozilla Firefox or Google Chrome". https://help.salesforce.com/s/articleView?id=000385903&language=en_US&type=1 (accessed 2026-12-05)
[^s5]: Salesforce Help, "Change the Data Type of a Custom Field". https://help.salesforce.com/s/articleView?id=customize_fieldtype.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s6]: Trailhead, "Create Custom Fields — Build an App to Track Your Trailblazer Journey". https://trailhead.salesforce.com/content/learn/projects/build-an-app-to-track-your-trailblazer-journey/create-trailblazer-journey-custom-fields (accessed 2026-12-05)
