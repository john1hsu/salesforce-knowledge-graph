---
id: kt:http-semantics-rfc-9110
type: ExternalConcept
title: HTTP Semantics (RFC 9110)
aliases: [RFC 9110, HTTP Semantics, STD 97, HTTP methods and status codes, HTTP method idempotency]
domain: integration
summary: >-
  The IETF standard (RFC 9110, June 2022, STD 97) that defines what HTTP methods, status codes and header fields
  mean, independent of HTTP version. Salesforce's REST API, Apex REST services and Apex callouts follow its
  method and status-code semantics, with a few platform-specific codes such as 300 for ambiguous external IDs
  and 420 for Salesforce Edge routing failures.
release: "Winter '27"
status: concept
broader: [kt:data-integration]
related: [kt:conditional-request-headers, kt:idempotent-integration-design, kt:integration-error-handling-and-retry, kt:api-request-limits, kt:json]
relations:
  - {predicate: consumedBy, object: kt:rest-api}
  - {predicate: consumedBy, object: kt:apex-rest-services}
  - {predicate: consumedBy, object: kt:apex-callouts}
sources:
  - id: s1
    title: "RFC 9110: HTTP Semantics"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc9110.html
    type: standards-body
    accessed: 2026-12-26
  - id: s2
    title: "Status Codes and Error Responses (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/errorcodes.html
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "Apex REST Methods (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_rest_methods.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "HttpRequest Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_http_httprequest.htm
    type: official-docs
    accessed: 2026-12-26
created: 2026-12-26
---

# HTTP Semantics (RFC 9110)

**RFC 9110, "HTTP Semantics"** is the IETF Standards Track document (STD 97, June 2022, edited by R. Fielding, M. Nottingham and J. Reschke) that defines the meaning of HTTP: its methods, status codes, header fields and content negotiation.[^s1] It replaced RFC 7231, 7232, 7233, 7235 and several others, and pulled the rules that used to be spread across the HTTP/1.1 specs into one version-independent document.[^s1] Caching moved to RFC 9111 and HTTP/1.1 wire syntax to RFC 9112, so the same semantics apply whether a message travels over HTTP/1.1, HTTP/2 or HTTP/3.[^s1] For a Salesforce architect it is the contract behind every REST call into or out of the platform.

## Methods: safe and idempotent

RFC 9110 calls GET, HEAD, OPTIONS and TRACE **safe**, meaning essentially read-only.[^s1] It calls PUT, DELETE and the safe methods **idempotent**: sending the same request twice has the same intended effect as sending it once.[^s1] That property is what allows automatic retries. The standard says idempotent requests can be repeated after a connection failure, while a client should not automatically retry a non-idempotent request such as POST unless it knows the repeat is harmless.[^s1] PATCH is not defined in RFC 9110 itself; the standard points to RFC 5789 for partial updates.[^s1]

On the platform, the REST API returns 201 Created for a successful POST, 204 No Content for a successful DELETE, and 200, 201 or 204 for PATCH depending on the operation.[^s2] Apex REST services map methods to `@HttpGet`, `@HttpPost`, `@HttpPut`, `@HttpPatch` and `@HttpDelete` annotations; one class may have only one method per HTTP verb, and GET and DELETE handlers take no parameters because those requests carry no body.[^s3] For outbound callouts, `HttpRequest.setMethod` accepts DELETE, GET, HEAD, PATCH, POST, PUT and TRACE.[^s4]

## Status codes

The standard groups status codes into five classes: 1xx informational, 2xx success, 3xx redirection, 4xx client error and 5xx server error, and a client that meets an unknown code must treat it as the x00 code of its class.[^s1] Some distinctions matter in practice. A 401 means the request lacked valid credentials, while a 403 means the server understood the request and refuses it, so retrying with the same credentials is pointless.[^s1] A 409 signals a conflict with the resource's current state, and 412 means a request precondition such as If-Match evaluated to false.[^s1] A 503 means temporary overload or maintenance and may carry a `Retry-After` header giving a wait as seconds or an HTTP-date.[^s1]

Salesforce's REST API mostly follows these meanings but adds platform rules.[^s2]

- **401** means the session ID or OAuth token expired or is invalid; refresh the token and retry once.[^s2]
- **403 with REQUEST_LIMIT_EXCEEDED** means the org hit its API request limit, not a permission problem, so inspect `errorCode` before deciding.[^s2]
- **300 Multiple Choices** is returned when an external ID matches more than one record, and the body lists the matches.[^s2]
- **420** (nonstandard) means Salesforce Edge has no routing information for the host; **502** means Edge couldn't reach the instance.[^s2]
- **414** and **431** fire when the URI, or URI plus headers, exceeds 16,384 bytes.[^s2]

Error bodies are a JSON array of objects with `message`, `errorCode` and, where relevant, `fields`.[^s2]

Apex REST sets status codes automatically: 200 for a successful GET or non-void PATCH, 204 for a void PATCH, 405 when no method handles the verb, 406 or 415 for unsupported formats, and 400 or 500 for unhandled exceptions.[^s3] To return a deliberate code such as 201 or 409, set `RestContext.response.statusCode` yourself.[^s3] One gotcha: if heap is exceeded during serialization, Apex REST can return HTTP 200 with an error appended to the body, so clients shouldn't trust the status alone.[^s3]

## Design guidance

- Treat POST to Salesforce as non-idempotent: retry it only with an external ID upsert or another duplicate guard.[^s1][^s2]
- Retry 503 and network failures with backoff, honoring `Retry-After` when present; don't retry 400, 403 or 404 unchanged.[^s1][^s2]
- In outbound callouts, set an explicit timeout; `setTimeout` accepts 1 to 120,000 milliseconds.[^s4]
- Use the conditional headers (If-Match, If-Modified-Since) the standard defines to avoid lost updates and to skip unchanged data.[^s1][^s2]

## Connections

- **broader → Data Integration** (`kt:data-integration`): HTTP is the transport semantics under most point-to-point integration.[^s1]
- **consumedBy → REST API**, **Apex REST Services** and **Apex Callouts** (`kt:rest-api`, `kt:apex-rest-services`, `kt:apex-callouts`): the inbound API, custom inbound endpoints and outbound calls all speak RFC 9110 methods and codes.[^s2][^s3][^s4]
- **related → Conditional Request Headers** (`kt:conditional-request-headers`): Salesforce's implementation of the standard's precondition rules.[^s1][^s2]
- **related → Idempotent Integration Design** and **Integration Error Handling and Retry**: method idempotency and status classes decide what is safe to retry.[^s1]
- **related → API Request Limits** (`kt:api-request-limits`): surfaced as a 403 with REQUEST_LIMIT_EXCEEDED.[^s2]
- **related → JSON** (`kt:json`): the default content type of these exchanges and of Salesforce error bodies.[^s2]

## Sources

[^s1]: IETF, R. Fielding, M. Nottingham, J. Reschke (eds.), "RFC 9110: HTTP Semantics", June 2022. https://www.rfc-editor.org/rfc/rfc9110.html (accessed 2026-12-26)
[^s2]: Salesforce Developers, "Status Codes and Error Responses", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/errorcodes.html (accessed 2026-12-26)
[^s3]: Salesforce Developers, "Apex REST Methods", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_rest_methods.htm (accessed 2026-12-26)
[^s4]: Salesforce Developers, "HttpRequest Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_http_httprequest.htm (accessed 2026-12-26)
