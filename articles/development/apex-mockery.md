---
id: kt:apex-mockery
type: Tool
title: apex-mockery
aliases: [Apex Mockery, salesforce/apex-mockery, apex mockery library]
domain: development
summary: >-
  A lightweight, open-source Apex mocking library published by Salesforce engineers under the salesforce GitHub
  organization, built on the Apex Stub API, that lets unit tests create mocks with Mock.forType, configure method spies,
  and assert calls with a fluent Expect.that API.
release: "Winter '27"
status: current
broader: [kt:apex-testing]
related: [kt:testing-strategy, kt:test-setup-methods, kt:unlocked-packages]
relations:
  - {predicate: dependsOn, object: kt:apex-stub-api}
  - {predicate: dependsOn, object: kt:apex-interfaces}
  - {predicate: alternativeTo, object: kt:apex-mocks}
sources:
  - id: s1
    title: "Apex Developer Guide: Build a Mocking Framework with the Stub API (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_testing_stub_api.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "Introducing apex-mockery, a Unit Test Mocking Library"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/06/introducing-apex-mockery-a-unit-test-mocking-library
    type: official-blog
    accessed: 2026-12-06
  - id: s3
    title: "salesforce/apex-mockery (README)"
    publisher: GitHub (salesforce)
    url: https://github.com/salesforce/apex-mockery
    type: community
    accessed: 2026-12-06
created: 2026-12-06
---

# apex-mockery

apex-mockery is a lightweight mocking library for Apex, published as the `salesforce/apex-mockery` repository on GitHub under the BSD-3-Clause license.[^s3] Salesforce Service Cloud engineers built it while developing an internally managed package: they wanted simple Arrange steps, readable assertions and easy dependency mocking, found no library in the ecosystem that fit, and open-sourced the one they wrote.[^s2] Its README says its API borrows ideas from Mockito, chai.js, sinon.js and jest.[^s3]

## How it works

The library sits on the Apex Stub API, which Salesforce released in Spring '17.[^s2] That API has two parts, the `StubProvider` callback interface and `Test.createStub()`, and it builds stub objects at run time as anonymous subclasses, so mock classes need no separate packaging or deployment.[^s1] apex-mockery wraps that plumbing in a small set of types:[^s3][^s2]

- `Mock.forType(MyType.class)` creates a mock; its `stub` property is cast to the dependency type and injected into the class under test.[^s3]
- `mock.spyOn('methodName')` returns a `MethodSpy`, which records calls and returns `null` by default until it is configured.[^s3]
- Default behaviour is set with `returns(value)` or `throwsException(ex)`, with `returnsOnce`, `throwsExceptionOnce` and `behaves(...)` variants for finer control.[^s3]
- Argument-specific behaviour uses `whenCalledWith(args).thenReturn(value)` or `.thenThrow(ex)`; these are checked before the defaults.[^s2][^s3]
- Assertions start with `Expect.that(spy)` and chain `hasBeenCalled()`, `hasNotBeenCalled()`, `hasBeenCalledTimes(n)`, `hasBeenCalledWith(...)` or `hasBeenLastCalledWith(...)`.[^s2]

Argument matchers include `Argument.any()`, `Argument.equals(...)` (the default for raw values), `Argument.jsonEquals(...)` and `Argument.ofType(...)`, and teams can write custom matchers by implementing `Argument.Matchable`.[^s3] The README defines an evaluation order: one-shot and counted argument-specific configurations first, then one-shot global ones, then argument-specific, then global, and a spy configured only for other arguments throws a `ConfigurationException`.[^s3]

## Installation

The README offers three routes: a deploy button, copying the library classes into an SFDX project, or installing the no-namespace unlocked package from the latest GitHub release.[^s3] A no-namespace unlocked package cannot be installed in a namespaced org, so namespaced ISV projects install from source or build their own namespaced package; the README advises against a 2GP package depending on the unlocked one.[^s3]

## Limits and gotchas

Because apex-mockery delegates to the Stub API, it inherits that API's constraints. The class being mocked must be in the same namespace as the `Test.createStub()` call, and static methods (including future methods), private methods, properties, triggers, inner classes, system types, Batchable classes and classes with only private constructors cannot be mocked.[^s1] Iterators also cannot be used as return or parameter types.[^s1] To mock a type in a namespace of your own, the README has you implement a `StubBuilder` in that namespace and pass it to `Mock.forType`.[^s3] `Argument.jsonEquals` on namespaced custom types needs `@JsonAccess(serializable='always')` when the unlocked-package version is used.[^s3]

## When to use it (and when not)

The library targets truly decoupled unit tests that avoid DML and SOQL, which run faster than integration-style tests built on `@TestSetup` and inserted records; the blog ties this to shorter feedback loops, CI runs and deployments.[^s2] It assumes code designed for dependency injection, typically through constructor-injected interfaces.[^s3][^s2] Its README pairs it with dependency injection and inversion of control, so for code that calls static methods or system types directly, refactoring or database-backed tests are still needed.[^s3][^s1]

## Connections

apex-mockery is a tool within **Apex testing**, its broader node, and it **depends on** the **Apex Stub API**, which supplies `Test.createStub()` and `StubProvider`.[^s1][^s2] It **depends on** **Apex interfaces** in practice, since mocks are injected where code depends on a contract.[^s2] It is an **alternative to** **ApexMocks**, the fflib framework built on the same API.[^s3] It relates to **test setup methods**, the database-backed approach its fast unit tests complement, to a team's **testing strategy**, and to **unlocked packages**, one of its distribution formats.[^s2][^s3]

## Sources
[^s1]: Salesforce Developers, "Apex Developer Guide: Build a Mocking Framework with the Stub API" (Winter '27, API version 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_testing_stub_api.htm (accessed 2026-12-06)
[^s2]: Salesforce Developers Blog, "Introducing apex-mockery, a Unit Test Mocking Library" (June 20, 2023). https://developer.salesforce.com/blogs/2023/06/introducing-apex-mockery-a-unit-test-mocking-library (accessed 2026-12-06)
[^s3]: GitHub, "salesforce/apex-mockery" README. https://github.com/salesforce/apex-mockery (accessed 2026-12-06)
