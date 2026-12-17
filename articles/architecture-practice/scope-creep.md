---
id: kt:scope-creep
type: AntiPattern
title: Scope Creep
aliases: [requirements creep, feature creep, uncontrolled scope growth, unauthorized scope change]
domain: architecture-practice
summary: >-
  The growth of a project's features, requirements or work without authorization or an assessment of the effect on
  time, cost and resources. On Salesforce implementations it erodes the signed statement of work, and it is countered
  by a clear scope boundary, traceable requirements and a working change process.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:project-management-plan, kt:project-charter, kt:work-breakdown-structure, kt:requirements-traceability-matrix, kt:product-backlog-management, kt:minimum-viable-product]
relations:
  - {predicate: contrastsWith, object: kt:change-order-process}
  - {predicate: dependsOn, object: kt:statement-of-work}
sources:
  - id: s1
    title: "Gather Requirements (Best Practices for Project Management)"
    publisher: "Salesforce Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/gather-requirements
    type: official-learning
    accessed: 2026-12-17
  - id: s2
    title: "Use Project Management Plan Lite"
    publisher: "Salesforce Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/use-pm-plan-lite
    type: official-learning
    accessed: 2026-12-17
  - id: s3
    title: "Execute the Project and Manage Your Budget (Project Management Essentials)"
    publisher: "Salesforce Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/execute-the-project-and-manage-your-budget
    type: official-learning
    accessed: 2026-12-17
  - id: s4
    title: "Top Five Causes of Scope Creep"
    publisher: "Richard Larson and Elizabeth Larson, Project Management Institute"
    url: https://www.pmi.org/learning/library/top-five-causes-scope-creep-6675
    type: community
    accessed: 2026-12-17
  - id: s5
    title: "Requirements Change: What's the Alternative?"
    publisher: "Alan M. Davis et al., IEEE COMPSAC 2008 (University of Technology Sydney repository)"
    url: https://opus.lib.uts.edu.au/bitstream/10453/10742/1/2008000737.pdf
    type: peer-reviewed
    accessed: 2026-12-17
  - id: s6
    title: "Weapon System Requirements: Detailed Systems Engineering Prior to Product Development Positions Programs for Success (GAO-17-77)"
    publisher: "U.S. Government Accountability Office"
    url: https://www.gao.gov/products/gao-17-77
    type: government
    accessed: 2026-12-17
created: 2026-12-17
---

# Scope Creep

Scope is the work needed to deliver the expected outcome, stated precisely enough to show what is included and what is not.[^s1] Scope creep is what happens when work is added to that boundary without approval, and Trailhead calls it a major cause of failed projects.[^s1]

The key word is *unauthorized*. A paper published by the Project Management Institute (PMI) argues that an expansion which has been approved is not scope creep at all, however large it is. The problem is adding features without dealing with the effect on time, cost and resources, or without the customer's agreement.[^s4]

## Why it hurts

Scope, schedule and cost are linked, so a change to one moves the others. If the deadline is fixed, extra scope needs more people and more money. If the budget is fixed, some requirements have to be deferred.[^s1] Creep hides that trade-off, because nobody is asked to make it.

Research on software requirements shows how common change is. A 2008 IEEE conference paper cites earlier studies in which 20% to 53% of the original requirements had changed by the end of the project. It also reports that most data link more change with higher cost, longer development and more defects.[^s5]

## Causes

The PMI paper names five main causes:[^s4]

- **Vague scope:** the definition is ambiguous or was never refined, so people fill the gaps differently.[^s4]
- **No formal management:** scope or requirements are not actively managed once they are written down.[^s4]
- **Inconsistent requirements work:** there is no steady process for collecting what stakeholders need.[^s4]
- **Absent sponsors and stakeholders:** nobody with authority is involved enough to settle scope questions.[^s4]
- **Long projects:** the paper lists project length itself as a cause, and favors splitting work into shorter subprojects.[^s4]

Not every overrun is creep. The U.S. Government Accountability Office (GAO) examined the claim that unplanned requirement changes drive cost and schedule growth in weapon programs. It tied the growth more directly to too little systems engineering before development began.[^s6] Those programs are far from a Salesforce rollout, but the caution carries over: check whether the original requirements were ever feasible before blaming later requests.

## How to control it

- **Draw the box.** Trailhead suggests a whiteboard exercise: write in-scope items inside a box and everything else outside it, so that stakeholders see the boundary.[^s1]
- **Separate needs from wants.** Some wants can be negotiated out or deferred, which is easier to agree before the build starts.[^s1]
- **Check the statement of work early.** Salesforce's Project Management Plan Lite guidance has the delivery team confirm after signing that the statement of work is realistic, and use change control if it is not.[^s2]
- **Ask what gives.** The same template records whether the customer would put scope, cost, time or quality first, which speeds up later decisions.[^s2]
- **Price additions openly.** When a client adds functionality mid-project, the project manager should assess the cost and explain the trade-offs, so the client can decide how to fund it.[^s3]
- **Trace and decompose.** A work breakdown structure, requirements traceability and scope models such as context diagrams make unplanned work easier to spot.[^s4]

## Agile delivery and the opposite mistake

Traditional methods fix the scope, then send each change through formal review and approval. Agile methods expect requirements to change and manage that change as they go.[^s1] A new backlog item is therefore not creep in itself. It becomes creep when it is added to a fixed commitment and nothing is traded out.

Controls can also be too tight. The PMI paper uses the term "scope kill" for a change process so rigid that it rejects valid changes.[^s4] The IEEE authors make a similar point: refusing all change is easy, but if the real need has moved, the project delivers the wrong thing. They recommend weighing the risks and benefits of each change and openly prioritizing.[^s5]

## Gotchas

- **Informal contact between client and team:** practitioners quoted in the PMI paper list unmanaged contact as a source of creep, so route requests through one place.[^s4]
- **Designing too early:** starting design before requirements are analyzed is another cause they report.[^s4]
- **Small extras add up:** the PMI case study includes an unauthorized web page and an unapproved ledger change among the project's pitfalls.[^s4]

## Connections

Scope creep **depends on** a baseline such as the `kt:statement-of-work`: without one, there is nothing to measure growth against.[^s2] It **contrasts with** the `kt:change-order-process`, which handles the same requests with analysis and approval.[^s1] The `kt:project-charter`, `kt:work-breakdown-structure` and `kt:requirements-traceability-matrix` are among the preventive tools PMI's authors recommend.[^s4] The `kt:project-management-plan` records how scope will be managed and changed.[^s2] In agile work, `kt:product-backlog-management` and a `kt:minimum-viable-product` give deferred wants somewhere to go. All of this sits under `kt:salesforce-governance`.

## Sources

[^s1]: Salesforce Trailhead, "Gather Requirements (Best Practices for Project Management)". https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/gather-requirements (accessed 2026-12-17)
[^s2]: Salesforce Trailhead, "Use Project Management Plan Lite". https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/use-pm-plan-lite (accessed 2026-12-17)
[^s3]: Salesforce Trailhead, "Execute the Project and Manage Your Budget (Project Management Essentials)". https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/execute-the-project-and-manage-your-budget (accessed 2026-12-17)
[^s4]: Richard Larson and Elizabeth Larson, Project Management Institute, "Top Five Causes of Scope Creep". https://www.pmi.org/learning/library/top-five-causes-scope-creep-6675 (accessed 2026-12-17)
[^s5]: Alan M. Davis et al., IEEE COMPSAC 2008 (University of Technology Sydney repository), "Requirements Change: What's the Alternative?". https://opus.lib.uts.edu.au/bitstream/10453/10742/1/2008000737.pdf (accessed 2026-12-17)
[^s6]: U.S. Government Accountability Office, "Weapon System Requirements: Detailed Systems Engineering Prior to Product Development Positions Programs for Success (GAO-17-77)". https://www.gao.gov/products/gao-17-77 (accessed 2026-12-17)
