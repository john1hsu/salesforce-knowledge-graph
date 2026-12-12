---
id: kt:story-point-estimation
type: Concept
title: Story Point Estimation
aliases: [story points, story pointing, relative sizing, relative estimation, planning poker]
domain: architecture-practice
summary: >-
  An agile technique for sizing user stories in relative, unitless points rather than hours, usually by comparing each
  story with a reference story and agreeing a value through planning poker. Combined with a team's historical velocity it
  supports sprint planning on Salesforce delivery teams, but points are team-specific and lose their value when converted
  to hours or used to compare teams.
release: "Winter '27"
status: concept
broader: [kt:project-estimation, kt:agile-delivery]
related: [kt:user-stories, kt:scrum, kt:product-backlog-management, kt:definition-of-done, kt:rough-order-of-magnitude-estimate]
relations:
  - {predicate: dependsOn, object: kt:user-stories}
  - {predicate: contrastsWith, object: kt:rough-order-of-magnitude-estimate}
sources:
  - id: s1
    title: "FAS-IT Playbook - Agile Resources - Quick Tips"
    publisher: U.S. General Services Administration (FAS-IT Playbook)
    url: https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/quick-tips/
    type: government
    accessed: 2026-12-12
  - id: s2
    title: "Agile Estimation: What's the Point? (FY20 Joint IT and Software Cost Forum)"
    publisher: U.S. Department of Homeland Security (presentation by Ian Brown, Galorath)
    url: https://dhs.gov/sites/default/files/publications/agile_estimation_whats_the_point_brown.pdf
    type: government
    accessed: 2026-12-12
  - id: s3
    title: "Points (estimates in) - Agile Glossary"
    publisher: Agile Alliance
    url: https://agilealliance.org/glossary/points-estimates-in
    type: community
    accessed: 2026-12-12
  - id: s4
    title: "Story Point"
    publisher: martinfowler.com (Martin Fowler)
    url: https://martinfowler.com/bliki/StoryPoint.html
    type: community
    accessed: 2026-12-12
  - id: s5
    title: "Overcommitting in Agile: (Part 2) 11 Practical Solutions"
    publisher: Salesforce Engineering Blog
    url: https://developer.salesforce.com/blogs/engineering/2015/04/overcommitting-agile-11-practical-solutions-part-2
    type: official-blog
    accessed: 2026-12-12
  - id: s6
    title: "Learn About Scrum (Scrum and Kanban at Salesforce)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/learn-about-scrum
    type: official-learning
    accessed: 2026-12-12
created: 2026-12-12
---

# Story Point Estimation

Story point estimation is the agile practice of sizing each user story in relative, unitless points instead of hours or days. The GSA FAS-IT Playbook describes story points as a unit of measure for the overall effort a story needs, assigned to each story during backlog refinement and before stories are organised into releases or sprints.[^s1] The Agile Alliance glossary calls story points probably the most widespread estimation unit in agile teams, preferred over man-days or man-hours.[^s3] It is generic agile practice rather than a Salesforce feature, but it underpins sprint planning on the Scrum teams that Salesforce itself and many implementation programmes run.[^s5][^s6]

## How it works

The core move is comparison, not calculation. Martin Fowler describes taking a new story, finding an already-estimated story of similar size and giving it the same number of points.[^s4] GSA calls the anchor a "keystone" story. In one of its examples a medium story is set at 5, a slightly simpler one becomes 3 and one twice as complex becomes 13; in another the smallest story is 1, and a story five times as complex is 5.[^s1] Only the relative values matter: a 2 is twice a 1 and two-thirds of a 3.[^s1]

Teams usually pick values from a short scale. Fowler cites 1, 2, 4, 8 and the Fibonacci-like 1, 2, 3, 5, 8, and notes that the top value really means "too big", so such stories should be split rather than estimated.[^s4] GSA recommends planning poker for agreeing values.[^s1] A DHS-hosted cost-forum presentation explains that planning poker lets everyone on the team contribute, and describes a cycle of initial estimates, then discussion and reconciliation, then a forecast based on velocity.[^s2] Fowler adds that pointing should be quick, with discussion reserved for stories where estimates differ widely.[^s4]

## From points to a sprint plan

Points become a schedule through velocity, the points a team actually completes per iteration. The Agile Alliance notes that velocity is dimensionless and is used to work out how many iterations the remaining work needs, which is why the choice of unit matters less than teams often think.[^s3] Fowler likewise describes combining points with velocity to forecast when stories will be finished.[^s4] Salesforce's own engineering teams advise planning the next sprint on "Yesterday's Weather", their average velocity, and checking each person's true capacity, including leave and other time away.[^s5] At Salesforce, Scrum teams agree a sprint plan together, and the Trailhead module stresses that commitment is not a promise to deliver a fixed scope by a set date.[^s6]

## Gotchas

The DHS presentation lists the common failure modes. Treating velocity as productivity, for example to compare teams or set improvement targets, invites inflated estimates. Each team defines its own points, so benchmarking across teams is not possible. Translating points into hours (its example is 1 point equals 4 hours) removes the benefit of relative sizing.[^s2] Customers and teams can also hold different definitions of a point, so agree the convention before comparing numbers.[^s2] Fowler warns that a top-of-scale value hides an unknown size and makes forecasts unreliable.[^s4] The Agile Alliance cautions against spending long debates on the unit itself.[^s3] Salesforce's engineering blog recommends a little slack in each sprint and a small ready queue of stories in case the team finishes early.[^s5]

## When to use it

Use story points once a backlog of refined user stories exists and a stable team will plan iteration by iteration. They suit sprint and release planning better than budgeting, which the DHS presentation lists as a hard case for points.[^s2] Because points are set team by team from a reference story, they need an established team; the DHS presentation also flags new Scrum teams as a hard case.[^s2] For an early, pre-contract view of total effort, a coarser top-down estimate fits better, with points taking over once the team and backlog are in place.[^s2][^s3]

## Connections

Story point estimation **depends on** `kt:user-stories`, since each estimate sizes one story and the INVEST checklist expects stories to be estimable and small.[^s1] It is a sub-practice of `kt:project-estimation` and of `kt:agile-delivery`, and it runs inside `kt:scrum` sprint planning, where the team agrees the plan together.[^s6] Pointing happens during `kt:product-backlog-management` refinement.[^s1] The team agrees its `kt:definition-of-done` alongside the sprint plan, and it marks when a story's points can count toward velocity.[^s6] It **contrasts with** `kt:rough-order-of-magnitude-estimate`, an early top-down range, whereas points are bottom-up and team-relative.[^s2][^s3]

## Sources
[^s1]: U.S. General Services Administration, "Agile Resources - Quick Tips", FAS-IT Playbook. https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/quick-tips/ (accessed 2026-12-12)
[^s2]: Ian Brown (Galorath), "Agile Estimation: What's the Point?", FY20 Joint IT and Software Cost Forum, hosted by DHS. https://dhs.gov/sites/default/files/publications/agile_estimation_whats_the_point_brown.pdf (accessed 2026-12-12)
[^s3]: Agile Alliance, "Points (estimates in)", Agile Glossary. https://agilealliance.org/glossary/points-estimates-in (accessed 2026-12-12)
[^s4]: Martin Fowler, "Story Point", 16 July 2013. https://martinfowler.com/bliki/StoryPoint.html (accessed 2026-12-12)
[^s5]: Michael Register, "Overcommitting in Agile: (Part 2) 11 Practical Solutions", Salesforce Engineering Blog, 1 April 2015. https://developer.salesforce.com/blogs/engineering/2015/04/overcommitting-agile-11-practical-solutions-part-2 (accessed 2026-12-12)
[^s6]: Salesforce Trailhead, "Learn About Scrum", Scrum and Kanban at Salesforce. https://trailhead.salesforce.com/content/learn/modules/scrum-and-kanban-at-salesforce/learn-about-scrum (accessed 2026-12-12)
