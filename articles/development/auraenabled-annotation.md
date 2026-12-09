---
id: kt:auraenabled-annotation
type: Feature
title: AuraEnabled Annotation
aliases: ["@AuraEnabled", AuraEnabled, "@AuraEnabled(cacheable=true)", cacheable Apex method, Lightning Apex controller method]
domain: development
summary: >-
  The Apex @AuraEnabled annotation, which exposes a static Apex method to Lightning Web Components and Aura components
  as a server-side action, with optional cacheable, scope and continuation parameters that control client caching and
  long-running callouts.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:wire-service, kt:lightning-data-service, kt:apex-continuations, kt:namespaceaccessible-annotation, kt:apex-security-with-sharing]
relations:
  - {predicate: consumedBy, object: kt:lightning-web-components}
  - {predicate: consumedBy, object: kt:aura-components}
  - {predicate: dependsOn, object: kt:apex-user-mode}
  - {predicate: configuredVia, object: kt:permission-sets}
sources:
  - id: s1
    title: "Apex Developer Guide (Winter '27): AuraEnabled Annotation"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_annotation_AuraEnabled.htm
    type: official-docs
    accessed: 2026-12-09
  - id: s2
    title: "Lightning Web Components Developer Guide: Client-Side Caching of Apex Method Results"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/apex-result-caching.html
    type: official-docs
    accessed: 2026-12-09
  - id: s3
    title: "Lightning Web Components Developer Guide: Wire Apex Methods to Lightning Web Components"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/apex-wire-method.html
    type: official-docs
    accessed: 2026-12-09
  - id: s4
    title: "Lightning Web Components Developer Guide: Call Apex Methods Imperatively"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/apex-call-imperative.html
    type: official-docs
    accessed: 2026-12-09
  - id: s5
    title: "Lightning Web Components Developer Guide: Secure Apex Classes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/apex-security.html
    type: official-docs
    accessed: 2026-12-09
  - id: s6
    title: "Lightning Aura Components Developer Guide: AuraEnabled Annotation"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.lightning.meta/lightning/controllers_server_apex_auraenabled_annotation.htm
    type: official-docs
    accessed: 2026-12-09
created: 2026-12-09
---

# AuraEnabled Annotation

`@AuraEnabled` is the Apex annotation that turns a method into a server action that Lightning Web Components (LWC) and Aura components can call; Apex methods without it are not exposed to Lightning at all.[^s1] The Winter '27 (API 68.0) Apex Developer Guide documents it with two optional parameters, `cacheable` and `scope`, and versioned behaviour that changed at API 44.0 and 55.0.[^s1] In Aura it has a second role: on instance methods and properties it marks members as serializable when an object is returned from a server action, and Salesforce advises not mixing the two uses in one class.[^s6]

## How it works

A callable method must be `static` and either `public` or `global`.[^s3] Only static annotated methods can be called from client code; instance properties and getters or setters are not reachable that way.[^s6] An LWC imports the method from the `@salesforce/apex` module, naming the namespace, class and method, and then calls it in one of two ways.[^s3]

- **Wired.** `@wire` binds the method to a property or function, and the method must be annotated `@AuraEnabled(cacheable=true)`; the Lightning Data Service cache is checked before any server call.[^s3]
- **Imperative.** The component calls the imported function and gets a promise with a single response. This is required for any method that is not cacheable, including every method that inserts, updates or deletes records.[^s4]

Parameters go in as a JavaScript object whose property names match the Apex parameter names. For a wired call, a `null` value still invokes the method, while an `undefined` one does not.[^s3]

## Caching parameters

`cacheable=true` (API 44.0 and later) stores results on the client and replaces the old Aura `setStorable()` call; it is meant only for methods that read data.[^s1] A cacheable method must not change data.[^s2] Refresh timing is managed automatically in Lightning Experience and the mobile app, and the default can change, so code should not assume a fixed cache lifetime.[^s2] To reload wired data, call `refreshApex()` with the value the wire emitted; after changing records through an imperative call, call `notifyRecordUpdateAvailable()` because Lightning Data Service does not track imperatively provisioned data.[^s2] Adding `scope='global'` to a cacheable method (API 55.0 and later) enables a global cache.[^s1]

For Aura continuations, a method that returns a `Continuation` uses `continuation=true`, and combining it with caching is written with a space rather than a comma between the two parameters.[^s6]

## Limits and gotchas

- **No overloading.** From API 55.0, overloaded `@AuraEnabled` methods are not allowed, and the LWC guide warns that overload resolution is non-deterministic.[^s1][^s3]
- **Type restrictions.** Maps cannot be passed as parameters, and decimals longer than 15 digits are serialized as JSON strings.[^s3] Aura-called methods cannot use an Apex inner class as a parameter or return type.[^s6]
- **No namespace sharing.** An `@AuraEnabled` method referenced from Aura cannot also carry `@NamespaceAccessible`.[^s6]
- **Class access is required.** Since API 50.0 admins must grant access to classes containing `@AuraEnabled` methods; a user, including a guest, can call one only through a profile or permission set that includes the class.[^s6][^s5]
- **Treat it as a public endpoint.** Salesforce says each method should be handled like a web service that an attacker can call with any input.[^s6]

## Security model

From API 67.0 Apex runs in user mode by default, so object permissions, field-level security and sharing are enforced unless the code opts into system mode; at API 66.0 and earlier the default is system mode.[^s5] A class with no sharing keyword behaves as `with sharing`, but those keywords govern record access only, not object or field access.[^s5] The guide recommends `WITH USER_MODE` queries or `Security.stripInaccessible()` over older describe-based checks.[^s5]

## When to use it (and when not)

Use a cacheable method with `@wire` for read-only data that UI API and the standard wire adapters cannot supply, and an imperative call when the method writes data, when timing must be controlled, or when objects such as Task and Event are not supported by UI API.[^s4] Because cacheable results flow through the Lightning Data Service cache, wired Apex can sit alongside the standard data adapters without duplicating server calls.[^s3]

## Connections

The annotation is part of **Apex** and is consumed by **Lightning Web Components** and **Aura components**, which call annotated methods as server actions.[^s1] Cacheable methods feed the **wire service** and its **Lightning Data Service** cache.[^s3][^s2] Its default security depends on **Apex user mode** and on **with sharing** semantics, and class access is configured through **permission sets** or profiles.[^s5] It carries the `continuation` flag used by **Apex continuations**, and cannot be combined with the **NamespaceAccessible annotation** on Aura-referenced methods.[^s6]

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide (Winter '27): AuraEnabled Annotation". https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_annotation_AuraEnabled.htm (accessed 2026-12-09)
[^s2]: Salesforce Developers, "Lightning Web Components Developer Guide: Client-Side Caching of Apex Method Results". https://developer.salesforce.com/docs/platform/lwc/guide/apex-result-caching.html (accessed 2026-12-09)
[^s3]: Salesforce Developers, "Lightning Web Components Developer Guide: Wire Apex Methods to Lightning Web Components". https://developer.salesforce.com/docs/platform/lwc/guide/apex-wire-method.html (accessed 2026-12-09)
[^s4]: Salesforce Developers, "Lightning Web Components Developer Guide: Call Apex Methods Imperatively". https://developer.salesforce.com/docs/platform/lwc/guide/apex-call-imperative.html (accessed 2026-12-09)
[^s5]: Salesforce Developers, "Lightning Web Components Developer Guide: Secure Apex Classes". https://developer.salesforce.com/docs/platform/lwc/guide/apex-security.html (accessed 2026-12-09)
[^s6]: Salesforce Developers, "Lightning Aura Components Developer Guide: AuraEnabled Annotation". https://developer.salesforce.com/docs/atlas.en-us.264.0.lightning.meta/lightning/controllers_server_apex_auraenabled_annotation.htm (accessed 2026-12-09)
