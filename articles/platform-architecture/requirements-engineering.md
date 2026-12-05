---
id: kt:requirements-engineering
type: ExternalConcept
title: Requirements Engineering
aliases: [RE, software requirements engineering, requirements management discipline]
domain: platform-architecture
summary: >-
  The software engineering discipline that identifies, analyses, specifies, validates and manages what a
  software-intensive system must do and how well, bridging stakeholders' real-world needs and what technology can
  deliver; standardized in ISO/IEC/IEEE 29148 and in SWEBOK's requirements knowledge area, and practised on Salesforce
  projects through elicitation, user stories, acceptance criteria and non-functional requirements.
release: "Winter '27"
status: concept
broader: [kt:software-engineering]
related: [kt:user-stories, kt:user-acceptance-testing, kt:product-backlog-management, kt:fit-gap-analysis, kt:iso-iec-25010]
relations:
  - {predicate: partOf, object: kt:software-engineering}
  - {predicate: hasPart, object: kt:requirements-gathering}
  - {predicate: hasPart, object: kt:non-functional-requirements}
  - {predicate: usedBy, object: kt:business-analyst}
sources:
  - id: s1
    title: "What is Requirements Engineering? (Fundamentals of Requirements Engineering, chapter 1)"
    publisher: Steve Easterbrook, University of Toronto
    url: https://www.cs.toronto.edu/~sme/papers/2004/FoRE-chapter01-v7.pdf
    type: academic
    accessed: 2026-12-05
  - id: s2
    title: "SWEBOK Guide V4.0 Topics"
    publisher: IEEE Computer Society
    url: https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics
    type: academic
    accessed: 2026-12-05
  - id: s3
    title: "ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering"
    publisher: ISO
    url: https://www.iso.org/standard/72089.html
    type: standards-body
    accessed: 2026-12-05
  - id: s4
    title: "ISO/IEC/IEEE CD 29148 (Edition 3) Systems and software engineering — Life cycle processes — Requirements engineering"
    publisher: ISO
    url: https://www.iso.org/standard/94091.html
    type: standards-body
    accessed: 2026-12-05
  - id: s5
    title: "Construct a User Story (User Story Creation Tips & Techniques)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/user-story-creation/construct-a-user-story
    type: official-learning
    accessed: 2026-12-05
  - id: s6
    title: "Business Analyst Requirements & Topics (Cert Prep: Salesforce Business Analyst)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/review-requirements
    type: official-learning
    accessed: 2026-12-05
created: 2026-12-05
---

# Requirements Engineering

Requirements engineering (RE) is the set of activities that identify and communicate the purpose of a software-intensive system and the contexts in which it will be used.[^s1] Steve Easterbrook describes it as the bridge between the real-world needs of users and customers and the capabilities that software can offer, and he defines quality as fitness for purpose: a system is only as good as its fit to the problem it was built for.[^s1] On a Salesforce project, RE is the umbrella over everything that happens before configuration or code: discovery workshops, user stories, acceptance criteria, quality targets and the scope decisions that follow from them.

## Why it matters

Errors get more expensive the later they are found. Drawing on Barry Boehm's studies from the 1970s, Easterbrook notes that a programming error caught at acceptance testing costs roughly ten times as much to fix as one caught while programming, and a requirements error found after delivery can cost about a hundred times as much.[^s1] He also treats many requirements problems as "wicked problems" in Rittel and Webber's sense, with no definitive formulation and no clear stopping point, which is why RE leans on abstraction, decomposition and projection (viewing a system from several stakeholders' perspectives) to manage complexity.[^s1]

## The body of knowledge

The IEEE Computer Society's SWEBOK Guide V4.0 places requirements first among its 18 knowledge areas, as chapter 1, "Software Requirements Fundamentals".[^s2] The chapter separates functional from nonfunctional requirements, treats technology constraints and quality-of-service constraints as distinct categories, and distinguishes product from project requirements and system from software requirements.[^s2] Its activities run in a recognizable sequence: elicitation from requirements sources; analysis, including formal analysis and resolving conflicts; specification in unstructured or structured natural language, as acceptance criteria or as models; validation through reviews, simulation and prototyping; and management through scrubbing, change control and scope matching.[^s2] Practical topics include the iterative nature of the process, prioritization, tracing, volatility and measurement, supported by requirements management, modelling and test-case generation tools.[^s2]

The international standard is ISO/IEC/IEEE 29148:2018, *Life cycle processes — Requirements engineering*, the second edition, published in November 2018 and confirmed at its 2024 review.[^s3] It specifies the processes required for RE across the system and software life cycle, gives guidance on applying them alongside ISO/IEC/IEEE 15288 and 12207, and defines the information items those processes must produce, with their content and format.[^s3] A third edition is under development as a committee draft and is slated to replace the 2018 text.[^s4]

## Requirements engineering on Salesforce projects

Salesforce teams usually specify requirements as user stories. Trailhead calls a story "an invitation to a conversation" and recommends Bill Wake's 2003 INVEST checklist: independent, negotiable, valuable, estimable, small and testable.[^s5] Every story should carry at least one acceptance criterion, a statement with a clear pass or fail result that says when the story is fulfilled, states intent rather than solution, and can be tested on its own.[^s5] This is SWEBOK's acceptance-criteria-based specification in practice, and it ties requirements directly to user acceptance testing.[^s2][^s5] Trailhead also lists common failures: writing stories without the team, leaving the user undefined, giving a feature-specific "why", writing vague criteria, and handing stories to implementers without discussion.[^s5]

Requirements work is also part of the Salesforce Business Analyst credential. Trailhead's exam-prep module says the requirements section makes up 18% of that exam.[^s6] It expects candidates to tell requirements apart from user stories, verify and prioritize existing requirements while spotting new ones, and keep requirements in a version-controlled repository so scope stays managed.[^s6]

## Connections

Requirements engineering is **part of software engineering**, where SWEBOK lists it as the first knowledge area.[^s2] Its elicitation activities are covered in **requirements gathering**, and its quality-of-service categories in **non-functional requirements**, which in turn draw on the **ISO/IEC 25010** quality model.[^s2] On the platform, RE outputs take the form of **user stories** and acceptance criteria, flow into **product backlog management**, and are confirmed through **user acceptance testing**.[^s5] **Fit-gap analysis** applies the same analysis step by checking requirements against standard Salesforce capabilities, and the **business analyst** is the role most directly responsible for the work.[^s6]

## Sources

[^s1]: Steve Easterbrook, "What is Requirements Engineering?", *Fundamentals of Requirements Engineering*, chapter 1 (draft, 2004), University of Toronto. https://www.cs.toronto.edu/~sme/papers/2004/FoRE-chapter01-v7.pdf (accessed 2026-12-05)
[^s2]: IEEE Computer Society, "SWEBOK Guide V4.0 Topics". https://www.computer.org/education/bodies-of-knowledge/software-engineering/topics (accessed 2026-12-05)
[^s3]: ISO, "ISO/IEC/IEEE 29148:2018 Systems and software engineering — Life cycle processes — Requirements engineering". https://www.iso.org/standard/72089.html (accessed 2026-12-05)
[^s4]: ISO, "ISO/IEC/IEEE CD 29148 Systems and software engineering — Life cycle processes — Requirements engineering". https://www.iso.org/standard/94091.html (accessed 2026-12-05)
[^s5]: Trailhead, "Construct a User Story" (User Story Creation Tips & Techniques). https://trailhead.salesforce.com/content/learn/modules/user-story-creation/construct-a-user-story (accessed 2026-12-05)
[^s6]: Trailhead, "Business Analyst Requirements & Topics" (Cert Prep: Salesforce Business Analyst). https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/review-requirements (accessed 2026-12-05)
