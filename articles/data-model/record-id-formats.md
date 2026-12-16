---
id: kt:record-id-formats
type: Concept
title: Record ID Formats
aliases: [Salesforce record ID, record ID, 15-character ID, 18-character ID, case-safe ID, CASESAFEID, key prefix, object key prefix]
domain: data-model
summary: >-
  The two forms of the unique identifier Salesforce generates for every record: a 15-character case-sensitive ID, and
  an 18-character case-safe ID that adds three characters encoding the capitalization. The first three characters, the
  key prefix, indicate the object type.
release: "Winter '27"
status: current
broader: [kt:standard-fields, kt:relational-database]
related: [kt:external-id-fields, kt:record-name-field, kt:polymorphic-relationships, kt:data-loader, kt:data-export-service, kt:record-types, kt:sandbox-types, kt:custom-metadata-types]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: queriedWith, object: kt:apex-schema-describe-methods}
  - {predicate: contrastsWith, object: kt:auto-number-fields}
sources:
  - id: s1
    title: "Field Types (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/guide/field-types.html
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Convert a Salesforce 15-Character Record ID to an 18-Character ID"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000005288
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Locate the Unique ID of a Record in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000004383
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Id Class (Apex Reference Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexcode/apex_methods_system_id.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "DescribeSObjectResult (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-describesobjects-describesobjectresult.html
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Primitive Data Types (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_primitives.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s7
    title: "Salesforce Entity Key Prefix Decoder"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000005995
    type: official-docs
    accessed: 2026-12-16
  - id: s8
    title: "DescribeSObjectResult Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_sobject_describe.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s9
    title: "Why You Should Avoid Hard Coding and Three Alternative Solutions"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2021/why-you-should-avoid-hard-coding-and-three-alternative-solutions
    type: official-blog
    accessed: 2026-12-16
created: 2026-12-16
---

# Record ID Formats

With rare exceptions, every Salesforce object has an `Id` field that works like a primary key. Salesforce generates the value when the record is created, makes it unique within the org's data, and doesn't let an update change it.[^s1] The ID survives even if the record is deleted and then undeleted.[^s3] The same ID can be written in two forms, 15 or 18 characters, and mixing them up is a common cause of failed matches outside Salesforce.[^s1][^s2]

## The two forms

| | 15-character | 18-character |
|---|---|---|
| Makeup | Base-62: digits, a–z and A–Z[^s1] | The same 15 characters plus 3 that encode their capitalization[^s1] |
| Case | Case-sensitive: two IDs can differ only by case[^s1] | Case-safe: still distinct if a tool ignores case[^s1] |
| Where you see it | Reports, which read the database directly[^s2] | API calls, Data Loader and the Weekly Data Export[^s1][^s3] |

Salesforce recommends the 18-character form, and says to use it in all API calls that create, edit or delete data. Dropping the last three characters gives back the 15-character form.[^s1]

**Case-safe does not mean case doesn't matter.** A case-insensitive tool can compare 18-character IDs without confusing two records, but if a tool changes the capitalization, Salesforce returns an error when you send the ID back.[^s1]

## How the suffix is built

The conversion needs no lookup in the org:[^s2]

1. Split the 15 characters into three blocks of five.[^s2]
2. In each block, add 1, 2, 4, 8 or 16 for an uppercase letter in position one to five.[^s2]
3. Use each total (0–31) to pick a character from `A`–`Z` followed by `0`–`5`.[^s2]

For example, the Apex guide's sample ID `00300000003T2PGAA0` ends in `AA0`.[^s6] The first two blocks have no uppercase letters, so each gives `A`. In the third block, `3T2PG`, the letters T, P and G add 2 + 8 + 16 = 26, which maps to `0`.[^s2][^s6]

## Converting and validating

- **Formula:** create a Text formula field with `CASESAFEID(Id)`. Salesforce recommends this for ongoing use, and the field can be added to reports that would otherwise show 15 characters.[^s2][^s3]
- **Apex, 15 to 18:** assigning a 15-character value to an `ID` variable converts it to 18 characters.[^s6]
- **Apex, 18 to 15:** the `to15()` method returns the 15-character case-sensitive string.[^s4]
- **Damaged capitalization:** `Id.valueOf(str, true)` restores the correct case of an 18-character ID. It throws a `StringException` for a 15-character ID, which carries no case information.[^s4]
- **Invalid values:** from API version 54.0, assigning an invalid 15- or 18-character ID to a variable throws a `StringException`.[^s4]

## Key prefixes

The first three characters identify the object type.[^s7] Common prefixes include `001` Account, `003` Contact, `005` User, `006` Opportunity, `00Q` Lead and `012` Record Type.[^s7]

- **Not always unique:** several objects can share a prefix, so it doesn't always identify one object.[^s5]
- **Sometimes blank:** Apex `getKeyPrefix()` returns a value only for objects whose prefix is stable.[^s8]
- **The published list lags:** Salesforce's prefix decoder article isn't updated with every release.[^s7]

In Apex, `getSObjectType()` on the ID returns the object's token, so code doesn't need to compare prefix strings.[^s4]

## Gotchas

- **Spreadsheets and case-insensitive databases:** don't match on 15-character IDs there. Salesforce's own example is Microsoft Access, which treats `000000000000Abc` and `000000000000aBC` as equal.[^s1]
- **Report-to-export joins:** a report's 15-character IDs won't equal a Data Loader export's 18-character IDs until one side is converted.[^s2][^s3]
- **Hard-coded IDs:** a component rebuilt in each org gets a different ID each time, so a formula or flow that names one ID breaks after deployment.[^s9] Look the record up by developer name, or store the value in custom metadata.[^s9]

## When to use it (and when not)

Use the record ID when both sides already know the Salesforce record. Reference fields such as `OwnerId` hold another record's ID and, unlike `Id` itself, can be updated.[^s1] If an outside system has its own key, an external ID field avoids storing Salesforce IDs there. For people, show the record name or an auto number, because an ID doesn't describe what it points to.[^s9]

## Connections

The ID is one of the **standard fields** on every object and plays the primary-key role from the **relational database** model.[^s1] It **contrasts with** **auto number fields** and the **record name field**, which are labels for people, and with **external ID fields**, which hold another system's key. **Polymorphic relationships** rely on the key prefix: it shows which object is the parent of a Task or Event.[^s5] Developers read prefixes through **Apex schema describe methods**[^s8] and retrieve IDs with **SOQL**. **Data Loader** and the **data export service** both output the 18-character form.[^s3] Hard-coded IDs, often of **record types**, cause trouble when changes move between **sandbox types** and production, and **custom metadata types** are Salesforce's preferred fix.[^s9]

## Sources

[^s1]: Salesforce Developers, "Field Types (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/platform/object-reference/guide/field-types.html (accessed 2026-12-16)
[^s2]: Salesforce Help, "Convert a Salesforce 15-Character Record ID to an 18-Character ID". https://help.salesforce.com/HTViewSolution?id=000005288 (accessed 2026-12-16)
[^s3]: Salesforce Help, "Locate the Unique ID of a Record in Salesforce". https://help.salesforce.com/apex/HTViewSolution?id=000004383 (accessed 2026-12-16)
[^s4]: Salesforce Developers, "Id Class (Apex Reference Guide, Winter '27)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexcode/apex_methods_system_id.htm (accessed 2026-12-16)
[^s5]: Salesforce Developers, "DescribeSObjectResult (SOAP API Developer Guide)". https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-describesobjects-describesobjectresult.html (accessed 2026-12-16)
[^s6]: Salesforce Developers, "Primitive Data Types (Apex Developer Guide, Winter '27)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_primitives.htm (accessed 2026-12-16)
[^s7]: Salesforce Help, "Salesforce Entity Key Prefix Decoder". https://help.salesforce.com/apex/HTViewSolution?id=000005995 (accessed 2026-12-16)
[^s8]: Salesforce Developers, "DescribeSObjectResult Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_sobject_describe.htm (accessed 2026-12-16)
[^s9]: Salesforce Admins Blog, "Why You Should Avoid Hard Coding and Three Alternative Solutions". https://admin.salesforce.com/blog/2021/why-you-should-avoid-hard-coding-and-three-alternative-solutions (accessed 2026-12-16)
