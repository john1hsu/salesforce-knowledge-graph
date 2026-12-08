---
id: kt:requirements-traceability-matrix
type: Concept
title: Requirements Traceability Matrix
aliases: [RTM, traceability matrix, requirements trace matrix, bidirectional traceability matrix]
domain: architecture-practice
summary: >-
  A table that links each requirement, by a unique ID, to the artefacts that realize and verify it (user stories,
  design elements, metadata changes, test cases and deployments), so a Salesforce team can prove coverage, find
  orphaned work and assess the impact of a change in either direction.
release: "Winter '27"
status: concept
broader: [kt:requirements-engineering]
related: [kt:requirements-gathering, kt:user-stories, kt:user-acceptance-testing, kt:testing-strategy, kt:devops-center, kt:solution-design-document]
relations:
  - {predicate: usedBy, object: kt:business-analyst}
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: dependsOn, object: kt:source-tracking}
  - {predicate: contrastsWith, object: kt:raci-matrix}
sources:
  - id: s1
    title: "traceability matrix - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/traceability_matrix
    type: standards-body
    accessed: 2026-12-08
  - id: s2
    title: "traceability - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/traceability
    type: standards-body
    accessed: 2026-12-08
  - id: s3
    title: "SWE-059 - Bidirectional Traceability Between Software Requirements and Software Design"
    publisher: NASA Software Engineering Handbook
    url: https://swehb.nasa.gov/display/SWEHBVB/SWE-059+-+Bidirectional+Traceability+Between+Software+Requirements+and+Software+Design
    type: government
    accessed: 2026-12-08
  - id: s4
    title: "Construct a User Story (User Story Creation)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/user-story-creation/construct-a-user-story
    type: official-learning
    accessed: 2026-12-08
  - id: s5
    title: "How DevOps Center Keeps Track of User Changes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.devops_center_dev.meta/devops_center_dev/devops_center_dev_workitem.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s6
    title: "Create and Assign Work Items to Track Changes (Lifecycle Center Setup)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/devops-center-setup/create-and-assign-a-work-item
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# Requirements Traceability Matrix

A **requirements traceability matrix (RTM)** is a grid that records how requirements relate to the other products of
delivery. NIST's glossary, drawing on ISO/IEC/IEEE 24765, defines a traceability matrix as a record of the
relationship between two or more development products, such as a component's requirements and its design.[^s1]
Traceability itself is a discernible association among entities such as requirements, system elements,
verifications or tasks.[^s2] On a Salesforce project the rows are usually requirement IDs and the columns point to
user stories, design decisions, changed metadata, test cases and the release that carried them to production.

## How it works

Every requirement gets a unique identifier when it is captured, and each downstream artefact cites the ID it
satisfies. NASA's software engineering handbook recommends starting the matrix at project kick-off, giving every
element a unique ID, naming an owner, and keeping it current for the life of the project; links need not be
one-to-one, and small projects can hold it in a spreadsheet as long as it stays maintained.[^s3]

The matrix is **bidirectional**. Read forward, it shows that every requirement is addressed by design, build and
tests (coverage). Read backward, it shows that every design element or piece of code traces to a requirement, which
exposes orphaned work and gold-plating.[^s3] A single matrix can show both directions at once.[^s3]

Typical columns on a Salesforce delivery:

- **Requirement**: ID, statement, source stakeholder, priority, and functional or non-functional category.[^s3]
- **User story and acceptance criteria**: Trailhead advises that each story carries at least one acceptance criterion with a clear pass/fail result, which is what makes a requirement testable.[^s4]
- **Design reference**: the section of the solution design document or decision record that answers it.[^s1]
- **Change record**: the work item and commits that delivered it; DevOps Center tracks changes per work item and records each commit as a Change Submission.[^s5][^s6]
- **Verification**: unit, system and UAT test cases, with their latest pass/fail result.[^s3]
- **Release**: the promotion or deployment that reached production; a closed work item means the change is in production.[^s6]

## Why teams use it

The main payoff is **impact analysis**. When a requirement changes or is dropped, the links show which design
items, documentation, source code and tests are affected.[^s3] The matrix also supports verification reviews: gaps
reveal requirements with no test, design elements not yet implemented, or code with no parent requirement.[^s3]
Requirements discovered during design or build should be added to the matrix and the requirements baseline revised,
rather than slipping in untracked.[^s3]

## Limits and gotchas

An RTM is only as good as its upkeep; a stale matrix gives false assurance, which is why the NASA guidance assigns
ownership and reviews it at milestones.[^s3] On Salesforce, declarative changes made in Setup are easy to lose:
DevOps Center relies on source tracking (Source Member records capture what changed, who changed it and when) to
attach org changes to a work item, so metadata types outside source tracking need manual entries.[^s5] Remote changes
belong to an environment rather than a work item, so several work items sharing one sandbox see the same pending
changes, and developers must commit carefully to keep the trace clean.[^s5]

## When to use it (and when not)

Fixed-scope, regulated or formally assured programmes benefit most; NASA, for example, makes recorded bidirectional
traceability a mandatory requirement for its software projects.[^s3] Small agile teams can often get
enough traceability from consistent story IDs carried into work items, branch names and test cases, instead of a
separately maintained grid.[^s4][^s6]

## Connections

- Broader: **Requirements Engineering**, whose management activity the matrix implements.[^s2]
- Fed by **Requirements Gathering** and **User Stories**, whose acceptance criteria become the verification column.[^s4]
- Linked to **DevOps Center** work items and **Source Tracking**, which supply the change-record column.[^s5][^s6]
- Closed out by **User Acceptance Testing** and the wider **Testing Strategy**, which supply verification evidence.[^s3]
- Owned in practice by the **Business Analyst** and reviewed by the **Salesforce Architect**; it contrasts with a **RACI Matrix**, which maps people to responsibilities rather than requirements to artefacts.[^s1]

## Sources

[^s1]: NIST CSRC, "traceability matrix - Glossary". https://csrc.nist.gov/glossary/term/traceability_matrix (accessed 2026-12-08)
[^s2]: NIST CSRC, "traceability - Glossary". https://csrc.nist.gov/glossary/term/traceability (accessed 2026-12-08)
[^s3]: NASA Software Engineering Handbook, "SWE-059 - Bidirectional Traceability Between Software Requirements and Software Design". https://swehb.nasa.gov/display/SWEHBVB/SWE-059+-+Bidirectional+Traceability+Between+Software+Requirements+and+Software+Design (accessed 2026-12-08)
[^s4]: Trailhead, "Construct a User Story (User Story Creation)". https://trailhead.salesforce.com/content/learn/modules/user-story-creation/construct-a-user-story (accessed 2026-12-08)
[^s5]: Salesforce Developers, "How DevOps Center Keeps Track of User Changes". https://developer.salesforce.com/docs/atlas.en-us.devops_center_dev.meta/devops_center_dev/devops_center_dev_workitem.htm (accessed 2026-12-08)
[^s6]: Trailhead, "Create and Assign Work Items to Track Changes (Lifecycle Center Setup)". https://trailhead.salesforce.com/content/learn/modules/devops-center-setup/create-and-assign-a-work-item (accessed 2026-12-08)
