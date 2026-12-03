---
id: kt:unique-and-case-sensitive-fields
type: Feature
title: Unique and Case-Sensitive Fields
aliases: [unique field, Unique attribute, unique field setting, case-sensitive unique field, caseSensitive attribute, Do not allow duplicate values]
domain: data-model
summary: >-
  The Unique attribute on a custom text, number or email field, which makes Salesforce reject any record whose value
  already exists in that field on another record of the object, optionally treating values that differ only in letter
  case as distinct (case-sensitive) or as duplicates (case-insensitive).
release: "Winter '27"
status: current
broader: [kt:custom-fields]
related: [kt:external-id-fields, kt:data-import-wizard, kt:data-loader]
relations:
  - {predicate: enables, object: kt:custom-indexes}
  - {predicate: enables, object: kt:query-optimizer-selectivity}
  - {predicate: contrastsWith, object: kt:duplicate-management}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: integratesWith, object: kt:shield-platform-encryption}
sources:
  - id: s1
    title: "Custom Fields — Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/guide/custom-fields.html
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "CustomField — Metadata API Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-customfield.html
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Differences between the 'External ID' field and the 'Unique ID' field setting"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385174&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Fixing Import Error: DUPLICATE_VALUE"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000390016&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Make a SOQL query selective by marking a field as External ID or Unique"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000320036&language=en_US
    type: official-docs
    accessed: 2026-12-03
  - id: s6
    title: "Considerations for Using Deterministic Encryption"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.security_pe_deterministic_considerations.htm&type=5
    type: official-docs
    accessed: 2026-12-03
  - id: s7
    title: "Error 'duplicate value found' on creating Recurring Event Series with unique field"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000395620&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-03
created: 2026-12-03
---

# Unique and Case-Sensitive Fields

**Unique** is a field-level constraint an admin sets when creating or editing a custom field. Once it is on, a value
saved in that field on one record cannot be reused on any other record of the same object; for example, if a
five-character text field holds 12345 on one record, a second record trying to save 12345 is blocked with a message that
the value is already in use.[^s3] Uniqueness is enforced across every record of that object type in the org, and it can
be configured as either case-sensitive or case-insensitive.[^s1] Salesforce Help lists the Unique option for text,
number and email fields only.[^s4]

## How it works

The setting is exposed in two field attributes. `unique` says whether duplicates are rejected, and `caseSensitive` says
how text is compared: when true, "ABC" and "abc" count as two different values; when false, they collide as the same
value.[^s1] In the UI the choice appears as an option to treat ABC and abc as duplicate values, so leaving that option
cleared gives a case-sensitive unique field. Both attributes are reported by describe calls but cannot be set or changed
through data API calls; they belong to the field definition, which is managed in Setup or through the `CustomField`
metadata type, where `unique` and `caseSensitive` are optional booleans.[^s1][^s2]

When an insert or update would create a duplicate, the platform fails that record with the `DUPLICATE_VALUE` status
code rather than saving it.[^s1] Salesforce also builds an index on a unique field automatically, much as it does for an
external ID field, so filters on it can use the index.[^s5] The older Metadata API `indexed` attribute recorded this
behaviour: it was set to true whenever a field was unique or an external ID.[^s2]

## Limits and gotchas

- **Imports fail row by row.** In the Data Import Wizard, Data Loader and other tools, a duplicate shows up as `DUPLICATE_VALUE` in the error file; the fix is to change the offending values or remove the Unique setting.[^s4]
- **Clearing Unique is the only escape hatch.** Help's guidance for a blocked import is either to edit the field and clear Unique, then re-run, or to find a value not already used and correct the row.[^s4]
- **Features that clone values collide.** A recurring event series copies the parent event's field values to every occurrence, so a unique custom field on Event makes the series fail with no workaround except clearing the attribute or leaving the field blank.[^s7]
- **Encryption interacts with case.** Under Shield deterministic encryption, a unique case-sensitive text field needs the case-sensitive scheme, and you cannot change the Unique, case-sensitive and Encrypted options in a single save.[^s6]
- **Case-insensitive encryption costs a field.** It stores a lowercase copy that counts toward the object's custom field total, and data must be synced after a scheme change or unique-field queries can return wrong results.[^s6]

## When to use it (and when not)

Use Unique when a value must identify exactly one record: an invoice number, a national product code, or an external
system's key. Salesforce Help recommends pairing it with the External ID attribute, because an external ID on its own
allows repeats, and parallel asynchronous jobs or concurrent users can then insert duplicates that only surface later
as `DUPLICATE_EXTERNAL_ID` errors during upserts; Unique catches them at insert time as `DUPLICATE_VALUE` instead.[^s3]
Choose case-insensitive when people type the value by hand, so variations in capitalisation cannot sneak past.[^s1]

Unique is a hard, single-field rule. It cannot express "unique per account" or fuzzy matches such as two spellings of a
company name; those cases call for broader duplicate-detection tooling rather than a field constraint. It also suits a field
that is filtered on large objects, since the automatic index helps SOQL queries stay selective below the optimizer's
thresholds (10% of rows and 200,000 records for custom objects).[^s5]

## Connections

Unique is an attribute of **custom fields**, its broader node, and is most often combined with **external ID fields**,
which provide the upsert key while Unique guarantees it is not repeated.[^s3][^s5] It **enables** a **custom index**
automatically, which in turn feeds **query-optimizer selectivity**.[^s5] It **contrasts with** **duplicate
management**: Unique is an absolute single-field constraint that always rejects a repeated value at save time.[^s3]
Violations surface during loads through the **Data Import Wizard** and **Data Loader**.[^s4] The attribute is
**configured via** the **Metadata API** `CustomField` type, and it must be planned together with **Shield Platform
Encryption** when the field is encrypted deterministically.[^s2][^s6]

## Sources

[^s1]: Salesforce Developers, "Custom Fields — Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/platform/object-reference/guide/custom-fields.html (accessed 2026-12-03)
[^s2]: Salesforce Developers, "CustomField — Metadata API Developer Guide". https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-customfield.html (accessed 2026-12-03)
[^s3]: Salesforce Help, "Differences between the 'External ID' field and the 'Unique ID' field setting". https://help.salesforce.com/s/articleView?id=000385174&language=en_US&type=1 (accessed 2026-12-03)
[^s4]: Salesforce Help, "Fixing Import Error: DUPLICATE_VALUE". https://help.salesforce.com/s/articleView?id=000390016&language=en_US&type=1 (accessed 2026-12-03)
[^s5]: Salesforce Help, "Make a SOQL query selective by marking a field as External ID or Unique". https://help.salesforce.com/apex/HTViewSolution?id=000320036&language=en_US (accessed 2026-12-03)
[^s6]: Salesforce Help, "Considerations for Using Deterministic Encryption". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.security_pe_deterministic_considerations.htm&type=5 (accessed 2026-12-03)
[^s7]: Salesforce Help, "Error 'duplicate value found' on creating Recurring Event Series with unique field". https://help.salesforce.com/s/articleView?id=000395620&language=en_US&type=1 (accessed 2026-12-03)
