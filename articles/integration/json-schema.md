---
id: kt:json-schema
type: ExternalConcept
title: JSON Schema
aliases: [JSON Schema 2020-12, JSON Schema specification, application/schema+json, schema.json validation keywords]
domain: integration
summary: >-
  The vocabulary-based specification (current version 2020-12, split into Core and Validation) for describing the
  structure and constraints of JSON data; on Salesforce it underpins the schema.json of custom Lightning types used
  by Agentforce, Prompt Builder and Experience Builder, and the schema objects in OpenAPI documents that External
  Services imports.
release: "Winter '27"
status: concept
broader: [kt:data-integration]
related: [kt:openapi-specification, kt:apex-json-serialization, kt:lightning-web-components]
relations:
  - {predicate: dependsOn, object: kt:json}
  - {predicate: consumedBy, object: kt:agentforce-custom-lightning-types}
  - {predicate: consumedBy, object: kt:prompt-builder}
  - {predicate: consumedBy, object: kt:external-services}
  - {predicate: consumedBy, object: kt:experience-builder}
sources:
  - id: s1
    title: "JSON Schema Specification"
    publisher: JSON Schema
    url: https://json-schema.org/specification
    type: standards-body
    accessed: 2026-12-31
  - id: s2
    title: "JSON Schema: A Media Type for Describing JSON Documents (draft 2020-12, Core)"
    publisher: JSON Schema (IETF Internet-Draft draft-bhutton-json-schema-01)
    url: https://json-schema.org/draft/2020-12/json-schema-core
    type: standards-body
    accessed: 2026-12-31
  - id: s3
    title: "JSON Schema Validation: A Vocabulary for Structural Validation of JSON (draft 2020-12)"
    publisher: JSON Schema (IETF Internet-Draft draft-bhutton-json-schema-validation-01)
    url: https://json-schema.org/draft/2020-12/json-schema-validation
    type: standards-body
    accessed: 2026-12-31
  - id: s4
    title: "Core Concepts of Custom Lightning Types (Lightning Types Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-core.html
    type: official-docs
    accessed: 2026-12-31
  - id: s5
    title: "Object-Based Custom Lightning Types (Lightning Types Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-object.html
    type: official-docs
    accessed: 2026-12-31
  - id: s6
    title: "External Services OpenAPI 3.0 Schema"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.external_services_examples_openapi_3_0.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-31
created: 2026-12-31
---

# JSON Schema

JSON Schema is a declarative language for saying what a JSON document must look like: which properties it has, what type each value is, which values are required, and what ranges or patterns they must fit. The Core document defines it as a JSON media type for describing the structure of JSON data, and proposes the media type `application/schema+json`.[^s2] The current version is 2020-12, which replaced 2019-09, and the specification is split into two parts, Core and Validation.[^s1] Both parts are published as IETF Internet-Drafts with informational intended status (`draft-bhutton-json-schema-01` and `draft-bhutton-json-schema-validation-01`, June 2022), not as RFCs.[^s2][^s3] For a Salesforce architect it matters because the platform uses it to type the data that flows between agents, prompts, components and external APIs.[^s4][^s6]

## How it works

A schema is itself JSON, and it must be either an object or a boolean. The boolean `true` accepts every instance, like the empty schema `{}`, and `false` rejects every instance.[^s2] Keywords are grouped into **vocabularies**, each a list of keywords with defined syntax and meaning, and the `$schema` keyword, allowed only in a schema resource's root, names the meta-schema the schema follows.[^s2] Core also defines how schemas are identified and reused: `$id` gives a schema resource its canonical URI, `$ref` applies another schema by reference, and `$defs` holds reusable subschemas inline.[^s2]

The Validation vocabulary supplies the assertions most schemas use:[^s3]

- Any type: `type`, `enum` and `const`, where `const` behaves like an `enum` with a single value.[^s3]
- Numbers: `multipleOf` (which must be greater than 0), `minimum`, `maximum`, `exclusiveMinimum` and `exclusiveMaximum`.[^s3]
- Strings: `minLength`, `maxLength` and `pattern`; regular expressions are not implicitly anchored, so add `^` and `$` yourself.[^s3]
- Arrays: `minItems`, `maxItems`, `uniqueItems`, `minContains` and `maxContains`.[^s3]
- Objects: `required`, `minProperties`, `maxProperties` and `dependentRequired`.[^s3]

A common gotcha is `format` (for example `date-time` or `email`). By default it is only collected as an annotation, and validators must keep format assertions switched off unless the optional Format-Assertion vocabulary is turned on, so a schema that relies on `format` alone may accept malformed values.[^s3]

## How Salesforce applies it

**Custom Lightning types.** Every `LightningTypeBundle` has a required `schema.json` that sets the data structure, validation rules and constraints using the JSON Schema specification; optional `editor.json` and `renderer.json` files add the input and output UI.[^s4] Salesforce extends the standard with its own keywords, chiefly `lightning:type`, whose value is a fully qualified name such as `lightning__objectType` or an Apex class reference like `@apexClassType/c__AvailableFlight`.[^s4][^s5] Titles and descriptions can be custom label expressions, using the `c` namespace prefix for org metadata.[^s4]

**Object-based types.** Instead of pointing at Apex, a schema can declare a top-level `lightning:type` of `lightning__objectType` with a `properties` block, where each field has a `title` and a standard type such as `lightning__textType`, `lightning__dateType` or `lightning__numberType`, plus an optional `required` array.[^s5] These types work in Prompt Builder and Experience Builder, and saving one generates a matching Apex class automatically.[^s5] Salesforce documents a small keyword set for this file (`title`, `description`, `lightning:type`, `properties`, `required`), so don't assume every JSON Schema keyword is honoured.[^s5]

**Changing a schema safely.** Edits to a deployed type follow compatibility rules: `maximum` and `maxLength` may only be raised, `minimum` and `minLength` may only be lowered, and `lightning:allowedUrlSchemes` may only gain schemes, so existing data stays valid.[^s5] Treat a schema like an API contract and version it with the same care.

**OpenAPI in External Services.** External Services imports OpenAPI 3.0 documents whose request and response bodies are schema objects built from JSON Schema keywords such as `type`, `properties`, `required`, `enum`, `format`, `$ref`, `allOf`, `oneOf`, `anyOf` and `additionalProperties`; reusable types go under `components/schemas`.[^s6] An object with `additionalProperties` that references a schema becomes a `Map<String, …>` in Apex, and generated object and property type names must stay under 255 characters to be used in Apex or Flow Builder.[^s6]

## Connections

JSON Schema **depends on** `kt:json`, since a schema is a JSON document that constrains other JSON documents.[^s2] It sits **broader** under `kt:data-integration` as a contract format. It is **consumed by** `kt:agentforce-custom-lightning-types`, whose `schema.json` uses it,[^s4] and by `kt:prompt-builder` and `kt:experience-builder`, which support object-based types.[^s5] It is **consumed by** `kt:external-services` through the schema objects of imported OpenAPI documents, which links it to the **related** `kt:openapi-specification`.[^s6] It is **related** to `kt:apex-json-serialization`, because generated Apex classes and wrapper classes carry the same shapes at runtime,[^s5] and to `kt:lightning-web-components`, which act as the editors and renderers for typed data.[^s4]

## Sources

[^s1]: JSON Schema, "Specification". https://json-schema.org/specification (accessed 2026-12-31)
[^s2]: A. Wright, H. Andrews, B. Hutton, G. Dennis, "JSON Schema: A Media Type for Describing JSON Documents" (draft 2020-12, draft-bhutton-json-schema-01). https://json-schema.org/draft/2020-12/json-schema-core (accessed 2026-12-31)
[^s3]: A. Wright, H. Andrews, B. Hutton, "JSON Schema Validation: A Vocabulary for Structural Validation of JSON" (draft 2020-12, draft-bhutton-json-schema-validation-01). https://json-schema.org/draft/2020-12/json-schema-validation (accessed 2026-12-31)
[^s4]: Salesforce Developers, "Core Concepts of Custom Lightning Types". https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-core.html (accessed 2026-12-31)
[^s5]: Salesforce Developers, "Object-Based Custom Lightning Types". https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-object.html (accessed 2026-12-31)
[^s6]: Salesforce Help, "External Services OpenAPI 3.0 Schema". https://help.salesforce.com/s/articleView?id=sf.external_services_examples_openapi_3_0.htm&language=en_US&type=5 (accessed 2026-12-31)
