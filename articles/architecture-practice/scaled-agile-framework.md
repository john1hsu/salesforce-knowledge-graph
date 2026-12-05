---
id: kt:scaled-agile-framework
type: ExternalConcept
title: Scaled Agile Framework
aliases: [SAFe, SAFe 6.0]
domain: architecture-practice
summary: >-
  Scaled Agile, Inc.'s framework for running Lean and Agile practices across many teams, built around Agile
  Release Trains of 50-125 people that plan together each Planning Interval; Salesforce programs meet it when
  the customer's delivery organization runs on SAFe.
release: "Winter '27"
status: concept
broader: [kt:agile-delivery]
related: [kt:scrum, kt:kanban, kt:product-backlog-management, kt:value-stream-mapping, kt:salesforce-seasonal-releases, kt:architectural-runway]
relations:
  - {predicate: contrastsWith, object: kt:togaf}
sources:
  - id: s1
    title: "Posters (SAFe Big Picture configurations)"
    publisher: Scaled Agile, Inc.
    url: https://framework.scaledagile.com/posters
    type: partner
    accessed: 2026-12-04
  - id: s2
    title: "Team and Technical Agility Discipline"
    publisher: Scaled Agile, Inc.
    url: https://framework.scaledagile.com/team-and-technical-agility-discipline
    type: partner
    accessed: 2026-12-04
  - id: s3
    title: "PI Planning"
    publisher: Scaled Agile, Inc.
    url: https://framework.scaledagile.com/pi-planning/
    type: partner
    accessed: 2026-12-04
  - id: s4
    title: "Comparing Methods for Large-Scale Agile Software Development: A Systematic Literature Review (IEEE Transactions on Software Engineering 48(8), 2022)"
    publisher: University of Galway Research
    url: https://research.universityofgalway.ie/en/publications/comparing-methods-for-large-scale-agile-software-development-a-sy-4/
    type: peer-reviewed
    accessed: 2026-12-04
  - id: s5
    title: "Do Agile Scaling Approaches Make A Difference? An Empirical Comparison of Team Effectiveness Across Popular Scaling Approaches"
    publisher: arXiv (Verwijs and Russo, Aalborg University)
    url: https://arxiv.org/pdf/2310.06599
    type: academic
    accessed: 2026-12-04
  - id: s6
    title: "Understand Why Salesforce Adopted Agile (Salesforce Agile Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-agile-basics/understand-why-salesforce-adopted-agile
    type: official-learning
    accessed: 2026-12-04
created: 2026-12-04
---

# Scaled Agile Framework

The Scaled Agile Framework (SAFe) is a commercial framework, published by Scaled Agile, Inc., for applying Lean and Agile practices across many teams, a whole solution or an entire portfolio. Its current Big Picture is version 6.0, offered in four configurations.[^s1] It is not a Salesforce product. Salesforce teams meet it when a customer's IT or delivery organization already plans and funds work through SAFe, so the CRM program has to fit into that structure.[^s2][^s4]

## Configurations

SAFe is sized by choosing one of four configurations:[^s1]

- **Essential SAFe**: the most basic configuration, the minimum needed to run one train of teams.[^s1]
- **Large Solution SAFe**: for large, complex solutions that need several trains but not a portfolio layer.[^s1]
- **Portfolio SAFe**: adds portfolio-level strategy and funding for organizations with fewer, loosely coupled solutions.[^s1]
- **Full SAFe**: the most comprehensive configuration, usually for solutions built by hundreds of people or more.[^s1]

## Teams and Agile Release Trains

The basic unit is the Agile Team: a cross-functional group of ten or fewer people that works with SAFe Scrum, SAFe Team Kanban or a hybrid of the two.[^s2] Teams are grouped into an **Agile Release Train (ART)**, a long-lived team of teams that usually has 50-125 people and is organized around one or more value streams.[^s2] Each train has four key roles. Product Management owns what gets built, and the System Architect owns the technical direction. The Release Train Engineer acts as chief Scrum Master or coach for the train, and Business Owners hold accountability for business outcomes.[^s2]

The train runs on a shared cadence. Each Planning Interval (PI) begins with PI Planning, and teams show an integrated System Demo every iteration.[^s2] The PI ends with Inspect and Adapt, a structured problem-solving workshop, held around an Innovation and Planning iteration.[^s2] SAFe also expects built-in quality, meaning quality practices run during development rather than as a check before release.[^s2]

## PI Planning

PI Planning is a cadence-based event in which the whole ART aligns on a shared mission and vision. It is typically two days long and happens every 8-12 weeks, led by the Release Train Engineer.[^s3] Its outputs are committed PI objectives from each team and an ART planning board that shows when features will be delivered and where teams depend on each other.[^s3] On a Salesforce program, that board is where cross-team dependencies surface early: shared objects, integrations and the order of metadata deployments between teams working in the same org.[^s3][^s2]

## Evidence and gotchas

Research is more cautious than the framework's marketing. A systematic review in IEEE Transactions on Software Engineering compared SAFe, LeSS, Scrum-at-Scale, Disciplined Agile Delivery and the Spotify model. It found that the literature focuses on the commercial frameworks' practices more than on their principles.[^s4] A large survey of Agile teams found only small differences in team effectiveness between scaling approaches, too small to matter in practice. A team's own Agile experience predicted effectiveness far better than the choice of framework.[^s5] The practical lesson is to pick the approach that fits the organization's culture and experience rather than expect a framework to fix delivery by itself.[^s5]

Salesforce's own history shows the problem SAFe targets. By 2006 its growing R&D organization was finding it hard to coordinate teams and hit release dates. It reorganized into small cross-functional Scrum teams and set a shared definition of done covering integration, security and performance.[^s6] Salesforce now ships three major releases a year. A SAFe program building on the platform has to fit its PIs and change freezes around that fixed seasonal schedule.[^s6]

## Connections

SAFe sits under `kt:agile-delivery` as a framework for scaling agile beyond single teams.[^s4] Its teams use `kt:scrum` and `kt:kanban` as their team-level methods.[^s2] Product Management's work feeds the backlog practices described in `kt:product-backlog-management`, and trains are organized around value streams, which links SAFe to `kt:value-stream-mapping`.[^s2] PI cadence has to fit `kt:salesforce-seasonal-releases`, the three major releases a year.[^s6] SAFe **contrasts with** `kt:togaf`: SAFe organizes how teams plan and deliver work, while TOGAF governs enterprise architecture content and decisions.[^s1][^s4]

## Sources
[^s1]: Scaled Agile, Inc., "Posters (SAFe Big Picture configurations)". https://framework.scaledagile.com/posters (accessed 2026-12-04)
[^s2]: Scaled Agile, Inc., "Team and Technical Agility Discipline". https://framework.scaledagile.com/team-and-technical-agility-discipline (accessed 2026-12-04)
[^s3]: Scaled Agile, Inc., "PI Planning". https://framework.scaledagile.com/pi-planning/ (accessed 2026-12-04)
[^s4]: Edison, Wang and Conboy, "Comparing Methods for Large-Scale Agile Software Development: A Systematic Literature Review", IEEE Transactions on Software Engineering 48(8), 2022. https://research.universityofgalway.ie/en/publications/comparing-methods-for-large-scale-agile-software-development-a-sy-4/ (accessed 2026-12-04)
[^s5]: Verwijs and Russo, "Do Agile Scaling Approaches Make A Difference? An Empirical Comparison of Team Effectiveness Across Popular Scaling Approaches", arXiv:2310.06599. https://arxiv.org/pdf/2310.06599 (accessed 2026-12-04)
[^s6]: Trailhead, "Understand Why Salesforce Adopted Agile" (Salesforce Agile Basics). https://trailhead.salesforce.com/content/learn/modules/salesforce-agile-basics/understand-why-salesforce-adopted-agile (accessed 2026-12-04)
