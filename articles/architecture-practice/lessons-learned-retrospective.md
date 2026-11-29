---
id: kt:lessons-learned-retrospective
type: ExternalConcept
title: Lessons Learned Retrospective
aliases: [project retrospective, lessons learned review, post-project review, sprint retrospective, lessons learned report, project post-mortem]
domain: architecture-practice
summary: >-
  A structured, blame-free review in which a delivery team examines what worked and what did not, during or at the
  end of a Salesforce release or project, and turns the findings into owned actions and reusable guidance; a
  general delivery practice used in Scrum sprints and in formal project closure.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:hypercare, kt:risk-and-assumption-logs, kt:go-live-readiness-assessment, kt:salesforce-center-of-excellence, kt:architecture-decision-records, kt:benefits-realization]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: contrastsWith, object: kt:benefits-realization}
sources:
  - id: s1
    title: "Implement Scrum (Scrum and Kanban at Salesforce module)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/implement-scrum
    type: official-learning
    accessed: 2026-11-29
  - id: s2
    title: "Programme and project management lessons learned"
    publisher: Department of Finance (Northern Ireland)
    url: https://www.finance-ni.gov.uk/articles/programme-and-project-management-lessons-learned
    type: government
    accessed: 2026-11-29
  - id: s3
    title: "Post programme or project review"
    publisher: Department of Finance (Northern Ireland)
    url: https://www.finance-ni.gov.uk/articles/post-programme-or-project-review
    type: government
    accessed: 2026-11-29
  - id: s4
    title: "Raising the bar at Intel: a project retrospectives case study"
    publisher: PMI (D. Lavell, PMI Global Congress North America, 2010)
    url: https://www.pmi.org/learning/library/retrospectives-review-lessons-learned-intel-6588
    type: community
    accessed: 2026-11-29
  - id: s5
    title: "Lessons (Really) Learned? How to Retain Project Knowledge and Avoid Recurring Nightmares"
    publisher: PMI (M. Dülgerler and M. Negri, PMI Global Congress EMEA, 2016)
    url: https://www.pmi.org/learning/library/knowledge-management-lessons-learned-10161
    type: community
    accessed: 2026-11-29
created: 2026-11-29
---

# Lessons Learned Retrospective

A lessons learned retrospective is a structured review in which the people who delivered a piece of work look back at how it went, record what to keep and what to change, and commit to specific improvements. In Salesforce's own Scrum practice the retrospective closes every sprint: the team briefly examines how well its process and its teamwork performed, then decides what to do differently next sprint.[^s1] In formal project governance the same idea appears as the lessons learned report written at closure, which government delivery guidance treats as part of the closure process while expecting lessons to be logged throughout the lifecycle.[^s2] Either way the aim is learning, not finding fault; Intel's long-running retrospective programme made that principle explicit.[^s4]

## Two cadences

**Iterative retrospectives.** Salesforce groups sprint demos and retrospectives as "inspect and adapt" meetings, whose job is to feed new learning into the next sprint and improve both process and product.[^s1] Each team is expected to leave a retrospective with a couple of actionable experiments, put them on its sprint or Kanban board, and name one person to follow up; Trailhead's example is a team that tried clear agendas and defined action items after complaining that meetings ran long.[^s1]

**Closure and post-project reviews.** At the end of a project the project manager collates recorded lessons into a lessons learned report covering unusual events, how methods and tools performed, and suggested improvements; together with the end project report it forms the project evaluation review.[^s3] A separate post-project review, commissioned by the senior responsible owner, usually follows six to eighteen months after closure so the new capability has time to bed in, and it compares achieved costs and benefits with the business case.[^s3]

## Running one well

Intel's programme, which reports roughly 500 retrospectives between 2002 and 2010, offers a practical template: a neutral trained facilitator rather than the project's own manager, a pre-work survey with open questions so dispersed team members can contribute, one session for learnings and another for action planning, and a one-page action plan with owners and dates reviewed with senior leaders.[^s4] It also moved many reviews into the middle of projects, because lessons gathered only at the end arrive too late to help that project.[^s4]

For a multi-release Salesforce programme this suggests layering the cadences: sprint retrospectives inside each team,[^s1] a review at the end of each tranche or major release, and a final review at programme closure, which is the pattern government guidance sets for programmes.[^s3] Lessons should be phrased as recommendations and published beyond the project, grouped by themes such as benefits, procurement, and risks and issues, so the next team can find them.[^s2]

## Gotchas

- **Lessons that are filed but never used.** A PMI paper describes lessons databases as a "black hole" and argues a lesson is not learned until it changes a checklist, template, procedure or KPI.[^s5]
- **Vague or overwhelming lists.** The same paper warns against generic "be careful" lessons and against capturing so many that the important ones get lost; it recommends prioritising and linking each lesson to a deliverable type such as a plan or risk response.[^s5]
- **No follow-through.** Intel found its early approach failed when action plans sat untracked, and credits quarterly follow-up, not the meeting format, with changing behaviour.[^s4]
- **Reviews held too late or not at all.** Government guidance notes that failing to learn from past projects is a recurring finding in audit reports.[^s2]

## Connections

The retrospective sits **broader** under Salesforce governance, because a Center of Excellence is the usual owner of the cross-project lessons repository and of turning lessons into standards, the step where a PMI paper says most organisations fall short.[^s5] It is **related** to the go-live readiness assessment, its forward-looking counterpart before launch, and to hypercare, whose wrap-up is a common moment to hold one. Risk and assumption logs and architecture decision records are key inputs, since they show which risks materialised and which decisions held up; government guidance likewise treats risks and issues as a standing lessons category.[^s2] It **contrasts with** benefits realization: a retrospective asks how the work was done, while a post-project review measures whether the promised benefits arrived against the business case.[^s3] It is **used by** Salesforce architects, who feed the findings back into reference designs and delivery standards.

## Sources
[^s1]: Salesforce Trailhead, "Implement Scrum" (Scrum and Kanban at Salesforce). https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/implement-scrum (accessed 2026-11-29)
[^s2]: Department of Finance (Northern Ireland), "Programme and project management lessons learned". https://www.finance-ni.gov.uk/articles/programme-and-project-management-lessons-learned (accessed 2026-11-29)
[^s3]: Department of Finance (Northern Ireland), "Post programme or project review". https://www.finance-ni.gov.uk/articles/post-programme-or-project-review (accessed 2026-11-29)
[^s4]: D. Lavell, "Raising the bar at Intel: a project retrospectives case study", PMI Global Congress North America 2010. https://www.pmi.org/learning/library/retrospectives-review-lessons-learned-intel-6588 (accessed 2026-11-29)
[^s5]: M. Dülgerler and M. Negri, "Lessons (Really) Learned?", PMI Global Congress EMEA 2016. https://www.pmi.org/learning/library/knowledge-management-lessons-learned-10161 (accessed 2026-11-29)
