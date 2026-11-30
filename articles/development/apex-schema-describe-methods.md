---
id: kt:apex-schema-describe-methods
type: Feature
title: Apex Schema Describe Methods
aliases: [Apex describe, Schema describe, Schema.getGlobalDescribe, Schema.describeSObjects, DescribeSObjectResult, DescribeFieldResult, Apex describe information]
domain: development
summary: >-
  The Apex Schema namespace methods and result classes (getGlobalDescribe, describeSObjects, DescribeSObjectResult,
  DescribeFieldResult) that let code inspect an org's objects, fields, record types, picklists and the running user's
  object and field access at runtime instead of hard-coding metadata.
release: "Winter '27"
status: current
broader: [kt:apex, kt:dynamic-apex]
related: [kt:dynamic-soql, kt:field-sets, kt:record-types, kt:picklist-fields, kt:person-accounts, kt:apex-user-mode]
relations:
  - {predicate: enables, object: kt:dynamic-soql}
  - {predicate: dependsOn, object: kt:field-level-security}
  - {predicate: contrastsWith, object: kt:security-stripinaccessible}
sources:
  - id: s1
    title: "Apex Reference Guide: Schema Class"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_methods_system_schema.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "Apex Developer Guide: Understanding Apex Describe Information"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/pages/apex_dynamic_describe_objects_understanding.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Apex Reference Guide: DescribeSObjectResult Class"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_sobject_describe.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Apex Reference Guide: DescribeFieldResult Class"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_fields_describe.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s5
    title: "Apex Developer Guide: Using Field Tokens"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_dynamic_field_tokens.htm
    type: official-docs
    accessed: 2026-11-30
  - id: s6
    title: "Apex Developer Guide: Dynamic Apex"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_dynamic.htm
    type: official-docs
    accessed: 2026-11-30
created: 2026-11-30
---

# Apex Schema Describe Methods

Describe methods are the part of Dynamic Apex that returns metadata about the objects and fields in an org, rather than about individual records.[^s6] They let code discover at runtime which sObjects exist, what fields and picklist values they carry, which record types are defined and what the running user may do with them, which is why they underpin code that must adapt to each org, such as AppExchange packages and generic utilities.[^s6] The entry point is the static `Schema` class, whose results are expressed through classes such as `DescribeSObjectResult` and `DescribeFieldResult`.[^s1][^s3][^s4]

## How it works

Apex separates **tokens** from **describe results**. A token (`Schema.SObjectType` or `Schema.SObjectField`) is a lightweight, serializable reference checked at compile time; a describe result is a richer object that is not serializable and is validated at runtime.[^s2] You get an object token with `Account.sObjectType` and its describe with `getDescribe()`, or directly with `Schema.SObjectType.Account`; field tokens come from static members such as `Account.Description`, and field describes from `getDescribe()` on the token or `Schema.SObjectType.Account.fields.Name`.[^s2][^s5]

The `Schema` class itself offers a few static entry points:[^s1]

- `getGlobalDescribe()` returns a map from object name to `SObjectType` token for the standard and custom objects in the org.[^s1]
- `describeSObjects(List<String>)` describes several objects in one call; an overload takes an `SObjectDescribeOptions` value, and the default is deferred loading.[^s1]
- `describeTabs()` returns tab sets (apps) with their tabs, excluding All Tabs; data-category methods cover `KnowledgeArticleVersion` and `Question`.[^s1][^s6]

`DescribeSObjectResult` exposes object-level facts: `fields.getMap()`, field sets, child relationships, record type info maps (by developer name, ID or name), the three-character key prefix, labels and permission checks such as `isAccessible()`, `isCreateable()`, `isUpdateable()`, `isDeletable()` and `isQueryable()`.[^s3] `SObjectDescribeOptions.FULL` loads everything, including child relationships, up front, while `DEFERRED` loads child relationships lazily on first use.[^s3] `DescribeFieldResult` covers a single field: its `DisplayType`, length, nillability, default value, reference targets, controlling field, formula flag and the active picklist values from `getPicklistValues()`, along with `isAccessible()`, `isCreateable()` and `isUpdateable()`.[^s4]

## Limits and gotchas

- `fields.getMap()` returns tokens, not describe results, because describing every field would use too many resources; describe only the fields you need.[^s5]
- Map keys from `getMap()` are case-insensitive and carry namespace prefixes, including the running code's own namespace since API 34.0.[^s5]
- Describe results for the same object or field are not guaranteed to be equal; compare `getSObjectType()` or `getSObjectField()` tokens with `==`.[^s3][^s4]
- `getPicklistValues()` returns only active values and throws a runtime error if the field is not a picklist.[^s4]
- From API 54.0, `isAccessible()` on custom settings and custom metadata types returns false when the user lacks permission.[^s3]
- From API 51.0, `getReferenceTo()` also lists parent objects the context user cannot access, so check access separately.[^s4]
- Record type info lists include record types the current user cannot use, so filter on availability before offering choices.[^s3]
- Field tokens don't exist for person account fields, so reference those fields by string name instead.[^s5]

## When to use it (and when not)

Use describes when the schema is not known at compile time: building a field list for dynamic SOQL, rendering a generic form from field metadata, mapping record type developer names to IDs instead of hard-coding IDs, or reading picklist values in Apex.[^s3][^s4][^s6] Prefer tokens and targeted calls over describing everything: get the one object's describe, then only the fields required, as the developer guide's recommended sequence does.[^s2] Keep in mind that the permission methods only report access as booleans; they do not enforce it, so code that relies on them must branch on every result itself.[^s3][^s4] For enforcing CRUD and field-level security on the records themselves, look at **Apex user mode** and **Security.stripInaccessible** instead, and keep describes for UI decisions and metadata discovery.

## Connections

Describes are a core capability of **Dynamic Apex**, alongside dynamic SOQL, SOSL and DML, and are part of the **Apex** language's `Schema` namespace.[^s6] They `enable` **dynamic SOQL**, which typically assembles its field lists from `getMap()` keys.[^s5][^s6] Their permission methods `dependOn` **field-level security** and object permissions, and they `contrastWith` **Security.stripInaccessible**, which applies those rules to records instead of reporting them.[^s3][^s4] Describe results also expose **field sets**, **record types** and **picklist fields**, and **person accounts** are a documented exception to field tokens.[^s3][^s5] Since API 54.0 they respect access to **custom metadata types** and custom settings.[^s3]

## Sources
[^s1]: Salesforce Developers, "Apex Reference Guide: Schema Class" (Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_methods_system_schema.htm (accessed 2026-11-30)
[^s2]: Salesforce Developers, "Apex Developer Guide: Understanding Apex Describe Information" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/pages/apex_dynamic_describe_objects_understanding.htm (accessed 2026-11-30)
[^s3]: Salesforce Developers, "Apex Reference Guide: DescribeSObjectResult Class". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_sobject_describe.htm (accessed 2026-11-30)
[^s4]: Salesforce Developers, "Apex Reference Guide: DescribeFieldResult Class". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_fields_describe.htm (accessed 2026-11-30)
[^s5]: Salesforce Developers, "Apex Developer Guide: Using Field Tokens". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_dynamic_field_tokens.htm (accessed 2026-11-30)
[^s6]: Salesforce Developers, "Apex Developer Guide: Dynamic Apex" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_dynamic.htm (accessed 2026-11-30)
