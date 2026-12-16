---
id: kt:waterfall-delivery
type: Concept
title: Waterfall Delivery
aliases: [waterfall, waterfall model, waterfall methodology, waterfall project management, predictive delivery, plan-driven delivery, traditional project delivery]
domain: architecture-practice
summary: >-
  A plan-driven, sequential way of delivering a project in which each phase (plan, analyze, design, build, test,
  implement) is finished before the next starts, requirements are fixed up front and the product is delivered once at
  the end; on Salesforce programs it still fits fixed-scope, fixed-price or tightly governed work, often in a hybrid
  with agile.
created: 2026-12-12
release: "Winter '27"
status: concept
broader: [kt:application-lifecycle-management]
related: [kt:project-charter, kt:work-breakdown-structure, kt:change-control-board, kt:statement-of-work, kt:user-acceptance-testing, kt:cutover-plan, kt:hybrid-delivery]
relations:
  - {predicate: contrastsWith, object: kt:agile-delivery}
  - {predicate: alternativeTo, object: kt:scrum}
sources:
  - id: s1
    title: "Explore Project Management Methodologies (Project Management Essentials)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/explore-project-management-methodologies
    type: official-learning
    accessed: 2026-12-12
  - id: s2
    title: "Understand Why Salesforce Adopted Agile (Salesforce Agile Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-agile-basics/understand-why-salesforce-adopted-agile
    type: official-learning
    accessed: 2026-12-12
  - id: s3
    title: "Agile vs. Waterfall- Scope, Schedule and Cost"
    publisher: U.S. General Services Administration (GSA IT)
    url: https://tech.gsa.gov/guides/agilevs.waterfall_scope_schedule_and_cost/
    type: government
    accessed: 2026-12-12
  - id: s4
    title: "1.1.4 Waterfall and Agile (CA-Agile Project Resources)"
    publisher: California Department of Technology
    url: https://projectresources.cdt.ca.gov/agile/waterfall-and-agile/
    type: government
    accessed: 2026-12-12
  - id: s5
    title: "1.1.5 Selecting the Right Approach (CA-Agile Project Resources)"
    publisher: California Department of Technology
    url: https://projectresources.cdt.ca.gov/agile/selecting-the-right-approach/
    type: government
    accessed: 2026-12-12
---

# Waterfall Delivery

**Waterfall delivery** is the traditional, plan-driven way to run a project. Work moves through a fixed sequence of phases, and each phase must be complete before the next one begins.[^s3] Requirements are defined in detail at the start, planning and documentation are extensive, and the result is handed over in a single delivery at the end.[^s1] GSA describes it as "a sequential process of a series of activities or phases."[^s3]

## How it works

A typical waterfall lifecycle follows the pattern plan, analyze, design, build, test and implement, with deployment happening once, at the end.[^s4] Detailed long-term planning comes first and usually starts with a project charter; the scope is then fixed while time and resources are estimated against it.[^s4] Trailhead compares it to building a skyscraper: design, then blueprints, then ground-breaking, foundation and frame, each finished before the next starts.[^s1]

Key traits:

- **Up-front requirements.** All requirements are assumed to be known at the start and captured in a comprehensive project plan with a risk register.[^s1]
- **Change is controlled, not expected.** Trailhead notes that changes are avoided, and any change must be formally reviewed and approved.[^s1]
- **Late feedback.** The customer usually first sees the product at final delivery, and defects often surface only in end-of-project testing, when changes are most expensive.[^s3]
- **Defined roles and episodic stakeholder involvement.** Stakeholders are mainly involved at the beginning and the end, unlike agile teams that involve them every iteration.[^s4]
- **Single up-front investment.** Funding is committed once and spread over the timeline, rather than released in stages as increments prove value.[^s3]

## Strengths and weaknesses

Waterfall is structured and predictable, and it suits long, complex efforts where the path is well understood.[^s1] Its weaknesses are the flip side: little flexibility, documentation that adds no direct customer value, minimal stakeholder involvement and a real risk that the final deliverable disappoints the customer.[^s1] Because the outcome is fixed at the beginning, it struggles with complex work that depends on feedback, risk-taking or innovation.[^s2]

## When to use it

Trailhead suggests waterfall for small, predictable projects with fixed scope, time and cost that do not depend heavily on stakeholder feedback once started.[^s1] GSA says it can work well when requirements are routine and predictable, while agile fits large, cross-functional, complex products.[^s3] California's playbook adds that waterfall suits clearly defined, complete requirements, organizations that need structure and a detailed plan, and projects where quality matters more than speed.[^s5]

In Salesforce practice this maps to fixed-price statements of work, regulated or public-sector programs with formal stage gates, and tightly scoped data migrations or cutovers. Salesforce itself moved its product engineering to Scrum in 2006, but Trailhead notes that some Salesforce teams still use waterfall.[^s2]

## Hybrid approaches

Many programs blend the two. California's playbook describes a modular approach that keeps the waterfall lifecycle but splits scope into components shipped across several releases, making iterations of four weeks or less attainable and easing a move toward agile.[^s5] It also lists readiness questions, such as how likely requirements are to change and how often stakeholders can collaborate, to help choose an approach.[^s5]

## Connections

- **Broader:** `kt:application-lifecycle-management` — waterfall is one lifecycle model for planning, building, testing and releasing changes.[^s4]
- **Contrasts with:** `kt:agile-delivery` — agile fixes time and resources and lets scope flex; waterfall fixes scope and estimates time and resources.[^s4]
- **Alternative to:** `kt:scrum` — the agile framework Salesforce adopted in place of sequential delivery.[^s2]
- **Related artifacts:** `kt:project-charter` opens the planning phase;[^s4] `kt:work-breakdown-structure` and `kt:statement-of-work` pin down the fixed scope; `kt:change-control-board` reviews the formal change requests the model relies on;[^s1] `kt:user-acceptance-testing` and `kt:cutover-plan` belong to the test and implement phases.

## Sources

[^s1]: Trailhead, "Explore Project Management Methodologies."
[^s2]: Trailhead, "Understand Why Salesforce Adopted Agile."
[^s3]: GSA IT, "Agile vs. Waterfall- Scope, Schedule and Cost."
[^s4]: California Department of Technology, "Waterfall and Agile."
[^s5]: California Department of Technology, "Selecting the Right Approach."
