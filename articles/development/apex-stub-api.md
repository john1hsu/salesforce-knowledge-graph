---
id: kt:apex-stub-api
type: API
title: Apex Stub API
aliases: [Stub API, StubProvider interface, System.StubProvider, Test.createStub, Apex StubProvider]
domain: development
summary: >-
  The Apex testing API, made up of the System.StubProvider callback interface and the Test.createStub() method, that
  creates stub objects at run time as anonymous subclasses of an Apex class so unit tests can replace a dependency's
  methods with programmed behavior.
release: "Winter '27"
status: current
broader: [kt:apex-testing]
related: [kt:apex-callouts, kt:testing-strategy, kt:apex-enterprise-patterns]
relations:
  - {predicate: consumedBy, object: kt:apex-mocks}
  - {predicate: dependsOn, object: kt:apex-inheritance-and-virtual-classes}
sources:
  - id: s1
    title: "Apex Developer Guide: Build a Mocking Framework with the Stub API (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_testing_stub_api.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "Apex Reference Guide: StubProvider Interface"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_interface_System_StubProvider.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Apex Reference Guide: Test Class (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexre/apex_methods_system_test.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s4
    title: "Apex Testing: Write Unit Tests — Use Mock and Stub Objects"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apex-testing-write-unit-tests/use-mock-and-stub-objects
    type: official-learning
    accessed: 2026-12-04
  - id: s5
    title: "The Salesforce Developer's Guide to the Winter '27 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release
    type: official-blog
    accessed: 2026-12-04
created: 2026-12-04
---

# Apex Stub API

The Stub API is the platform feature Apex developers use to build their own mocking frameworks.[^s1] It has exactly two parts: the `System.StubProvider` interface, which defines how a fake behaves, and the `System.Test.createStub()` method, which produces the fake.[^s1] The platform generates each stub at run time as an anonymous subclass of the Apex class being replaced, so there is no hand-written mock subclass that has to be packaged and deployed alongside the tests.[^s1] Salesforce's guide labels it an advanced feature that assumes a solid grasp of unit testing and mocking.[^s1]

## How it works

Using the API takes three steps: implement `StubProvider` to describe the behavior, call `Test.createStub()` to get an instance, and hand that instance to the code under test from a test method.[^s1] `Test.createStub()` takes the `System.Type` of the class to fake plus a `StubProvider` implementation and returns an `Object`, which the test casts back to the faked type.[^s3][^s1]

`StubProvider` is a callback interface with a single method, `handleMethodCall()`.[^s2] Every call to any method on the stub lands in that one method, which receives six arguments: the stubbed object, the invoked method's name, its return type, its parameter types, its parameter names, and the argument values actually passed.[^s2] Whatever `handleMethodCall()` returns becomes the method's return value, so an implementation typically branches on the method name or return type to decide what to hand back.[^s2][^s1]

Salesforce's worked example stubs a `DateHelper` class whose `getTodaysDate()` normally returns today's date.[^s1] A `MockProvider` class returns a fixed date string whenever the requested return type is `String`, a small factory wraps `Test.createStub()`, and the test asserts that a `DateFormatter` built on the stub produces a predictable sentence instead of one that changes every day.[^s1]

## Mocks, stubs and isolation

Trailhead describes mocks and stubs as fake objects that stand in for real instances and are often grouped together as mock objects; the distinction it draws is that a mock acts at the object level while a stub replaces individual methods.[^s4] Their main value is isolation: the test exercises one unit without depending on other classes, services or third-party code in the org.[^s4] The Trailhead stub pattern is to create test data, build a `StubProvider` instance, call the code under test with the stub inside `Test.startTest()` and `Test.stopTest()`, and then assert.[^s4] Its example injects a stubbed `AccountWrapper` into an `OpportunityDiscount` constructor so the test fully controls whether the account counts as high priority.[^s4] For a stubbed method that takes no parameters, the unit suggests setting a static variable on the provider class before creating the stub to vary its answer between tests.[^s4]

## Limits and gotchas

- The class being stubbed must live in the same namespace as the `Test.createStub()` call; the `StubProvider` implementation may be in another namespace.[^s1]
- Static methods (future methods included), private methods, properties, triggers, inner classes, system types, Batchable classes and classes with only private constructors cannot be stubbed.[^s1]
- An iterator cannot appear as a stubbed method's return type or parameter type.[^s1]
- Because stubs are subclasses, the code under test must accept the dependency from outside, for example through a constructor parameter, rather than creating it internally.[^s4][^s1]

## When to use it (and when not)

Reach for the Stub API when a unit test needs to control what a collaborating Apex class returns.[^s4] For HTTP callouts the platform offers a narrower route: implement `HttpCalloutMock` and register it with `Test.setMock()`, which keeps the test from making a real callout.[^s4][^s3] Mocks can also hide real integration faults; Winter '27 introduced Apex integration tests in developer preview partly because a mock can mask a broken named credential or payload.[^s5] Teams that stub many dependencies usually adopt a framework layered on the API instead of writing one provider per class.[^s1]

## Connections

The Stub API sits under **Apex testing**, its broader node.[^s1] It is **consumed by** **ApexMocks**, the open-source framework that implements `handleMethodCall()` generically, and it **depends on** **Apex inheritance**, since each stub is generated as an anonymous subclass of the target class.[^s1] It is related to **Apex callouts**, whose `HttpCalloutMock` and `Test.setMock()` pair is the specialized mocking path for web-service calls.[^s4] Within a **testing strategy** it supports fast, isolated unit tests, and it fits the injected service and selector layers of the **Apex Enterprise Patterns**.[^s4][^s1]

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide: Build a Mocking Framework with the Stub API" (Winter '27, API version 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_testing_stub_api.htm (accessed 2026-12-04)
[^s2]: Salesforce Developers, "Apex Reference Guide: StubProvider Interface". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexref.meta/apexref/apex_interface_System_StubProvider.htm (accessed 2026-12-04)
[^s3]: Salesforce Developers, "Apex Reference Guide: Test Class" (Winter '27, API version 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexre/apex_methods_system_test.htm (accessed 2026-12-04)
[^s4]: Trailhead, "Apex Testing: Write Unit Tests — Use Mock and Stub Objects". https://trailhead.salesforce.com/content/learn/modules/apex-testing-write-unit-tests/use-mock-and-stub-objects (accessed 2026-12-04)
[^s5]: Salesforce Developers Blog, "The Salesforce Developer's Guide to the Winter '27 Release" (October 5, 2026). https://developer.salesforce.com/blogs/2026/10/developers-guide-to-the-winter-27-release (accessed 2026-12-04)
