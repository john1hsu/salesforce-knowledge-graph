---
id: kt:product-backlog-management
type: Concept
title: Product Backlog Management
aliases: [backlog management, product backlog, backlog prioritization, backlog refinement, backlog grooming, Salesforce backlog]
domain: architecture-practice
summary: >-
  The ongoing practice of capturing, ordering, refining and selecting the work items (epics, stories, fixes, release
  updates) that improve a product; on Salesforce teams it is the single ordered queue that turns requests into sprint
  and release scope under governance.
release: "Winter '27"
status: concept
broader: [kt:agile-delivery, kt:salesforce-governance]
related: [kt:user-stories, kt:architecture-roadmaps, kt:salesforce-center-of-excellence, kt:release-updates, kt:org-check, kt:technical-debt-in-salesforce]
sources:
  - id: s1
    title: "The 2020 Scrum Guide"
    publisher: Ken Schwaber and Jeff Sutherland (Scrum Guides)
    url: https://www.scrumguides.org/scrum-guide.html
    type: community
    accessed: 2026-12-02
  - id: s2
    title: "FAS-IT Playbook - Epics and Stories (Issue Types)"
    publisher: U.S. General Services Administration (FAS-IT Playbook)
    url: https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/epics-and-stories/
    type: government
    accessed: 2026-12-02
  - id: s3
    title: "FAS-IT Playbook - Roadmaps, PIs, and Sprints"
    publisher: U.S. General Services Administration (FAS-IT Playbook)
    url: https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/roadmaps-pis-sprints/
    type: government
    accessed: 2026-12-02
  - id: s4
    title: "FAS-IT Playbook - Agile Resources - Terms & Definitions"
    publisher: U.S. General Services Administration (FAS-IT Playbook)
    url: https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/agile-terms-definitions
    type: government
    accessed: 2026-12-02
  - id: s5
    title: "How Can Agentforce Help Manage a Salesforce Backlog?"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2026/how-can-agentforce-help-manage-a-salesforce-backlog-podcast
    type: official-blog
    accessed: 2026-12-02
  - id: s6
    title: "Explore Product Management (Essential Habits for Salesforce Admins)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/essential-habits-for-salesforce-admins/explore-product-management
    type: official-learning
    accessed: 2026-12-02
created: 2026-12-02
---

# Product Backlog Management

**Product backlog management** is the continuous work of collecting everything a product might need, putting it in order, refining it into buildable pieces and handing the top of the list to the delivery team. The Scrum Guide defines the product backlog as an emergent, ordered list of what is needed to improve the product, and the single source of work for the team.[^s1] US federal agile guidance describes a backlog more generally as a holding area of issues, kept at portfolio, program or team level, from which work is prioritized and selected.[^s4]

For a Salesforce org the backlog is where enhancement requests, bugs, technical debt and platform-driven changes compete for the same admin and developer capacity. A 2026 Salesforce Admins podcast stresses that a backlog is a commitment to prioritize work, not a to-do list or task list.[^s5]

## Roles and accountability

In Scrum, one person, the Product Owner, is accountable for backlog management: developing and communicating the Product Goal, creating and explaining backlog items, ordering them, and keeping the backlog transparent and understood. The work can be delegated, but the accountability cannot, and the Product Owner is a person, not a committee.[^s1] The GSA playbook splits content authority by level: the Product Owner owns the team backlog and prioritizes and accepts stories, while the Product Manager owns the program backlog and prioritizes and accepts features.[^s4] On Salesforce programmes, the podcast recommends that a steering committee with executive sponsors also review the backlog regularly, so prioritization stays fair and visible.[^s5]

## Structure: goal, hierarchy, readiness

The backlog's commitment is the **Product Goal**, a long-term target state of the product that the team fulfils or abandons before taking on the next one.[^s1] Items are layered by size. GSA's standard hierarchy runs Initiative, Capability, Portfolio Epic, Epic and Story; an epic fits inside one program increment, a story inside one sprint, and tasks and bugs sit at story level.[^s2] Its definition of ready for a story requires INVEST compliance, acceptance criteria, an estimate, identified dependencies and a size that fits a sprint; epics also need a benefit statement and a WSJF estimate.[^s2] Scrum calls items that the team can finish within one sprint "ready for selection".[^s1]

## Refinement and selection

**Refinement** breaks items into smaller, more precise ones and adds description, order and size. It is ongoing, and the developers who will do the work size it.[^s1] In GSA's practice the Product Owner prioritizes stories during backlog refinement, and every program also runs PI planning and pre-PI planning.[^s2][^s3] At **Sprint Planning** the team agrees why the sprint is valuable (the Sprint Goal), which backlog items to pull, and how to do them, often splitting items into tasks of a day or less; for a one-month sprint the event is time-boxed to eight hours.[^s1] The backlog also feeds longer horizons: GSA plans in layers from strategic roadmap through PI plan and sprint plan to a daily plan.[^s3]

## Prioritizing a Salesforce backlog

The podcast's practical advice for admins and architects:

- Capture every request, improvement and idea in one central place, and score them all against the same criteria.[^s5]
- Phrase each item with an action verb and enough detail that effort can be estimated, ideally as a plain-language user story.[^s5]
- Turn value, effort and risk into a number; RICE scores Reach, Impact, Confidence and Effort.[^s5]
- Review the backlog twice a month when it is heavy and monthly when it is light, and archive completed items rather than deleting them.[^s5]
- Store it in Salesforce itself, for example as a custom object with status picklists and custom scoring fields.[^s5]

Platform-driven work belongs in the same queue. Trailhead's admin product-management unit points to the Release Updates page in Setup, grouped into Needs Action, Due Soon, Overdue and Archived, and to Org Check, whose findings carry a score, as inputs for deciding what to tackle next.[^s6]

## Gotchas

A backlog without a single accountable owner drifts into a wish list; Scrum's one-person rule exists to prevent that.[^s1] Items that are too large to fit a sprint, unestimated or missing acceptance criteria are not ready and should go back to refinement.[^s2] And mixing scoring scales across requesters defeats prioritization, which is why the podcast insists on common criteria.[^s5]

## Connections

Backlog management is a practice within **agile delivery** (`kt:agile-delivery`), whose planning layers it feeds.[^s3] It is also part of **Salesforce governance** (`kt:salesforce-governance`): Trailhead frames the admin's governance framework, sometimes called a Center of Excellence (`kt:salesforce-center-of-excellence`), as part of product management.[^s6] Its main item type is the `kt:user-stories` node, refined until it is ready for a sprint.[^s2] Its longer horizon is the roadmap (`kt:architecture-roadmaps`).[^s3] Platform inputs such as `kt:release-updates` and `kt:org-check` findings enter it alongside business requests, as does `kt:technical-debt-in-salesforce` remediation.[^s6]

## Sources

[^s1]: Ken Schwaber and Jeff Sutherland, "The 2020 Scrum Guide". https://www.scrumguides.org/scrum-guide.html (accessed 2026-12-02)
[^s2]: U.S. General Services Administration, "FAS-IT Playbook - Epics and Stories (Issue Types)". https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/epics-and-stories/ (accessed 2026-12-02)
[^s3]: U.S. General Services Administration, "FAS-IT Playbook - Roadmaps, PIs, and Sprints". https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/roadmaps-pis-sprints/ (accessed 2026-12-02)
[^s4]: U.S. General Services Administration, "FAS-IT Playbook - Agile Resources - Terms & Definitions". https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/agile-terms-definitions (accessed 2026-12-02)
[^s5]: Salesforce Admins, "How Can Agentforce Help Manage a Salesforce Backlog?" (podcast, 2026-03-19). https://admin.salesforce.com/blog/2026/how-can-agentforce-help-manage-a-salesforce-backlog-podcast (accessed 2026-12-02)
[^s6]: Trailhead, "Explore Product Management (Essential Habits for Salesforce Admins)". https://trailhead.salesforce.com/content/learn/modules/essential-habits-for-salesforce-admins/explore-product-management (accessed 2026-12-02)
