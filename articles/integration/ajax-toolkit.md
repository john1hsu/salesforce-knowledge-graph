---
id: kt:ajax-toolkit
type: API
title: AJAX Toolkit
aliases: [Salesforce AJAX Toolkit, sforce.connection, connection.js, apex.js, sforce.apex.execute]
domain: integration
summary: >-
  A JavaScript wrapper around the SOAP API (connection.js, plus apex.js for Apex) that lets Visualforce pages and
  Classic onclick JavaScript buttons and links call the API and Apex web service methods from the browser using the
  current user's session; a legacy client-side option best kept to small amounts of data.
release: "Winter '27"
status: current
broader: [kt:soap-api, kt:salesforce-apis]
related: [kt:visualforce, kt:query-more-results, kt:email-header, kt:salesforce-classic, kt:quick-actions]
relations:
  - {predicate: consumedBy, object: kt:custom-buttons-and-links}
  - {predicate: dependsOn, object: kt:apex-soap-web-services}
  - {predicate: alternativeTo, object: kt:lightning-web-components}
sources:
  - id: s1
    title: "AJAX Toolkit Developer Guide (introduction)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-introducing.html
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "Connecting to the API (AJAX Toolkit Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-connecting.html
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "Embedding API Calls in JavaScript (AJAX Toolkit Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-embedding.html
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "Processing Results (AJAX Toolkit Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-results.html
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "Apex in AJAX (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_and_ajax.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s6
    title: "Embrace Lightning and Leave JavaScript Buttons Behind: Use Quick Actions, Custom Buttons, or Apex"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/lex_javascript_button_migration/javascript_button_alternatives
    type: official-learning
    accessed: 2026-12-26
created: 2026-12-26
---

# AJAX Toolkit

The AJAX Toolkit is a JavaScript library that wraps the SOAP API so browser code can call Salesforce directly. It is built on the partner WSDL and supports every SOAP API call, plus `runTests()` from Apex; its typical homes are Visualforce pages and custom onclick JavaScript buttons and links.[^s1] Salesforce's own guidance is to use it with small amounts of data for best performance.[^s1] A companion script, `apex.js`, extends it to call Apex.[^s5]

## How it works

Code loads `connection.js` from the org's `/soap/ajax/<version>/` path; the Winter '27 docs use version 68.0. In Visualforce the page then sets `sforce.connection.sessionId` from `{!GETSESSIONID()}`, while an onclick button pulls the script in with `{!requireScript(...)}`.[^s2] Loading the script creates the global `sforce.connection` object, which picks up the endpoint and manages the session, so no separate login step is needed. Visualforce pages with `showHeader="false"` on a site must set the site URL prefix before loading the script.[^s2] Calls made through the toolkit always use the latest version of installed packages.[^s2]

Calls can be synchronous, returning the result directly, as in `sforce.connection.query("Select Name, Id from User")`, or asynchronous. An asynchronous call takes a callback object with `onSuccess` and `onFailure` functions plus an optional `source` value that carries state into the callbacks. Salesforce recommends sending failures to `onFailure` and results to `onSuccess`, and making calls from the page's `onload` handler so the HTML renders first.[^s3]

Query results arrive in batches. Code either loops on the result's `done` flag and calls `sforce.connection.queryMore()` with the `queryLocator`, or uses the toolkit's `QueryResultIterator`, which hides that paging. For other calls, such as `create()`, the caller must batch records itself, up to 200 at a time, and check each result's `success` flag.[^s4]

## Calling Apex

With `/soap/ajax/68.0/apex.js` loaded as well, JavaScript can run anonymous Apex with `sforce.apex.executeAnonymous(script)` or call a `webservice` method with `sforce.apex.execute(className, methodName, params)`.[^s5] The Apex Developer Guide's example is a `global with sharing` class with `webservice static` methods. Parameters can be primitives, sObjects, or lists of either; a method with no parameters still needs `{}` as the third argument; and in a namespaced org the class name must carry the namespace prefix. Setting `sforce.debug.trace=true` opens a debug window.[^s5]

## Gotchas and when to use something else

- Performance: the toolkit runs in the browser over SOAP, and Salesforce recommends it for small amounts of data for best performance.[^s1]
- Paging is manual unless you use `QueryResultIterator`, and DML-style calls need client-side batching of at most 200 records.[^s4]
- Session-based: the toolkit reuses the page's session ID and manages it, so calls act as the signed-in user.[^s2]
- Lightning migration: Trailhead's migration module maps JavaScript-button use cases to Lightning alternatives that work in both Classic and Lightning Experience.[^s6]

Those alternatives are quick actions for presave validation, prefilled record creation and list-view mass actions; custom URL buttons for redirects; Visualforce quick actions; and Lightning web component actions for API calls, third-party integrations, confirmation and feedback screens.[^s6] Trailhead calls these alternatives better in most cases, so new Lightning work usually starts there, and the toolkit stays mainly for maintaining existing Visualforce pages and Classic buttons.[^s6]

## Connections

The toolkit is a client for the **SOAP API** within the wider **Salesforce APIs**, and it exposes SOAP headers such as **EmailHeader** in its own syntax.[^s1] It is consumed by **custom buttons and links** (onclick JavaScript) and by **Visualforce** pages, both mainly **Salesforce Classic** patterns.[^s2] Its `sforce.apex.execute` call depends on **Apex SOAP web services**, the `webservice` methods it invokes.[^s5] Its paging mirrors **query more results** in the SOAP API.[^s4] On Lightning, **quick actions** and **Lightning web components** are its recommended alternatives.[^s6]

## Sources

[^s1]: Salesforce Developers, "AJAX Toolkit Developer Guide" (introduction). https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-introducing.html (accessed 2026-12-26)
[^s2]: Salesforce Developers, "Connecting to the API" (AJAX Toolkit Developer Guide). https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-connecting.html (accessed 2026-12-26)
[^s3]: Salesforce Developers, "Embedding API Calls in JavaScript" (AJAX Toolkit Developer Guide). https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-embedding.html (accessed 2026-12-26)
[^s4]: Salesforce Developers, "Processing Results" (AJAX Toolkit Developer Guide). https://developer.salesforce.com/docs/platform/ajax/guide/sforce-api-ajax-results.html (accessed 2026-12-26)
[^s5]: Salesforce Developers, "Apex in AJAX" (Apex Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_and_ajax.htm (accessed 2026-12-26)
[^s6]: Trailhead, "Embrace Lightning and Leave JavaScript Buttons Behind: Use Quick Actions, Custom Buttons, or Apex". https://trailhead.salesforce.com/lex_javascript_button_migration/javascript_button_alternatives (accessed 2026-12-26)
