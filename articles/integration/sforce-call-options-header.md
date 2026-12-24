---
id: kt:sforce-call-options-header
type: Feature
title: Sforce-Call-Options Header
aliases: [Call Options Header, CallOptions header, CallOptions SOAP header, Sforce-Call-Options, client ID header, defaultNamespace header]
domain: integration
summary: >-
  The request header (Sforce-Call-Options in REST and Bulk API 2.0, CallOptions in the Partner WSDL of SOAP API)
  that lets an integration name itself with a client string, which then shows up in log files such as API Total
  Usage, and set a defaultNamespace so unqualified managed-package field names resolve to that namespace.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:integration-monitoring-and-alerting]
related: [kt:api-total-usage-event-type, kt:namespace-registry, kt:second-generation-managed-packages]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: consumedBy, object: kt:bulk-api-2}
sources:
  - id: s1
    title: "Call Options Header (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/headers-calloptions.html
    type: official-docs
    accessed: 2026-12-24
  - id: s2
    title: "CallOptions (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_calloptions.htm
    type: official-docs
    accessed: 2026-12-24
  - id: s3
    title: "Sforce Call Options Header (Bulk API 2.0 and Bulk API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-asynch/guide/bulk-api-2-0-headers-sforce-call-options.html
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "API Total Usage (EventLogFile Supported Event Types, Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/eventlogfile-supported-event-types/object-eventlogfile-apitotalusage.html
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Sforce-Call-Options Header

The call options header is an optional request header that an API client sends to describe itself and to set a default namespace for the request. In REST API and Bulk API 2.0 it is the HTTP header `Sforce-Call-Options`; in SOAP API it is the `CallOptions` SOAP header, which is available only with the Partner WSDL.[^s1][^s2][^s3] It carries two settings, `client` and `defaultNamespace`, and changes nothing about limits or security. Its value to an architect is traceability and cleaner code for integrations that work with managed packages.[^s1][^s2]

## The two settings

- **client**: a string that identifies the client sending the request. The REST guide says the value appears in log files, so you can tell which client sent a request.[^s1] Bulk API 2.0 gives event log files as the example use.[^s3]
- **defaultNamespace**: a developer namespace prefix used as the default for the request, so field names from a managed package resolve without the prefix.[^s1][^s2]

In REST the settings are written as name=value pairs, for example `Sforce-Call-Options: client=caseSensitiveToken; defaultNamespace=battle`.[^s1] The Bulk API 2.0 guide shows the same pair separated by a comma instead of a semicolon.[^s3] With `defaultNamespace=battle`, a query that names `botID__c` resolves to the namespaced field `battle__botID__c`; if the query already includes the prefix, the response leaves it out.[^s1]

## Where it applies

On the REST side, the header is supported by the sObject Basic Information, sObject Rows, sObject Rows by External ID, Query, QueryAll and Search resources.[^s1] On the SOAP side, `defaultNamespace` applies to create, merge, query, queryAll, queryMore, retrieve, search, update and upsert, while `client` applies to those calls and many more, including login, delete, convertLead, the describe calls, getUpdated, getDeleted and getUserInfo.[^s2] Describe calls ignore `defaultNamespace` in every API that documents it.[^s1][^s2][^s3]

For SOAP, if no valid client name is given the platform uses the value 000000000009998, and a later call can override the client name.[^s2] The SOAP guide's sample code notes that the real client ID for a partner application is an API token that Salesforce provides after a security review.[^s2]

## How it shows up in monitoring

The API Total Usage event type records a client name for each SOAP, REST and Bulk API request, and its description says this includes values passed in the `Sforce-Call-Options` header.[^s4] That makes the header the simplest way to label traffic: when several integrations share an integration user or connected app, a distinct `client` value per integration lets you group API Total Usage events by client and find which one is consuming the API allocation.[^s4][^s1]

## Gotchas

- **SOAP needs the Partner WSDL.** The `CallOptions` header is not available to Enterprise WSDL clients.[^s2]
- **Bulk support is documented inconsistently.** The REST guide says `defaultNamespace` is not supported in Bulk API, while the Bulk API 2.0 guide documents both settings, so test it in your org before relying on it for bulk jobs.[^s1][^s3]
- **It is a label, not authentication.** Nothing in the documentation ties the `client` value to identity or access; a connected app and user still govern what the request can do.[^s1][^s2]
- **Separator differs by example.** Follow the syntax shown in the guide for the API you are calling, since the REST and Bulk API 2.0 examples use different separators.[^s1][^s3]

## Connections

The header sits under `kt:salesforce-apis` as a cross-API request option and under `kt:integration-monitoring-and-alerting` because its `client` value is how integrations make themselves identifiable in logs.[^s1][^s4] It is **consumed by** `kt:rest-api`, `kt:soap-api` (Partner WSDL only) and `kt:bulk-api-2`, each of which documents it.[^s1][^s2][^s3] It is **related** to `kt:api-total-usage-event-type`, which records the client value per request, and to `kt:namespace-registry` and `kt:second-generation-managed-packages`, because `defaultNamespace` exists to resolve field names that carry a managed package's namespace prefix.[^s4][^s1][^s2]

## Sources

[^s1]: Salesforce Developers, "Call Options Header", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/headers-calloptions.html (accessed 2026-12-24)
[^s2]: Salesforce Developers, "CallOptions", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_calloptions.htm (accessed 2026-12-24)
[^s3]: Salesforce Developers, "Sforce Call Options Header", Bulk API 2.0 and Bulk API Developer Guide. https://developer.salesforce.com/docs/platform/api-asynch/guide/bulk-api-2-0-headers-sforce-call-options.html (accessed 2026-12-24)
[^s4]: Salesforce Developers, "API Total Usage", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/platform/object-reference/references/eventlogfile-supported-event-types/object-eventlogfile-apitotalusage.html (accessed 2026-12-24)
