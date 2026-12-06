---
id: kt:apex-static-and-instance-members
type: Concept
title: Apex Static and Instance Members
aliases: [Apex static variables, Apex static methods, Apex instance variables, Apex initialization code, static initialization block in Apex, Apex constants]
domain: development
summary: >-
  The Apex distinction between members that belong to a class (static variables, methods and initialization blocks,
  allowed only in outer classes and scoped to a single transaction) and members that belong to each object instance.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-triggers, kt:trigger-framework-pattern, kt:recursive-save, kt:apex-inheritance-and-virtual-classes, kt:visualforce]
relations:
  - {predicate: dependsOn, object: kt:transaction-control}
  - {predicate: dependsOn, object: kt:namespaceaccessible-annotation}
sources:
  - id: s1
    title: "Apex Developer Guide: Static and Instance Methods, Variables, and Initialization Code (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/apex_classes_static.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "Apex Developer Guide: Using the final Keyword (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_keywords_final.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "Apex Developer Guide: Constants (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/langCon_apex_constants.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "Apex Developer Guide: Using the transient Keyword (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_keywords_transient.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s5
    title: "Apex Developer Guide: Class Variables (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_declaring_variables.htm
    type: official-docs
    accessed: 2026-12-06
created: 2026-12-06
---

# Apex Static and Instance Members

Every variable and method in an Apex class is either a **static** member, which belongs to the class itself, or an **instance** member, which belongs to each object created from the class. Static members are initialized when the class is loaded, while instance members are created anew for every object that is instantiated. A third kind of variable, the local variable, lives only inside the code block that declares it and must be initialized before it is used.[^s1]

## How it works

A class variable is declared with an optional access modifier, the optional `final` and `static` modifiers, a data type, a name and an optional initial value, for example `private static final Integer MY_INT;`.[^s5] Static methods behave as utility methods: they do not depend on the values of instance variables and cannot read them. Static members are reached through the class name, as in `MyClass.myStaticMethod()`; Apex does not allow them to be referenced through an object reference such as `myInstance.myStaticVariable`.[^s1]

Unlike Java, Apex allows static methods and static variables only in **outer** (top-level) classes. Inner classes may declare instance variables but have no static members, and an inner-class object has no implicit pointer back to an instance of its outer class.[^s1]

### Transaction scope

The defining Apex rule is that a static variable is static only for the duration of one transaction, not across the server or the org. Its value persists for the rest of that transaction and is reset when a new transaction begins.[^s1] The final-keyword page puts it the same way: non-final statics carry class-level state, for example between triggers, but are not shared across requests.[^s2]

Because statics are shared by all code running in the transaction, triggers fired by a single DML request can communicate through them, and a recursive trigger can check a class-level static flag to decide when to stop. The developer guide's example declares `public static boolean firstRun = true` in a helper class and has an Account trigger flip it after the first execution.[^s1] For Bulk API loads (API 21.0 and later), governor limits reset between the trigger invocations of one HTTP request, but static variables do not.[^s1]

### Initialization code

Apex supports Java-style initialization blocks. An instance block (a bare `{ ... }`) runs every time an object is created, before the constructor; a static block (`static { ... }`) runs only once, the first time the class is used. A class may contain any number of either kind, anywhere in its body, and they run in the order they appear in the file. Salesforce suggests a simple initializer in the declaration where possible, reserving blocks for complex set-up such as filling a static map.[^s1]

### Constants

A constant is a variable marked both `static` and `final`. A final variable can be assigned only once: a static final variable either where it is declared or in a static initialization block, and an instance final variable where declared, in an instance initialization block or in a constructor.[^s2] The constants page shows both styles, including a `static final` value assigned inside a `static { }` block by calling a static method.[^s3]

## Limits and gotchas

- A static declared directly inside a trigger does not keep its value between trigger contexts, such as before insert and after insert; declare it in a class instead.[^s1]
- Static variables are not transmitted as part of a Visualforce page's view state, so a controller cannot rely on them surviving a postback.[^s4]
- To keep an instance variable out of view state, mark it `transient`; that keyword applies to instance variables in serializable classes such as controllers, extensions, and Batchable or Schedulable classes.[^s4]
- A local variable named like a class (the guide uses `String`) hides that class, so later references to it fail to compile; local names resolve before class names.[^s1]
- Methods and classes are final by default and `final` cannot be applied to properties; use `virtual` to allow overriding.[^s2]

## When to use it (and when not)

Use static members for per-transaction state that several pieces of code must share, such as recursion guards in a trigger handler, cached describe or query results, and true constants. Use instance members for data tied to one object, such as a controller's page fields or a service object that is configured and then reused.[^s1] Do not use statics as a cache that outlives the transaction: they reset at every transaction boundary and are not shared across requests, so state that must survive a request has to be stored somewhere other than a static variable.[^s2] Also remember that a static Boolean recursion flag can suppress legitimate re-entry, for example on later chunks of a bulk load, because statics are not reset between those invocations.[^s1]

## Connections

Static and instance members are part of the class model of `kt:apex`, alongside the overriding rules described in `kt:apex-inheritance-and-virtual-classes`, which depend on methods being final unless declared virtual.[^s2] The transaction-scoped lifetime of statics ties them to `kt:transaction-control`, and it is the mechanism behind recursion guards in `kt:apex-triggers`, `kt:trigger-framework-pattern` handlers and the re-entry problems described in `kt:recursive-save`.[^s1] Their exclusion from view state, together with the `transient` keyword, shapes how `kt:visualforce` controllers hold data between requests.[^s4] Since API 50.0, scope and accessibility rules are enforced on members annotated with `kt:namespaceaccessible-annotation`.[^s5]

## Sources
[^s1]: Salesforce Developers, "Apex Developer Guide: Static and Instance Methods, Variables, and Initialization Code" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/apexcode/apex_classes_static.htm (accessed 2026-12-06)
[^s2]: Salesforce Developers, "Apex Developer Guide: Using the final Keyword" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_keywords_final.htm (accessed 2026-12-06)
[^s3]: Salesforce Developers, "Apex Developer Guide: Constants" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/langCon_apex_constants.htm (accessed 2026-12-06)
[^s4]: Salesforce Developers, "Apex Developer Guide: Using the transient Keyword" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_keywords_transient.htm (accessed 2026-12-06)
[^s5]: Salesforce Developers, "Apex Developer Guide: Class Variables" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_declaring_variables.htm (accessed 2026-12-06)
