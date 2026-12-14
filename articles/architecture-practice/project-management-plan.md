---
id: kt:project-management-plan
type: Concept
title: Project Management Plan
aliases: [PM plan, PMP document, project plan, Project Management Plan Lite, PM Plan Lite]
domain: architecture-practice
summary: >-
  The document, built after the charter is approved (or, on a Salesforce partner project, after the statement of work
  is signed), that sets out how a project will be managed, documented and produced: its objectives and scope, how
  scope, schedule and budget are controlled, who does what, and how risks, changes, reporting and communication are
  handled. Salesforce offers Micro, Lite and Large templates sized to the project.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:raci-matrix, kt:project-status-reporting, kt:risk-and-assumption-logs, kt:change-control-board, kt:change-order-process]
relations:
  - {predicate: dependsOn, object: kt:project-charter}
  - {predicate: dependsOn, object: kt:statement-of-work}
  - {predicate: hasPart, object: kt:work-breakdown-structure}
  - {predicate: hasPart, object: kt:communication-plan}
sources:
  - id: s1
    title: "Discover Project Management Plan Lite (Project Management Plan Lite)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/discover-pm-plan-lite
    type: official-learning
    accessed: 2026-12-14
  - id: s2
    title: "Use Project Management Plan Lite (Project Management Plan Lite)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/use-pm-plan-lite
    type: official-learning
    accessed: 2026-12-14
  - id: s3
    title: "Get to Know Project Management Fundamentals (Project Management Essentials)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/get-to-know-project-management-fundamentals
    type: official-learning
    accessed: 2026-12-14
  - id: s4
    title: "Brainstorm, Plan, and Schedule Your Project (Technical Project Manager Responsibilities)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/brainstorm-plan-and-schedule-your-project
    type: official-learning
    accessed: 2026-12-14
  - id: s5
    title: "Design and development of a schedule management plan"
    publisher: Project Management Institute
    url: https://www.pmi.org/learning/library/project-development-schedule-management-plan-6205
    type: standards-body
    accessed: 2026-12-14
  - id: s6
    title: "5. Project Planning (Project Management Fundamentals)"
    publisher: Seneca Polytechnic Pressbooks
    url: https://pressbooks.senecapolytechnic.ca/projectmanagementfundamentals/?p=69
    type: textbook
    accessed: 2026-12-14
created: 2026-12-14
---

# Project Management Plan

A project management plan is the document that says how a project will be run. Salesforce's Trailhead glossary defines it as the document that sets out how the project is managed, documented and produced.[^s1] Salesforce's general project-management training describes it as the document used to execute, monitor and control, and close the project, and places it in the Develop the Plan step that follows an approved charter.[^s3] PMI material calls it the main guiding document for project planning, one that pulls together several subsidiary plans such as a schedule management plan.[^s5] The term is generic project-management language, not a Salesforce feature, but Salesforce publishes its own templates for partner-led implementations.

## Salesforce templates: Micro, Lite and Large

Trailhead offers three templates sized to the work: Micro for the smallest projects, Lite for small to medium projects, and Large for bigger ones.[^s1] On a partner engagement the plan records how customer and partner will manage the project together, and Salesforce recommends raising it during pre-sales and listing it in the statement of work as a deliverable owed to the customer.[^s1] Trailhead calls the plan the project manager's most important tool for managing expectations.[^s1]

## What goes in it

The Lite template groups its sections around four questions:[^s2]

- **Why the project exists:** overview, business objectives, the customer's critical success factors, and what is in and out of scope.[^s2]
- **Constraints:** how scope, schedule and budget are managed, plus a flexibility section recording whether scope, cost, time or quality gives first.[^s2]
- **Work responsibilities:** roles on both the customer and partner teams, and the escalation path.[^s2]
- **Managing the project:** a RAID log (risks, actions, issues, dependencies), change control, status reporting, and a communication plan.[^s2]

The budget section tracks variance against a cost baseline, which is either the SOW cost or the cost fixed at the end of the architect stage.[^s2] The generic view in Project Management Essentials is broader: the plan covers scope (including the work breakdown structure), schedule, cost, quality, resources, communications, risks, procurement and stakeholders.[^s3] A project-management textbook makes a useful distinction: scope states what work will be done, while the other plans state how it will be done.[^s6]

## How it is built

On a Salesforce partner project, work on the plan starts once the deal closes and the SOW is signed.[^s2] The project manager holds a knowledge-transfer meeting with sales, checks with the technical architect that the SOW is realistic, finds risks and issues the handover missed, and explains scope and risk management to the customer.[^s2] The plan is then reviewed with the customer and revised until they sign off; Trailhead estimates one to two hours of writing once the inputs are gathered.[^s2] For technical projects, Trailhead stresses involving security early and naming who signs off on which parts of the project.[^s4]

## Gotchas

- **Scaling it wrongly:** a full plan suits medium to complex projects and is rarely worth it for simple ones, which is why Micro and Lite templates exist.[^s6][^s1]
- **Treating it as static:** the plan governs monitoring and control, so it must be checked against progress and adjusted.[^s3]
- **Ignoring the triple constraint:** a change to scope, cost or schedule affects the other two, even when stakeholders agree to it.[^s4]
- **Uncosted changes:** PMI guidance asks that every change be analyzed for both cost and time impact.[^s5]

## Connections

The plan sits under `kt:salesforce-governance` because it defines how scope, schedule and budget are controlled.[^s2] It **depends on** `kt:project-charter`, which must be approved before planning starts,[^s3] and on `kt:statement-of-work`, the contract that triggers the plan and supplies its overview and baseline cost on partner projects.[^s2] It **has part** `kt:work-breakdown-structure`, which Trailhead lists under scope planning,[^s3] and `kt:communication-plan`, one of the Lite template's sections.[^s2] Its RAID section is kept in `kt:risk-and-assumption-logs`, its reporting section drives `kt:project-status-reporting`, and its roles section is made precise in a `kt:raci-matrix`.[^s2] Its change-control section is put into practice by a `kt:change-control-board` and the `kt:change-order-process`, so that approved scope changes can be assessed for impact.[^s2][^s6]

## Sources
[^s1]: Salesforce Trailhead, "Discover Project Management Plan Lite", Project Management Plan Lite. https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/discover-pm-plan-lite (accessed 2026-12-14)
[^s2]: Salesforce Trailhead, "Use Project Management Plan Lite", Project Management Plan Lite. https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/use-pm-plan-lite (accessed 2026-12-14)
[^s3]: Salesforce Trailhead, "Get to Know Project Management Fundamentals", Project Management Essentials. https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/get-to-know-project-management-fundamentals (accessed 2026-12-14)
[^s4]: Salesforce Trailhead, "Brainstorm, Plan, and Schedule Your Project", Technical Project Manager Responsibilities. https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/brainstorm-plan-and-schedule-your-project (accessed 2026-12-14)
[^s5]: Christopher W. Carson, "Design and development of a schedule management plan", PMI Global Congress 2011 EMEA, Project Management Institute. https://www.pmi.org/learning/library/project-development-schedule-management-plan-6205 (accessed 2026-12-14)
[^s6]: Shelly Morris, "5. Project Planning", Project Management Fundamentals, Seneca Polytechnic Pressbooks. https://pressbooks.senecapolytechnic.ca/projectmanagementfundamentals/?p=69 (accessed 2026-12-14)
