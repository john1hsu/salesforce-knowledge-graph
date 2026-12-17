---
id: kt:apex-formula-evaluation
type: Feature
title: Formula Evaluation in Apex
aliases: [FormulaEval namespace, dynamic formulas in Apex, FormulaBuilder class, FormulaInstance class, Formula.builder, Apex formula template mode]
domain: development
summary: >-
  An Apex capability, exposed through the FormulaEval namespace, that builds, validates and evaluates formula
  expressions supplied as strings against an in-memory SObject or global Apex object, without a formula field or DML.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:validation-rules, kt:custom-metadata-types, kt:dynamic-soql, kt:polymorphic-relationships]
relations:
  - {predicate: alternativeTo, object: kt:formula-fields}
  - {predicate: contrastsWith, object: kt:formula-field-compile-size-limit}
  - {predicate: dependsOn, object: kt:apex-access-modifiers}
sources:
  - id: s1
    title: "Formula Evaluation in Apex (Apex Developer Guide, Winter '27)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_formulaeval.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "FormulaBuilder Class (Apex Reference Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_class_formulaeval_FormulaBuilder.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "FormulaInstance Class (Apex Reference Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_class_formulaeval_FormulaInstance.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Formula Class (Apex Reference Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_Formula.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "The Salesforce Developer's Guide to the Spring '25 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/01/spring25-developers
    type: official-blog
    accessed: 2026-12-17
  - id: s6
    title: "The Salesforce Developer's Guide to the Summer '25 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/05/summer25-developers
    type: official-blog
    accessed: 2026-12-17
  - id: s7
    title: "Evaluate Dynamic Formulas in Apex GA"
    publisher: Bob Buzzard Blog
    url: https://bobbuzzard.blogspot.com/2025/02/evaluate-dynamic-formulas-in-apex-ga.html
    type: community
    accessed: 2026-12-17
  - id: s8
    title: "Evaluate Dynamic Formulas in Apex in Summer '25"
    publisher: Bob Buzzard Blog
    url: https://bobbuzzard.blogspot.com/2025/04/evaluate-dynamic-formulas-in-apex-in.html?m=1
    type: community
    accessed: 2026-12-17
created: 2026-12-17
---

# Formula Evaluation in Apex

Formula evaluation in Apex lets code take a formula held in a string, check it, and calculate its result against an object in memory. Salesforce positions it for two jobs: evaluating formulas that are only known at run time, and avoiding DML performed just to make formula fields recalculate.[^s1] The classes live in the `FormulaEval` namespace, and the feature became generally available in Spring '25.[^s5] Template mode followed in Summer '25.[^s6]

## How it works

`Formula.builder()`, on the `System.Formula` class, returns a `FormulaEval.FormulaBuilder`.[^s4] The builder is configured through chained calls:

- `withFormula()` is required and supplies the formula expression as a string.[^s2]
- `withReturnType()` is required and sets the output data type from the `FormulaReturnType` enum.[^s2]
- `withType()` sets the context, which is either an SObject type or a global, user-defined Apex class.[^s2]
- `withGlobalVariables()` is optional and lists the global variables that the formula may reference.[^s2]
- `treatNumericNullAsZero()` is optional and defaults to false; when true, a null number is treated as zero.[^s2]
- `parseAsTemplate()` is optional, defaults to false, and switches on template mode.[^s2]

Calling `build()` validates the field references, functions and syntax. It returns a `FormulaInstance`, or throws `FormulaValidationException` if validation fails.[^s2] The instance has two methods: `evaluate()` takes the context object and returns an `Object`, and `getReferencedFields()` returns the set of field names the formula uses.[^s3]

The shape of a call is therefore `Formula.builder().withType(Schema.Contact.class).withReturnType(FormulaEval.FormulaReturnType.STRING).withFormula(text).build()`, followed by `evaluate(record)` and a cast of the result to the expected type.[^s6]

Formulas can follow standard and custom lookups and polymorphic relationship fields. They can also read component values of the Apex system types Address, Location, URL and UUID.[^s1]

**Template mode** swaps `&` concatenation for merge-field syntax, and the return type must be STRING.[^s2] The Summer '25 developer guide demonstrates it with a template such as `{!FirstName} {!LastName}` evaluated against a Contact.[^s6]

## Limits and gotchas

- A formula can have up to 3,900 characters, counting spaces, return characters and comments. The formula field compile size limit does not apply.[^s1]
- The available functions are those offered in validation rules, so not every function from other formula contexts can be assumed to work.[^s1]
- With an Apex class as context, the class and every field, property or method the formula references must be global.[^s1][^s2]
- Formulas are built and evaluated in the subscriber org's namespace, so packaged code must fully qualify its own field names.[^s3]
- `getReferencedFields()` is case-sensitive. One tester got four entries for four spellings of `name`, which causes a duplicate-field error in a query unless names are normalized.[^s8]
- A formula with no field references returns an empty set, so code that builds a `SELECT` list from it needs a fallback such as `Id`.[^s8]
- Salesforce's template example wraps evaluation in a try/catch, because an unexpectedly null field can make it fail.[^s6]

## When to use it (and when not)

A good fit is a rule engine in which administrators store criteria as formula text in custom metadata or custom settings, and Apex evaluates them. Another is checking that a formula is valid before anyone creates a field from it.[^s7] The usual pattern is to build the instance, query the fields it references with dynamic SOQL, then evaluate each record.[^s7] Where formula text comes from users, treat that query as dynamic SOQL like any other and review access and injection risks; the demonstration code does not discuss them.[^s7]

If the goal is only to refresh existing formula fields, use `Formula.recalculateFormulas()` instead. It updates the values on SObjects in memory, and it affects SOQL limits only when data needed by the formulas is missing from those records.[^s4] If every user and report needs the value, a formula field remains the simpler choice; Apex evaluation returns a result only to the code that asked for it.[^s3]

## Connections

This is a capability of **Apex** (broader).[^s1] It is an alternative to **formula fields** when a calculation should not exist as a field, and it escapes the **formula field compile size limit** while keeping the same character limit.[^s1] It shares its function list with **validation rules**.[^s1] Rule engines built on it pair naturally with **custom metadata types** for storage and **dynamic SOQL** for loading the referenced fields.[^s7] **Apex access modifiers** matter because context members must be global, and **polymorphic relationships** can be traversed in expressions.[^s1]

## Sources
[^s1]: Salesforce, "Formula Evaluation in Apex (Apex Developer Guide, Winter '27)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_formulaeval.htm (accessed 2026-12-17)
[^s2]: Salesforce, "FormulaBuilder Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_class_formulaeval_FormulaBuilder.htm (accessed 2026-12-17)
[^s3]: Salesforce, "FormulaInstance Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_class_formulaeval_FormulaInstance.htm (accessed 2026-12-17)
[^s4]: Salesforce, "Formula Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_Formula.htm (accessed 2026-12-17)
[^s5]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Spring '25 Release". https://developer.salesforce.com/blogs/2025/01/spring25-developers (accessed 2026-12-17)
[^s6]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Summer '25 Release". https://developer.salesforce.com/blogs/2025/05/summer25-developers (accessed 2026-12-17)
[^s7]: Bob Buzzard Blog, "Evaluate Dynamic Formulas in Apex GA". https://bobbuzzard.blogspot.com/2025/02/evaluate-dynamic-formulas-in-apex-ga.html (accessed 2026-12-17)
[^s8]: Bob Buzzard Blog, "Evaluate Dynamic Formulas in Apex in Summer '25". https://bobbuzzard.blogspot.com/2025/04/evaluate-dynamic-formulas-in-apex-in.html?m=1 (accessed 2026-12-17)
