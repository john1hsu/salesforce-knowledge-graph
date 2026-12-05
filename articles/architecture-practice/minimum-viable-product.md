---
id: kt:minimum-viable-product
type: Concept
title: Minimum Viable Product
aliases: [MVP, minimum lovable product, MLP, minimum valuable product]
domain: architecture-practice
summary: >-
  The smallest usable release of a product or feature that lets a team test, with real users, whether an idea
  delivers value before committing to a full build; on Salesforce programs it frames the first, deliberately narrow
  release scope, with the "minimum lovable product" variant raising the quality bar for that first release.
release: "Winter '27"
status: concept
broader: [kt:agile-delivery]
related: [kt:proof-of-concept, kt:product-backlog-management, kt:user-stories, kt:user-personas, kt:architecture-roadmaps, kt:success-metrics-and-kpis]
sources:
  - id: s1
    title: "Agile lexicon"
    publisher: 18F, U.S. General Services Administration
    url: https://guides.18f.org/agile/agile-lexicon
    type: government
    accessed: 2026-12-05
  - id: s2
    title: "Build the product (18F Product Guide)"
    publisher: 18F, U.S. General Services Administration
    url: https://guides.18f.org/product/deliver/build/
    type: government
    accessed: 2026-12-05
  - id: s3
    title: "Minimum Viable Product (MVP): Definition"
    publisher: Nielsen Norman Group
    url: https://nngroup.com/articles/mvp-definition
    type: community
    accessed: 2026-12-05
  - id: s4
    title: "Minimum Viable Product: How to Set Up Your MVP"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/minimum-viable-to-minimum-valuable-product/
    type: official-blog
    accessed: 2026-12-05
  - id: s5
    title: "Consider the Scope of Your Implementation (Implementation of Marketing Cloud Personalization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/implementation-of-marketing-cloud-personalization/consider-the-scope-of-your-implementation
    type: official-learning
    accessed: 2026-12-05
  - id: s6
    title: "The Minimum Lovable Product"
    publisher: Aha!
    url: https://www.aha.io/blog/the-minimum-lovable-product
    type: community
    accessed: 2026-12-05
created: 2026-12-05
---

# Minimum Viable Product

A **minimum viable product (MVP)** is the smallest usable thing a team can put in front of real users to start validating whether an idea is worth pursuing. 18F's agile lexicon defines it in those terms and places it as the first turn of the build–measure–learn cycle popularized by *The Lean Startup*.[^s1] Nielsen Norman Group describes it as the simplest version of a product or feature that lets a team judge whether users get meaningful value from it, and stresses that it is an experiment for gathering feedback rather than a finished product.[^s3] Salesforce's own small-business guidance frames it the same way: core features only, aimed at early adopters, with the main goal of getting feedback from real customers.[^s4]

## Why teams use it

The MVP exists to buy learning cheaply. Salesforce's guide lists validating demand before full-scale development, avoiding spend on features nobody wants, lowering financial risk, and keeping the option to pivot quickly.[^s4] NN/G warns that the real risk in product work is the cost of being wrong, not the cost of building, so faster build tools (including AI coding) do not remove the need to test value first.[^s3] 18F cautions that the term means different things to different people, so a team should agree explicitly on what its MVP is meant to prove.[^s1]

## How it is scoped and built

18F derives the MVP from the product roadmap by keeping only the "must haves" that deliver high value to end users, then breaks it into small, prioritized features written as user stories with acceptance criteria agreed before work starts.[^s2] Uncertain areas get time-boxed spikes, work is deployed every sprint, and completed increments are tested with users to confirm they meet real needs.[^s2] Salesforce's guide adds a plan–build–iterate sequence: define the problem and personas, prioritize features with MoSCoW, resist feature creep, prototype or wireframe first, then launch to early adopters, track engagement and satisfaction, and refine.[^s4]

NN/G separates two questions an MVP can test. A value hypothesis asks whether users want the thing at all and can often be tested with paper or clickable prototypes or a Wizard-of-Oz setup; a solution hypothesis asks whether a specific implementation delivers that value and usually needs live code plus analytics.[^s3] Each should have success criteria set in advance, and a poorly usable MVP ends up testing the interface instead of the idea.[^s3]

## MVP scope on Salesforce implementations

Salesforce programs often apply the idea to release scope rather than to a new market product. Trailhead's Marketing Cloud Personalization implementation unit offers an MVP tier: a small development effort for one specific use case on a short timeline, during which the customer team learns the development process from its partner so it can own later work.[^s5] It recommends that tier for teams new to web personalization, teams that must integrate other systems, or sites that change often, and contrasts it with larger "Implement for Today" and "Plan for Tomorrow" scopes that configure far more up front.[^s5] The same trade-off applies to most org rollouts: a narrow first release gets real usage data sooner, at the cost of deferring breadth to later increments.[^s5][^s2]

## Minimum lovable product and other critiques

The **minimum lovable product (MLP)** is a reaction to MVPs shipped as "barely enough". Aha!'s Brian de Haaff argued in 2013 that an MVP aims for adequacy rather than delight, and that the first release should instead be something customers love rather than merely tolerate.[^s6] NN/G makes a related point from the opposite direction: an MVP is not a stripped-down product launch, and teams should not read a weak minimal test as proof an idea has failed.[^s3] In practice the two framings agree that scope stays small while the slice that ships must be usable enough to give a fair test.[^s3][^s6]

## Gotchas

- Treating the MVP as a cheap version 1.0 instead of an experiment with stated hypotheses and success criteria.[^s3]
- Letting the label drift: write down what "MVP" means for this program before scoping.[^s1]
- Carrying throwaway shortcuts into production; 18F warns against piling up technical debt in code that will ship.[^s2]

## Connections

An MVP is a practice of **agile delivery** (`kt:agile-delivery`), built from the "must have" slice of the `kt:product-backlog-management` backlog and expressed as `kt:user-stories` with acceptance criteria.[^s2] It is cut from the `kt:architecture-roadmaps` that sequence later increments.[^s2] Scoping starts from `kt:user-personas` and the problem they face.[^s4] It differs from a `kt:proof-of-concept`, which tests technical feasibility in a disposable build, whereas an MVP is a usable release that tests user value.[^s1][^s3] Its success criteria and engagement metrics connect it to `kt:success-metrics-and-kpis`.[^s3][^s4]

## Sources

[^s1]: 18F, U.S. General Services Administration, "Agile lexicon". https://guides.18f.org/agile/agile-lexicon (accessed 2026-12-05)
[^s2]: 18F, U.S. General Services Administration, "Build the product (18F Product Guide)". https://guides.18f.org/product/deliver/build/ (accessed 2026-12-05)
[^s3]: Nielsen Norman Group, "Minimum Viable Product (MVP): Definition". https://nngroup.com/articles/mvp-definition (accessed 2026-12-05)
[^s4]: Salesforce, "Minimum Viable Product: How to Set Up Your MVP". https://www.salesforce.com/blog/minimum-viable-to-minimum-valuable-product/ (accessed 2026-12-05)
[^s5]: Trailhead, "Consider the Scope of Your Implementation (Implementation of Marketing Cloud Personalization)". https://trailhead.salesforce.com/content/learn/modules/implementation-of-marketing-cloud-personalization/consider-the-scope-of-your-implementation (accessed 2026-12-05)
[^s6]: Aha!, "The Minimum Lovable Product". https://www.aha.io/blog/the-minimum-lovable-product (accessed 2026-12-05)
