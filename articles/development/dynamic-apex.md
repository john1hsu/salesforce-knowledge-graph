---
id: kt:dynamic-apex
type: Feature
title: Dynamic Apex
aliases: [Apex dynamic programming, dynamic DML, dynamic SOSL, Search.query, sObject tokens]
domain: development
summary: >-
  The family of Apex capabilities that let code discover and work with objects, fields and apps chosen at run time
  instead of compile time: describe information and sObject/field tokens, dynamic SOQL, dynamic SOSL and dynamic DML.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:sosl, kt:apex-dml, kt:apex-user-mode, kt:external-id-fields, kt:soql-injection, kt:second-generation-managed-packages]
relations:
  - {predicate: hasPart, object: kt:apex-schema-describe-methods}
  - {predicate: hasPart, object: kt:dynamic-soql}
  - {predicate: contrastsWith, object: kt:static-soql}
sources:
  - id: s1
    title: "Apex Developer Guide: Dynamic Apex"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_dynamic.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "Apex Developer Guide: Understanding Apex Describe Information"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/pages/apex_dynamic_describe_objects_understanding.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Apex Developer Guide: Dynamic DML"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_dynamic_dml.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "Apex Developer Guide: Dynamic SOSL"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/pages/apex_dynamic_sosl.htm
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# Dynamic Apex

**Dynamic Apex** is Salesforce's umbrella term for the Apex features that let code work with metadata and data it
does not know about when it is compiled. The Apex Developer Guide groups three capabilities under it: reading describe
information about sObjects and fields, reading describe information about apps and tabs, and building SOQL queries,
SOSL searches and DML operations at run time.[^s1] Used together, these let an application adapt to the org it is
installed in and to the running user's permissions, which the guide singles out as valuable for apps distributed
through AppExchange.[^s1]

## How it works

**Tokens and describe results.** Dynamic code usually starts from a token. A token is a lightweight, serializable
reference to an sObject or field that the compiler validates; a describe result (`Schema.DescribeSObjectResult` or
`Schema.DescribeFieldResult`) holds the full set of properties, is not serializable, and is validated at run
time.[^s2] An sObject token can be read from the type (`Account.sObjectType`) or from an instance, list or map with
`getSObjectType()`; field describes come from forms such as `Schema.sObjectType.Account.fields.Name`, and the two
directions connect through `getDescribe()`, `getSObjectType()` and `getSObjectField()`.[^s2] Describe information
covers objects and fields (labels, whether create or undelete is supported, child relationships, field types, default
values), not individual records.[^s1]

**Dynamic SOQL and SOSL.** A dynamic query is a string assembled at run time and run through `Database` methods
(covered in its own node). Dynamic SOSL works the same way: `Search.query()` takes a search string and returns a list of
lists of sObjects, one list per object type, in the order the `RETURNING` clause names them.[^s4] It can be used
anywhere an inline SOSL search can, including assignments and for loops, and it is subject to the same governor limits
as static SOSL.[^s4] For searches that use `WITH SNIPPET`, `Search.find()` returns a `Search.SearchResults` object whose
entries expose both the record and its highlighted snippet.[^s4]

**Dynamic DML.** Calling `newSObject()` on a token creates a record of that type, for example after looking the type up
by name in `Schema.getGlobalDescribe()`; the result must be cast to a concrete type before use as that type, and
passing an ID to `newSObject()` yields a reference to an existing record that can then be updated.[^s3] Fields are read
and written generically with `get()` and `put()`, keyed by API name or field token, and values travel as the generic
`Object` type.[^s3] Related records are reached with `getSObject()`, `getSObjects()` and `putSObject()`, so a dynamic
query with a child subquery can be walked without naming the relationship at compile time.[^s3]

## Limits and gotchas

- Dynamic SOSL is subject to the same governor limits as static SOSL, so moving a search to run time buys no extra headroom.[^s4]
- Values assigned through `put()` are checked at run time: from API version 15.0, a String too long for the field raises a runtime error.[^s3]
- When populating a lookup, set the parent ID on the foreign-key field itself; an ID set on a nested parent sObject is ignored by DML.[^s3]
- A few standard objects, such as RecordType, have a real field named `sObjectType`, so use `getSObjectType()` to get their token.[^s2]
- Strings built from user input are open to injection; for SOSL the guide's remedy is `escapeSingleQuotes()`.[^s4]

## When to use it (and when not)

Prefer compile-time references (inline queries, typed sObjects) whenever the objects and fields are known: the
compiler catches mistakes, and tokens are cheaper than describe calls when only the type is needed.[^s2] Reach for
Dynamic Apex when the code must adapt to the org's schema or the user's permissions, as AppExchange apps must, or when
the object to create, query or search is only known by name at run time.[^s1][^s3][^s4]

## Connections

Dynamic Apex sits **broader** under **Apex**.[^s1] It **has parts** **Apex Schema Describe Methods**, which supply the
describe information, and **Dynamic SOQL**, the run-time query form, and it **contrasts with** **Static SOQL**, the
inline, compile-time-checked style.[^s1][^s2] It is **related** to **SOSL**, whose dynamic form is `Search.query()`, and
to **Apex DML**, whose dynamic form builds records from tokens.[^s4][^s3] The guide's examples run dynamic queries and
DML in **Apex user mode**, and its foreign-key rules tie it to **external ID fields**.[^s3] Because it builds strings at
run time it is **related** to **SOQL injection** and its SOSL counterpart, and its adaptability is what
makes it valuable to package developers such as those building **second-generation managed packages**.[^s4][^s1]

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide: Dynamic Apex" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_dynamic.htm (accessed 2026-12-12)
[^s2]: Salesforce Developers, "Apex Developer Guide: Understanding Apex Describe Information" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/pages/apex_dynamic_describe_objects_understanding.htm (accessed 2026-12-12)
[^s3]: Salesforce Developers, "Apex Developer Guide: Dynamic DML" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_dynamic_dml.htm (accessed 2026-12-12)
[^s4]: Salesforce Developers, "Apex Developer Guide: Dynamic SOSL" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/pages/apex_dynamic_sosl.htm (accessed 2026-12-12)
