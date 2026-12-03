---
id: kt:steering-committee
type: Concept
title: Steering Committee
aliases: [SteerCo, executive steering committee, project board, program steering committee, operating steering committee]
domain: architecture-practice
summary: >-
  The senior governance body that gives a Salesforce program or Center of Excellence its direction, funding backing
  and decision authority: it sets priorities and the roadmap, approves business cases and out-of-tolerance changes,
  and resolves issues the delivery team cannot settle on its own.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance, kt:salesforce-center-of-excellence]
related: [kt:design-authority, kt:business-case, kt:raci-matrix, kt:product-backlog-management, kt:architecture-roadmaps, kt:benefits-realization]
relations:
  - {predicate: partOf, object: kt:salesforce-center-of-excellence}
  - {predicate: contrastsWith, object: kt:design-authority}
  - {predicate: mitigates, object: kt:technical-debt-in-salesforce}
sources:
  - id: s1
    title: "Define Your Salesforce CoE (Build a Center of Excellence for Your Salesforce Platform)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-governance-with-a-center-of-excellence/define-your-salesforce-coe
    type: official-learning
    accessed: 2026-12-03
  - id: s2
    title: "Get Started with a Salesforce CoE (Start and Scale a Salesforce Center of Excellence)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-governance-with-a-center-of-excellence/get-started-with-a-salesforce-coe
    type: official-learning
    accessed: 2026-12-03
  - id: s3
    title: "Build a Salesforce Center of Excellence That Keeps Pace with AI"
    publisher: Salesforce Architect blog (Allison Park, 2026-08-11)
    url: https://www.salesforce.com/blog/center-of-excellence-ai-governance/
    type: official-blog
    accessed: 2026-12-03
  - id: s4
    title: "Steering Committee guidance (PGO SteerCo guidance document)"
    publisher: University of Queensland, Project Governance Office
    url: https://governance-risk.uq.edu.au/files/10764/PGO%20SteerCo%20guidance%20document.pdf
    type: academic
    accessed: 2026-12-03
  - id: s5
    title: "Project Board"
    publisher: Imperial College London, Property Division
    url: https://www.imperial.ac.uk/admin-services/property/contractor-portal/project-process/task-breakdowns/project-management/project-board/
    type: academic
    accessed: 2026-12-03
  - id: s6
    title: "III: Structuring and Managing the Project (Table 6: Overall project structure and responsibilities)"
    publisher: EDUCAUSE
    url: https://www.educause.edu/ir/library/html/pub5003/ch3/3a2.html
    type: academic
    accessed: 2026-12-03
created: 2026-12-03
---

# Steering Committee

A **steering committee** (often shortened to *SteerCo*, and called a *project board* in some methods) is the group of senior stakeholders that directs a program and makes the decisions that sit above the delivery team's authority.[^s4] In general project governance it is accountable to the project sponsors, sets the vision and planning principles, and approves plans, budgets, deliverables and schedules.[^s6] In the Salesforce world the idea shows up inside the Center of Excellence (CoE): Trailhead describes the CoE itself as both a steering committee and a knowledge hub for Salesforce initiatives, with members ranging from executive sponsors to technical architects and team leads.[^s1] It is an operating practice, not a platform feature.

## Who sits on it

Typical membership is a project sponsor who is accountable for overall success, a project owner who is accountable for realizing the benefits, representatives of key stakeholder groups, and subject matter experts as needed.[^s4] The project manager attends and reports but, in University of Queensland guidance, is not a voting member.[^s4] For a Salesforce CoE, Trailhead recommends an executive sponsor such as a CIO, CTO or VP of Sales who provides vision, acts as liaison to the executive team and organizes funding.[^s2] Salesforce's architect blog adds an operating steering committee of business leads, one named representative per business unit that uses Salesforce, who turn strategy into priorities and own the business backlog; it argues the sponsor should be C-suite or report directly to it and hold budget authority.[^s3]

## What it decides

Drawing on university project-governance guidance, the committee's core responsibilities are:

- Approve the business case and key plans, and authorize the project to move from one stage to the next.[^s5]
- Set and approve tolerances for scope, time, cost and risk, and decide changes that fall outside them or escalate them further.[^s5]
- Scrutinize variation requests that change scope or funding, and approve or decline them.[^s4]
- Resolve issues and disputes the project team cannot settle, under the direction of the sponsor.[^s4]
- Stop or pause the project when it no longer makes sense to continue.[^s5]

Imperial College's project board guidance expects decisions by consensus where possible, with the chair deciding when consensus fails, and requires decisions to be documented.[^s5]

In a Salesforce CoE the same authority is applied to the org. The CoE prioritizes incoming change requests to the metadata against business priorities, and the steering-level forum reviews the backlog and decides when technical debt is retired.[^s3] Trailhead's guidance is that roadmaps should be prioritized by ROI and strategic value, reserve time for maintenance, and allow for schedule changes when emergencies arise.[^s1] Without an executive sponsor behind it, Trailhead warns, a CoE lacks the authority to make changes and enforce standards.[^s2]

## Cadence and escalation

Salesforce's guidance splits governance into tiers: weekly operational meetings for delivery and technical topics, and a monthly session for strategy and roadmap planning.[^s2] The architect blog describes the monthly strategic review as the place where business leads and the executive sponsor review the backlog, contrasting it with slower quarterly governance.[^s3] Escalation runs upward: the project manager escalates to the steering committee when delivery is at risk,[^s4] and the board itself escalates when tolerances are forecast to be exceeded or a decision exceeds its delegated authority.[^s5]

## Steering committee vs. design authority

The two bodies are easy to confuse. The steering committee owns *what* gets done and *why*: priorities, funding, scope and benefits.[^s3] The Design Authority is the architecture subgroup that ensures designs meet best practice, security and compliance standards, and in a centralized CoE model it can veto designs.[^s2] A healthy model routes business trade-offs to the steering committee and technical trade-offs to the Design Authority, with a RACI matrix making the split explicit.

## Connections

The committee sits under `kt:salesforce-governance` as that framework's senior decision-making layer, and it is **part of** the `kt:salesforce-center-of-excellence`, which Trailhead itself frames as a steering committee.[^s1] It **contrasts with** the `kt:design-authority`: one decides priorities and funding, the other reviews technical design.[^s2] It approves the `kt:business-case` and endorses benefit realisation plans owned by the project owner, linking it to `kt:benefits-realization`.[^s4] It steers `kt:architecture-roadmaps` and `kt:product-backlog-management` through the monthly backlog review, and that same review is where retiring debt is decided, which is why it **mitigates** `kt:technical-debt-in-salesforce`.[^s3] Its decision rights are often recorded in a `kt:raci-matrix`.

## Sources

[^s1]: Salesforce Trailhead, "Define Your Salesforce CoE". https://trailhead.salesforce.com/content/learn/modules/salesforce-governance-with-a-center-of-excellence/define-your-salesforce-coe (accessed 2026-12-03)
[^s2]: Salesforce Trailhead, "Get Started with a Salesforce CoE". https://trailhead.salesforce.com/content/learn/modules/salesforce-governance-with-a-center-of-excellence/get-started-with-a-salesforce-coe (accessed 2026-12-03)
[^s3]: Allison Park, "Build a Salesforce Center of Excellence That Keeps Pace with AI", Salesforce Architect blog, 2026-08-11. https://www.salesforce.com/blog/center-of-excellence-ai-governance/ (accessed 2026-12-03)
[^s4]: University of Queensland, Project Governance Office, "Steering Committee guidance". https://governance-risk.uq.edu.au/files/10764/PGO%20SteerCo%20guidance%20document.pdf (accessed 2026-12-03)
[^s5]: Imperial College London, Property Division, "Project Board". https://www.imperial.ac.uk/admin-services/property/contractor-portal/project-process/task-breakdowns/project-management/project-board/ (accessed 2026-12-03)
[^s6]: EDUCAUSE, "III: Structuring and Managing the Project". https://www.educause.edu/ir/library/html/pub5003/ch3/3a2.html (accessed 2026-12-03)
