---
id: kt:saga-pattern
type: Pattern
title: Saga Pattern
aliases: [saga, sagas, saga distributed transactions pattern, compensating transactions pattern, long-lived transaction saga]
domain: integration
summary: >-
  A pattern for keeping data consistent across systems without a distributed transaction: a business process runs as
  a sequence of local transactions, and if a later step fails, compensating transactions undo the earlier ones; on
  Salesforce each step is an ordinary all-or-none transaction, coordinated by platform events or by middleware.
release: "Winter '27"
status: concept
broader: [kt:integration-patterns, kt:event-driven-architecture]
related: [kt:transactional-outbox-pattern, kt:integration-error-handling-and-retry, kt:event-ordering-and-duplicate-delivery, kt:enterprise-service-bus, kt:composite-api, kt:flow-orchestrator]
relations:
  - {predicate: integratesWith, object: kt:transactional-outbox-pattern}
  - {predicate: integratesWith, object: kt:platform-events}
  - {predicate: dependsOn, object: kt:idempotent-integration-design}
  - {predicate: contrastsWith, object: kt:transaction-control}
sources:
  - id: s1
    title: "SAGAS (Technical Report TR-070-87)"
    publisher: Princeton University Department of Computer Science (Garcia-Molina and Salem)
    url: https://www.cs.princeton.edu/research/techreps/598
    type: academic
    accessed: 2027-01-01
  - id: s2
    title: "Pattern: Saga"
    publisher: microservices.io (Chris Richardson)
    url: https://microservices.io/patterns/data/saga
    type: community
    accessed: 2027-01-01
  - id: s3
    title: "Saga distributed transactions pattern (Azure Architecture Center)"
    publisher: Microsoft
    url: https://learn.microsoft.com/en-us/azure/architecture/patterns/saga
    type: partner
    accessed: 2027-01-01
  - id: s4
    title: "Remote Process Invocation—Request and Reply (Integration Patterns and Practices)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_remote_process_invocation_state.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s5
    title: "Event-Driven Architecture (Salesforce Architects Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/event-driven
    type: official-docs
    accessed: 2027-01-01
  - id: s6
    title: "Event-Driven Software Architecture (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-intro-architecture.html
    type: official-docs
    accessed: 2027-01-01
created: 2027-01-01
---

# Saga Pattern

A **saga** keeps data consistent across several systems when a single ACID transaction can't span them. The business
process is split into a sequence of local transactions, one per system; if a step fails, **compensating transactions**
undo the changes the completed steps already made.[^s2][^s3] The idea comes from a 1987 Princeton technical report by
Hector Garcia-Molina and Kenneth Salem on long-lived transactions. It promised that either every transaction in the saga
completes, or compensating transactions repair the partial run.[^s1] In microservice and integration design, the saga
is the usual answer when a two-phase commit is not an option.[^s2]

## How it works

Steps fall into three kinds. **Compensable** steps can be undone by another transaction with the opposite effect; the
**pivot** step is the point of no return; and **retryable** steps after the pivot are idempotent, so they can be
repeated until they succeed.[^s3] Before the pivot, a failure is handled by compensating backwards; after it, by retrying
forwards, because compensating transactions might not always succeed either.[^s3]

Sagas are coordinated in one of two ways:[^s2][^s3]

- **Choreography:** each local transaction publishes an event that triggers the next step elsewhere; no central coordinator.[^s2]
- **Orchestration:** an orchestrator tells each participant which local transaction to run, and runs compensations on failure.[^s2]
- Choreography suits simple flows with few participants but risks cyclic dependencies and is hard to test end to end.[^s3]
- Orchestration suits complex flows and centralises tracking, but the orchestrator becomes a point of failure.[^s3]

## How it maps to Salesforce

Salesforce already gives each step a local transaction. In the request-and-reply pattern, changes are not committed in
Salesforce until the caller gets a successful response, and the caller can retry on error.[^s4] What the platform does
not give is a transaction across Salesforce and an ERP, billing or payment system. Salesforce's integration guide says
that keeping transactional integrity across calls to several systems is best served by middleware or by calling a
composite service.[^s4] In practice that makes middleware, such as an enterprise service bus, the natural saga
orchestrator.[^s4]

Choreographed sagas map to **platform events**. The event bus decouples producers from consumers, and producers don't
know which consumers will receive an event, so each system can react to the previous step's event and publish its own
result.[^s6] The Salesforce Architects guide names platform events and Change Data Capture as the preferred mechanisms
for event-driven work, and recommends Pub/Sub API for new patterns.[^s5] Each step must still publish its event
reliably, which is why the saga is often paired with a transactional outbox: a service must update its data and
publish its message atomically.[^s2]

## Limits and gotchas

- **No automatic rollback.** Every compensation is code you write, and a compensation itself can fail, so it needs retries and monitoring.[^s2][^s3]
- **No isolation.** Other transactions can see a saga's intermediate state, causing lost updates, dirty reads and fuzzy reads.[^s2][^s3]
- **Countermeasures.** Use semantic locks (such as a Pending status), commutative updates, rereading values before writing, or a pessimistic step order.[^s3]
- **Duplicates.** Salesforce notes it can't guarantee a call is made only once, so receivers should track unique message IDs and use upsert.[^s4]
- **Finite replay.** The Architects guide lists a three-day replay period for platform events, Change Data Capture and Pub/Sub API.[^s5]
- **Not for people waiting on screen.** The same guide says event-driven designs shouldn't serve processes that need an immediate, synchronous human response.[^s5]

## When to use it (and when not)

Use a saga when one business process, such as order to cash across Salesforce, an ERP and a payment gateway, must stay
consistent without tightly coupling the systems.[^s3] Avoid it when the steps are tightly coupled, when compensations
would run in earlier participants, or when the participants depend on each other in cycles.[^s3] If all the work lives
inside one Salesforce transaction, the platform's own all-or-none behavior is simpler than a saga.[^s4]

## Connections

The saga sits under `kt:integration-patterns` and `kt:event-driven-architecture`.[^s2][^s6] It integrates with
`kt:transactional-outbox-pattern`, which lets each step publish its event atomically, and with `kt:platform-events`,
the usual Salesforce channel for choreography.[^s2][^s5] It depends on `kt:idempotent-integration-design`, because
retryable steps and duplicate messages must be safe to repeat, and relates to `kt:event-ordering-and-duplicate-delivery`
and `kt:integration-error-handling-and-retry`.[^s3][^s4] It contrasts with `kt:transaction-control`, the single-org
all-or-none transaction that each saga step relies on.[^s4] Orchestrated sagas usually run in middleware such as an
`kt:enterprise-service-bus` or behind a `kt:composite-api`; inside one org, `kt:flow-orchestrator` coordinates
multi-step work but is not a cross-system transaction manager.[^s4][^s5]

## Sources

[^s1]: Garcia-Molina, H. and Salem, K., "SAGAS", Princeton University Department of Computer Science, TR-070-87 (1987). https://www.cs.princeton.edu/research/techreps/598 (accessed 2027-01-01)
[^s2]: microservices.io, "Pattern: Saga". https://microservices.io/patterns/data/saga (accessed 2027-01-01)
[^s3]: Microsoft, "Saga distributed transactions pattern", Azure Architecture Center. https://learn.microsoft.com/en-us/azure/architecture/patterns/saga (accessed 2027-01-01)
[^s4]: Salesforce Developers, "Remote Process Invocation—Request and Reply", Integration Patterns and Practices. https://developer.salesforce.com/docs/atlas.en-us.integration_patterns_and_practices.meta/integ/integ_pat_remote_process_invocation_state.htm (accessed 2027-01-01)
[^s5]: Salesforce Architects, "Event-Driven Architecture" decision guide. https://architect.salesforce.com/decision-guides/event-driven (accessed 2027-01-01)
[^s6]: Salesforce Developers, "Event-Driven Software Architecture", Platform Events Developer Guide. https://developer.salesforce.com/docs/platform/platform-events/guide/platform-events-intro-architecture.html (accessed 2027-01-01)
