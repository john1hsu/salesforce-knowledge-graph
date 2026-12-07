---
id: kt:namespaceaccessible-annotation
type: Feature
title: NamespaceAccessible Annotation
aliases: ["@NamespaceAccessible", NamespaceAccessible, "@namespaceAccessible", namespace-accessible Apex]
domain: development
summary: >-
  The Apex @NamespaceAccessible annotation, which exposes public Apex classes, methods, interfaces and properties in one
  package to other packages that share the same namespace, without making them global and visible to subscribers.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:package-dependencies, kt:apex-interfaces, kt:invocable-apex-actions]
relations:
  - {predicate: consumedBy, object: kt:second-generation-managed-packages}
  - {predicate: consumedBy, object: kt:unlocked-packages}
  - {predicate: dependsOn, object: kt:namespace-registry}
sources:
  - id: s1
    title: "Apex Developer Guide (Winter '27): NamespaceAccessible Annotation"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_annotation_NamespaceAccessible.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Second-Generation Managed Packaging Developer Guide: Namespace-Based Visibility for Apex Classes in Second-Generation Managed Packages"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.pkg2_dev.meta/pkg2_dev/sfdx_dev_dev2gp_namespace_visibility.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "Salesforce DX Developer Guide: Namespace-Based Visibility for Apex Classes in Unlocked Packages"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.sfdx_dev.meta/sfdx_dev/sfdx_dev_unlocked_namespace_visibility.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "Apex Developer Guide (Winter '27): Access Modifiers"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_access_modifiers.htm
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# NamespaceAccessible Annotation

`@NamespaceAccessible` is an Apex annotation that makes `public` Apex in one package usable by other packages that share the same namespace. Without it, the classes, methods, interfaces, properties and abstract classes of a second-generation managed package are invisible to sibling packages, even when those packages carry the identical namespace prefix.[^s1] It exists because Apex `public` is narrower than Java `public`: it means visible to all Apex within the same package, not to everything in the org.[^s4] The Winter '27 (API 68.0) Apex Developer Guide still documents the annotation, along with the rules that control where it can be placed.[^s1]

## How it works

Apex has four access levels. `private` (the default) limits an item to its defining class, `protected` adds inner classes and subclasses, `public` covers the package, and `global` exposes the item to any Apex that can see the class, including subscriber code outside the package and SOAP API callers.[^s4] `@NamespaceAccessible` adds a step between `public` and `global`: the code is shared across the publisher's own packages in one namespace, but subscribers still cannot call it. `global` Apex does not need the annotation, since it is already visible everywhere.[^s1]

The same rule applies to unlocked packages that use a namespace.[^s3] In a package with no namespace, `public` code behaves as if it were already namespace accessible.[^s4] The DX guide adds that a Lightning component outside such a package, whether from another package or built in the org, can call a public Apex method installed from a no-namespace unlocked package, because for Apex method access that package is treated like an unmanaged one.[^s3]

Placement follows the enclosing scope. For a `public` or `protected` variable or method to be reachable, its defining class must itself be `global` or `public` with the annotation, and the same holds for the enclosing class of a public or protected inner class.[^s1] On a `public` interface the annotation applies to every member, and individual interface members cannot be annotated on their own.[^s1] The documented example shows a class with one annotated constructor that other packages can use and an unannotated constructor that stays package-private.[^s2]

## Limits and gotchas

- **Not for Lightning or Flow entry points.** The annotation cannot be placed on `@AuraEnabled` or `@InvocableMethod` methods.[^s1][^s2]
- **No cross-package component calls.** Since API 47.0, an Aura or LWC component in one package cannot call an Apex method in another package of the same namespace; an `@AuraEnabled` method can call a namespace-accessible method in a sibling package.[^s1]
- **Stricter enforcement since API 50.0.** Scope and accessibility rules are enforced on annotated variables, methods, inner classes and interfaces from API 50.0 onward.[^s1]
- **Removable, but with care.** It can be added or removed at any time, even on released managed code, but removing it can break dependent packages.[^s1]
- **Installed versions matter.** Publishers should make sure no customer keeps a version installed that would fail to compile after an upgrade that adds or removes the annotation is pushed.[^s2]

## When to use it (and when not)

Use it when a product is split into several packages under one namespace, such as a core package and extensions that depend on it, and the extensions need the core's service classes without those classes becoming part of the public API that subscribers can call.[^s2][^s4] Salesforce advises using `global` sparingly, because dependencies across applications are hard to maintain; the annotation lets internal sharing grow without adding to that contract.[^s4] It is the wrong tool when subscribers or code in another namespace must call the code, which needs `global`, or when a sibling package's Lightning component needs a server method, which has to live in the component's own package.[^s1]

## Connections

The annotation is part of the **Apex** access model and is mainly consumed by **second-generation managed packages** and namespaced **unlocked packages**, the two package types whose code can share a namespace.[^s2][^s3] It depends on the **namespace registry**, since only packages linked to the same registered namespace count as siblings.[^s2] It is the code-sharing mechanism behind **package dependencies** within one namespace.[^s1] Its all-or-nothing behaviour on **Apex interfaces** shapes how shared contracts are designed, and its ban on `@InvocableMethod` keeps **invocable Apex actions** out of its scope.[^s1]

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide (Winter '27): NamespaceAccessible Annotation". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_annotation_NamespaceAccessible.htm (accessed 2026-12-07)
[^s2]: Salesforce Developers, "Second-Generation Managed Packaging Developer Guide: Namespace-Based Visibility for Apex Classes in Second-Generation Managed Packages". https://developer.salesforce.com/docs/atlas.en-us.264.0.pkg2_dev.meta/pkg2_dev/sfdx_dev_dev2gp_namespace_visibility.htm (accessed 2026-12-07)
[^s3]: Salesforce Developers, "Salesforce DX Developer Guide: Namespace-Based Visibility for Apex Classes in Unlocked Packages". https://developer.salesforce.com/docs/atlas.en-us.264.0.sfdx_dev.meta/sfdx_dev/sfdx_dev_unlocked_namespace_visibility.htm (accessed 2026-12-07)
[^s4]: Salesforce Developers, "Apex Developer Guide (Winter '27): Access Modifiers". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_access_modifiers.htm (accessed 2026-12-07)
