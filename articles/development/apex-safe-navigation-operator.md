---
id: kt:apex-safe-navigation-operator
type: Feature
title: Apex Safe Navigation Operator
aliases: [safe navigation operator, "?. operator", Apex null-safe operator, null-safe navigation]
domain: development
summary: >-
  The Apex ?. operator, which short-circuits a method, field, relationship or SOQL chain to null when the
  expression on its left is null, instead of throwing a NullPointerException.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:null-coalescing-operator, kt:static-soql, kt:object-relationships, kt:custom-exceptions]
relations:
  - {predicate: consumedBy, object: kt:soql}
sources:
  - id: s1
    title: "Apex Developer Guide: Safe Navigation Operator (Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/langCon_apex_SafeNavigationOperator.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Apex Developer Guide: Null Coalescing Operator"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/langCon_apex_NullCoalescingOperator.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Apex Developer Guide: Safe Navigation Operator (Winter '21, API version 50.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.228.0.apexcode.meta/apexcode/langCon_apex_SafeNavigationOperator.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s4
    title: "Winter '21 Is Live: See What's Included This Release"
    publisher: Salesforce News & Insights
    url: https://www.salesforce.com/news/?p=41831
    type: news
    accessed: 2026-12-08
created: 2026-12-08
---

# Apex Safe Navigation Operator

The safe navigation operator, written `?.`, lets Apex code walk a chain of references without writing an explicit null check at every step. When the expression to the left of `?.` evaluates to null, the rest of the chain is skipped and the whole expression returns null rather than throwing a `NullPointerException`.[^s1] In other words, `a?.b` behaves like `a == null ? null : a.b`.[^s1]

## History

The operator arrived in the Winter '21 release, and the API version 50.0 edition of the Apex Developer Guide already documents it with the same core examples used today.[^s3] Salesforce's Winter '21 launch announcement listed it among features that began as community ideas on the IdeaExchange.[^s4] It remains documented and generally available in the Winter '27 (API 68.0) guide.[^s1]

## How it works

Because every Apex type is implicitly nullable, the operator does not change an expression's type: `Integer x = anObject?.anIntegerField;` still yields an `Integer`, which may be null.[^s1] Evaluation short-circuits, so once the left side is null, any variable reference, method call or array access to its right is never evaluated.[^s1]

The guard applies only at the position where `?.` appears. In `a[x]?.aMethod().aField`, a null `a[x]` returns null, but if `aMethod()` itself returns null the trailing `.aField` still throws; you need `?.` at each link that can be null.[^s1] Parentheses also bound the short circuit: placing `?.` after a cast's closing parenthesis, as in `((T)a1?.b1)?.c1()`, guards the cast result, while `((T)a1?.b1).c1()` protects only against a null `a1`.[^s1]

## Common uses

- **Method and property chains**: replacing nested `if (x != null)` blocks, for example `user.getProfileUrl()?.toExternalForm()`.[^s1]
- **SObject relationship traversal**: `contact.Account?.BillingCity` returns null when the contact has no parent account.[^s1]
- **Single-row SOQL**: `[SELECT Name FROM Account WHERE Id = :accId]?.Name` returns null when no row matches, where the unguarded form throws.[^s1][^s3]

The SOQL case is the most practical win, because assigning a zero-row query result to a single sObject normally raises an exception. Note that the operator handles only the zero-row case; a query that returns more than one row still throws a `QueryException`.[^s1]

## Limits and gotchas

The compiler rejects `?.` in several positions:[^s1]

- Type and static dotted names such as namespaces, `Trigger.new` and `{Type}.class`.[^s1]
- Static method calls and static variables, for example `AClass.AStaticMethodCall()` or `String.format(...)`.[^s1]
- Assignable expressions on the left of an assignment, such as `foo?.bar = 42;` or `++foo?.bar;`.[^s1]
- SOQL and SOSL bind expressions like `:X?.query`, and `addError()` called on a scalar sObject field.[^s1]

`addError()` on an sObject itself, including lookup and master-detail relationship fields, does work with the operator.[^s1] Overusing `?.` can also hide data problems: a silently null result may be worse than a clear exception when a value is genuinely required, in which case an explicit check that throws a custom exception communicates intent better.[^s1]

## Connections

- **Broader**: it is a language feature of `kt:apex`.[^s1]
- **Null coalescing operator** (`kt:null-coalescing-operator`): `??` returns its right operand when the left is null, so the two combine naturally, as in `city?.countMatches('San Francisco') ?? 0`.[^s2] `??` can also supply a default record when a single-row query finds nothing.[^s2]
- **SOQL / static SOQL** (`kt:soql`, `kt:static-soql`): the operator is consumed by inline queries to avoid zero-row exceptions, though it is not allowed in bind expressions.[^s1]
- **Object relationships** (`kt:object-relationships`): null-safe traversal of lookup and master-detail parents is a core use case.[^s1]
- **Custom exceptions** (`kt:custom-exceptions`): the alternative when a null should be treated as an error rather than tolerated.[^s1]

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide: Safe Navigation Operator (Winter '27)."
[^s2]: Salesforce Developers, "Apex Developer Guide: Null Coalescing Operator."
[^s3]: Salesforce Developers, "Apex Developer Guide: Safe Navigation Operator (Winter '21, API version 50.0)."
[^s4]: Salesforce News & Insights, "Winter '21 Is Live: See What's Included This Release."
