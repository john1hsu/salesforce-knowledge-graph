---
id: kt:definition-of-done
type: Concept
title: Definition of Done
aliases: [DoD, Done criteria, team definition of done]
domain: architecture-practice
summary: >-
  A team-wide, written set of quality standards that every backlog item must meet before it counts as finished and
  releasable; in Scrum it is the commitment attached to the Increment, and on Salesforce teams it typically bundles
  tests, coverage, scans and acceptance criteria into one gate.
release: "Winter '27"
status: concept
broader: [kt:agile-delivery]
related: [kt:scrum, kt:user-stories, kt:user-acceptance-testing, kt:testing-strategy, kt:non-functional-requirements, kt:code-analyzer]
sources:
  - id: s1
    title: "The 2020 Scrum Guide"
    publisher: Ken Schwaber and Jeff Sutherland (Scrum Guides)
    url: https://www.scrumguides.org/scrum-guide.html
    type: community
    accessed: 2026-12-04
  - id: s2
    title: "What is a Definition of Done?"
    publisher: Scrum.org
    url: https://www.scrum.org/resources/what-definition-done
    type: community
    accessed: 2026-12-04
  - id: s3
    title: "FAS-IT Playbook - Requirements & Criteria"
    publisher: U.S. General Services Administration (GSA FAS)
    url: https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/requirements-criteria/
    type: government
    accessed: 2026-12-04
  - id: s4
    title: "Agile lexicon"
    publisher: 18F, U.S. General Services Administration
    url: https://guides.18f.org/agile/agile-lexicon
    type: government
    accessed: 2026-12-04
  - id: s5
    title: "Learn the Elements of the Scrum Workflow (Scrum and Kanban at Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/modules/scrum-and-kanban-at-salesforce/units/learn-the-elements-of-the-scrum-workflow
    type: official-learning
    accessed: 2026-12-04
created: 2026-12-04
---

# Definition of Done

The **Definition of Done (DoD)** is a shared, written statement of the quality standards a piece of work must meet before a team may call it finished. The 2020 Scrum Guide describes it as a formal description of the Increment's state once it meets the quality measures the product requires, and names it the commitment that belongs to the Increment, alongside the Product Goal for the Product Backlog and the Sprint Goal for the Sprint Backlog.[^s1] Scrum.org frames it as every ingredient an Increment needs to be complete and releasable.[^s2] Outside Scrum the idea is the same: GSA's FAS IT-Playbook calls it an agreed set of requirements applied consistently as the official gate between "in progress" and "done".[^s3]

## How it works

The rule is binary. In the Scrum Guide, an Increment exists only once a Product Backlog item meets the DoD; an item that falls short cannot be released or even shown at the Sprint Review, and goes back to the Product Backlog for later consideration.[^s1] The DoD is also what makes progress transparent, because everyone shares one understanding of what completed work includes.[^s1][^s2] Developers must conform to it, use it to size what they can forecast in Sprint Planning, and inspect it at the Sprint Retrospective.[^s1]

Who writes it depends on the organization. If the organization already sets a DoD as a standard, every Scrum team must follow it as a minimum and may add to it; otherwise each team writes one fit for its product.[^s1][^s2] Several teams building one product must agree on and follow the same DoD.[^s1] Scrum.org suggests the simplest start is the team collaborating and writing its criteria down together, and notes that complex work tends to add more stringent characteristics over time.[^s2]

## What goes in it

Typical criteria are cross-cutting quality checks rather than feature behaviour. GSA's examples include a target percentage of unit-test code coverage, automated tests created and passing for each story, acceptance criteria met, and security scans showing no critical vulnerabilities.[^s3] Scrum.org's example for a health application lists completed testing, no known defects, a passed code review, HIPAA compliance and general security requirements.[^s2] 18F's lexicon lists related quality standards such as unit tests on every build, coverage targets, and non-functional needs like performance and browser compatibility.[^s4]

Trailhead's Scrum unit gives Salesforce's own shorthand: work counts as complete when it is checked-in, tested, and deployed.[^s5] It treats unfinished work in progress as waste and has teammates swarm to finish the last stretch before starting anything new.[^s5] Teams there aim to ship value every two-week sprint rather than holding work for Salesforce's thrice-yearly platform releases.[^s5]

## DoD vs. acceptance criteria

The two are complementary and often confused. 18F defines the DoD as a team working agreement that applies to every user story, while acceptance criteria are story-specific conditions describing one story's functional goals, usable for a demo or an automated test.[^s4] GSA calls acceptance criteria the "what" of a story and treats meeting them as one line of the DoD.[^s3] In short, acceptance criteria say whether this story does the right thing; the DoD says whether any story was built to the team's quality bar.[^s3][^s4]

## Gotchas

A DoD that lives only in people's heads defeats its purpose of transparency, so write it down and keep it visible.[^s1][^s2] Partially done items should not be demonstrated or released as if they were finished; they return to the backlog.[^s1] Keep the list to checks the team can actually perform every time, and tighten it in retrospectives as automation improves.[^s1][^s2]

## Connections

The DoD is a core practice of **agile delivery** (`kt:agile-delivery`) and one of the three commitments in **Scrum** (`kt:scrum`).[^s1] It applies uniformly to every item written as `kt:user-stories`, whose own acceptance criteria are one of its checks.[^s3][^s4] Its test and coverage lines put a team's `kt:testing-strategy` into daily practice, and passing them precedes business sign-off in `kt:user-acceptance-testing`.[^s3][^s4] Quality attributes from `kt:non-functional-requirements`, such as performance and compatibility, often appear as DoD items.[^s4] Security-scan criteria are where a Salesforce team would require a clean run of a static-analysis tool such as `kt:code-analyzer`.[^s3]

## Sources

[^s1]: Ken Schwaber and Jeff Sutherland, "The 2020 Scrum Guide". https://www.scrumguides.org/scrum-guide.html (accessed 2026-12-04)
[^s2]: Scrum.org, "What is a Definition of Done?". https://www.scrum.org/resources/what-definition-done (accessed 2026-12-04)
[^s3]: U.S. General Services Administration, "FAS-IT Playbook - Requirements & Criteria". https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/requirements-criteria/ (accessed 2026-12-04)
[^s4]: 18F, U.S. General Services Administration, "Agile lexicon". https://guides.18f.org/agile/agile-lexicon (accessed 2026-12-04)
[^s5]: Trailhead, "Learn the Elements of the Scrum Workflow (Scrum and Kanban at Salesforce)". https://trailhead.salesforce.com/en/modules/scrum-and-kanban-at-salesforce/units/learn-the-elements-of-the-scrum-workflow (accessed 2026-12-04)
