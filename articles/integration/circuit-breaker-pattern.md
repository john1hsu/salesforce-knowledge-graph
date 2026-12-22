---
id: kt:circuit-breaker-pattern
type: Pattern
title: Circuit Breaker Pattern
aliases: [circuit breaker, integration circuit breaker, Apex circuit breaker]
domain: integration
summary: >-
  A resilience pattern that stops Salesforce from calling an external system after repeated failures, fails fast while
  the "circuit" is open, and lets a few test calls through later to detect recovery; on the platform its state is
  usually kept in Platform Cache.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:well-architected-framework]
related: [kt:integration-error-handling-and-retry, kt:apex-callouts, kt:platform-cache, kt:platform-events, kt:idempotent-integration-design, kt:integration-monitoring-and-alerting]
relations:
  - {predicate: dependsOn, object: kt:platform-cache}
  - {predicate: integratesWith, object: kt:platform-events}
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: mitigates, object: kt:cascading-integration-failure}
  - {predicate: integratesWith, object: kt:integration-error-handling-and-retry}
sources:
  - id: s1
    title: "Reliability (Salesforce Well-Architected)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/well-architected/guide/reliability.html
    type: official-docs
    accessed: 2026-12-22
  - id: s2
    title: "Callout Limits and Limitations (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Platform Cache Considerations (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_platform_cache_limitations.htm
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Circuit Breaker pattern (Azure Architecture Center)"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker
    type: partner
    accessed: 2026-12-22
  - id: s5
    title: "Circuit breaker pattern (AWS Prescriptive Guidance, Cloud design patterns)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/circuit-breaker.html
    type: partner
    accessed: 2026-12-22
created: 2026-12-22
---

# Circuit Breaker Pattern

The circuit breaker pattern stops a caller from repeatedly calling a remote service that keeps failing or timing out, and detects when that service works again.[^s5] Instead of retrying an operation that is likely to fail, the breaker blocks access for a while once failures cross a threshold.[^s4] AWS credits Michael Nygard's book *Release It!* with popularizing the pattern.[^s5] Salesforce's Well-Architected Reliability guide recommends it for integrations: it lists circuit breakers among the measures that contain the blast radius of a failure, and tells architects to use them to detect failing integrations.[^s1]

## How it works

A breaker wraps calls to one dependency and moves between three states.[^s1][^s4]

- **Closed:** calls pass through and failures are counted; when failures in a time window exceed a threshold, the breaker opens and starts a timer.[^s4]
- **Open:** calls fail at once without reaching the remote system, so the caller can take a fallback path.[^s4]
- **Half-open:** after the timer expires, a limited number of trial calls go through; enough successes close the breaker, and any failure reopens it.[^s4]

Retry and circuit breaker solve different problems. Retry suits faults expected to clear soon; the breaker prevents calls that are likely to fail. They combine well: retries go through the breaker and stop when it reports a fault that isn't transient.[^s4] AWS's sample design retries with exponential backoff before it opens the circuit.[^s5]

## Implementing it on Salesforce

Apex has no built-in breaker, so the state must live somewhere every transaction can read. The Reliability guide recommends Platform Cache for the breaker state and Platform Events for the surrounding flow.[^s1] Org cache supports concurrent reads and writes from many simultaneous Apex transactions, which suits a shared failure count or an "open until" timestamp.[^s3] When a dependency is down, the guide says to queue requests through Platform Events rather than block users, and lists fallbacks: another data source, a default behavior, a manual process, or a queue for later retry.[^s1] Its graceful degradation guidance ranks features by criticality so that losing an optional integration doesn't take down a critical process.[^s1]

The breaker matters because Apex callouts are expensive to wait on. A transaction can make at most 100 callouts, the default timeout is 10 seconds, and the cumulative callout timeout per transaction is capped at 120 seconds.[^s2] A slow endpoint called without a breaker can therefore use up a user's request time and the transaction's callout budget on calls that were never going to succeed. The Reliability guide suggests 5–10 second timeouts for user-facing synchronous calls and 30–60 seconds for background work.[^s1]

## Limits and gotchas

- **Cache is not durable:** Platform Cache isn't persisted, misses can happen, and editing an Apex class can invalidate some or all of it.[^s3] Treat a missing entry as "closed" so a lost cache never blocks traffic.
- **Lost updates:** concurrent writes to the same key resolve with the last write winning arbitrarily, so failure counters are approximate.[^s3] Aim for a breaker that tolerates small counting errors.
- **Entry lifetime:** org cache values last at most 48 hours, which comfortably exceeds typical open-state timers.[^s3]
- **Scope each breaker:** don't merge errors from independent providers or endpoints into one breaker, or one failing system will block healthy ones.[^s4]
- **Not for everything:** Microsoft lists cases where a breaker adds little, such as event-driven flows that already use dead-letter queues, or when retries alone are enough.[^s4]
- **Admin control and logging:** both AWS and Microsoft advise letting an administrator force a breaker open or closed and logging calls rejected while it is open.[^s4][^s5]

## When to use it

Use a breaker for synchronous callouts to systems whose outages or latency would otherwise stall users or exhaust limits, especially when the caller would see timeouts from a slow callee.[^s5] For asynchronous, at-least-once flows, retry queues and dead-letter handling may be enough without one.[^s4]

## Connections

This node sits under **Integration Patterns** and the **Well-Architected Framework**, whose Reliability guide recommends it.[^s1] It depends on **Platform Cache** for shared state and integrates with **Platform Events** for queuing work while a dependency is down.[^s1][^s3] It works alongside **Integration Error Handling and Retry**: retries handle transient faults, while the breaker stops them when the fault persists.[^s4] It protects **Apex Callouts** and is governed by **Governor Limits**, notably the per-transaction callout and timeout limits.[^s2] Retried work must be **idempotent**, and an open breaker is a signal for **Integration Monitoring and Alerting**.[^s1][^s5] It mitigates **cascading integration failure**, where one failing system drags down the processes that call it.[^s1]

## Sources

[^s1]: Salesforce Architects, "Reliability", Salesforce Well-Architected. https://architect.salesforce.com/docs/architect/well-architected/guide/reliability.html (accessed 2026-12-22)
[^s2]: Salesforce Developers, "Callout Limits and Limitations", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_callouts_timeouts.htm (accessed 2026-12-22)
[^s3]: Salesforce Developers, "Platform Cache Considerations", Apex Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_platform_cache_limitations.htm (accessed 2026-12-22)
[^s4]: Microsoft Learn, "Circuit Breaker pattern", Azure Architecture Center. https://learn.microsoft.com/azure/architecture/patterns/circuit-breaker (accessed 2026-12-22)
[^s5]: Amazon Web Services, "Circuit breaker pattern", AWS Prescriptive Guidance. https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/circuit-breaker.html (accessed 2026-12-22)
