---
id: kt:callout-timeout-handling
type: Pattern
title: Callout Timeout Handling
aliases: [callout timeouts, Apex callout timeout handling, handling slow external services, fail-fast callouts]
domain: integration
summary: >-
  The design practice of choosing an explicit timeout for every outbound Salesforce callout, staying inside the
  per-transaction timeout budget, and deciding what happens when a remote system is slow or silent: fail fast,
  move the call off the user's thread, or retry safely.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:integration-error-handling-and-retry]
related: [kt:apex-callouts, kt:apex-continuations, kt:flow-http-callout, kt:circuit-breaker-pattern, kt:queueable-apex]
relations:
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: mitigates, object: kt:cascading-integration-failure}
  - {predicate: dependsOn, object: kt:idempotent-integration-design}
  - {predicate: integratesWith, object: kt:apex-continuations}
sources:
  - id: s1
    title: "Callout Limits and Limitations (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Asynchronous Callout Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_continuation_limits.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "Avoiding Apex Speeding Tickets (Concurrent Request Limits via Synchronous Callouts)"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2015/11/avoiding-the-concurrent-request-limit-via-synchronous-callout-optimization
    type: official-blog
    accessed: 2026-12-23
  - id: s4
    title: "Integration Patterns Overview (Salesforce Architects)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/fundamentals/integration-patterns
    type: official-docs
    accessed: 2026-12-23
  - id: s5
    title: "Integrations Are Easier Than Ever with Flow HTTP Callouts"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2023/integrations-are-easier-than-ever-with-flow-http-callouts
    type: official-blog
    accessed: 2026-12-23
created: 2026-12-23
---

# Callout Timeout Handling

Callout timeout handling is the practice of deciding, for each outbound call Salesforce makes to another system, how long the platform will wait for an answer and what it does when the answer doesn't come. A synchronous callout blocks the transaction until the remote side responds or the timeout expires, so a slow endpoint becomes a slow page, a stuck job or a failed transaction on the Salesforce side.[^s1][^s4] The decision sits inside the broader error-handling design for an integration: who detects the failure, whether the call is retried, and whether a retry is safe.[^s4]

## The limits that frame the design

Apex lets a transaction make up to 100 HTTP or API callouts. Each callout waits 10 seconds by default, and a custom timeout can be set anywhere from 1 millisecond to 120,000 milliseconds. The timeouts of all callouts in one transaction are added together and cannot exceed 120 seconds.[^s1] For HTTP callouts the value is set with `HttpRequest.setTimeout()`; for WSDL2Apex SOAP stubs it is the stub's `timeout_x` property, also in milliseconds.[^s1]

Two further rules shape where callouts can run. A callout can't follow pending work in the same transaction, such as uncommitted DML, enqueued asynchronous Apex or a queued email, though it can run before them.[^s1] And if the remote server doesn't honor an `Expect: 100-Continue` header with an HTTP/1.1 100 Continue reply, the callout times out.[^s1]

Continuations have their own budget: each continuation has a 120-second maximum timeout, and any timeout set on the individual `HttpRequest` or SOAP stub is ignored. A single continuation can run up to three callouts in parallel, and up to three can be chained.[^s2]

## Choosing a timeout

The default of 10 seconds is rarely the right value. The Salesforce engineering guidance is to fail fast: pick a tight timeout that reflects how quickly the remote service should normally answer (its example uses 5 seconds), catch the resulting exception, and tell the user rather than leaving them waiting.[^s3] A long timeout on a user-facing call holds the request open, and when one downstream service slows down, many waiting requests pile up and can push the whole org into request-limit errors. That is the cascading failure that circuit breakers and caching are also meant to stop.[^s3]

The Apex documentation now says that HTTP callout wait time is excluded from the timer for the org's limit on requests running longer than five seconds. Older blog posts that warn about callouts counting toward that limit predate this change.[^s1][^s3] Timeouts still matter, because they spend the 120-second transaction budget and the user's patience.[^s1]

## Where to put a slow call

- **User is waiting, remote system is fast:** a synchronous request-and-reply callout with a short timeout and a clear error message.[^s3][^s4]
- **User is waiting, remote system may be slow:** a continuation, so the request doesn't hold a thread while it waits.[^s4][^s2]
- **No one is waiting:** a fire-and-forget design, where control returns before the remote work finishes.[^s4]
- **Multi-step cross-system work:** orchestrate it in middleware to stay clear of Salesforce timeout and governor limits.[^s4]

## Timeouts and retries

A timeout is an unknown outcome: the remote system may have done the work and the reply was lost. In request-and-reply, errors go back to the caller, and Salesforce changes aren't committed until the caller gets a successful response, so the caller can retry.[^s4] Retrying is only safe when the remote operation is idempotent. Salesforce recommends tracking duplicates with a unique message ID, or upserting on a Salesforce record ID, so a repeated call doesn't create a second record.[^s4]

Flow HTTP Callout needs the same discipline in declarative form. The Admins blog suggests a Decision after the action that checks for a 2xx response and loops back to retry, with a warning not to build an endless loop if the API keeps failing.[^s5]

## Connections

This node sits under `kt:integration-patterns` and is one concrete part of `kt:integration-error-handling-and-retry`.[^s4] It is `governedBy` `kt:governor-limits`, which hold the callout count and 120-second cumulative cap, and it applies to `kt:apex-callouts` and `kt:flow-http-callout`.[^s1][^s5] It `integratesWith` `kt:apex-continuations` for long waits behind a user interface, and slow work without a waiting user moves to `kt:queueable-apex` or another async route.[^s2][^s4] Tight timeouts `mitigate` `kt:cascading-integration-failure`, alongside `kt:circuit-breaker-pattern`.[^s3] Safe retry after a timeout `dependsOn` `kt:idempotent-integration-design`.[^s4]

## Sources

[^s1]: Salesforce Developers, "Callout Limits and Limitations (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm (accessed 2026-12-23)
[^s2]: Salesforce Developers, "Asynchronous Callout Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_continuation_limits.htm (accessed 2026-12-23)
[^s3]: Salesforce Developers Blog, "Avoiding Apex Speeding Tickets (Concurrent Request Limits via Synchronous Callouts)". https://developer.salesforce.com/blogs/engineering/2015/11/avoiding-the-concurrent-request-limit-via-synchronous-callout-optimization (accessed 2026-12-23)
[^s4]: Salesforce Architects, "Integration Patterns Overview". https://architect.salesforce.com/fundamentals/integration-patterns (accessed 2026-12-23)
[^s5]: Salesforce Admins Blog, "Integrations Are Easier Than Ever with Flow HTTP Callouts". https://admin.salesforce.com/blog/2023/integrations-are-easier-than-ever-with-flow-http-callouts (accessed 2026-12-23)
