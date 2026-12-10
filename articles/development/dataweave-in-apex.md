---
id: kt:dataweave-in-apex
type: Feature
title: DataWeave in Apex
aliases: [DataWeave Apex integration, DataWeave namespace, DataWeave.Script, DataWeaveResource, DataWeaveScriptResource]
domain: development
summary: >-
  A native Apex capability that runs MuleSoft DataWeave transformation scripts, deployed as DataWeaveResource metadata,
  on Salesforce application servers to convert data between CSV, JSON, XML and Apex objects, invoked through the
  DataWeave namespace classes Script and Result.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:mule-runtime-engine, kt:apex-logging-and-debug-logs, kt:metadata-api, kt:apex-callouts]
relations:
  - {predicate: dependsOn, object: kt:dataweave}
  - {predicate: alternativeTo, object: kt:apex-json-serialization}
  - {predicate: governedBy, object: kt:apex-heap-size-limit}
  - {predicate: governedBy, object: kt:apex-cpu-time-limit}
sources:
  - id: s1
    title: "DataWeave in Apex (Apex Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/DataWeaveInApex.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "Implementing DataWeave in Apex (Apex Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/DataWeaveInApex_impl.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "Limitations of DataWeave in Apex (Apex Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/DataWeaveInApex_limitations.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "DataWeave Namespace (Apex Reference Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_namespace_dataweave.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "Examples of DataWeave in Apex (Apex Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/DataWeaveInApex_UseCase.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s6
    title: "5 Ways to Use MuleSoft's Magical Transformation Language: DataWeave"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/12/5-ways-to-use-mulesofts-magical-transformation-language-dataweave
    type: official-blog
    accessed: 2026-12-10
created: 2026-12-10
---

# DataWeave in Apex

DataWeave in Apex brings MuleSoft's DataWeave transformation language into the Salesforce core platform. A developer writes a DataWeave script that reads data in one format, reshapes it, and writes it out in another; the script is stored as metadata and called from Apex.[^s1] The scripts execute on Salesforce application servers rather than on a Mule runtime, and they are subject to the same heap and CPU limits as ordinary Apex code. Salesforce states that no special license is needed to use the feature.[^s1] The supported formats are CSV, JSON, XML and Apex objects.[^s1]

The capability was first offered as a beta, which a December 2023 Salesforce Developers Blog post described as available from Summer '23, pitching it as a way to use DataWeave without building a Mule application.[^s6] In the Winter '27 Apex Developer Guide it is documented as a standard part of Apex, with no beta label.[^s1]

## How it works

Each script is a `.dwl` file deployed with an accompanying `-meta.xml` file as `DataWeaveResource` metadata, which carries an API version and an `isGlobal` flag.[^s2] Deployed scripts can be listed in Setup under **DataWeave Resources**, showing their name, namespace prefix and API version.[^s1]

From Apex, the `DataWeave` namespace provides two classes. `DataWeave.Script` loads a script with `createScript()` and runs it with `execute()`, which returns a `DataWeave.Result`; the `Result` class exposes the transformed output.[^s4][^s2] For each deployed script the platform also generates a strongly typed inner class, `DataWeaveScriptResource.<ScriptName>`, that extends `DataWeave.Script` and can be instantiated directly instead of calling `createScript()`. A script referenced that way can't be deleted while the reference exists, and setting `isGlobal` to true makes the generated class global so it can be used outside its namespace.[^s2]

A typical flow is shown in Salesforce's CSV example: a script reads input declared as `application/csv`, maps each row to a Contact, and declares `application/apex` output; Apex passes the CSV text in a map keyed by the script's input name and casts `getValue()` on the result to a list of Contacts.[^s5] The blog's examples add a REST pattern in which a callout's JSON response is transformed by a script and the output read back with `getValueAsString()`.[^s6]

Runtime failures in a script surface as the catchable `System.DataWeaveScriptException`. Scripts can call `log()` to emit `DATAWEAVE_USER_DEBUG` events, which appear in the Apex debug log under the Apex Code category at DEBUG level.[^s2] The DataWeave language version follows the resource's API version: 61.0 and earlier use DataWeave 2.5, 62.0 uses 2.8, and 63.0 and later use 2.9.[^s2]

## Limits and gotchas

Verified against the Winter '27 Apex Developer Guide:[^s3]

- An org can hold at most 50 DataWeave scripts, and one script body is capped at 100,000 characters.[^s3]
- Apex classes must be at API version 53.0 or later to call the DataWeave integration methods.[^s3]
- The Java bridge, `readURL` and `envVar` are disabled, and these are rejected when the script is created.[^s3]
- External libraries, custom DataWeave modules and importing other scripts aren't supported; built-in modules are.[^s3]
- Flat File, Excel and Avro content types aren't supported, and XML entity expansion is permanently blocked.[^s3]
- Blob input needs an explicit encoding, such as UTF-8, before it can be treated as a string.[^s3]

Because execution counts against Apex heap and CPU, large transformations still need bulk-aware design.[^s1]

## When to use it (and when not)

The documented sweet spots are cases where hand-written Apex parsing is awkward: serializing Apex objects with custom date formats, handling JSON keys that collide with Apex reserved words, stripping or adding XML namespaces or `__c` suffixes, and parsing CSV that follows RFC 4180.[^s1] For simple round-trips between JSON and matching Apex types, the built-in JSON class remains the lighter choice, and the 50-script org cap argues for keeping DataWeave for transformations that are genuinely complex.[^s3]

## Connections

DataWeave in Apex is a capability of **Apex** (broader) and depends on the **DataWeave** language that MuleSoft also runs inside the **Mule runtime engine**.[^s1][^s6] It is an alternative to **Apex JSON serialization** for format conversion, and it is governed by the **Apex heap size limit** and **Apex CPU time limit** because it shares those budgets.[^s1] Its scripts are deployed as metadata through the **Metadata API** and Salesforce CLI, its `log()` output lands in **Apex debug logs**, and it is commonly paired with **Apex callouts** to reshape external responses.[^s2][^s5][^s6]

## Sources
[^s1]: Salesforce, "DataWeave in Apex", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/DataWeaveInApex.htm (accessed 2026-12-10)
[^s2]: Salesforce, "Implementing DataWeave in Apex", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/DataWeaveInApex_impl.htm (accessed 2026-12-10)
[^s3]: Salesforce, "Limitations of DataWeave in Apex", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/DataWeaveInApex_limitations.htm (accessed 2026-12-10)
[^s4]: Salesforce, "DataWeave Namespace", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_namespace_dataweave.htm (accessed 2026-12-10)
[^s5]: Salesforce, "Examples of DataWeave in Apex", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/DataWeaveInApex_UseCase.htm (accessed 2026-12-10)
[^s6]: Alex Martinez, "5 Ways to Use MuleSoft's Magical Transformation Language: DataWeave", Salesforce Developers Blog, 2023-12-06. https://developer.salesforce.com/blogs/2023/12/5-ways-to-use-mulesofts-magical-transformation-language-dataweave (accessed 2026-12-10)
