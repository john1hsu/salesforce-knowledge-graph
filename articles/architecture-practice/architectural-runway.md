---
id: kt:architectural-runway
type: ExternalConcept
title: Architectural Runway
aliases: [architecture runway, runway (SAFe)]
domain: architecture-practice
summary: >-
  The existing technical foundation (platforms, shared services, frameworks and infrastructure) that lets teams build
  the next increment of high-priority features without disruptive redesign; a Scaled Agile Framework term that
  Salesforce programs use for the platform groundwork laid ahead of feature delivery.
release: "Winter '27"
status: concept
broader: [kt:agile-delivery, kt:scaled-agile-framework]
related: [kt:architecture-roadmaps, kt:product-backlog-management, kt:proof-of-concept, kt:salesforce-architect, kt:well-architected-framework]
relations:
  - {predicate: mitigates, object: kt:technical-debt-in-salesforce}
  - {predicate: dependsOn, object: kt:non-functional-requirements}
sources:
  - id: s1
    title: "Architectural Runway"
    publisher: Scaled Agile, Inc.
    url: https://www.scaledagileframework.com/architectural-runway
    type: partner
    accessed: 2026-12-05
  - id: s2
    title: "10 Recommended Practices for Achieving Agile at Scale"
    publisher: Carnegie Mellon University Software Engineering Institute (Ozkaya, Nord)
    url: https://www.sei.cmu.edu/blog/10-recommended-practices-for-achieving-agile-at-scale/
    type: academic
    accessed: 2026-12-05
  - id: s3
    title: "Agile and Architecture Practices for Rapid Delivery"
    publisher: Carnegie Mellon University Software Engineering Institute (Bellomo, Ozkaya, Nord)
    url: https://sei.cmu.edu/blog/agile-and-architecture-practices-for-rapid-delivery
    type: academic
    accessed: 2026-12-05
  - id: s4
    title: "Make Solutions Adaptable (Salesforce Well-Architected)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-well-architected/make-solutions-adaptable
    type: official-learning
    accessed: 2026-12-05
created: 2026-12-05
---

# Architectural Runway

Architectural runway is the stock of existing technical infrastructure that allows a delivery organization to implement its highest-priority near-term features without redesign that would delay them. In the Scaled Agile Framework (SAFe), runway exists when the platforms already contain enough code and infrastructure to support the features planned for the coming Program Increment; keeping it there takes continual investment in refactoring and extending those platforms.[^s1] Researchers at Carnegie Mellon's Software Engineering Institute describe the same practice as defining the architectural features teams will need early, sometimes at the organizational level as shared platforms or product lines, so that later iterations have the stability they need.[^s2]

The metaphor comes from burndown charts: a release train whose increments cannot "land" because foundations are missing misses its objectives.[^s1] On a Salesforce program the runway is the platform groundwork that feature teams build on, such as a settled data model, integration patterns, a trigger or automation framework, security model and environment pipeline.

## How runway is built

SAFe treats runway work as architectural epics that are split into architectural features. Each feature is implemented incrementally in the main code base by a release train, rather than as a long branch merged in one big bang, and each must finish within an increment so the system still runs at every increment boundary.[^s1] New infrastructure can be built behind the scenes and switched on for users later. For greenfield platforms, one or two teams build the first slice of infrastructure over a few iterations, sometimes with the System Architect acting as product owner, and feature teams then prove it with the first consumable features.[^s1]

The SEI guidance puts the architect in charge of ordering this work: which architectural features come first is decided by the architecturally significant quality-attribute requirements, and the runway is then extended continuously.[^s2] Eliciting quality-attribute scenarios while the runway is being built matters because quality problems found late in the lifecycle tend to cause significant rework and schedule delay.[^s2]

## Why runway gets consumed

Runway is not a one-off deliverable. SAFe lists four forces that use it up: agile teams move fast, product owners and managers press for features, technologies change and make architecture fragile, and customer needs shift quickly.[^s1] It argues that architecture investment must be continuous rather than occasional, and that larger systems with higher velocity need more runway.[^s1]

An SEI study of five organizations found a common pattern of high initial velocity followed by a slowdown caused by stability problems. It recommended making stability work visible to the business, monitoring technical debt, and planning releases with architectural considerations, so that teams neither over-build infrastructure nor neglect it.[^s3] The same study defines technical debt as degraded quality resulting from shortcuts, intended or not.[^s3]

## Using the idea on Salesforce programs

Salesforce's Well-Architected guidance frames the goal in its Adaptable pillar: solutions should be resilient and composable so that they evolve with the business. Composability depends on clear functional units, interoperability and packageability, informed by an understanding of where the business is heading.[^s4] Its resilience patterns include tying features to named releases on a roadmap and choosing release paths according to change risk, which is where runway items are scheduled alongside features.[^s4]

In practice this means slicing runway work small enough to deliver within each increment, proving a risky new foundation within a few iterations before many features depend on it, and keeping a technical roadmap that covers both short- and long-term issues.[^s1][^s3]

## Connections

Runway is a core idea of the `kt:scaled-agile-framework` and of agile delivery generally, which is why both are its broader nodes.[^s1] It is ordered by `kt:non-functional-requirements`, since quality-attribute needs decide which architectural features come first.[^s2] Continuous runway investment mitigates `kt:technical-debt-in-salesforce`, which otherwise accumulates as velocity outpaces stability.[^s3] Runway items are sequenced on `kt:architecture-roadmaps` and managed alongside features in `kt:product-backlog-management`; a `kt:proof-of-concept` is the usual way to prove a new foundation quickly.[^s1] The `kt:salesforce-architect` typically owns the runway, and the Adaptable pillar of the `kt:well-architected-framework` describes the resilient, composable end state it aims for.[^s2][^s4]

## Sources
[^s1]: Scaled Agile, Inc., "Architectural Runway". https://www.scaledagileframework.com/architectural-runway (accessed 2026-12-05)
[^s2]: Ozkaya and Nord, Carnegie Mellon SEI, "10 Recommended Practices for Achieving Agile at Scale" (2015). https://www.sei.cmu.edu/blog/10-recommended-practices-for-achieving-agile-at-scale/ (accessed 2026-12-05)
[^s3]: Bellomo, Ozkaya and Nord, Carnegie Mellon SEI, "Agile and Architecture Practices for Rapid Delivery" (2013). https://sei.cmu.edu/blog/agile-and-architecture-practices-for-rapid-delivery (accessed 2026-12-05)
[^s4]: Trailhead, "Make Solutions Adaptable". https://trailhead.salesforce.com/content/learn/modules/salesforce-well-architected/make-solutions-adaptable (accessed 2026-12-05)
