---
id: kt:cascading-integration-failure
type: Concept
title: Cascading Integration Failure
aliases: [cascading failure, integration cascading failure, retry storm, domino failure in integrations]
domain: integration
summary: >-
  A failure mode in which a slow or failing external system drags down the Salesforce org and the other systems that
  call it, because waiting callouts, blocked requests and repeated retries feed back into more load; it is contained
  with tight timeouts, fail-fast circuit breakers, bounded retries and asynchronous queuing.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:well-architected-framework]
related: [kt:circuit-breaker-pattern, kt:integration-error-handling-and-retry, kt:apex-continuations, kt:synchronous-callouts-from-triggers, kt:platform-events, kt:integration-monitoring-and-alerting]
relations:
  - {predicate: governedBy, object: kt:concurrent-long-running-apex-limit}
  - {predicate: dependsOn, object: kt:apex-callouts}
sources:
  - id: s1
    title: "Reliability (Salesforce Well-Architected)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/well-architected/guide/reliability.html
    type: official-docs
    accessed: 2026-12-23
  - id: s2
    title: "Callout Limits and Limitations (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm
    type: official-docs
    accessed: 2026-12-23
  - id: s3
    title: "App Development Without Limits: Concurrency"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-concurrency
    type: official-learning
    accessed: 2026-12-23
  - id: s4
    title: "Avoiding the Concurrent Request Limit via Synchronous Callout Optimization"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/engineering/2015/11/avoiding-the-concurrent-request-limit-via-synchronous-callout-optimization
    type: official-blog
    accessed: 2026-12-23
  - id: s5
    title: "Site Reliability Engineering, Chapter 22: Addressing Cascading Failures"
    publisher: Google / O'Reilly Media
    url: https://sre.google/sre-book/addressing-cascading-failures/
    type: textbook
    accessed: 2026-12-23
created: 2026-12-23
---

# Cascading Integration Failure

A **cascading integration failure** happens when trouble in one system spreads to the systems connected to it. Google's SRE book defines a cascading failure as one that grows over time through positive feedback: when one component fails, the load it was carrying shifts onto the rest, which then fail in turn, like dominoes.[^s5] In a Salesforce landscape the typical trigger is an external service that becomes slow rather than fully down. Salesforce's Well-Architected reliability guide tells architects to assume everything fails, and lists callout timeouts caused by slowing external services as one of the failures to expect.[^s1]

## How it spreads

The SRE book names server overload as the most common cause, with resource exhaustion (CPU, memory, threads, file descriptors) as the usual mechanism.[^s5] Retries make it worse: every failed call that is retried adds load to a system that is already struggling, and retries stacked at several layers multiply into many attempts per user action.[^s5]

On the platform, the damage shows up as blocked work. A Salesforce engineering blog post describes synchronous callouts as calls that hold a thread while they wait. When a chain of systems (a page, middleware, a backend, its database) slows down, the waits add up, threads pile up and users see the error that the concurrent requests limit was exceeded.[^s4] Trailhead adds that a slow responding external system causes problems because an org can run only a limited number of callouts at once, and that long-running API requests (over 20 seconds) are capped at 25 running at a time per org.[^s3] The current Apex Developer Guide notes that HTTP callout time is excluded from the timer for the org's long-running request limit, which applies to requests over 5 seconds, so a timed-out callout ties up its user and transaction budget even when it doesn't count toward that limit.[^s2]

## Limits that bound the blast radius (Winter '27)

The Winter '27 Apex Developer Guide sets these callout limits:[^s2]

- At most 100 callouts per Apex transaction.[^s2]
- Default callout timeout of 10 seconds; a custom timeout can range from 1 ms to 120,000 ms.[^s2]
- All callout timeouts in one transaction add up to a 120-second maximum.[^s2]
- No callout may follow pending work in the same transaction (DML, asynchronous Apex, scheduled Apex or sending email).[^s2]

Because the 120 seconds are shared, the reliability guide treats timeouts as a budget. It suggests 5–10 seconds for user-facing synchronous callouts, 30–60 seconds for background asynchronous ones, and the full 120 seconds only for batch work where no user is waiting.[^s1]

## How to contain it

- **Fail fast.** Set tight timeouts and catch the exception, so a dead dependency costs seconds instead of the maximum wait.[^s4]
- **Circuit breakers.** Count failures and stop calling a dependency once it is clearly failing. Well-Architected describes closed, open and half-open states, with state kept in Platform Cache and changes broadcast with Platform Events.[^s1]
- **Bounded, typed retries.** Back off exponentially (for example 1, 2, 4, then 8 seconds, capped); honour `Retry-After` on HTTP 429; don't retry other 4xx errors; and re-queue governor-limit failures asynchronously.[^s1]
- **Retry budgets and jitter.** Limit retries per request, cap retries server-wide, and add random jitter to backoff so clients don't retry in lockstep.[^s5]
- **Go asynchronous.** Move work off the synchronous path, as Trailhead recommends for concurrency problems, or use Continuations so Visualforce pages don't hold a request while waiting.[^s3][^s4]
- **Queue instead of block.** When an external system is down, queue requests through Platform Events rather than making users wait on it.[^s1]
- **Degrade gracefully.** Rank features by criticality and define a fallback for each, such as stale cached data, a default behaviour, a manual process or a retry queue.[^s1]

Load shedding and graceful degradation are the server-side answers in the SRE book: refuse or simplify work early instead of letting queues grow until everything times out.[^s5]

## Connections

This concept sits under **Integration Patterns** and the **Well-Architected Framework**, whose reliability guidance targets it directly.[^s1] The **Circuit Breaker Pattern** is the main defence against it, and **integration error handling and retry** decides whether retries help or amplify the failure.[^s1][^s5] It is bounded by the **concurrent long-running Apex limit**, the org-level ceiling that a pile-up of blocked requests hits first.[^s2][^s4] It depends on how **Apex callouts** are configured, especially timeouts.[^s2] **Apex Continuations** and **Platform Events** take waiting off the synchronous path, and **synchronous callouts from triggers** is an anti-pattern that makes it more likely.[^s1][^s4] **Integration monitoring and alerting** is how teams notice the slowdown before it spreads.[^s1]

## Sources

[^s1]: Salesforce Architects, "Reliability" (Salesforce Well-Architected). https://architect.salesforce.com/docs/architect/well-architected/guide/reliability.html (accessed 2026-12-23)
[^s2]: Salesforce Developers, "Callout Limits and Limitations" (Apex Developer Guide, Winter '27). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm (accessed 2026-12-23)
[^s3]: Trailhead, "App Development Without Limits: Concurrency". https://trailhead.salesforce.com/content/learn/modules/app-development-without-limits/app-development-without-limits-concurrency (accessed 2026-12-23)
[^s4]: Salesforce Developers Blog, "Avoiding the Concurrent Request Limit via Synchronous Callout Optimization" (2015). https://developer.salesforce.com/blogs/engineering/2015/11/avoiding-the-concurrent-request-limit-via-synchronous-callout-optimization (accessed 2026-12-23)
[^s5]: Mike Ulrich, "Addressing Cascading Failures", Site Reliability Engineering, ch. 22 (Google / O'Reilly, 2017). https://sre.google/sre-book/addressing-cascading-failures/ (accessed 2026-12-23)
