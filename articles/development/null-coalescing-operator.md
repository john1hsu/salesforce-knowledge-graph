---
id: kt:null-coalescing-operator
type: Feature
title: Apex Null Coalescing Operator
aliases: [null coalescing operator, Apex nullish coalescing operator]
domain: development
summary: >-
  The Apex ?? operator, which returns its left operand when that operand is not null and otherwise
  evaluates and returns its right operand, replacing verbose null checks and supplying defaults.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-safe-navigation-operator, kt:static-soql, kt:apex-user-mode, kt:lightning-web-components]
relations:
  - {predicate: consumedBy, object: kt:soql}
sources:
  - id: s1
    title: "Apex Developer Guide: Null Coalescing Operator (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/langCon_apex_NullCoalescingOperator.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "Apex Developer Guide: Operator Precedence"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/langcon-apex-expressions-operators-precedence.html
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "The Salesforce Developer's Guide to the Spring '24 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/01/spring24-developers
    type: official-blog
    accessed: 2026-12-12
  - id: s4
    title: "Apex Developer Guide: Null Coalescing Operator (Winter '25, API version 62.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.252.0.apexcode.meta/apexcode/langCon_apex_NullCoalescingOperator.htm
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "Apex Developer Guide: Expressions and Operators (Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/langCon_apex_expressions.htm
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# Apex Null Coalescing Operator

The null coalescing operator, written `??`, is a binary Apex operator that picks a fallback value when an expression is null. For `a ?? b`, Apex returns `a` when `a` is not null and returns `b` otherwise.[^s1] The Apex expressions overview describes it the same way: the right-hand operand is returned when the left-hand operand is null.[^s5] Its main job is to collapse the common "if null, use a default" pattern into one expression.

## History

Salesforce introduced `??` in the Spring '24 release. The developer blog's Spring '24 roundup listed it under new Apex additions, framing it as a way to simplify code full of verbose null checks.[^s3] The same post noted that Lightning Web Components can use JavaScript's own nullish coalescing operator.[^s3] The Winter '25 (API 62.0) guide documents the same semantics and restrictions as the current Winter '27 (API 68.0) edition; the newer edition mainly rewords the definition and adds `WITH USER_MODE` to its SOQL examples.[^s4][^s1]

## How it works

A typical rewrite replaces a ternary such as `(anInteger != null) ? anInteger : 100` with `anInteger ?? 100`.[^s1][^s3] The operator is left-associative.[^s1] Apex evaluates the left operand only once, and evaluates the right operand only when the left one is null, so an expensive or side-effecting right-hand expression runs only when the fallback is actually needed.[^s1]

Both operands must be type-compatible, or compilation fails. When the result is assigned to a variable of some type, both operands must be instances of that type.[^s1]

## Defaults for single-row SOQL

Assigning a single-row SOQL query to one sObject normally throws when no rows come back. With `??`, a query that returns a row yields that row, while a query that returns nothing yields the right operand instead, for example a default `Account` built in memory.[^s1] The guide pairs this with the safe navigation operator: `[SELECT BillingCity ...]?.BillingCity` returns null for a missing record, and a trailing `?? 0` turns a null count into zero.[^s1] Salesforce advises against putting multiple SOQL queries into one statement that uses `??`.[^s1]

## Limits and gotchas

- **Precedence**: `??` ranks 13th of 15 levels, below arithmetic, comparison, `&&` and `||`, and above the ternary `?:` and assignment.[^s2]
- **Surprising grouping**: `top ?? 100 - bottom ?? 0` parses as `top ?? (100 - bottom ?? 0)`, so add parentheses to get the intended result.[^s1][^s2]
- **No assignment target**: a `??` expression cannot appear on the left of an assignment, so `a??b = 42;` and `a??b++;` fail to compile.[^s1]
- **No bind expressions**: SOQL and SOSL binds such as `:X??query` are not supported; compute the value into a variable first.[^s1]

## When to use it

Use `??` for defaults on nullable values, optional parameters and zero-row queries. Prefer an explicit check that throws when a null value signals a real data problem, because a silent default can hide bugs. For walking a chain of references, use `?.` instead, and combine the two when a chain needs a final default.[^s1][^s5]

## Connections

- **Broader**: it is a language feature of `kt:apex`.[^s1]
- **Safe navigation operator** (`kt:apex-safe-navigation-operator`): `?.` returns null for a broken reference chain, and `??` replaces that null with a default.[^s1][^s5]
- **SOQL and static SOQL** (`kt:soql`, `kt:static-soql`): inline single-row queries are a common left operand, though `??` is not allowed inside bind expressions.[^s1]
- **User mode** (`kt:apex-user-mode`): the Winter '27 guide's query examples add `WITH USER_MODE`, which the Winter '25 edition's examples lacked.[^s1][^s4]
- **Lightning Web Components** (`kt:lightning-web-components`): JavaScript's nullish coalescing operator is the client-side counterpart in LWC code.[^s3]

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide: Null Coalescing Operator (Winter '27, API version 68.0)."
[^s2]: Salesforce Developers, "Apex Developer Guide: Operator Precedence."
[^s3]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Spring '24 Release" (January 9, 2024).
[^s4]: Salesforce Developers, "Apex Developer Guide: Null Coalescing Operator (Winter '25, API version 62.0)."
[^s5]: Salesforce Developers, "Apex Developer Guide: Expressions and Operators (Winter '27)."
