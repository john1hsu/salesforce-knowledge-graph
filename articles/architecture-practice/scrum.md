---
id: kt:scrum
type: Concept
title: Scrum
aliases: [Scrum framework, Scrum methodology, sprints, Scrum Guide, Scrum at Salesforce]
domain: architecture-practice
summary: >-
  A lightweight agile framework in which a small, self-managing team delivers value in fixed-length iterations
  called sprints, guided by a product owner's ordered backlog and regular inspect-and-adapt events; it is the
  default workflow for most Salesforce product teams and a common delivery model on Salesforce implementations.
release: "Winter '27"
status: concept
broader: [kt:agile-delivery]
related: [kt:product-backlog-management, kt:definition-of-done, kt:user-stories, kt:lessons-learned-retrospective, kt:scaled-agile-framework]
relations:
  - {predicate: alternativeTo, object: kt:kanban}
sources:
  - id: s1
    title: "Learn About Scrum (Scrum and Kanban at Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/learn-about-scrum
    type: official-learning
    accessed: 2026-12-07
  - id: s2
    title: "Implement Scrum (Scrum and Kanban at Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/implement-scrum
    type: official-learning
    accessed: 2026-12-07
  - id: s3
    title: "The 2020 Scrum Guide"
    publisher: Ken Schwaber and Jeff Sutherland (Scrum Guides)
    url: https://www.scrumguides.org/scrum-guide.html
    type: community
    accessed: 2026-12-07
  - id: s4
    title: "Popular Approaches to Agile Adoption"
    publisher: U.S. General Services Administration (GSA IT)
    url: https://tech.gsa.gov/guides/popular_approaches/
    type: government
    accessed: 2026-12-07
  - id: s5
    title: "Ken Schwaber and Dr. Jeff Sutherland Update the Scrum Guide on the 25th Anniversary of the Scrum Framework"
    publisher: Scrum.org
    url: https://www.scrum.org/resources/ken-schwaber-and-dr-jeff-sutherland-update-scrum-guide-25th-anniversary-scrum-framework
    type: news
    accessed: 2026-12-07
created: 2026-12-07
---

# Scrum

**Scrum** is a lightweight framework that helps a team generate value for complex problems through adaptive solutions. A product owner orders the work into a product backlog, the team turns a selection of it into a usable increment during a fixed-length iteration called a sprint, and the team and stakeholders then inspect the result and adjust.[^s3] Its authors, Ken Schwaber and Jeff Sutherland, describe it as deliberately incomplete: it defines the minimum structure and leaves practices to the team.[^s3] GSA calls Scrum the most popular agile approach and stresses that it is neither a synonym for agile nor a tool, though tools can support it.[^s4]

Salesforce adopted Scrum in 2006, and Trailhead reports that it remains the framework for about 70% of the company's teams.[^s1] Partners and customer delivery teams use the same vocabulary, so Scrum literacy is assumed on most Salesforce implementation projects.

## Theory and values

The Scrum Guide grounds the framework in empiricism (knowledge comes from experience and observed facts) and lean thinking (reduce waste, focus on essentials).[^s3] Three pillars put that into practice: transparency, inspection and adaptation.[^s3] Five values guide behavior: commitment, focus, openness, respect and courage, the same five that Trailhead and GSA list.[^s3][^s1][^s4] Trailhead notes that commitment at Salesforce does not mean promising a fixed scope by a date; it means trust and shared agreements on work, working agreements, roles and the definition of done.[^s1]

## Accountabilities

The 2020 guide defines one Scrum Team with no sub-teams or hierarchy, typically 10 or fewer people, holding three accountabilities.[^s3]

- **Product Owner**: one person, not a committee, who maximizes product value and orders the product backlog.[^s3]
- **Scrum Master**: establishes Scrum, coaches the team, removes impediments and keeps events within their timebox.[^s3]
- **Developers**: build the sprint backlog, hold quality to the definition of done and adapt their plan daily toward the sprint goal.[^s3]

Salesforce adapts the names. Its **Scrum Lead** removes blockers and coaches the team and is not a full-time role; managers, tech leads or product managers can act as product owner; and teams of three to nine people draw on shared subject matter experts such as writers and designers, with technical program managers coordinating dependencies across clouds.[^s1] GSA gives the same three-to-nine team size.[^s4]

## Events and artifacts

The sprint is a container event of one month or less, and a new sprint starts as soon as the previous one ends.[^s3] For a one-month sprint the guide caps sprint planning at 8 hours, the sprint review at 4 hours and the retrospective at 3 hours; the daily scrum is a 15-minute event for the developers.[^s3] Only the product owner may cancel a sprint, and only when its goal becomes obsolete.[^s3]

Salesforce teams run two-week cycles. Trailhead describes backlog refinement and sprint planning every 2 weeks, a brief daily stand-up (most teams skip Thursdays under a no-meetings rule), a sprint demo to product owners and stakeholders, and a retrospective that should yield a couple of actionable experiments.[^s2] That team cadence nests inside release planning, which follows the platform's four-month major release cycle.[^s2]

Each of the three artifacts carries a commitment: the product backlog has the product goal, the sprint backlog has the sprint goal and the increment has the definition of done.[^s3][^s5]

## History

Scrum drew on Takeuchi and Nonaka's 1986 Harvard Business Review article on product development and was first co-presented by Schwaber and Sutherland at OOPSLA in 1995.[^s5][^s3] The November 2020 revision simplified the language, replaced the separate development team with one team of three accountabilities, stressed self-management and added the product goal.[^s5]

## When to use it (and when not)

Scrum suits planned work whose stakeholders can wait for a sprint to finish; Trailhead frames it as delivering or demoing something every sprint to collect frequent feedback.[^s1] Teams whose priorities change mid-sprint, such as production support, often prefer Kanban's continuous flow, and GSA notes that Kanban teams can keep Scrum roles, planning and retrospectives.[^s4] Common gotchas on Salesforce projects are treating sprint commitments as fixed-scope contracts, which Salesforce's own definition of commitment rejects, and skipping refinement so that unready stories enter planning.[^s1][^s2]

## Connections

Scrum is a framework within **agile delivery** (`kt:agile-delivery`) and the main alternative to **Kanban** (`kt:kanban`).[^s4] Its product backlog is the subject of **product backlog management** (`kt:product-backlog-management`), usually filled with **user stories** (`kt:user-stories`), and its increment commitment is the **definition of done** (`kt:definition-of-done`).[^s3][^s2] The sprint retrospective is the team-level form of a **lessons learned retrospective** (`kt:lessons-learned-retrospective`).[^s2] At enterprise scale, the **Scaled Agile Framework** (`kt:scaled-agile-framework`) coordinates many Scrum teams, much as Salesforce aligns its teams through release planning.[^s2]

## Sources

[^s1]: Trailhead, "Learn About Scrum (Scrum and Kanban at Salesforce)". https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/learn-about-scrum (accessed 2026-12-07)
[^s2]: Trailhead, "Implement Scrum (Scrum and Kanban at Salesforce)". https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/implement-scrum (accessed 2026-12-07)
[^s3]: Ken Schwaber and Jeff Sutherland, "The 2020 Scrum Guide". https://www.scrumguides.org/scrum-guide.html (accessed 2026-12-07)
[^s4]: U.S. General Services Administration, "Popular Approaches to Agile Adoption". https://tech.gsa.gov/guides/popular_approaches/ (accessed 2026-12-07)
[^s5]: Scrum.org, "Ken Schwaber and Dr. Jeff Sutherland Update the Scrum Guide on the 25th Anniversary of the Scrum Framework". https://www.scrum.org/resources/ken-schwaber-and-dr-jeff-sutherland-update-scrum-guide-25th-anniversary-scrum-framework (accessed 2026-12-07)
