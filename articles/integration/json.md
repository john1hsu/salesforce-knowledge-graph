---
id: kt:json
type: ExternalConcept
title: JSON (JavaScript Object Notation)
aliases: [JSON, JavaScript Object Notation, RFC 8259, ECMA-404, application/json]
domain: integration
summary: >-
  The lightweight, text-based data interchange format standardized by the IETF (RFC 8259) and Ecma (ECMA-404);
  it is the default payload format of Salesforce's REST API and is read and written in Apex through the JSON,
  JSONGenerator and JSONParser classes.
release: "Winter '27"
status: concept
broader: [kt:data-integration]
related: [kt:soap-api, kt:graphql-api, kt:apex-callouts, kt:integration-patterns]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:apex-json-serialization}
  - {predicate: consumedBy, object: kt:json-web-token}
sources:
  - id: s1
    title: "RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc8259.html
    type: standards-body
    accessed: 2026-12-10
  - id: s2
    title: "The JSON Data Interchange Syntax (ECMA-404, 3rd edition draft)"
    publisher: Ecma International TC39
    url: https://tc39.es/ecma404/
    type: standards-body
    accessed: 2026-12-10
  - id: s3
    title: "REST Resources and Requests (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-resources.html
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "REST API Architecture (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-architecture.html
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "JSON Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_Json.htm
    type: official-docs
    accessed: 2026-12-10
created: 2026-12-10
---

# JSON (JavaScript Object Notation)

JSON is a text-based, language-independent format for exchanging structured data. Its current IETF specification is RFC 8259 (December 2017, edited by Tim Bray), an Internet Standards Track document that replaces RFC 7159, which had itself obsoleted Douglas Crockford's original RFC 4627.[^s1] The same grammar is published by Ecma International as ECMA-404; the two documents state that their syntax is intended to be identical and will be kept aligned.[^s1][^s2] In the Salesforce ecosystem JSON is the everyday wire format: the REST API defaults to it, and Apex has built-in classes for producing and consuming it.[^s3][^s5]

## The data model

JSON represents four primitive types (strings, numbers, booleans and null) and two structured types: objects, which are unordered collections of name/value pairs, and arrays, which are ordered sequences of values.[^s1] ECMA-404 deliberately defines only this syntax. It does not say what a document means or how it maps onto a programming language's data structures, so producer and consumer must agree on semantics separately, which is the role of an API contract or schema.[^s2] The ECMA grammar permits only digit-based numbers, so values such as Infinity and NaN cannot be expressed.[^s2]

## Interoperability rules that matter in integrations

RFC 8259 adds rules that ECMA-404 leaves open, and most integration bugs trace back to one of them:[^s1][^s2]

- **Encoding.** JSON exchanged outside a closed ecosystem must be UTF-8, and senders must not add a byte order mark (parsers may tolerate one).[^s1]
- **Duplicate names.** Object member names should be unique; when they are not, behaviour is unpredictable, since parsers variously keep the last value, raise an error or keep all pairs.[^s1] ECMA-404's syntax does not require uniqueness at all.[^s2]
- **Numbers.** Implementations may cap range and precision. RFC 8259 points to IEEE 754 double precision as the common baseline, so only integers in [-(2^53)+1, (2^53)-1] are guaranteed to round-trip exactly; large IDs or amounts are safer sent as strings.[^s1]
- **Media type.** The registered type is `application/json` with the `.json` extension, and the registration defines no `charset` parameter.[^s1]

## JSON in Salesforce APIs

In the REST API, the `Accept` header selects the response format and the `Content-Type` header declares the request body format, each as `application/json` or `application/xml`; if `Accept` is missing or malformed, JSON is used by default.[^s3] JSON requests are supported in UTF-8, while XML accepts UTF-8 and UTF-16.[^s4] Up to API version 57.0 a client could also append `.json` or `.xml` to the resource URI, but from version 58.0 that suffix is no longer supported, so clients must use the header.[^s4] This is a common gotcha when upgrading older integration code to a newer API version.[^s4]

## JSON in Apex

The `System.JSON` class holds static methods for turning Apex objects into JSON and back. `serialize` and `serializePretty` produce a string (optionally suppressing null fields), `deserialize` maps a string onto a given Apex type, `deserializeUntyped` returns nested maps and lists of primitives, and `createGenerator` and `createParser` return streaming `JSONGenerator` and `JSONParser` instances.[^s5] Strictness differs by method: `deserializeStrict` throws when the JSON contains attributes absent from the target Apex class, whereas `deserialize` silently ignores extra attributes for Apex classes in any API version and for sObjects from API 35.0 onward.[^s5] The null-suppression option does not apply to sObjects retrieved with SOQL.[^s5]

## When to use it (and when not)

JSON is the natural choice for REST, callouts and event payloads because it is compact and maps directly onto Apex and JavaScript types.[^s3][^s5] XML remains necessary where the contract demands it, such as SOAP endpoints and WSDL-based services, and is still selectable in the REST API.[^s3] Because JSON carries no semantics of its own, a typed Apex class with `deserializeStrict` gives earlier failure on contract drift than untyped maps.[^s2][^s5]

## Connections

JSON sits under `kt:data-integration` as a foundational interchange format. It is consumed by `kt:rest-api`, whose default request and response format it is, and by `kt:apex-json-serialization`, the Apex-side implementation of the standard.[^s3][^s5] `kt:json-web-token` builds a signed token format on JSON objects, while `kt:soap-api` represents the XML alternative and `kt:graphql-api` returns JSON-shaped results. Payloads parsed in `kt:apex-callouts` and the message formats chosen in `kt:integration-patterns` are where the interoperability rules above become practical design decisions.[^s1][^s4]

## Sources
[^s1]: IETF / RFC Editor, "RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format". https://www.rfc-editor.org/rfc/rfc8259.html (accessed 2026-12-10)
[^s2]: Ecma International TC39, "The JSON Data Interchange Syntax (ECMA-404, 3rd edition draft)". https://tc39.es/ecma404/ (accessed 2026-12-10)
[^s3]: Salesforce Developers, "REST Resources and Requests". https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-resources.html (accessed 2026-12-10)
[^s4]: Salesforce Developers, "REST API Architecture". https://developer.salesforce.com/docs/platform/api-rest/guide/intro-rest-architecture.html (accessed 2026-12-10)
[^s5]: Salesforce Developers, "JSON Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_Json.htm (accessed 2026-12-10)
