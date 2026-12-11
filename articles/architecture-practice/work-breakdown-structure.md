---
id: kt:work-breakdown-structure
type: Concept
title: Work Breakdown Structure
aliases: [WBS, WBS dictionary, work packages]
domain: architecture-practice
summary: >-
  A deliverable-oriented, hierarchical decomposition of a project's total scope down to work packages that can be
  assigned, estimated and tracked; with its WBS dictionary it forms part of the scope baseline and is the input to
  the schedule, cost estimate and responsibility assignments of a Salesforce implementation.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:project-charter, kt:statement-of-work, kt:raci-matrix, kt:change-control-board]
relations:
  - {predicate: dependsOn, object: kt:requirements-gathering}
  - {predicate: partOf, object: kt:project-management-plan}
  - {predicate: contrastsWith, object: kt:product-backlog-management}
sources:
  - id: s1
    title: "Plan the Activities, Schedule, and Cost (Best Practices for Project Management)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/plan-the-activities-schedule-and-cost
    type: official-learning
    accessed: 2026-12-11
  - id: s2
    title: "Get to Know Project Management Fundamentals (Project Management Essentials)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/get-to-know-project-management-fundamentals
    type: official-learning
    accessed: 2026-12-11
  - id: s3
    title: "Work Breakdown Structure: Define the Work Before You Build It"
    publisher: Project Management Institute
    url: https://www.pmi.org/blog/work-breakdown-structure
    type: standards-body
    accessed: 2026-12-11
  - id: s4
    title: "Applying the work breakdown structure to the project management lifecycle"
    publisher: Project Management Institute (PMI Global Congress 2008 paper)
    url: https://www.pmi.org/learning/library/applying-work-breakdown-structure-project-lifecycle-6979
    type: academic
    accessed: 2026-12-11
  - id: s5
    title: "5.4. Work Breakdown Structures (Essentials of Project Management)"
    publisher: eCampusOntario Pressbooks
    url: https://ecampusontario.pressbooks.pub/essentialsofprojectmanagement/chapter/5-4-work-breakdown-structures/
    type: textbook
    accessed: 2026-12-11
created: 2026-12-11
---

# Work Breakdown Structure

A work breakdown structure (WBS) breaks the total scope of a project into a hierarchy of smaller, manageable components. The Project Management Institute (PMI) describes it as deliverable-oriented: the top is the whole project, each level adds detail, and the lowest level is the work package.[^s3] Salesforce's project management training lists creating a WBS as part of scope management during planning, alongside validating and controlling scope.[^s2] Its planning unit calls the WBS the common tool for capturing scope, built from requirements supplied by the sponsor and key stakeholders, and says the schedule and cost are planned from it.[^s1] The concept is generic project-management practice rather than a Salesforce feature, but it is how many Salesforce implementations turn a signed scope into plannable work.

## Structure and rules

A WBS is usually coded with outline numbers. Trailhead's example runs from 1.0 for the whole system, through 1.1 and 1.1.1 subdeliverables, down to leaf items such as defining software evaluation criteria.[^s1] A textbook treatment shows the same coding letting a team filter one branch, for example sending only the electrical branch to a subcontractor.[^s5] The governing principle is the **100% rule**: the WBS contains all of the work in scope, and the children of any element add up to exactly that element, no more and no less.[^s3][^s4] PMI's shorthand is that work missing from the WBS is not part of the project.[^s3]

The **work package** is the lowest level. PMI says each one has a unique identifier and a single point of responsibility and can be estimated, managed and measured; a control account above work packages is where scope, budget and schedule are integrated for performance measurement.[^s3] The textbook treats work packages as assignable units, given to one person, one contractor or one team, and suggests reassessing any WBS with more than five layers of sub-deliverables.[^s5] A PMI conference paper adds that a WBS should have at least two levels and be created by the people who will do the work.[^s4]

The **WBS dictionary** documents each element: its scope, milestones, responsible party, resources and acceptance criteria.[^s3] The textbook calls it a living document and offers a template with responsibility, schedule, resource, cost, quality and acceptance columns.[^s5]

## Deliverables, not activities

PMI's main guidance is to build the WBS from deliverables, and it names activity lists as the most common mistake.[^s3] The 2008 PMI paper argues the same and describes the WBS as the "what" of a project, not the how or when.[^s4] Practice varies at the leaf level: the textbook names deliverables with nouns but phrases work packages with verbs, and Trailhead's example labels its leaves as activities.[^s5][^s1] A WBS is also not a schedule or an org chart; dependencies and dates come later.[^s3]

## How it feeds the plan

The WBS is the input to activity definition, sequencing and schedule development, and it supports cost estimating, resource allocation and risk assessment.[^s4] On Trailhead, durations are estimated for each WBS activity, laid out in a Gantt chart with predecessors, and costed from people's rates and purchases.[^s1] Costs and hours roll up the tree, so a parent's cost is the sum of its children, which helps with make-or-buy decisions.[^s5] Once approved, the scope statement, WBS and dictionary form the scope baseline, which PMI says should be change-controlled.[^s3][^s4]

## Gotchas

- **Fixing dates first:** Trailhead warns that imposing a deadline and budget before understanding scope is a mistake.[^s1]
- **Hidden work:** PMI flags under-scoped work such as supervision and rework, and gaps that invite scope creep.[^s3]
- **Over-decomposition:** stop when packages can be estimated and tracked, before detail costs more than it informs.[^s3]

## Connections

The WBS sits under `kt:salesforce-governance` because its baseline is what change control protects.[^s3] It **depends on** `kt:requirements-gathering`, since Trailhead builds scope from sponsor and stakeholder requirements.[^s1] It is **part of** `kt:project-management-plan`, the planning stage in which Salesforce's training places WBS creation.[^s2] It **contrasts with** `kt:product-backlog-management`: PMI notes that on adaptive projects the WBS can align with a backlog of epics and user stories.[^s3] It follows the `kt:project-charter` and the contractual scope in a `kt:statement-of-work`, and its single point of responsibility per package is what a `kt:raci-matrix` records.[^s3] Changes to the baselined WBS go through a `kt:change-control-board`.[^s4]

## Sources
[^s1]: Salesforce Trailhead, "Plan the Activities, Schedule, and Cost", Best Practices for Project Management. https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/plan-the-activities-schedule-and-cost (accessed 2026-12-11)
[^s2]: Salesforce Trailhead, "Get to Know Project Management Fundamentals", Project Management Essentials. https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/get-to-know-project-management-fundamentals (accessed 2026-12-11)
[^s3]: Project Management Institute, "Work Breakdown Structure: Define the Work Before You Build It", PMI Blog. https://www.pmi.org/blog/work-breakdown-structure (accessed 2026-12-11)
[^s4]: S. A. Brotherton, R. T. Fried, E. S. Norman, "Applying the work breakdown structure to the project management lifecycle", PMI Global Congress 2008. https://www.pmi.org/learning/library/applying-work-breakdown-structure-project-lifecycle-6979 (accessed 2026-12-11)
[^s5]: eCampusOntario Pressbooks, "5.4. Work Breakdown Structures", Essentials of Project Management. https://ecampusontario.pressbooks.pub/essentialsofprojectmanagement/chapter/5-4-work-breakdown-structures/ (accessed 2026-12-11)
