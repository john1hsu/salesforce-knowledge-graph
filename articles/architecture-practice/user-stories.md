---
id: kt:user-stories
type: Concept
title: User Stories
aliases: [user story, agile user stories, story card, "As a, I want, so that"]
domain: architecture-practice
summary: >-
  Short, user-centred descriptions of a feature in the form "As a <who>, I want <what> so that <why>", paired with
  pass/fail acceptance criteria; on Salesforce projects they are the unit of work that links discovery to build,
  testing and sign-off.
release: "Winter '27"
status: concept
broader: [kt:requirements-gathering]
related: [kt:user-personas, kt:fit-gap-analysis, kt:user-acceptance-testing, kt:testing-strategy, kt:product-backlog-management, kt:business-analyst-certification]
relations:
  - {predicate: usedBy, object: kt:business-analyst}
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: enables, object: kt:user-acceptance-testing}
  - {predicate: consumedBy, object: kt:devops-center}
  - {predicate: coveredBy, object: kt:business-analyst-certification}
sources:
  - id: s1
    title: "Learn About User Stories (Effective User Story Writing for Analysts)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/user-story-creation/learn-about-user-stories
    type: official-learning
    accessed: 2026-12-01
  - id: s2
    title: "Construct a User Story (User Story Creation Tips & Techniques)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/user-story-creation/construct-a-user-story
    type: official-learning
    accessed: 2026-12-01
  - id: s3
    title: "Refresh Your User Story Skills (Salesforce Business Analyst Certification Prep)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/refresh-your-user-story-skills
    type: official-learning
    accessed: 2026-12-01
  - id: s4
    title: "FAS-IT Playbook - Agile Resources - Quick Tips"
    publisher: U.S. General Services Administration (FAS-IT Playbook)
    url: https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/quick-tips/
    type: government
    accessed: 2026-12-01
  - id: s5
    title: "The Three C's (Agile Glossary)"
    publisher: Agile Alliance
    url: https://agilealliance.org/glossary/three-cs
    type: community
    accessed: 2026-12-01
  - id: s6
    title: "Create and Assign a Work Item (Lifecycle Center Setup)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/devops-center-setup/create-and-assign-a-work-item
    type: official-learning
    accessed: 2026-12-01
created: 2026-12-01
exam_checked: 2026-12-27
---

# User Stories

A **user story** is a brief description of a feature written from the point of view of the person who will use it. Trailhead frames it as an agile artefact that, for a Salesforce business analyst, names a user role, what that role wants to do in the org and what it wants to achieve. A story is a synopsis of a requirement, not the whole requirement.[^s1] US federal agile guidance adds a sizing rule: stories are small building blocks, written from one user's perspective, that a team can finish within a single sprint.[^s4]

Stories exist to keep delivery anchored on user value. Trailhead lists their benefits as faster prioritisation, a focus on value for the end user, freedom from locking in specification details too early, better collaboration and transparency, features that users actually need, and help with testing.[^s1]

## Anatomy of a story

The standard template is "As a <who>, I want <what> so that <why>". The *who* is a user persona, the *what* is the goal the user accomplishes in the org and the *why* is the reason the user needs it. Trailhead treats all three parts as equally important.[^s1] A Trailhead example: a customer care representative wants to take ownership of new cases and talk to customers, so that they can give high-touch service.[^s1] GSA's playbook names the same three parts role, task and outcome.[^s4]

A story is more than its sentence. Ron Jeffries' 2001 "Card, Conversation, Confirmation" formula describes the whole thing: a card gives the story a durable form, conversations between customers, users, developers and testers fill in the details, and confirmation shows that the goals of those conversations were met.[^s5] Jeffries proposed it to set "social" user stories apart from "documentary" practices such as use cases.[^s5]

## Acceptance criteria and done

Each story carries at least one acceptance criterion. Each criterion is a statement with a clear pass/fail result that can be tested on its own, and it may be phrased as an if/then statement.[^s2] Criteria describe intent, not a solution. Trailhead's example contrasts "the district manager clicks an Approve button" (a solution) with "the district manager can approve or disapprove a discounted price" (an intent).[^s2] GSA calls acceptance criteria the primary artefact for the "what", with examples such as blocking form submission until all required fields are filled.[^s4]

Acceptance criteria are specific to one story; the **definition of done** is a team-wide quality bar. GSA's examples include a unit-test coverage target, automated tests passing, criteria met and security scans with no critical findings, and it warns that the definition must describe what the team can achieve today, not a future state.[^s4] The Business Analyst certification prep unit asks candidates to contrast the two, and to keep stories in a version-controlled repository to manage scope.[^s3]

## Writing good stories

Trailhead uses Bill Wake's 2003 **INVEST** checklist: a story should be Independent, Negotiable, Valuable, Estimable, Small and Testable.[^s2] Small matters for planning, because smaller stories are estimated more accurately; GSA defines Small as fitting within one sprint.[^s2][^s4] Teams usually size stories in relative story points, where a 2 is twice the effort of a 1, during backlog refinement or before sprint planning, often with planning poker and a well-understood "keystone" story as the baseline.[^s4] GSA also recognises story types beyond business stories: spikes, refactoring and re-engineering, and enablers.[^s4]

Trailhead's five common mistakes and their fixes:

1. **No team involvement.** Hold a story-writing workshop near the start of the project with product managers, developers, admins, UX designers and users.[^s2]
2. **Undefined "who".** Build personas before writing stories.[^s2]
3. **Feature-specific "why".** Keep the user's need first and review stories for technical bias.[^s2]
4. **Vague criteria.** Make each criterion independent and answerable true or false.[^s2]
5. **Stories handed to implementers without discussion.** Review each story with the team when it is assigned.[^s2]

## Tracking stories in Salesforce delivery

On Salesforce projects a story usually becomes a tracked unit of change. In DevOps Center (labelled Lifecycle Center in its current Trailhead setup module) a **work item** records one change or a small set of related changes, such as a bug fix or a new feature, with a subject, description, assignee and development environment.[^s6] Moving a work item to In Progress creates a feature branch named after its ID, and the item then moves through In Review, Ready to Promote, Promoted and Closed as the change travels the pipeline to production.[^s6] Linking each story to a work item keeps the trace from requirement to deployed metadata.

## Connections

User stories are an output of `kt:requirements-gathering`, which is why that node is their **broader** concept.[^s1] Each story's "who" should be a `kt:user-personas` entry.[^s2] Stories are **used by** the `kt:business-analyst` and the `kt:salesforce-architect`; the Business Analyst exam gives its User Stories section 18% of the weight.[^s3] Individual stories are the unit that `kt:fit-gap-analysis` scores, and `kt:product-backlog-management` prioritises them and breaks them into tasks.[^s4] Their acceptance criteria **enable** `kt:user-acceptance-testing` and feed the wider `kt:testing-strategy`, because they tell testers what to verify.[^s2] They are **consumed by** `kt:devops-center`, where work items carry each change from sandbox to production.[^s6]

## Sources

[^s1]: Trailhead, "Learn About User Stories (Effective User Story Writing for Analysts)". https://trailhead.salesforce.com/content/learn/modules/user-story-creation/learn-about-user-stories (accessed 2026-12-01)
[^s2]: Trailhead, "Construct a User Story (User Story Creation Tips & Techniques)". https://trailhead.salesforce.com/content/learn/modules/user-story-creation/construct-a-user-story (accessed 2026-12-01)
[^s3]: Trailhead, "Refresh Your User Story Skills (Salesforce Business Analyst Certification Prep)". https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/refresh-your-user-story-skills (accessed 2026-12-01)
[^s4]: U.S. General Services Administration, "FAS-IT Playbook - Agile Resources - Quick Tips". https://fas.itplaybook.gsa.gov/standards-alignment/agile-delivery/quick-tips/ (accessed 2026-12-01)
[^s5]: Agile Alliance, "The Three C's" (Agile Glossary). https://agilealliance.org/glossary/three-cs (accessed 2026-12-01)
[^s6]: Trailhead, "Create and Assign a Work Item (Lifecycle Center Setup)". https://trailhead.salesforce.com/content/learn/modules/devops-center-setup/create-and-assign-a-work-item (accessed 2026-12-01)
