---
id: kt:agile-delivery
type: Concept
title: Agile Delivery
aliases: [agile, agile development, agile methodology, agile project delivery, iterative delivery, agile at Salesforce]
domain: architecture-practice
summary: >-
  A value-based, iterative way of planning and building software in which small cross-functional teams deliver
  working increments in short cycles and re-prioritize from feedback; it is the umbrella for frameworks such as
  Scrum, Kanban and SAFe, and the way Salesforce itself has built its product since 2006.
release: "Winter '27"
status: concept
broader: [kt:application-lifecycle-management]
related: [kt:scrum, kt:kanban, kt:scaled-agile-framework, kt:product-backlog-management, kt:definition-of-done, kt:hybrid-delivery]
relations:
  - {predicate: contrastsWith, object: kt:waterfall-delivery}
sources:
  - id: s1
    title: "Understand Why Salesforce Adopted Agile (Salesforce Agile Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-agile-basics/understand-why-salesforce-adopted-agile
    type: official-learning
    accessed: 2026-12-06
  - id: s2
    title: "Learn About Scrum (Scrum and Kanban at Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/learn-about-scrum
    type: official-learning
    accessed: 2026-12-06
  - id: s3
    title: "Implement Scrum (Scrum and Kanban at Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/implement-scrum
    type: official-learning
    accessed: 2026-12-06
  - id: s4
    title: "What is Agile? (FAS-IT Playbook)"
    publisher: U.S. General Services Administration
    url: https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/what-is-agile/
    type: government
    accessed: 2026-12-06
  - id: s5
    title: "Agile Values & Principles (FAS-IT Playbook)"
    publisher: U.S. General Services Administration
    url: https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/agile-values-principles
    type: government
    accessed: 2026-12-06
  - id: s6
    title: "Agile vs. Waterfall - Scope, Schedule and Cost"
    publisher: U.S. General Services Administration (GSA IT)
    url: https://tech.gsa.gov/guides/agilevs.waterfall_scope_schedule_and_cost/
    type: government
    accessed: 2026-12-06
created: 2026-12-06
---

# Agile Delivery

**Agile delivery** is a value-based, iterative approach to project management and software development: instead of fixing every requirement up front, a team builds and releases the product in small increments, gathers feedback, and re-plans as it learns.[^s4][^s6] Agile is an umbrella term rather than a single method. It names the mindset and values (the "what"), while frameworks such as Scrum, Kanban, LeSS and SAFe supply the "how".[^s4][^s1] GSA notes that hundreds of frameworks exist and that Scrum is by far the most common base for enterprise adoption.[^s4]

For Salesforce practitioners the idea matters twice over: most Salesforce implementation programs are run in sprints, and Salesforce itself reorganized its own product engineering around agile.[^s1][^s3]

## Values and principles

The FAS-IT Playbook restates the four values of the Manifesto for Agile Software Development: individuals and interactions over processes and tools, working software over comprehensive documentation, customer collaboration over contract negotiation, and responding to change over following a plan.[^s5] Its summary of the twelve supporting principles stresses frequent delivery of working software as the main measure of progress, welcoming changing requirements, daily collaboration between business people and developers, self-organizing teams, sustainable pace, and regular reflection and tuning.[^s5] GSA also frames change as a valuable variable rather than an expense to be avoided.[^s4]

## Agile vs. waterfall

Waterfall is a sequential process: requirements are captured at the start, each phase finishes before the next begins, and the customer sees the product only at final delivery.[^s6][^s1] GSA contrasts the two on three axes:[^s6]

- **Scope**: agile lets the product owner and development team negotiate and re-prioritize requirements throughout the work.[^s6]
- **Schedule**: waterfall front-loads months of planning; agile sets intermediate milestones and ships deployable increments every sprint, typically 2-3 weeks.[^s6]
- **Cost**: waterfall commits one initial investment, while agile releases funding in phases so the team can learn and course-correct while budget remains.[^s6]

Agile is not automatically the right answer. Trailhead notes that some Salesforce teams still run waterfall, and that the choice depends on how much is known at the start; agile fits work driven by feedback, risk and innovation, such as products never built before.[^s1]

## How Salesforce adopted agile

Salesforce, founded in 1999, shipped reliably until growth around 2006 slowed innovation: time between major releases grew while features delivered per team fell, and the company came close to a Dreamforce with no new products.[^s1] After a pilot, the Technology & Products organization reorganized into agile teams in 2006, chose Scrum, and placed about 150 people into small cross-functional teams working in sprints.[^s1] The change also brought standardized processes, Lean principles and a shared definition of done.[^s1] Today Scrum is the framework for about 70% of Salesforce teams, and the company ships three major releases a year.[^s2][^s1]

## Practices in a Salesforce-style cadence

Trailhead describes the cadence Salesforce teams use, which many implementation partners mirror:[^s3]

- **Release planning** at the start of each four-month core platform release cycle, to set roadmap and delivery expectations.[^s3]
- **Backlog refinement** every two weeks, breaking backlog items into smaller pieces and drafting conditions of satisfaction.[^s3]
- **Sprint planning** every two weeks, where the team commits to work from the top of the ordered backlog.[^s3]
- **Daily stand-up**, a **sprint demo** to product owners and stakeholders, and a **retrospective** that yields a couple of actionable experiments.[^s3]

Roles are responsibilities rather than job titles: a product owner owns the what and why and orders the backlog, a Scrum lead removes blockers without micromanaging, and the team of three to nine people self-organizes.[^s2]

## Gotchas

Agile adoption is a culture change, not just a new set of meetings; GSA's playbook lists mindset, change management, accountability and transparency as adoption concerns.[^s5] Salesforce's own move met pushback, and it needed a common definition of done to keep "finished" consistent across teams.[^s1] Sprints do not replace longer-range planning: even Salesforce's two-week sprints nest inside a release-level roadmap meeting held at the start of each four-month platform release cycle, where schedules are negotiated.[^s3] And GSA cautions that agile success is still judged against criteria agreed at the start of the project.[^s6]

## Connections

Agile delivery is the parent of the frameworks in this graph: **Scrum** (`kt:scrum`), the flow-based **Kanban** (`kt:kanban`) and the scaled **SAFe** (`kt:scaled-agile-framework`).[^s4][^s2] Its backlog practice is covered in `kt:product-backlog-management`, and its shared standard for finished work in `kt:definition-of-done`.[^s3][^s1] It sits under **application lifecycle management** (`kt:application-lifecycle-management`) as the planning and iteration model that drives each develop-test-release loop, and it contrasts with sequential **waterfall delivery** (`kt:waterfall-delivery`).[^s6][^s1]

## Sources

[^s1]: Trailhead, "Understand Why Salesforce Adopted Agile (Salesforce Agile Basics)". https://trailhead.salesforce.com/content/learn/modules/salesforce-agile-basics/understand-why-salesforce-adopted-agile (accessed 2026-12-06)
[^s2]: Trailhead, "Learn About Scrum (Scrum and Kanban at Salesforce)". https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/learn-about-scrum (accessed 2026-12-06)
[^s3]: Trailhead, "Implement Scrum (Scrum and Kanban at Salesforce)". https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/implement-scrum (accessed 2026-12-06)
[^s4]: U.S. General Services Administration, "What is Agile? (FAS-IT Playbook)". https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/what-is-agile/ (accessed 2026-12-06)
[^s5]: U.S. General Services Administration, "Agile Values & Principles (FAS-IT Playbook)". https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/agile-values-principles (accessed 2026-12-06)
[^s6]: U.S. General Services Administration (GSA IT), "Agile vs. Waterfall - Scope, Schedule and Cost". https://tech.gsa.gov/guides/agilevs.waterfall_scope_schedule_and_cost/ (accessed 2026-12-06)
