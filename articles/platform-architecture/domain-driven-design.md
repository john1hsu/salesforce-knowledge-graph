---
id: kt:domain-driven-design
type: ExternalConcept
title: Domain-Driven Design
aliases: [DDD, domain driven design, bounded contexts, ubiquitous language]
domain: platform-architecture
summary: >-
  A software design approach, introduced by Eric Evans, that shapes a system around a model of the business domain,
  using a shared ubiquitous language and splitting the model into bounded contexts; on Salesforce it guides org
  strategy, package boundaries and integration design.
release: "Winter '27"
status: concept
broader: [kt:software-architecture]
related: [kt:microservices-architecture, kt:org-strategy, kt:unlocked-packages, kt:platform-events, kt:event-driven-architecture]
relations:
  - {predicate: contrastsWith, object: kt:apex-enterprise-patterns}
  - {predicate: integratesWith, object: kt:mulesoft-anypoint-platform}
sources:
  - id: s1
    title: "Domain-Driven Design in Software Development: A Systematic Literature Review on Implementation, Challenges, and Effectiveness"
    publisher: "Özkan, Babur and van den Brand (Eindhoven University of Technology; Wageningen University and Research), arXiv:2310.01905"
    url: https://arxiv.org/html/2310.01905v4
    type: academic
    accessed: 2026-12-12
  - id: s2
    title: "Composing Complex Systems with Domain-Driven Design"
    publisher: Salesforce Architecture Blog
    url: https://www.salesforce.com/blog/composing-complex-systems-domain-driven-design/
    type: official-blog
    accessed: 2026-12-12
  - id: s3
    title: "Apex Enterprise Patterns: Domain & Selector Layers — Learn Domain Layer Principles"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/apex_patterns_dsl/apex_patterns_dsl_learn_dl_principles
    type: official-learning
    accessed: 2026-12-12
created: 2026-12-12
---

# Domain-Driven Design

Domain-driven design (DDD) is an approach to building software in which the code follows a model of the business domain that developers and domain experts work out together. It was pioneered by Eric Evans in his book *Domain-Driven Design: Tackling Complexity in the Heart of Software*, and a 2023 systematic review of 36 primary studies describes it as both a conceptual framework and a development approach.[^s1] Salesforce's Architecture Blog presents it as a way to keep large Salesforce solutions coherent as more teams and business areas share one platform.[^s2]

## Core ideas

DDD splits into **strategic** patterns, which decide how a large system is divided, and **tactical** patterns, which shape the model inside each part.[^s1]

- **Ubiquitous language**: one shared vocabulary for developers, experts and stakeholders, carried straight into the code.[^s1]
- **Bounded context**: a boundary inside which one model and one language apply; the same word can mean different things elsewhere.[^s1]
- **Context mapping**: describes how contexts relate, using patterns such as Shared Kernel, Customer/Supplier, Conformist and Anti-Corruption Layer.[^s1]
- **Tactical building blocks**: entities, value objects, aggregates, domain services and domain events; aggregates guard data integrity.[^s1]

Teams often find context boundaries with EventStorming, a workshop technique credited to Alberto Brandolini.[^s1] Domains themselves are classed as **core** (where the business differentiates), **supporting** or **generic**. In an IT service management example, Salesforce's architects treat incident management as core, knowledge management as supporting, and logging or notifications as generic.[^s2]

## Applying it on Salesforce

The Salesforce Architecture Blog maps bounded contexts onto concrete platform decisions:[^s2]

- **Org strategy**: context boundaries inform whether a domain belongs in a shared org or justifies a separate one.[^s2]
- **Packaging**: a volatile domain can live in its own unlocked package, and packages should not query each other's objects directly.[^s2]
- **Service interfaces**: cross-domain calls go through an Apex service layer or an interface, using dependency inversion instead of reaching into another domain's data.[^s2]
- **Integration**: Platform Events decouple domains, and an anti-corruption layer, for example built with MuleSoft, shields a model from external systems.[^s2]

The same post shows why language matters: "Employee" means one thing in HR and another in service management, so each context keeps its own definition.[^s2] It recommends naming services after business intent, such as an incident-resolution method rather than a generic case update, and recording each field's domain meaning in its metadata description.[^s2]

## Gotchas

DDD is not the same as the **Domain layer** in Apex Enterprise Patterns. That Trailhead unit builds on Martin Fowler's Domain Model pattern from *Patterns of Enterprise Application Architecture*, treats custom objects as the domain, and wraps trigger logic in domain classes from the open-source fflib library.[^s3] It is a useful tactical layer, but it does not cover bounded contexts or ubiquitous language.[^s3]

The research record is mixed. The review found that DDD improved modularity, maintainability and scalability, especially for microservices, which were the most-studied system type (16 of 36 studies).[^s1] It also reports that integration layers between contexts can become burdensome, that finding the right service boundaries is hard, that newcomers need extra onboarding time, and that 17 studies gave no concrete evaluation metrics.[^s1]

## When to use it

DDD pays off when several business areas share a complex system and their terms collide. It matters less for a small, single-team app. On a multi-cloud or multi-team Salesforce estate, the strategic patterns (contexts, context maps, core-domain focus) usually give more value than strict tactical modelling, because the platform's standard objects already supply much of the data model.[^s2][^s1]

## Connections

DDD is a branch of **software architecture**. Its bounded contexts are the usual way to cut **microservices architecture** into services, and the review highlights clear service boundaries as its main microservices benefit.[^s1] On Salesforce it informs **org strategy**, **unlocked packages** as context boundaries, and **Platform Events** and **event-driven architecture** for decoupling domains.[^s2] It **integrates with MuleSoft Anypoint Platform**, which can host an anti-corruption layer.[^s2] It **contrasts with Apex Enterprise Patterns**, whose "domain layer" shares the word but comes from Fowler's Domain Model pattern instead.[^s3]

## Sources

[^s1]: Özkan, Babur and van den Brand, "Domain-Driven Design in Software Development: A Systematic Literature Review on Implementation, Challenges, and Effectiveness", arXiv:2310.01905. https://arxiv.org/html/2310.01905v4 (accessed 2026-12-12)
[^s2]: Salesforce Architecture Blog, "Composing Complex Systems with Domain-Driven Design" (Jose Garcia Ponce, 2026). https://www.salesforce.com/blog/composing-complex-systems-domain-driven-design/ (accessed 2026-12-12)
[^s3]: Trailhead, "Apex Enterprise Patterns: Domain & Selector Layers — Learn Domain Layer Principles". https://trailhead.salesforce.com/content/learn/modules/apex_patterns_dsl/apex_patterns_dsl_learn_dl_principles (accessed 2026-12-12)
