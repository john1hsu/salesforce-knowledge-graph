---
id: kt:testvisible-annotation
type: Feature
title: TestVisible Annotation
aliases: ["@TestVisible", TestVisible, "@TestVisible annotation", accessing private test class members]
domain: devops-and-alm
summary: >-
  The Apex @TestVisible annotation, which lets test methods read and call private or protected methods, member
  variables and inner classes of another class, without widening what non-test code can see.
release: "Winter '27"
status: current
broader: [kt:apex-testing]
related: [kt:coverage-only-tests, kt:apex-stub-api, kt:test-data-factory, kt:test-setup-methods]
relations:
  - {predicate: alternativeTo, object: kt:test-isrunningtest-misuse}
sources:
  - id: s1
    title: "TestVisible Annotation (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_classes_annotation_testvisible.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "Accessing Private Test Class Members (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_testvisible.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s3
    title: "Apex Testing: Get Started with Apex Unit Tests"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_intro
    type: official-learning
    accessed: 2027-01-01
  - id: s4
    title: "IsTest Annotation (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_istest.htm
    type: official-docs
    accessed: 2027-01-01
created: 2027-01-01
---

# TestVisible Annotation

`@TestVisible` is an Apex annotation that lets test methods reach private or protected members of a class other
than the test class itself. It can be placed on methods, member variables and inner classes, and the Apex Developer
Guide describes it as granting a more permissive access level for running tests only.[^s1] The annotation does not
change visibility for ordinary code: when a non-test class touches the member, the original `private` or
`protected` modifier still applies.[^s1]

## The problem it solves

Apex test classes are separate, top-level classes marked `@IsTest`, and Salesforce requires them to be top-level
rather than nested inside the class under test.[^s4] Because the test lives in its own class, the private state and
helper methods of the production class are out of its reach.[^s2] The guide names two ways out: make those members
public, or keep them private and annotate them with `@TestVisible`.[^s2] The second option keeps the production API
narrow while still letting tests set up state, inspect results and call helpers directly.

The issue became common when Salesforce stopped allowing test methods inside non-test classes from API version 28.0.
Teams upgrading older classes that mixed test and production code have to move the tests into a new `@IsTest`
class, and the guide recommends `@TestVisible` to clear the visibility errors that move creates.[^s2]

## How it works

The guide's example production class, declared `public with sharing`, marks several members with the annotation: two
private fields, a private inner class with its constructor, a private method, and a private custom exception
class.[^s2] Its companion test class (`@IsTest private with sharing`) then assigns the private fields, builds an
instance of the private inner class, calls the private method and throws the private exception, all without making
any of them public.[^s2] A shorter reference example shows a test reading a private static counter and calling a
private static method in the same way.[^s1]

Access is tied to test context. Annotated members can be used by test methods and by code running in test context,
and nothing else gains access.[^s2] That is consistent with how other test-only code behaves: the methods of a public
`@IsTest` class can only be called from a running test.[^s4]

Key facts for practitioners:

- Targets: methods, member variables and inner classes, including inner exception classes and constructors.[^s1][^s2]
- It adds test-only access; non-test callers still see the member's declared `private` or `protected` modifier.[^s1]
- It sits on the production class, not the test class; the test class itself carries `@IsTest`.[^s2][^s4]

## When to use it, and gotchas

`@TestVisible` suits unit tests that need to seed internal state or assert on an intermediate value, or that want to
exercise a private helper in isolation. It is a cleaner choice than adding public setters or branching production
code on `Test.isRunningTest()`, because the shipped logic stays the same and only the test gains access.[^s1][^s2]

It does not replace good test design. Trailhead warns against aiming only for the 75% coverage that deployment
requires; tests should verify behaviour, and all of them must pass.[^s3] Reaching into private members can couple
tests tightly to implementation details, so many teams prefer to test through public methods first and annotate a
member only when there is no practical public path. For dependencies such as callouts or other classes, mocks and the
Stub API are usually the better tool than exposing internals.

Because `@IsTest` classes don't count toward the org's 6 MB Apex code limit, moving tests out of production classes
and using `@TestVisible` for access also keeps test code from consuming that allocation.[^s3][^s4]

## Connections

This node is **broader**-linked to `kt:apex-testing`, the discipline it supports: it only matters because tests live
in separate top-level `@IsTest` classes.[^s4] It is an **alternative to** `kt:test-isrunningtest-misuse`, since it
lets tests reach internal state without adding test-only branches to production code. It is **related**
to `kt:test-setup-methods` and `kt:test-data-factory`, whose setup code often uses it to seed private state before
assertions; to `kt:apex-stub-api`, the better fit when the need is to replace a dependency rather than see inside a
class; and to `kt:coverage-only-tests`, the trap of testing for coverage rather than behaviour.[^s3]

## Sources

[^s1]: Salesforce Developers, "TestVisible Annotation" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_classes_annotation_testvisible.htm (accessed 2027-01-01)
[^s2]: Salesforce Developers, "Accessing Private Test Class Members" (Apex Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_testing_testvisible.htm (accessed 2027-01-01)
[^s3]: Trailhead, "Get Started with Apex Unit Tests" (Apex Testing module). https://trailhead.salesforce.com/content/learn/modules/apex_testing/apex_testing_intro (accessed 2027-01-01)
[^s4]: Salesforce Developers, "IsTest Annotation" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_annotation_istest.htm (accessed 2027-01-01)
