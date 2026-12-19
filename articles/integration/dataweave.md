---
id: kt:dataweave
type: Language
title: DataWeave
aliases: [DataWeave language, MuleSoft DataWeave, DataWeave 2.0, DW script, Mule expression language]
domain: integration
summary: >-
  MuleSoft's functional programming language for reading, transforming and writing data between formats such as
  JSON, XML and CSV; it is the expression language of the Mule runtime and also runs inside Salesforce through
  DataWeave in Apex.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:anypoint-studio, kt:anypoint-code-builder, kt:api-led-connectivity, kt:data-integration]
relations:
  - {predicate: consumedBy, object: kt:mule-runtime-engine}
  - {predicate: consumedBy, object: kt:dataweave-in-apex}
  - {predicate: alternativeTo, object: kt:apex-json-serialization}
sources:
  - id: s1
    title: "DataWeave Overview (DataWeave 2.13)"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/dataweave/latest/
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "DataWeave Language Guide"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/dataweave/latest/dataweave-language-guide
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "DataWeave Selectors"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/dataweave/latest/dataweave-selectors
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "DataWeave API Reference (dw::Core and modules)"
    publisher: MuleSoft (Salesforce)
    url: https://dataweave.mulesoft.com/learn/docs.html
    type: official-docs
    accessed: 2026-12-19
  - id: s5
    title: "DataWeave in Apex (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/DataWeaveInApex.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s6
    title: "Getting started with DataWeave: Part I"
    publisher: MuleSoft Developers
    url: https://developer.mulesoft.com/tutorials-and-howtos/dataweave/getting-started-with-dataweave-part-1/
    type: official-learning
    accessed: 2026-12-19
created: 2026-12-19
---

# DataWeave

DataWeave is a programming language from MuleSoft built for data transformation: a script reads and parses data in one format, reshapes it, and writes it out in another, for example turning CSV into JSON or XML into a flat file.[^s1] It is also the expression language of the Mule runtime, so the same syntax configures components and connectors throughout a Mule application, most visibly in the Transform Message component.[^s1][^s6] The current line is DataWeave 2.13, which ships with Mule 4.13.[^s1]

## How it works

A script has two parts separated by a line of three dashes (`---`). The **header** holds directives that apply to the whole script, such as the `%dw 2.0` version line, the `output` MIME type (for instance `application/json`), `import` statements, and declarations of variables (`var`) and functions (`fun`). The **body** is a single expression whose value becomes the output.[^s2][^s6] Variables declared in the header are global to the body, while a `do` block opens a nested scope with its own header and body.[^s6]

MuleSoft describes DataWeave as a functional language. It supports pure, first-class and higher-order functions, lambdas and function composition; variables are immutable once defined; and evaluation is lazy (call-by-need).[^s2] There are no `for` or `while` loops: iteration is done with functions such as `map`, `filter` and `reduce`.[^s2] Every script automatically imports the `dw::Core` module, which supplies everyday functions like `map`, `pluck`, `reduce`, `upper`, `now` and `uuid`; other modules such as `dw::core::Strings`, `dw::core::Arrays`, `dw::core::Dates` and `dw::Crypto` must be imported explicitly.[^s2][^s4]

Navigation through input data uses **selectors**. The guide lists, among others:[^s3]

- `.keyName` (single value), `.*keyName` (all matching values) and `..keyName` (descendants at any depth).[^s3]
- `[index]` and `[n to m]` for array positions and ranges; a negative index counts from the end, and an out-of-range index returns null.[^s3]
- `.@` for XML attributes, `.#` for namespaces, `keyName?` to test presence, `keyName!` to assert it, and `[?(condition)]` to filter.[^s3]

Inside a Mule flow, scripts reach event data through names such as `payload`, `attributes` and `vars`; the tutorial example reads `payload.message` from a posted JSON body and logs it.[^s6]

## Versions

DataWeave versions track Mule runtime versions one for one in Mule 4: Mule 4.1 runs DataWeave 2.1, Mule 4.4 runs 2.4, and so on up to Mule 4.13 with 2.13.[^s1] Mule 3 used the 1.x line: 1.0 on Mule 3.7, 1.1 on 3.8 and 1.2 on 3.9.[^s1] Each documentation set is published per DataWeave version, and the reference guide still links to the separate DataWeave 1.0 operator pages for Mule 3 code.[^s1][^s4]

## Gotchas and when to use it

- **Think in expressions, not statements.** Developers coming from Apex or Java often look for loops and mutable counters; DataWeave expects `map`/`reduce` pipelines instead.[^s2]
- **Infix calls.** A function can be called infix (`a fn b`) only when it takes exactly two parameters.[^s2]
- **Match docs to the runtime.** Because each Mule 4 minor version bundles its own DataWeave version, read the documentation for the runtime the app is deployed on.[^s1]

Use DataWeave whenever data moves through Mule between systems with different shapes, which is the core of most MuleSoft integrations.[^s1] Inside a Salesforce org, the same language is available without a Mule runtime: DataWeave in Apex runs scripts deployed as metadata on Salesforce application servers, under the same heap and CPU limits as Apex.[^s5] Salesforce suggests it for jobs that are awkward in plain Apex, such as custom date formats during serialization, JSON whose keys clash with Apex reserved words, stripping `__c` suffixes or namespaces, and parsing RFC 4180 CSV.[^s5]

## Connections

DataWeave belongs to the **MuleSoft Anypoint Platform** and is **consumed by the Mule runtime engine**, which evaluates it in every flow.[^s1] Developers write it in **Anypoint Studio** or **Anypoint Code Builder**, and it does the mapping work in **API-led connectivity** layers and other **data integration** designs.[^s1][^s6] On the Salesforce side, **DataWeave in Apex** consumes the language for in-org transformations, making it an **alternative to Apex JSON serialization** when the payload shape doesn't map cleanly to Apex classes.[^s5]

## Sources

[^s1]: MuleSoft, "DataWeave Overview" (DataWeave 2.13). https://docs.mulesoft.com/dataweave/latest/ (accessed 2026-12-19)
[^s2]: MuleSoft, "DataWeave Language Guide". https://docs.mulesoft.com/dataweave/latest/dataweave-language-guide (accessed 2026-12-19)
[^s3]: MuleSoft, "DataWeave Selectors". https://docs.mulesoft.com/dataweave/latest/dataweave-selectors (accessed 2026-12-19)
[^s4]: MuleSoft, "DataWeave API Reference". https://dataweave.mulesoft.com/learn/docs.html (accessed 2026-12-19)
[^s5]: Salesforce Developers, "DataWeave in Apex" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/DataWeaveInApex.htm (accessed 2026-12-19)
[^s6]: MuleSoft Developers, "Getting started with DataWeave: Part I". https://developer.mulesoft.com/tutorials-and-howtos/dataweave/getting-started-with-dataweave-part-1/ (accessed 2026-12-19)
