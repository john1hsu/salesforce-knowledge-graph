---
id: kt:project-charter
type: Concept
title: Project Charter
aliases: [charter document, project initiation charter]
domain: architecture-practice
summary: >-
  The short initiation document, prepared by the project manager with stakeholders and approved by the sponsor, that
  formally authorizes a project, states its objectives and high-level scope, and gives the project manager authority
  to use organizational resources before detailed planning begins.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:stakeholder-mapping, kt:raci-matrix, kt:steering-committee]
relations:
  - {predicate: dependsOn, object: kt:business-case}
  - {predicate: enables, object: kt:project-management-plan}
  - {predicate: contrastsWith, object: kt:statement-of-work}
sources:
  - id: s1
    title: "Get to Know Project Management Fundamentals (Project Management Essentials)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/get-to-know-project-management-fundamentals
    type: official-learning
    accessed: 2026-12-10
  - id: s2
    title: "Discover Project Management Plan Lite (Project Management Plan Lite)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/discover-pm-plan-lite
    type: official-learning
    accessed: 2026-12-10
  - id: s3
    title: "Get to Know the Template (Project Management Plan Lite)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/get-to-know-the-template
    type: official-learning
    accessed: 2026-12-10
  - id: s4
    title: "The Project Charter: How to Authorize the Work and Align It to Strategy"
    publisher: Project Management Institute
    url: https://www.pmi.org/blog/project-charter
    type: standards-body
    accessed: 2026-12-10
  - id: s5
    title: "4.4. Project Charter (Essentials of Project Management)"
    publisher: eCampusOntario Pressbooks
    url: https://ecampusontario.pressbooks.pub/essentialsofprojectmanagement/chapter/4-4-project-charter/
    type: textbook
    accessed: 2026-12-10
created: 2026-12-10
---

# Project Charter

A project charter is the document that formally starts a project. Salesforce's project management training places it in the Initiate phase: the project manager works with stakeholders to prepare a charter that defines the project's scope and objectives, then presents it to the leader or sponsor for approval.[^s1] That approval is what gives the project manager authority to draw on the organization's people and resources.[^s1] The Project Management Institute (PMI) frames it the same way, as a document issued by the initiator or sponsor that authorizes the project and empowers the project manager.[^s4] The term is generic project-management language, not a Salesforce product, but it is the usual first artifact of an internal Salesforce implementation or Center of Excellence initiative.

## What goes in a charter

PMI lists the core content as the business need, objectives and success criteria, high-level in-scope and out-of-scope items, key stakeholders, assumptions and constraints, and the named sponsor and project manager.[^s4] A project-management textbook adds background, deliverables, major milestones and a budget, and recommends that the charter name who reviews and approves it, typically closing with a sign-off from sponsors or customers.[^s5] The same text notes charters range from a few pages to 50–100 pages, but suggests keeping one under five pages.[^s5] PMI stresses brevity too, because the charter is written during initiation on partial information, before significant resources are committed.[^s4]

## Who writes it, and when

The project manager usually drafts the charter, but authorization belongs to the sponsor, and PMI advises getting it in writing even if only as a one-line reply.[^s4] Timing matters: the charter comes before detailed planning. On Trailhead, once the charter is approved the next step is the project management plan, which covers scope, schedule, cost, quality, resources, communications, risks, procurement and stakeholders.[^s1] PMI says the charter should be revisited only when a major change affects scope, objectives, authority, funding or success criteria.[^s4]

## Charter versus project management plan

The two are often confused. The charter is short and high level: it says why the project exists and that it is allowed to proceed.[^s4] Salesforce defines the project management plan as the document that sets out how the project is managed, documented and produced, and offers Micro, Lite and Large templates sized to the project.[^s2] In Salesforce's partner-delivery example, the project manager starts from the signed statement of work, completes a RACI, builds the plan and holds a kickoff meeting with stakeholders.[^s3]

## Gotchas

- **Skipping authorization:** a charter nobody signed gives the project manager no real authority over shared resources.[^s4]
- **Treating it as the plan:** detailed schedules and task lists belong in the plan that follows approval, not in the charter.[^s1]
- **Letting it bloat:** a long charter slows approval and goes stale; keep detailed content for later documents.[^s5]

## Connections

The charter sits under `kt:salesforce-governance` as the control that decides whether a project may start and who leads it.[^s1] It **depends on** `kt:business-case`, since PMI expects the charter to state the business need and align the work to strategy.[^s4] It **enables** `kt:project-management-plan`, the detailed plan that Trailhead places after charter approval.[^s1] It **contrasts with** `kt:statement-of-work`, the contractual scope baseline a Salesforce partner's project manager reviews before kickoff.[^s3] Naming key stakeholders and approvers links it to `kt:stakeholder-mapping` and `kt:steering-committee`.[^s5] The preliminary split of roles it records is later made precise in a `kt:raci-matrix`.[^s3]

## Sources
[^s1]: Salesforce Trailhead, "Get to Know Project Management Fundamentals", Project Management Essentials. https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/get-to-know-project-management-fundamentals (accessed 2026-12-10)
[^s2]: Salesforce Trailhead, "Discover Project Management Plan Lite", Project Management Plan Lite. https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/discover-pm-plan-lite (accessed 2026-12-10)
[^s3]: Salesforce Trailhead, "Get to Know the Template", Project Management Plan Lite. https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/get-to-know-the-template (accessed 2026-12-10)
[^s4]: Project Management Institute, "The Project Charter: How to Authorize the Work and Align It to Strategy", PMI Blog. https://www.pmi.org/blog/project-charter (accessed 2026-12-10)
[^s5]: eCampusOntario Pressbooks, "4.4. Project Charter", Essentials of Project Management. https://ecampusontario.pressbooks.pub/essentialsofprojectmanagement/chapter/4-4-project-charter/ (accessed 2026-12-10)
