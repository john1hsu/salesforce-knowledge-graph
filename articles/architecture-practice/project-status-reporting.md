---
id: kt:project-status-reporting
type: Concept
title: Project Status Reporting
aliases: [project status report, status report, project performance reporting, RAG status reporting]
domain: architecture-practice
summary: >-
  The recurring practice in which a project manager summarizes a project's health against its schedule, budget,
  scope and resources, usually with a red/amber/green rating, and distributes it to the sponsor, governance bodies and
  stakeholders so that variances, risks and decisions surface early.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:steering-committee, kt:risk-and-assumption-logs, kt:success-metrics-and-kpis, kt:stakeholder-mapping, kt:project-charter]
relations:
  - {predicate: partOf, object: kt:project-management-plan}
  - {predicate: dependsOn, object: kt:earned-value-management}
  - {predicate: usedBy, object: kt:project-manager}
sources:
  - id: s1
    title: "Manage Project Performance (Best Practices for Project Management)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/manage-project-performance
    type: official-learning
    accessed: 2026-12-13
  - id: s2
    title: "Monitor Project Progress (Technical Project Manager Responsibilities)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/monitor-project-progress
    type: official-learning
    accessed: 2026-12-13
  - id: s3
    title: "Project Status Report (VPAF Project Management Office)"
    publisher: University of Waterloo
    url: https://uwaterloo.ca/vpaf-project-management-office/node/196
    type: academic
    accessed: 2026-12-13
  - id: s4
    title: "11.1 Monitoring and Controlling Project Work (Project Management, 2nd Edition)"
    publisher: Cleveland State University Pressbooks
    url: https://pressbooks.ulib.csuohio.edu/projectmanagement2ndedition/wp-json/pressbooks/v2/chapters/331
    type: textbook
    accessed: 2026-12-13
  - id: s5
    title: "RAG status definitions"
    publisher: University of Cambridge, University Information Services
    url: https://www.uis.cam.ac.uk/node/1471
    type: academic
    accessed: 2026-12-13
created: 2026-12-13
---

# Project Status Reporting

Project status reporting is how a project tells its sponsor and stakeholders where it stands. Salesforce's project management training treats it as a core duty: the project manager reports performance through status meetings and written reports distributed to sponsors and stakeholders.[^s1] The University of Waterloo's project management office describes the status report as a regular, concise summary of the project measured against its constraints of schedule, resources and budget, sent to governance, the team and other stakeholders.[^s3] The practice is generic project management, not a Salesforce feature, but it is the main feedback loop on any Salesforce implementation, release train or Center of Excellence initiative.

## What a status report contains

Trailhead lists the usual content of a performance report: progress on project tasks, what was accomplished this period, what is planned for the next, earned value data, management information, and current issues, action items and risks.[^s1] A project management textbook separates three related report types: a status report (where the project stands at a point in time), a progress report (what was done during a period), and a forecast report (where current trends will take the project).[^s4] Its sample status report opens with an overall rating of green for on track, yellow for caution, and red for a problem.[^s4] Waterloo's template likewise rates overall health and resource health red, yellow or green by comparing actual progress with the planned schedule and milestones.[^s3]

## RAG ratings and escalation

A red/amber/green (RAG) rating only helps if every color maps to an action. The University of Cambridge's shared definitions tie each color to who must act: green means on track with no intervention needed, amber means an issue the delivery team can still handle but that may later need the oversight group, and red means a significant risk to schedule, scope, budget or resources that needs the oversight group to resolve.[^s5] The same scheme assigns an owner at each level and adds a closed state for items that no longer need watching.[^s5] On escalation, the sources agree on one rule: bad news travels early. Trailhead advises informing key stakeholders as soon as a project is really in trouble, and bringing facts plus alternatives or solutions.[^s1] Waterloo recommends telling the sponsor before a red report goes out, so the sponsor is not caught by surprise, and opening conversations about the constraints and risk mitigations whenever status turns yellow or red.[^s3]

## Measures behind the color

A color is only as good as the numbers behind it. Trailhead's earned value material gives the arithmetic that keeps ratings honest: cost variance is earned value minus actual cost, schedule variance is earned value minus planned value, and the cost and schedule performance indices divide earned value by actual cost and planned value.[^s1] Its worked example shows a project with negative cost and schedule variance and indices below 1, meaning it is over budget and behind schedule.[^s1] The technical project manager module adds budget indicators such as actual cost, cost variance and return on investment, and tells project managers to share variances with stakeholders so there are no surprises.[^s2]

## Cadence and audience

There is no single correct frequency. The textbook notes that reports may go out daily, weekly, monthly or quarterly, and that high-interest, high-influence stakeholders get more detail more often.[^s4] Waterloo sets a floor of at least monthly and expects the format to vary by audience.[^s3] Trailhead advises settling reporting needs at the start of the project, defining what information goes to whom, when and how.[^s1] The textbook also points out that a project dashboard can show current schedule and budget status between formal reports.[^s4] On Salesforce projects, teams often build that dashboard in the org itself, but the report still needs the project manager's judgment, not just raw metrics.

## Connections

Status reporting is part of the communication approach laid out in the `kt:project-management-plan` and authorized at the start by the `kt:project-charter`.[^s1] Its main audience is the `kt:steering-committee`, which acts when a red rating calls for oversight intervention.[^s5] The issues and risks section draws from the `kt:risk-and-assumption-logs`, and the measures come from `kt:earned-value-management` and the project's `kt:success-metrics-and-kpis`.[^s1] `kt:stakeholder-mapping` decides who gets which level of detail and how often.[^s4] The `kt:project-manager` owns the report and gathers updates from the team to produce it.[^s3]

## Sources
[^s1]: Salesforce Trailhead, "Manage Project Performance (Best Practices for Project Management)". https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/manage-project-performance (accessed 2026-12-13)
[^s2]: Salesforce Trailhead, "Monitor Project Progress (Technical Project Manager Responsibilities)". https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/monitor-project-progress (accessed 2026-12-13)
[^s3]: University of Waterloo, "Project Status Report (VPAF Project Management Office)". https://uwaterloo.ca/vpaf-project-management-office/node/196 (accessed 2026-12-13)
[^s4]: Cleveland State University Pressbooks, "11.1 Monitoring and Controlling Project Work (Project Management, 2nd Edition)". https://pressbooks.ulib.csuohio.edu/projectmanagement2ndedition/wp-json/pressbooks/v2/chapters/331 (accessed 2026-12-13)
[^s5]: University of Cambridge, University Information Services, "RAG status definitions". https://www.uis.cam.ac.uk/node/1471 (accessed 2026-12-13)
