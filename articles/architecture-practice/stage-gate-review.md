---
id: kt:stage-gate-review
type: ExternalConcept
title: Stage-Gate Review
aliases: [stage gate, phase gate, phase-gate review, phase gate review, gate review, Stage-Gate process]
domain: architecture-practice
summary: >-
  A formal decision point between two project phases, where named gatekeepers compare finished deliverables with
  agreed exit criteria and decide whether the project advances, advances with conditions, pauses or stops; on
  Salesforce programs it is how sponsors control plan-driven or hybrid delivery.
created: 2026-12-17
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:hybrid-delivery, kt:project-closure, kt:business-case, kt:design-authority, kt:solution-design-document, kt:authority-to-operate]
relations:
  - {predicate: dependsOn, object: kt:steering-committee}
  - {predicate: hasPart, object: kt:go-live-readiness-assessment}
  - {predicate: consumedBy, object: kt:waterfall-delivery}
  - {predicate: contrastsWith, object: kt:definition-of-done}
  - {predicate: contrastsWith, object: kt:change-control-board}
sources:
  - id: s1
    title: "Enterprise Performance Life Cycle Framework, Overview Document (July 18, 2012)"
    publisher: U.S. Department of Health and Human Services
    url: https://www.hhs.gov/sites/default/files/ocio/eplc-lifecycle-framework.pdf
    type: government
    accessed: 2026-12-17
  - id: s2
    title: "Assurance and approvals for agile delivery of digital services, v1.3 (August 2026)"
    publisher: UK National Infrastructure and Service Transformation Authority
    url: https://assets.publishing.service.gov.uk/media/6a846dabc9205b515d421e3b/Guide_on_Assurance_for_Agile_Delivery_of_Digital_Services_August_2026.pdf
    type: government
    accessed: 2026-12-17
  - id: s3
    title: "Manage the Launch and Post-Launch Activities"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cc-project-mgmt/cc-launch-and-post-launch
    type: official-learning
    accessed: 2026-12-17
  - id: s4
    title: "Plan the B2C Commerce Implementation"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cc-project-mgmt/cc-plan
    type: official-learning
    accessed: 2026-12-17
  - id: s5
    title: "Managing the Hybrid Organization: How Can Agile and Traditional Project Management Coexist? (Zasa, Patrucco and Pellizzoni, 2021, post-print)"
    publisher: Research-Technology Management
    url: https://re.public.polimi.it/bitstream/11311/1160935/3/PostPrint.pdf
    type: peer-reviewed
    accessed: 2026-12-17
  - id: s6
    title: "Block 7, Management of Innovation (course slides, 2023-2024)"
    publisher: University of Trieste
    url: https://moodle2.units.it/pluginfile.php/590250/mod_resource/content/1/BLOCK_7.pdf
    type: academic
    accessed: 2026-12-17
---

# Stage-Gate Review

A **stage-gate review** is a formal decision between two phases of a project. The team shows that the current phase is finished, and people with authority over the money decide whether the next one may start. The US Department of Health and Human Services (HHS) says the main job of these reviews is to determine that a project is ready to advance.[^s1] The idea is also widely taught in product innovation, where a typical system has four to seven stages with a gate between each.[^s6]

## How a gate works

HHS's life cycle framework for IT projects is a useful public model. It is dated July 2012, so treat it as an illustration and check an agency's current policy before relying on it.[^s1]

1. **Deliverables are checked first.** The project manager confirms that the phase's deliverables are complete and acceptable before anyone looks at the exit criteria.[^s1]
2. **Experts recommend.** Reviewers from areas such as security, architecture, finance and accessibility recommend approval, approval with conditions, or no approval.[^s1]
3. **The governance body decides.** It can approve the next phase with or without conditions, require issues to be fixed first, or discontinue the project.[^s1]

Product-innovation teaching describes a similar set of outcomes: pass, pass with minor revisions, repeat the review after major revisions, hold, or reject. It also stresses clear, unambiguous criteria and cross-functional gatekeepers.[^s6]

## Which gates matter most

The HHS phases from Initiation through Implementation each end in a stage-gate review. The governance body may delegate some to the project manager, but must run these four itself:[^s1]

| Gate | End of phase | Salesforce equivalent (our mapping) |
|---|---|---|
| Project Selection Review[^s1] | Concept | Business case approved |
| Project Baseline Review[^s1] | Planning | Scope, cost and schedule agreed |
| Preliminary Design Review[^s1] | Design | Solution design signed off |
| Operational Readiness Review[^s1] | Implementation | Go-live decision |

A delegated gate goes back up to the governance body if the project's baselines need to change.[^s1]

## Gates in Salesforce projects

Trailhead's B2C Commerce project management module contains a named example, the **Launch Gate**. It is one of two parts of the site readiness assessment, which runs from kickoff to launch. The other part is a specification review, and two rounds of that are not unusual.[^s4]

The Launch Gate verifies that the code, business preparedness and launch readiness reviews are complete. Its approval is a listed launch deliverable, alongside the launch plan, communication plan and completed checklist.[^s3] The project plan also calls for customer sign-off that the site is ready.[^s4] The communication plan should name who can sign off a successful rollout and who can order a rollback.[^s3]

## Gates and agile delivery

Gates and sprints can work together if they decide different things. In a 2021 study based on interviews with eight agile coaches, the hybrid model leaves key strategic decisions at predefined gates and gives key operational decisions to the team. Each stage then holds a series of sprints of two to four weeks.[^s5]

UK government guidance ties gates to agile phases: Gate 3 at the end of Alpha, and Gate 4 at the end of Beta, before going live. During Beta, Gate 4 reviews would normally cover only material releases, not every release. Reviewers rely more on observation and engagement than on documents, and at least one must have agile delivery experience.[^s2]

## Limits and gotchas

- **Conditional approval creates work.** HHS requires the governance body to set up a process that keeps oversight and ensures the conditions are met; exceptions carry specific actions and due dates.[^s1]
- **Slow approvals cancel out sprints.** The 2021 study found a bottleneck in bureaucratic organizations, where long approval times limit what each sprint can release.[^s5]
- **Legal and audit sign-offs are dependencies.** The same study lists approvals needed before release among the obstacles to hybrid delivery, so plan for them early.[^s5]
- **Tailor openly.** HHS lets projects waive or combine reviews, but the choice must be justified in a written agreement approved at the Project Baseline Review.[^s1]
- **Security approval comes first.** In the HHS model, an Authority to Operate must be obtained before the Operational Readiness Review.[^s1]

## When to use it (and when not)

Use gates where a decision is costly to reverse: committing budget, fixing a design, or going live. They suit fixed-scope contracts, regulated programs and multi-phase rollouts. For a steady flow of small changes to a live org, a full gate per release is usually too heavy; the UK's material-release test is a sensible filter.[^s2] Automated pipeline checks don't replace a gate, because they test a change and not whether the investment should continue.

## Connections

- **Broader:** `kt:salesforce-governance`, since a gate is one way of exercising decision rights over a program.[^s1]
- **Depends on:** `kt:steering-committee`, the usual Salesforce counterpart of the HHS governance body that makes the decision.[^s1]
- **Has part:** `kt:go-live-readiness-assessment`, which supplies evidence for the final gate, as the Launch Gate does on B2C Commerce.[^s3]
- **Used by:** `kt:waterfall-delivery` at phase ends, and `kt:hybrid-delivery`, where gates frame the sprints.[^s5]
- **Contrasts with:** `kt:definition-of-done`, which applies to each backlog item, and `kt:change-control-board`, which judges individual changes; a gate judges the whole project.[^s1]
- **Related:** `kt:business-case` and `kt:solution-design-document` are typical gate evidence, `kt:design-authority` can act as an expert reviewer, `kt:authority-to-operate` precedes the HHS go-live gate, and `kt:project-closure` follows the last one.[^s1]

## Sources

[^s1]: U.S. Department of Health and Human Services, "Enterprise Performance Life Cycle Framework, Overview Document (July 18, 2012)". https://www.hhs.gov/sites/default/files/ocio/eplc-lifecycle-framework.pdf (accessed 2026-12-17)
[^s2]: UK National Infrastructure and Service Transformation Authority, "Assurance and approvals for agile delivery of digital services, v1.3 (August 2026)". https://assets.publishing.service.gov.uk/media/6a846dabc9205b515d421e3b/Guide_on_Assurance_for_Agile_Delivery_of_Digital_Services_August_2026.pdf (accessed 2026-12-17)
[^s3]: Salesforce Trailhead, "Manage the Launch and Post-Launch Activities". https://trailhead.salesforce.com/content/learn/modules/cc-project-mgmt/cc-launch-and-post-launch (accessed 2026-12-17)
[^s4]: Salesforce Trailhead, "Plan the B2C Commerce Implementation". https://trailhead.salesforce.com/content/learn/modules/cc-project-mgmt/cc-plan (accessed 2026-12-17)
[^s5]: Research-Technology Management, "Managing the Hybrid Organization: How Can Agile and Traditional Project Management Coexist? (Zasa, Patrucco and Pellizzoni, 2021, post-print)". https://re.public.polimi.it/bitstream/11311/1160935/3/PostPrint.pdf (accessed 2026-12-17)
[^s6]: University of Trieste, "Block 7, Management of Innovation (course slides, 2023-2024)". https://moodle2.units.it/pluginfile.php/590250/mod_resource/content/1/BLOCK_7.pdf (accessed 2026-12-17)
