---
id: kt:value-stream-mapping
type: Concept
title: Value Stream Mapping
aliases: [value stream map, VSM, value-stream mapping, material and information flow diagram, development value stream mapping]
domain: architecture-practice
summary: >-
  A lean technique that diagrams every step, hand-off and wait needed to deliver value to a customer, records lead
  time, process time and percent complete and accurate per step, and uses the gaps to find the one constraint to fix;
  Salesforce teams apply it to business processes and to their idea-to-release DevOps pipeline.
release: "Winter '27"
status: concept
broader: [kt:lean-thinking]
related: [kt:value-streams, kt:current-state-assessment, kt:release-management, kt:devops-center, kt:fit-gap-analysis]
relations:
  - {predicate: usedBy, object: kt:business-analyst}
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: alternativeTo, object: kt:business-process-mapping}
sources:
  - id: s1
    title: "Create Value Stream Maps (Salesforce DevOps with Copado)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-devops-with-copado/map-value-streams
    type: official-learning
    accessed: 2026-11-30
  - id: s2
    title: "Understanding the Fundamentals of Value-Stream Mapping"
    publisher: Lean Enterprise Institute
    url: https://www.lean.org/the-lean-post/articles/understanding-the-fundamentals-of-value-stream-mapping/
    type: partner
    accessed: 2026-11-30
  - id: s3
    title: "Creating a development value stream map (Using development value stream mapping to identify constraints to DevOps outcomes)"
    publisher: AWS Prescriptive Guidance
    url: https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-devops-value-stream-mapping/create-value-stream-map.html
    type: partner
    accessed: 2026-11-30
  - id: s4
    title: "Mapping Your Value Stream (DA FLEX)"
    publisher: Project Management Institute (Disciplined Agile)
    url: https://www.pmi.org/disciplined-agile/da-flex-toc/mapping-your-value-stream
    type: standards-body
    accessed: 2026-11-30
created: 2026-11-30
---

# Value Stream Mapping

**Value stream mapping (VSM)** is a lean technique for drawing a value stream: every action, value-creating or not, that moves a product or service from its starting point to the customer, together with the flow of information that drives that work.[^s2] Toyota developed it as part of the Toyota Production System, where it is called a material and information flow diagram.[^s2] PMI's Disciplined Agile guidance describes a value stream as the set of activities that add value for customers, running from the initial request until the customer realizes that value.[^s4] On Salesforce programs the technique is used in two places: to understand a business process before redesigning it on the platform, and to analyze the team's own path from an idea to a production release.[^s1][^s4]

## How it works

A mapping exercise normally produces a **current-state map** of how work actually flows today, and then a **future-state map**, a target picture of how work and information should flow, which feeds an implementation plan.[^s2] The current-state map aims to capture the end-to-end flow well enough to reason about, not to be a perfectly precise drawing.[^s2]

AWS's guidance for software teams breaks the exercise into eight steps: identify the value stream, set start and end points (for example "ready" and "done"), identify the teams involved, train participants, map the steps including failure paths, evaluate speed and quality per step, identify constraints, and improve continuously.[^s3] It suggests a working group of five to eight participants, with figures supplied by the owners of each step rather than pulled from systems.[^s3]

Each step on the map carries a small data box. The core measures are:[^s2][^s3]

- **Lead time (LT)**: elapsed time from when a step accepts work until it hands it on, including waiting.[^s3]
- **Process time (PT)**: the time one person would need to do the work with no interruptions or downtime.[^s3]
- **Percent complete and accurate (%C/A)**: the share of a step's output that the next step can use without rework.[^s2][^s3]

Totals are added across steps, and the chance that an item passes through the whole stream without rework is the product of the %C/A values.[^s3] The Trailhead example shows why that matters: a six-stage Salesforce delivery team (request, planning, architect review, development, testing, change approval and release) estimated about 75% complete and accurate at each stage, which leaves only around 18% of work flowing through cleanly.[^s1]

## Finding the constraint

The map is a diagnostic, not a deliverable. The step with the widest gap between lead time and process time is the speed constraint, and the step with the lowest %C/A is the quality constraint.[^s3] Trailhead ties this to the theory of constraints: there is one main bottleneck at any moment, so a team should fix that one rather than tune everything at once.[^s1] Lead time is usually far longer than processing time because of multitasking and work sitting idle in queues.[^s1] For knowledge work, Disciplined Agile notes that much of the benefit comes from the visibility and conversations the map creates, with precise numbers mattering most in classic lean settings; it recommends focusing on the vital few problem areas.[^s4]

## When to use it (and when not)

Use VSM when the question is "why does delivery take so long?" or "where is value lost between teams?" — for example, before choosing DevOps tooling, or before automating a cross-department process that spans Salesforce and other systems.[^s1][^s3] Lean practice distinguishes it from process mapping: VSM shows the big picture of a whole stream, while a process map details how one operation is performed.[^s2] When the task is to specify a single process for configuration, a detailed process map is the better tool; when the task is to locate delays and rework across hand-offs, start with a value stream map.[^s2]

## Connections

VSM is a technique from **lean thinking**, sitting beside Toyota's broader production system.[^s2] It complements **value streams** in business architecture: a value stream names the stages that deliver customer value, and the map measures how well work actually flows through them.[^s4] It is a common input to a **current-state assessment** and to **fit-gap analysis**, and is a practice used by the **Salesforce business analyst** and **Salesforce architect** roles.[^s1][^s4] Applied to delivery, it informs **release management** and the design of a pipeline in **DevOps Center** or a partner DevOps tool, which Trailhead demonstrates with Copado's value stream mapping tool.[^s1] It is an alternative to finer-grained **business process mapping** when the goal is the end-to-end picture rather than step-level detail.[^s2]

## Sources

[^s1]: Salesforce Trailhead, "Create Value Stream Maps" (Salesforce DevOps with Copado). https://trailhead.salesforce.com/content/learn/modules/salesforce-devops-with-copado/map-value-streams (accessed 2026-11-30)
[^s2]: Lean Enterprise Institute, "Understanding the Fundamentals of Value-Stream Mapping". https://www.lean.org/the-lean-post/articles/understanding-the-fundamentals-of-value-stream-mapping/ (accessed 2026-11-30)
[^s3]: AWS Prescriptive Guidance, "Creating a development value stream map". https://docs.aws.amazon.com/prescriptive-guidance/latest/strategy-devops-value-stream-mapping/create-value-stream-map.html (accessed 2026-11-30)
[^s4]: Project Management Institute, Disciplined Agile, "Mapping Your Value Stream". https://www.pmi.org/disciplined-agile/da-flex-toc/mapping-your-value-stream (accessed 2026-11-30)
