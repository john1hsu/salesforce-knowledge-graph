---
id: kt:apex-access-modifiers
type: Feature
title: Apex Access Modifiers
aliases: [Apex access modifier, private protected public global, global access modifier, Apex visibility modifiers, public vs global in Apex]
domain: development
summary: >-
  The Apex keywords private, protected, public and global, which control how far a class, method or
  variable is visible: within its class, to subclasses and inner classes, within its package or
  namespace, or to any Apex code anywhere.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-inheritance-and-virtual-classes, kt:apex-interfaces, kt:namespaceaccessible-annotation, kt:apex-static-and-instance-members, kt:apex-security-with-sharing]
relations:
  - {predicate: consumedBy, object: kt:second-generation-managed-packages}
  - {predicate: consumedBy, object: kt:apex-soap-web-services}
sources:
  - id: s1
    title: "Apex Developer Guide: Access Modifiers (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_access_modifiers.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s2
    title: "Apex Developer Guide: Apex Class Definition (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_defining.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "Apex Developer Guide: Best Practices for Using Global Apex in Managed Packages"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_manpkgs_global_best_practices.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s4
    title: "Second-Generation Managed Packaging Developer Guide: Namespace-Based Visibility for Apex Classes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev-dev2gp-namespace-visibility.html
    type: official-docs
    accessed: 2026-12-09
created: 2026-12-09
---

# Apex Access Modifiers

Apex lets developers mark methods and variables with one of four access modifiers: `private`, `protected`, `public` or `global`.[^s1] Classes take modifiers too. A top-level class must declare one (such as `public` or `global`), while an inner class may omit it and is then private to its enclosing code.[^s2] The modifiers resemble Java's, but Apex `public` is deliberately narrower, and that difference drives most design decisions around packaging.[^s1]

## The four levels

- **private**: visible only inside the class that defines it. This is the default for methods and variables with no modifier.[^s1]
- **protected**: visible to inner classes of the defining class and to classes that extend it; it applies only to instance methods and member variables.[^s1]
- **public**: visible to all Apex within one package or namespace, not to the whole world as in Java.[^s1]
- **global**: usable by any Apex that can reach the class, including subscriber code and SOAP API callers.[^s1]

Salesforce explains that Apex `public` was scoped to the application to discourage tightly joining separate applications; code that needs Java-style public reach must be `global`.[^s1] Methods declared in an interface take the interface's own modifier, which is either `public` or `global`.[^s1]

## Rules that couple class and member access

A member's visibility can't exceed its container's. Declaring a method or variable `global` forces the enclosing class to be `global`, and a `global` method or inner class forces the outer top-level class to be `global` as well.[^s1][^s2] Every class that contains a `webservice` method must also be declared `global`.[^s2] In unpackaged or no-namespace code, `public` Apex is treated as though it carried `@NamespaceAccessible`.[^s1]

Two versioned behaviours matter during upgrades. From API version 65.0, an `abstract` or `override` method must carry `protected`, `public` or `global`; leaving it unmarked makes it private and fails compilation.[^s1][^s2] From API version 61.0, a private method is no longer overridden by a same-signature instance method in a subclass, though earlier versions did override it.[^s2]

## Packaging: why global is a one-way door

In a managed package, `global` members form a public API that subscribers compile against, so after release Salesforce applies strict manageability rules.[^s3] Once a version is released, you can't delete or rename a global class, method, variable or enum. You also can't change a global method's parameters or return type, or downgrade `global` to a narrower modifier. Adding overloads and new enum values remains allowed.[^s3] Retiring a global member goes through `@Deprecated`, which only raises compile-time warnings for subscribers and can't be removed after release.[^s3] For released global classes, you can't later add an abstract method. Any method added to a virtual global class must also be virtual and implemented.[^s2]

The guide's advice is to use `global` sparingly. Keep global classes as thin entry points that delegate to public implementation classes, and prefer parameter objects over long primitive signatures.[^s3] The Access Modifiers page says the same in one line: use global "rarely, if at all."[^s1]

## Sharing code across packages in one namespace

Second-generation managed packages that share a namespace can't see each other's plain `public` Apex. Annotating it with `@NamespaceAccessible` exposes it to sibling packages without making it global.[^s4] Unlike `global`, that annotation can be added or removed even on released code, provided no dependent package or installed subscriber version would break.[^s4] It can't be placed on `@AuraEnabled` or `@InvocableMethod` methods. An annotated public or protected member also needs a defining class that is either global or public and namespace-accessible.[^s4]

## When to use which

Default to `private` and widen only when a caller needs access. Use `protected` for extension points in virtual or abstract base classes, and `public` for in-org code and for code shared within a single package.[^s1] Use `public` plus `@NamespaceAccessible` across packages in the same namespace, and reserve `global` for deliberate external contracts: subscriber-facing APIs, SOAP `webservice` methods and similar entry points.[^s3][^s4]

## Connections

Access modifiers are part of the core `kt:apex` language. They interact with `kt:apex-inheritance-and-virtual-classes`, where `protected`, `virtual` and `override` define extension points, and with `kt:apex-interfaces`, whose methods inherit the interface's access level.[^s1][^s2] `kt:namespaceaccessible-annotation` sits between `public` and `global` for `kt:second-generation-managed-packages`.[^s4] The `global` requirement for `webservice` methods links this node to `kt:apex-soap-web-services`.[^s2] Visibility modifiers are independent of record access. The `kt:apex-security-with-sharing` keywords control which records a class can see, not which code can call it.[^s2] `kt:apex-static-and-instance-members` combine with these modifiers on each member declaration.[^s1]

## Sources
[^s1]: Salesforce Developers, "Apex Developer Guide: Access Modifiers" (Winter '27, API version 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_access_modifiers.htm (accessed 2026-12-09)
[^s2]: Salesforce Developers, "Apex Developer Guide: Apex Class Definition" (Winter '27, API version 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_defining.htm (accessed 2026-12-09)
[^s3]: Salesforce Developers, "Best Practices for Using Global Apex in Managed Packages". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_manpkgs_global_best_practices.htm (accessed 2026-12-09)
[^s4]: Salesforce Developers, "Namespace-Based Visibility for Apex Classes in Second-Generation Managed Packages". https://developer.salesforce.com/docs/platform/pkg2-dev/guide/sfdx-dev-dev2gp-namespace-visibility.html (accessed 2026-12-09)
