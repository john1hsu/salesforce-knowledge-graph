---
id: kt:change-order-process
type: Concept
title: Change Order Process
aliases: [change order, change request process, project change request, SOW change order, scope change control]
domain: architecture-practice
summary: >-
  The formal, written procedure by which a customer and a Salesforce implementation partner propose, assess, approve
  and record a change to the scope, schedule or fees agreed in a statement of work. It keeps the signed baseline
  intact by forcing every departure through impact analysis and an explicit decision.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:change-control-board, kt:steering-committee, kt:risk-and-assumption-logs, kt:requirements-traceability-matrix, kt:project-management-plan]
relations:
  - {predicate: partOf, object: kt:statement-of-work}
  - {predicate: mitigates, object: kt:scope-creep}
  - {predicate: contrastsWith, object: kt:change-management-and-adoption}
sources:
  - id: s1
    title: "Optimize Your Statement of Work Creation (Statement of Work Best Practices)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sow-best-practices/understand-a-sow
    type: official-learning
    accessed: 2026-12-13
  - id: s2
    title: "Crafting Effective Statements of Work (Statement of Work Best Practices)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sow-best-practices/build-a-sow
    type: official-learning
    accessed: 2026-12-13
  - id: s3
    title: "FAR Subpart 43.2 - Change Orders"
    publisher: U.S. General Services Administration (Acquisition.gov)
    url: https://www.acquisition.gov/far/subpart-43.2
    type: government
    accessed: 2026-12-13
  - id: s4
    title: "Integrated Change Control Procedure"
    publisher: Virginia Tech Division of Information Technology
    url: https://it.vt.edu/projects/project_management/integratedchangecontrol.html
    type: academic
    accessed: 2026-12-13
  - id: s5
    title: "Project Change Request"
    publisher: University of Waterloo Project Management Office
    url: https://uwaterloo.ca/ist-project-management-office/methodologies/project-management/execution/project-change-request
    type: academic
    accessed: 2026-12-13
  - id: s6
    title: "Managing project scope and change"
    publisher: Victorian Government (vic.gov.au)
    url: https://www.vic.gov.au/tafe-toolkit-managing-project-scope-and-change
    type: government
    accessed: 2026-12-13
created: 2026-12-13
---

# Change Order Process

A change order process is the agreed way to alter a project after its scope has been signed. In a Salesforce
implementation the statement of work (SOW) sets the baseline, and Trailhead's SOW guidance states that departures from
it need a formal change request.[^s1] The SOW's terms and conditions should therefore require the customer to submit any
project change as a written request, so that new objects, integrations or features are never added on a hallway
promise.[^s2]

## Why the SOW sets it up

Change orders only work when the original contract is precise. Trailhead advises partners to list what is out of scope,
to spell out what they assume the customer will do, and to make clear in the fee section what happens when scope
changes, whatever pricing method is used.[^s2] It also warns against cutting estimated hours while keeping scope
unchanged, a common pressure that a change order should resist rather than absorb.[^s2] Without these anchors there is
nothing to measure a request against, and the process turns into negotiation.

## How the process runs

University and public-sector project offices describe nearly the same sequence. A request is raised on a change form,
logged, assigned for impact analysis, decided by the right authority, and then reflected in updated plans and
budgets.[^s6] Virginia Tech's procedure has five stages: identification by any stakeholder, a quick assessment by the
project manager, detailed analysis of effort and cost by the team, approval, and implementation and close.[^s4] The
University of Waterloo adds that the project sponsor should approve, and that an approved change must flow into the
project plan, the RAID log and the schedule, then be communicated to stakeholders.[^s5]

The impact analysis is the core of the process. A single request can touch scope, schedule, cost, risk, quality,
contract terms and customer satisfaction, so each dimension is estimated before anyone decides.[^s4] The outcome is one
of three states: implemented, deferred or rejected.[^s4] Every request, including rejected ones, stays in a change log;
the Victorian guidance notes a simple spreadsheet is enough if it is reviewed on a regular cadence.[^s6]

## Who decides

Approval authority scales with impact. At Virginia Tech, low-risk changes need only the project manager or sponsor,
high-impact changes go to the steering committee, and any change that alters the contract also goes to the contracts
office.[^s4] The Victorian guidance likewise ties decisions to the project's governance structure and expects formal
approval before work on a change is instructed.[^s6]

In U.S. federal contracts the mechanism is codified. FAR Subpart 43.2 lets the contracting officer make written,
unilateral changes within areas defined by the contract's Changes clause, and requires the contractor to keep
performing the contract as changed.[^s3] Unpriced change orders are later settled through an equitable adjustment in a
supplemental agreement, which contracting officers must negotiate as quickly as practicable.[^s3] Partners delivering
Salesforce for public-sector customers meet this model rather than a mutual change form.

## Gotchas

- Treating small requests as favours: unlogged work erodes the baseline and is how scope creep starts.[^s6]
- Approving a change without updating the plan, schedule and RAID log leaves the project tracking against a stale baseline.[^s5]
- Pricing changes inconsistently with the SOW's fee method; the SOW should already say how changes are charged.[^s2]

## Connections

The process is part of the `kt:statement-of-work`, whose signed baseline it protects.[^s1] It sits under
`kt:salesforce-governance` and routes large decisions to the `kt:steering-committee`, while a `kt:change-control-board`
gates technical changes to the org itself; the two often share members but answer different questions.[^s4] Each change
updates the `kt:project-management-plan`, the `kt:risk-and-assumption-logs` and, where requirements move, the
`kt:requirements-traceability-matrix`.[^s5] Its main purpose is to stop scope creep.[^s6] It contrasts with
`kt:change-management-and-adoption`, which is about helping people adopt a new system rather than changing a contract.

## Sources
[^s1]: Salesforce Trailhead, "Optimize Your Statement of Work Creation". https://trailhead.salesforce.com/content/learn/modules/sow-best-practices/understand-a-sow (accessed 2026-12-13)
[^s2]: Salesforce Trailhead, "Crafting Effective Statements of Work". https://trailhead.salesforce.com/content/learn/modules/sow-best-practices/build-a-sow (accessed 2026-12-13)
[^s3]: Acquisition.gov, "FAR Subpart 43.2 - Change Orders". https://www.acquisition.gov/far/subpart-43.2 (accessed 2026-12-13)
[^s4]: Virginia Tech, "Integrated Change Control Procedure". https://it.vt.edu/projects/project_management/integratedchangecontrol.html (accessed 2026-12-13)
[^s5]: University of Waterloo, "Project Change Request". https://uwaterloo.ca/ist-project-management-office/methodologies/project-management/execution/project-change-request (accessed 2026-12-13)
[^s6]: Victorian Government, "Managing project scope and change". https://www.vic.gov.au/tafe-toolkit-managing-project-scope-and-change (accessed 2026-12-13)
