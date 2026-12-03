---
id: kt:kanban
type: Concept
title: Kanban
aliases: [Kanban method, Kanban workflow, Kanban board, Scrumban, WIP limits, work-in-progress limits]
domain: architecture-practice
summary: >-
  A flow-based agile method that makes work visible on a board, caps work in progress per workflow stage and lets
  the team pull the next item as capacity frees up; Salesforce uses it for interruption-driven teams such as
  operations, platform support and architecture.
release: "Winter '27"
status: concept
broader: [kt:agile-delivery]
related: [kt:product-backlog-management, kt:value-stream-mapping, kt:lessons-learned-retrospective, kt:user-stories, kt:path, kt:hypercare]
relations:
  - {predicate: alternativeTo, object: kt:scrum}
sources:
  - id: s1
    title: "Learn About Kanban (Scrum and Kanban at Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/learn-about-kanban
    type: official-learning
    accessed: 2026-12-03
  - id: s2
    title: "Choose the Best Workflow (Scrum and Kanban at Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/choose-the-best-workflow
    type: official-learning
    accessed: 2026-12-03
  - id: s3
    title: "Introduction to Kanban Part 1"
    publisher: 18F, U.S. General Services Administration (digital.gov)
    url: https://digital.gov/s3/files/m-files/IntroToKanbanPartI.pdf
    type: government
    accessed: 2026-12-03
  - id: s4
    title: "Popular Approaches to Agile Adoption"
    publisher: U.S. General Services Administration (GSA IT)
    url: https://tech.gsa.gov/guides/popular_approaches/
    type: government
    accessed: 2026-12-03
  - id: s5
    title: "Use Kanban to Work with Graphical Views of Your Records"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=kanban.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s6
    title: "Visualize Success with Path and Kanban"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/visualize-success-with-path-and-kanban
    type: official-learning
    accessed: 2026-12-03
created: 2026-12-03
---

# Kanban

**Kanban** is an agile delivery method built around continuous flow rather than fixed-length iterations. Work items sit as cards on a physical or virtual board whose columns map the stages of the team's workflow, each stage has a cap on how many items may be in progress, and the team pulls the next item only when it has capacity.[^s1][^s3] The Japanese word means roughly a visible sign or card; Toyota line workers used real cards to signal manufacturing steps, and GSA describes the visual cues as a way to cut waste and speed delivery.[^s4] Trailhead calls Kanban less prescriptive than Scrum and easier to adopt.[^s1]

On Salesforce projects Kanban matters in two ways: as a delivery choice for admin, platform and support teams, and as a familiar mental model behind the platform's own Kanban list views.[^s2][^s5]

## Core practices

Trailhead names four key traits of Kanban as practised at Salesforce:[^s1]

- **Visualize the workflow**: cards move column by column as each stage completes; Salesforce's own teams use a virtual wall in their internal tool, GUS.[^s1]
- **Limit work in progress (WIP)**: each workflow state has a maximum, and when it is hit the team swarms to unblock work instead of starting more.[^s1]
- **Evolve incrementally**: the process changes in small, continuous steps rather than wholesale reorganizations.[^s1]
- **Measure flow**: cycle time (days to finish an item once started), throughput (work completed per period) and lead time (request to delivery).[^s1]

18F's training adds that a board without WIP limits and a pull system is not really a Kanban board. Unfinished knowledge work is costly inventory that decays and blocks pivots, and excess WIP lengthens cycle time.[^s3] Boards should carry explicit policies for moving a card between columns, and teams can use classes of service, buffer queues and swim lanes to handle variable demand.[^s3]

## Getting started

Both GSA sources advise starting where you are. Map the current value stream, then set start and end points, tying the end to the Definition of Done.[^s4] Agree initial WIP limits and the policy for breaking them, plus classes of service such as standard, expedite and fixed delivery date.[^s4] A whiteboard and sticky notes are enough before any tool is chosen.[^s3][^s4] Initial WIP limits are a guess: 18F recommends starting loose, and Trailhead treats limits as experiments set from team capacity and tuned at retrospectives.[^s3][^s1]

## Kanban vs. Scrum

At Salesforce, Trailhead reports that 70% of teams use Scrum, 20% Kanban and the rest a mix.[^s2] The deciding factor is how interruption-driven the work is. Scrum suits large planned projects such as a new website, where the team can commit to a two-week sprint and stakeholders can wait for it to end.[^s2] Kanban suits teams whose priorities shift, such as architecture, service or platform-support teams handling outages, or teams for which at least 25% of work changes mid-sprint.[^s2]

The mechanics differ accordingly. Scrum caps work per sprint and parks urgent requests in the product backlog; Kanban caps work per workflow state, has no sprint backlog or sprint commitment, and starts the top backlog item as soon as someone has capacity.[^s1][^s2] In both, the product owner orders the backlog.[^s2]

## Gotchas

Kanban is not a cure for poor planning. Trailhead warns that if urgency comes from failing to plan ahead, the work is not truly interruption-driven; teams should first check whether it is business-stopping.[^s2] Without enforced WIP limits, inefficiency stays hidden and the board degrades into a to-do list.[^s3] Many Salesforce teams therefore run **Scrumban**: they keep Scrum's roles and planning and review cadence, and add Kanban WIP limits to absorb urgent work.[^s1][^s2]

## Kanban in the Salesforce UI

The platform applies the same board metaphor to records. Kanban views are available for most objects, with exceptions such as tasks, and each is built on a list view with its own settings.[^s5] Users can filter, drag cards between columns to update records and edit cards in place.[^s5] For opportunities the board groups by Stage by default and sums Amount per column; Kanban Settings can change Group By and Summarize By.[^s6] This is a record-visualization feature, not a WIP-limited delivery process.

## Connections

Kanban is one method within **agile delivery** (`kt:agile-delivery`) and the main alternative to Scrum (`kt:scrum`).[^s2][^s4] It consumes the same ordered queue as **product backlog management** (`kt:product-backlog-management`), with the product owner prioritizing and items often written as `kt:user-stories`.[^s2] Setting up a board starts from **value stream mapping** (`kt:value-stream-mapping`), and WIP limits are tuned in retrospectives (`kt:lessons-learned-retrospective`).[^s4][^s1] Trailhead positions Kanban for operations teams that support production issues, the same kind of work as a post-go-live `kt:hypercare` queue.[^s1] In the product, Kanban views sit beside `kt:path`, which an admin enables and configures to guide records through stages.[^s6]

## Sources

[^s1]: Trailhead, "Learn About Kanban (Scrum and Kanban at Salesforce)". https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/learn-about-kanban (accessed 2026-12-03)
[^s2]: Trailhead, "Choose the Best Workflow (Scrum and Kanban at Salesforce)". https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/choose-the-best-workflow (accessed 2026-12-03)
[^s3]: 18F, U.S. General Services Administration, "Introduction to Kanban Part 1". https://digital.gov/s3/files/m-files/IntroToKanbanPartI.pdf (accessed 2026-12-03)
[^s4]: U.S. General Services Administration, "Popular Approaches to Agile Adoption". https://tech.gsa.gov/guides/popular_approaches/ (accessed 2026-12-03)
[^s5]: Salesforce Help, "Use Kanban to Work with Graphical Views of Your Records". https://help.salesforce.com/apex/HTViewHelpDoc?id=kanban.htm (accessed 2026-12-03)
[^s6]: Trailhead, "Visualize Success with Path and Kanban". https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/visualize-success-with-path-and-kanban (accessed 2026-12-03)
