---
id: kt:apex-soap-web-services
type: Feature
title: Apex SOAP Web Services
aliases: [Apex SOAP API, webservice keyword, webservice methods, Apex web service methods, custom SOAP web service in Apex]
domain: integration
summary: >-
  The Apex capability for exposing static methods of a global class as custom SOAP web service operations using the
  webservice keyword, with a class-specific WSDL generated from Setup that external clients consume to call the code.
release: "Winter '27"
status: current
broader: [kt:apex, kt:salesforce-apis]
related: [kt:remote-call-in, kt:soap-api, kt:apex-callouts, kt:apex-testing, kt:apex-enums]
relations:
  - {predicate: alternativeTo, object: kt:apex-rest-services}
  - {predicate: dependsOn, object: kt:apex-security-with-sharing}
  - {predicate: dependsOn, object: kt:apex-schema-describe-methods}
  - {predicate: dependsOn, object: kt:soap-api}
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: contrastsWith, object: kt:apex-user-mode}
sources:
  - id: s1
    title: "Exposing Apex Methods as SOAP Web Services (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services.html
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Webservice Methods (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services-methods.html
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Considerations for Using the webservice Keyword (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services-methods-considerations.html
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Exposing Data with Webservice Methods (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services-methods-exposing.html
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Overloading Web Service Methods (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services-methods-overloading.html
    type: official-docs
    accessed: 2026-12-03
  - id: s6
    title: "Apex Web Services (Apex Integration Services)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apex_integration_services/apex_integration_webservices
    type: official-learning
    accessed: 2026-12-03
created: 2026-12-03
---

# Apex SOAP Web Services

Apex SOAP web services let an external application invoke Apex methods through SOAP, so custom server-side logic can be offered as web service operations rather than as a sequence of standard API calls.[^s1] A method is exposed by marking it with the `webservice` keyword; the Apex Developer Guide's example is a `webservice static` method inside a `global with sharing` class that creates a Contact for a given Account.[^s2]

## How it works

Trailhead summarises the recipe: declare the class `global`, then add `webservice` and `static` to each method that should be callable.[^s6] An administrator or developer generates the class's WSDL from Setup by opening **Apex Classes**, selecting the class and clicking **Generate WSDL**.[^s2] That WSDL is typically handed to the third-party developers, whose tooling turns it into a client so the methods can be called as web service operations.[^s6]

Calls must be authenticated. Because the class WSDL describes only the custom operations, Trailhead notes that clients also use the Enterprise or Partner WSDL of `kt:soap-api` for login, after which they call the custom endpoint with the resulting session.[^s6] The main benefit is that one request can run several operations on the server, which is faster than issuing many individual API calls from the client.[^s6]

Data structures can be exposed too. A `global` inner class can hold `webservice` member variables, which must not be `static`, so a structured object can be passed in or returned.[^s3] The guide's example passes such an `AccountInfo` object into a `createAccount` method and returns an Account.[^s3]

## Rules and restrictions

The `webservice` keyword has a narrower set of valid positions than most modifiers:

- It applies only to methods of top-level (outer) classes, never to a class itself or to an inner class's methods.[^s3]
- It cannot define an interface or an interface's methods and variables, and it cannot be used in a trigger.[^s3]
- Every class containing `webservice` methods must be `global`, and the methods themselves must be `static`.[^s3]
- The keyword behaves as an access modifier granting more access than `global`, so these methods are inherently global.[^s3]
- System-defined enums cannot be used in web service methods.[^s3]

Some Apex types have no SOAP equivalent. Maps, Sets, Pattern and Matcher objects, and Exception objects are not allowed as parameters or return values.[^s3] Overloading is also off the table: SOAP and WSDL handle it poorly, so two `webservice` methods with the same name in one class fail at compile time.[^s5] In managed package code, `webservice` methods and variables cannot be deprecated, which makes their signatures a long-lived public contract.[^s3]

## Security and gotchas

The documented default is permissive. Invoking a custom `webservice` method uses system context, so a caller with access to the method gets its full power regardless of object permissions, field-level security or sharing.[^s4] Sharing is enforced only when the class is declared `with sharing`, and object and field checks have to be coded explicitly, for example with `DescribeSObjectResult` and `DescribeFieldResult`.[^s4] Trailhead makes the same contrast: unlike the standard Salesforce APIs, these methods do not respect the user's object and field permissions.[^s6] The current guide's examples write data with `insert as user`, so the write itself runs in user mode instead of relying on the default.[^s2][^s3]

Several runtime behaviours catch integrators out:

- Requests from an AppExchange package granted "Restricted" access are denied, as are its `executeanonymous` calls.[^s3]
- Code saved at API version 15.0 or later throws a runtime error when a String value is too long for its field.[^s3]
- After a login with an expired or temporary password, calls return `INVALID_OPERATION_WITH_EXPIRED_PASSWORD` until the user resets it.[^s3]

Tests call the static method directly from an `@IsTest` class and assert on the result, as the guide's `SpecialAccountsTest` example does; no SOAP request is needed.[^s3]

## When to use it (and when not)

Choose a SOAP web service when the consumer is an enterprise stack that expects a typed WSDL contract and the logic should run as one server-side unit.[^s1][^s6] For JSON-oriented web and mobile clients, the Apex Developer Guide pairs this page with exposing Apex classes as REST web services.[^s1] If the client only needs record CRUD and queries, the standard SOAP API avoids custom code entirely.[^s6]

## Connections

This feature is part of `kt:apex` and one of the inbound entry points in `kt:salesforce-apis`; it is a custom-code way to implement `kt:remote-call-in`.[^s1] It is an `alternativeTo` `kt:apex-rest-services`, and it `dependsOn` `kt:soap-api` because clients log in with the Enterprise or Partner WSDL.[^s6] Its data access `dependsOn` the sharing keywords in `kt:apex-security-with-sharing` and on explicit checks with `kt:apex-schema-describe-methods`, and its system-context default `contrastsWith` `kt:apex-user-mode`.[^s4] Like all Apex it is `governedBy` `kt:governor-limits`.[^s1] It is the inbound counterpart to WSDL-based `kt:apex-callouts`, its enum rules tie it to `kt:apex-enums`, and its methods are verified through `kt:apex-testing`.[^s3]

## Sources

[^s1]: Salesforce Developers, "Exposing Apex Methods as SOAP Web Services (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services.html (accessed 2026-12-03)
[^s2]: Salesforce Developers, "Webservice Methods (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services-methods.html (accessed 2026-12-03)
[^s3]: Salesforce Developers, "Considerations for Using the webservice Keyword (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services-methods-considerations.html (accessed 2026-12-03)
[^s4]: Salesforce Developers, "Exposing Data with Webservice Methods (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services-methods-exposing.html (accessed 2026-12-03)
[^s5]: Salesforce Developers, "Overloading Web Service Methods (Apex Developer Guide)". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-web-services-methods-overloading.html (accessed 2026-12-03)
[^s6]: Trailhead, "Apex Web Services (Apex Integration Services)". https://trailhead.salesforce.com/content/learn/modules/apex_integration_services/apex_integration_webservices (accessed 2026-12-03)
