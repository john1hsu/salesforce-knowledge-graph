---
id: kt:apex-enums
type: Concept
title: Apex Enums
aliases: [Apex enum, enum keyword in Apex, Apex enumeration, System enums in Apex]
domain: development
summary: >-
  Apex abstract data types whose values are drawn from a fixed, developer-specified set of identifiers; declaring an
  enum creates a new type, and every enum shares the built-in values, valueOf, name and ordinal methods.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-interfaces, kt:apex-schema-describe-methods, kt:apex-logging-and-debug-logs, kt:apex-json-serialization]
relations:
  - {predicate: consumedBy, object: kt:apex-soap-web-services}
  - {predicate: dependsOn, object: kt:second-generation-managed-packages}
sources:
  - id: s1
    title: "Apex Developer Guide: Enums (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/langCon_apex_enums.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Apex Reference Guide: Enum Methods"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_methods_system_enum.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Apex Developer Guide: Switch Statements (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/langCon_apex_switch.htm
    type: official-docs
    accessed: 2026-12-03
created: 2026-12-03
---

# Apex Enums

An Apex enum is an abstract data type in which every value is exactly one identifier from a finite list the developer defines. Salesforce positions enums for sets that have no numeric ordering, such as the suits in a deck of cards or the seasons of the year. Internally each value maps to an integer, but that mapping is hidden, so enum values cannot take part in arithmetic.[^s1]

## How it works

An enum is declared with the `enum` keyword and a comma-separated list of identifiers, for example `public enum Season {WINTER, SPRING, SUMMER, FALL}`. The declaration also creates a new data type named `Season`, which can be used wherever any other type name can: as a variable type, a method parameter or a return type. A variable of that type may only hold one of the enum's own values. A top-level enum class is declared the same way, without the `class` keyword.[^s1]

Unlike Java, Apex gives the enum type no constructor syntax, and developers cannot attach their own methods to enum values. Behaviour is therefore limited to a small set of methods that the platform supplies for every enum, whether user-defined or built in.[^s2]

- `values()` is called on the type and returns all of its values as a list of that enum type.[^s2]
- `valueOf(String)` converts a string to the matching constant and throws an exception when nothing matches.[^s2]
- `name()` is called on a value and returns its identifier as a String.[^s2]
- `ordinal()` returns the value's position in the declaration as an Integer, counting from zero.[^s2]

## System-defined enums

The platform ships its own enums that code reads or passes to system methods. The guide lists `System.StatusCode` (API error codes), `System.LoggingLevel` (the level argument to `System.debug`), `System.RoundingMode` (used by Decimal and Double rounding methods), `System.DisplayType` and `System.SoapType` (returned by field describe results), `System.JSONToken` (JSON parsing), `System.XmlTag`, `System.ApplicationReadWriteMode` (read-only mode during upgrades), `ApexPages.Severity` (Visualforce messages) and `Dom.XmlNodeType`.[^s1]

## Enums in switch statements

`switch on` accepts Integer, Long, sObject, String and Enum expressions, and a `when` clause can name a single enum value or several separated by commas, as in `when SPRING, SUMMER`. There is no fall-through: once a matching block runs, the statement exits, and each `when` value must be unique. A `when else` block is optional and must come last when present.[^s3] Salesforce specifically recommends including `when else` for enum switches, because a managed package may add values in a later version and the default block catches values the code did not anticipate.[^s3]

## Limits and gotchas

- Enum values carry no user-defined methods or fields; logic keyed on a value belongs in a switch, a map or a separate class.[^s2]
- `valueOf` throws when the string has no matching constant, so validate untrusted input such as picklist values or request parameters before converting.[^s2]
- A `webservice` method may use user-defined enums in its signature, and the generated WSDL then lists the enum and its values; system-defined enums are not allowed there.[^s1]
- `ordinal()` depends on declaration order, so persisting ordinals instead of `name()` ties stored data to the order in which values are declared.[^s2]

## When to use it (and when not)

Use an enum for a closed set of states or options that code branches on, because the compiler then rejects values outside the set and `switch on` can enumerate them clearly.[^s3] Prefer a String or a picklist-driven configuration when admins must change the list without a deployment, since enum values exist only in code and cannot hold behaviour of their own.[^s1] When several values need different behaviour, combine the enum with a switch or with interface-based strategy classes rather than expecting methods on the values.[^s2]

## Connections

Enums are a core type of `kt:apex`, alongside classes and `kt:apex-interfaces`, which together supply the behaviour that enum values themselves cannot carry.[^s1] Several system enums surface in neighbouring features: `System.LoggingLevel` sets the level in `kt:apex-logging-and-debug-logs`, `System.DisplayType` and `System.SoapType` come back from `kt:apex-schema-describe-methods`, and `System.JSONToken` is used for JSON parsing, as in `kt:apex-json-serialization`.[^s1] User-defined enums are consumed by `kt:apex-soap-web-services`, where they appear in the generated WSDL.[^s1] The recommendation to keep a `when else` branch exists because enums shipped in `kt:second-generation-managed-packages` can gain values in later versions.[^s3]

## Sources
[^s1]: Salesforce Developers, "Apex Developer Guide: Enums" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/langCon_apex_enums.htm (accessed 2026-12-03)
[^s2]: Salesforce Developers, "Apex Reference Guide: Enum Methods". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_methods_system_enum.htm (accessed 2026-12-03)
[^s3]: Salesforce Developers, "Apex Developer Guide: Switch Statements" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/langCon_apex_switch.htm (accessed 2026-12-03)
