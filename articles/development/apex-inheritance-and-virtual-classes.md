---
id: kt:apex-inheritance-and-virtual-classes
type: Concept
title: Apex Inheritance and Virtual Classes
aliases: [Apex inheritance, virtual class, abstract class in Apex, Apex override keyword, Apex super keyword, extends keyword in Apex]
domain: development
summary: >-
  Apex's single-inheritance class model: a class marked virtual or abstract can be extended with the extends keyword,
  and the subclass replaces virtual or abstract methods using override and reaches parent members through super.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-interfaces, kt:apex-enterprise-patterns, kt:custom-exceptions, kt:apex-security-with-sharing, kt:second-generation-managed-packages]
relations:
  - {predicate: enables, object: kt:apex-mocks}
  - {predicate: dependsOn, object: kt:api-version-lifecycle}
sources:
  - id: s1
    title: "Apex Developer Guide: Apex Class Definition (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_defining.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Apex Developer Guide: Extending a Class (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_extending.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Apex Developer Guide: Using the super Keyword (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_keywords_super.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Apex Developer Guide: Extended Class Example"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/connectapi/apex_classes_example.htm
    type: official-docs
    accessed: 2026-12-03
created: 2026-12-03
---

# Apex Inheritance and Virtual Classes

Inheritance in Apex lets one class build on another: the child names its parent with `extends`, picks up the parent's methods and properties, and can supply its own versions of methods the parent has opened for replacement. Apex allows a class to extend only a single parent, so each class has at most one superclass, although it may also implement any number of interfaces.[^s2] Whether a class can serve as a parent at all is decided in its declaration, through the `virtual` and `abstract` modifiers.[^s1]

## How it works

The class declaration syntax places `virtual` or `abstract` alongside the access and sharing keywords, followed by optional `implements` and `extends` clauses. A `virtual` class permits extension and overrides, and the guide states that the `override` keyword cannot be used unless the parent was declared virtual. An `abstract` class is one that contains abstract methods, which have a signature and no body.[^s1]

The guide's marker example shows the pattern. A virtual `Marker` class defines virtual `write()` and `discount()` methods; `YellowMarker` and `RedMarker` each extend it and override `write()`, while `RedMarker` also adds a `computePrice()` method of its own. When a `YellowMarker` instance is stored in a variable typed as `Marker`, calling `write()` runs the subclass version and calling `discount()` runs the inherited parent version, which is polymorphism. A method that exists only on the subclass, such as `computePrice()`, is reachable only through a reference of the subclass type.[^s2]

A subclass reaches its parent with `super`. Inside an overriding method, `super.printName()` runs the parent's implementation before or after the child adds its own behaviour, and a subclass constructor can call `super(...)` with arguments to choose a specific parent constructor rather than the default one. Salesforce limits `super` to classes that extend a virtual or abstract class, and only inside methods marked `override`.[^s3]

The guide's extended class example combines these pieces in one listing. An abstract child class overrides a virtual parent method, declares an abstract method of its own, and adds a protected method that shares a name with a parent method but has a different signature, so it counts as a new method rather than an override. A concrete grandchild then implements the abstract method. Calling code can upcast an instance to a parent or interface type implicitly, and can test it with `instanceof` before casting it back down explicitly. Trying to construct the abstract class directly is shown as illegal.[^s4]

## Limits and gotchas

- One parent per class: `extends` takes exactly one class, so shared behaviour from several sources must come through interfaces or composition.[^s2]
- Overriding needs a virtual parent; the `override` keyword is rejected when the parent class was not declared `virtual`.[^s1]
- From API version 65.0, `abstract` and `override` methods must carry `protected`, `public` or `global`; leaving the modifier off makes them private and the class fails to compile.[^s2]
- From API version 61.0, a subclass instance method with the same signature as a parent private method no longer overrides it; classes saved at 60.0 or earlier keep the old overriding behaviour.[^s1]
- A subclass cannot narrow visibility when it overrides: the example notes that an override may not restrict the parent's access level.[^s4]
- Managed packages: once a global class ships in a Managed - Released version you cannot add abstract methods to it, new methods on a released virtual class must be virtual with a body, and subscribers cannot override public or protected virtual methods of a global class in an installed package.[^s1]
- Abstract classes cannot be instantiated; only a concrete subclass that implements every abstract method can be constructed.[^s4]

## When to use it (and when not)

Choose a virtual or abstract base class when several implementations need to share real code, such as a common `execute` skeleton with subclass-specific steps, because the parent supplies method bodies and subclasses override only what differs.[^s2] Prefer an interface when callers only need a contract and implementations share nothing, or when a class must satisfy several contracts at once, since a class can implement many interfaces but extend only one class.[^s1] Avoid deep hierarchies in packaged code: the restrictions on changing released global and virtual classes make a published base class hard to evolve.[^s1]

## Connections

Inheritance is a core part of the `kt:apex` language, so this node sits under it.[^s1] Its closest neighbour is `kt:apex-interfaces`: Apex pairs one class hierarchy with any number of implemented interfaces, and interfaces can themselves extend other interfaces.[^s2] Custom exception classes, covered in `kt:custom-exceptions`, are a common everyday use, since they extend the built-in `Exception` class, and the guide's example declares both a virtual and an abstract exception subclass.[^s4] Class declarations combine inheritance keywords with sharing keywords, which links this node to `kt:apex-security-with-sharing`.[^s1] Overridable base classes and polymorphic references underpin the layered designs of `kt:apex-enterprise-patterns` and enable test doubles in `kt:apex-mocks`, where a subclass stands in for a parent type.[^s2] The released-package restrictions tie the topic to `kt:second-generation-managed-packages`, and the behaviour changes at API versions 61.0 and 65.0 make it depend on `kt:api-version-lifecycle`, because a class's saved API version decides which rules apply.[^s1]

## Sources
[^s1]: Salesforce Developers, "Apex Developer Guide: Apex Class Definition" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_defining.htm (accessed 2026-12-03)
[^s2]: Salesforce Developers, "Apex Developer Guide: Extending a Class" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_extending.htm (accessed 2026-12-03)
[^s3]: Salesforce Developers, "Apex Developer Guide: Using the super Keyword" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_keywords_super.htm (accessed 2026-12-03)
[^s4]: Salesforce Developers, "Apex Developer Guide: Extended Class Example". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/connectapi/apex_classes_example.htm (accessed 2026-12-03)
