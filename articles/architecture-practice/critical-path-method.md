---
id: kt:critical-path-method
type: Concept
title: Critical Path Method
aliases: [CPM, critical path, critical path scheduling, total float]
domain: architecture-practice
summary: >-
  A network scheduling technique that uses forward and backward passes over the project's activities and their
  dependencies to find the longest chain of work, which sets the shortest possible project duration, and the float
  available on every other activity; used to plan and protect the timeline of a Salesforce implementation.
release: "Winter '27"
status: concept
broader: [kt:project-management-plan]
related: [kt:work-breakdown-structure, kt:project-estimation, kt:minimum-viable-product, kt:project-status-reporting, kt:cutover-plan, kt:resource-capacity-planning]
relations:
  - {predicate: dependsOn, object: kt:work-breakdown-structure}
  - {predicate: contrastsWith, object: kt:kanban}
sources:
  - id: s1
    title: "Execute the Project and Manage Your Budget (Project Management Essentials)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/execute-the-project-and-manage-your-budget
    type: official-learning
    accessed: 2026-12-19
  - id: s2
    title: "Plan the Activities, Schedule, and Cost (Best Practices for Project Management)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/plan-the-activities-schedule-and-cost
    type: official-learning
    accessed: 2026-12-19
  - id: s3
    title: "Follow the yellow brick road (the critical path)"
    publisher: Project Management Institute (PMI Global Congress 2011 paper, W. J. Scott)
    url: https://www.pmi.org/learning/library/critical-path-scheduling-work-breakdown-6212
    type: academic
    accessed: 2026-12-19
  - id: s4
    title: "Fundamental Scheduling Procedures (Project Management for Construction, ch. 10)"
    publisher: Carnegie Mellon University
    url: https://www.cmu.edu/cee/projects/PMbook/10_Fundamental_Scheduling_Procedures.html
    type: textbook
    accessed: 2026-12-19
  - id: s5
    title: "5.6. Managing the Schedule (Essentials of Project Management)"
    publisher: eCampusOntario Pressbooks
    url: https://ecampusontario.pressbooks.pub/essentialsofprojectmanagement/chapter/5-6-managing-the-schedule/
    type: textbook
    accessed: 2026-12-19
  - id: s6
    title: "8.3 Critical Path and Float (Project Management for Instructional Designers)"
    publisher: Pressbooks (Wiley et al., Brigham Young University)
    url: https://pressbooks.pub/pm4id/chapter/8-3-critical-path-and-float/
    type: textbook
    accessed: 2026-12-19
created: 2026-12-19
---

# Critical Path Method

The critical path method (CPM) is a scheduling technique that models a project as a network of activities linked by dependencies and finds the longest chain of work through it. That chain, the critical path, sets the shortest time in which the whole project can finish: a delay to any activity on it delays the project unless later critical work is finished early.[^s3][^s4] Salesforce's project management training presents the critical path as the set of activities that most affect finishing on schedule and the ones a project manager should watch most closely on the way to a minimum viable product.[^s1] CPM is generic project-management practice, not a Salesforce feature, but it is how a waterfall or hybrid Salesforce implementation turns its scope into a defensible timeline.

## Inputs

CPM starts from the work breakdown structure. A PMI conference paper says finding the critical path begins with the WBS, and a textbook adds that every work package must appear in the network, because leaving one out can change duration, cost and resources.[^s3][^s5] Each activity then needs a duration and its predecessors. Trailhead's planning unit defines a predecessor as an activity that must be completed first, gives the example that quote responses cannot be evaluated before the request for quote is sent, and warns that predecessor logic can get complex and must be right for the schedule to be accurate.[^s2] The PMI paper classifies dependencies as mandatory, discretionary or external, and notes that leads and lags can adjust finish-to-start links.[^s3] Activity-on-node diagrams are the usual way to draw the network today; they avoid the dummy activities that activity-on-arrow diagrams can need.[^s4][^s5]

## How the calculation works

A **forward pass** moves from the start of the network and computes each activity's early start and early finish; where several predecessors converge, the latest of their finishes wins.[^s3][^s4] A **backward pass** moves back from the finish and computes late finish and late start; where paths diverge, the earliest value wins.[^s3] The textbook treatments describe the same two passes and note that resource calendars, such as equipment available only on some days, can shift the dates they produce.[^s5][^s6]

**Float** (or slack) is the room an activity has to slip. Total float, late start minus early start, is how far an activity can be delayed without delaying the project; free float is how far it can slip without delaying any successor, so free float is never more than total float.[^s3][^s4] Activities with zero total float form the critical path, and a network can have more than one.[^s3][^s4] Float can go negative when the calculated finish is later than the target date, which signals the plan cannot meet its deadline as drawn.[^s6]

## Using it on a Salesforce project

Trailhead shows the result most often communicated as a Gantt chart, where each activity is a bar whose position and length show start, duration and end, and which can be shown in outline form or as bars for executives.[^s1][^s2] Its worked schedule counts only working days and shows a predecessor with a lag, such as a task starting ten days after another.[^s2] Once the path is known, the PMI paper lists the levers for a schedule that is too long: fast tracking, crashing, changing dependency logic and changing resources.[^s3] It also warns that moving a resource off a non-critical activity for longer than that activity's float simply creates a second critical path.[^s3]

## Gotchas

- **Fixed-duration assumption:** basic CPM assumes durations are known and ignores resource limits beyond those implied by precedence, so resource conflicts must be modeled or levelled separately.[^s4][^s3]
- **Logic quality degrades with size:** the PMI paper notes that dependency quality falls as the network grows and that excess finish-to-start links lengthen the schedule.[^s3]
- **Tool output needs judgment:** manual passes are error prone, and scheduling software still has to be checked with common sense.[^s6]

## Connections

CPM sits under `kt:project-management-plan`, the planning stage where Trailhead builds the schedule and cost.[^s2] It **depends on** `kt:work-breakdown-structure`, since the WBS supplies the activities in the network.[^s3][^s5] Durations come from `kt:project-estimation`, and the path is what `kt:project-status-reporting` watches, because a slip on it moves the go-live date and the `kt:cutover-plan`.[^s1][^s3] Trailhead ties the critical path to reaching a `kt:minimum-viable-product`.[^s1] It **contrasts with** `kt:kanban`, which the same Trailhead unit presents as a board of cards flowing through columns rather than a dated network.[^s1] Resource levelling against float links it to `kt:resource-capacity-planning`.[^s3]

## Sources
[^s1]: Salesforce Trailhead, "Execute the Project and Manage Your Budget", Project Management Essentials. https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/execute-the-project-and-manage-your-budget (accessed 2026-12-19)
[^s2]: Salesforce Trailhead, "Plan the Activities, Schedule, and Cost", Best Practices for Project Management. https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/plan-the-activities-schedule-and-cost (accessed 2026-12-19)
[^s3]: W. J. Scott, "Follow the yellow brick road (the critical path)", PMI Global Congress 2011 North America. https://www.pmi.org/learning/library/critical-path-scheduling-work-breakdown-6212 (accessed 2026-12-19)
[^s4]: Carnegie Mellon University, "Fundamental Scheduling Procedures", Project Management for Construction, ch. 10. https://www.cmu.edu/cee/projects/PMbook/10_Fundamental_Scheduling_Procedures.html (accessed 2026-12-19)
[^s5]: eCampusOntario Pressbooks, "5.6. Managing the Schedule", Essentials of Project Management. https://ecampusontario.pressbooks.pub/essentialsofprojectmanagement/chapter/5-6-managing-the-schedule/ (accessed 2026-12-19)
[^s6]: Wiley et al., "8.3 Critical Path and Float", Project Management for Instructional Designers. https://pressbooks.pub/pm4id/chapter/8-3-critical-path-and-float/ (accessed 2026-12-19)
