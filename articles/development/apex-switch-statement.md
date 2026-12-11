---
id: kt:apex-switch-statement
type: Feature
title: Apex Switch Statement
aliases: [switch on, Apex switch, "switch on ... when", Apex when else]
domain: development
summary: >-
  The Apex switch statement, which tests an Integer, Long, String, sObject or Enum expression against
  unique when values and runs the first matching block, with no fall-through and an optional when else.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-enums, kt:apex-triggers, kt:trigger-framework-pattern, kt:polymorphic-relationships, kt:apex-safe-navigation-operator]
sources:
  - id: s1
    title: "Apex Developer Guide: Switch Statements (Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/langCon_apex_switch.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Summer'18: Rethink Trigger Logic with Apex Switch"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2018/05/summer18-rethink-trigger-logic-with-apex-switch
    type: official-blog
    accessed: 2026-12-11
  - id: s3
    title: "Apex Developer Guide: Trigger Context Variables"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_triggers_context_variables.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "Apex Reference Guide: TriggerOperation Enum"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_enum_System_TriggerOperation.htm
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
---

# Apex Switch Statement

The Apex switch statement evaluates one expression and compares it against a series of `when` values, running the code block of the branch that matches. Its shape is `switch on expression { when value1 { ... } when value2 { ... } when else { ... } }`, where the `when else` block is an optional default.[^s1] It is the idiomatic replacement for long `if ... else if` chains that test the same variable, and it is documented as current in the Winter '27 (API 68.0) Apex Developer Guide.[^s1]

## History

Switch arrived in the Summer '18 release after a long-running IdeaExchange request. Salesforce chose the keyword `when` rather than the familiar `case` because `Case` is already the name of a standard sObject class in Apex.[^s2] The launch post highlighted switching on sObject types and enums as the notable new capabilities, especially for trigger logic.[^s2]

## How it works

The switch expression must be one of five types: Integer, Long, sObject, String or Enum.[^s1] Each `when` clause takes one of three forms:[^s1]

- **Literal values** for Integer, Long and String, with several values allowed in one clause, as in `when 2, 3, 4`.[^s1]
- **An sObject type plus a variable**, as in `when Account a`, which checks the type and casts in one step.[^s1]
- **Enum values**, again optionally comma-separated, as in `when SPRING, SUMMER`.[^s1]

`null` is a legal `when` value for every supported type, so a null check can live inside the switch rather than before it.[^s1] The expression itself can be a method call, not only a variable.[^s1]

Matching follows strict rules. Every `when` value must be unique, each block can match at most once, and String comparisons are case-sensitive.[^s1] There is no fall-through: once the matching block runs, the statement exits, so the first match wins and no `break` is needed.[^s1][^s2] If nothing matches and there is no `when else`, no code runs; when present, `when else` must be the final block.[^s1]

## Common use: trigger dispatch

The most cited use is routing trigger logic. The `Trigger.operationType` context variable returns a `System.TriggerOperation` enum value for the current event, and the Apex Developer Guide suggests pairing it with a switch.[^s3] The enum has seven values: `BEFORE_INSERT`, `AFTER_INSERT`, `BEFORE_UPDATE`, `AFTER_UPDATE`, `BEFORE_DELETE`, `AFTER_DELETE` and `AFTER_UNDELETE`.[^s4] A handler can therefore write `switch on Trigger.operationType` and group events, such as `when AFTER_INSERT, AFTER_UPDATE`, instead of combining `Trigger.isBefore`, `Trigger.isInsert` and similar Booleans.[^s2][^s3]

## Limits and gotchas

- **One sObject type per block**: a `when` clause can name only a single sObject type, unlike literal clauses.[^s1]
- **Plan for new enum values**: a `when else` is recommended for enums, especially from managed packages, since a later version can add values.[^s1]
- **Polymorphic fields need an upcast**: the launch post notes that a polymorphic relationship field must be cast to `SObject` before switching on its type.[^s2]
- **Unsupported types**: Boolean, Decimal, Double, Date and Id are not among the switchable types, so those still need `if` statements.[^s1]

Because there is no fall-through, logic shared by several values belongs in one clause with comma-separated values rather than in adjacent empty blocks.[^s1]

## Connections

- **Broader**: switch is a control-flow feature of `kt:apex`.[^s1]
- **Apex enums** (`kt:apex-enums`): enums are a first-class switch type, and `TriggerOperation` is the best-known example.[^s1][^s4]
- **Apex triggers** and the **trigger framework pattern** (`kt:apex-triggers`, `kt:trigger-framework-pattern`): switching on `Trigger.operationType` is a compact way for a handler to dispatch each trigger event.[^s3]
- **Polymorphic relationships** (`kt:polymorphic-relationships`): sObject-type `when` clauses let code branch on the actual record type behind a polymorphic field, after upcasting.[^s2]
- **Safe navigation operator** (`kt:apex-safe-navigation-operator`): a sibling null-handling convenience; `when null` covers the null branch inside a switch.[^s1]

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide: Switch Statements (Winter '27)."
[^s2]: Salesforce Developers Blog, "Summer'18: Rethink Trigger Logic with Apex Switch."
[^s3]: Salesforce Developers, "Apex Developer Guide: Trigger Context Variables."
[^s4]: Salesforce Developers, "Apex Reference Guide: TriggerOperation Enum."
