---
id: kt:communication-plan
type: Concept
title: Communication Plan
aliases: [communications plan, communications management plan, communication management plan, project communications plan, communications matrix]
domain: architecture-practice
summary: >-
  The part of a project or release plan that records who needs which information, why, when, through which channel
  and from whom, so that sponsors, the delivery team and end users hear about a Salesforce change at the right time.
release: "Winter '27"
status: concept
broader: [kt:project-management-plan]
related: [kt:project-status-reporting, kt:raci-matrix, kt:release-management, kt:in-app-guidance, kt:cutover-plan]
relations:
  - {predicate: partOf, object: kt:project-management-plan}
  - {predicate: dependsOn, object: kt:stakeholder-mapping}
  - {predicate: enables, object: kt:change-management-and-adoption}
sources:
  - id: s1
    title: "Communications Management (Enterprise Performance Life Cycle Framework Practices Guide)"
    publisher: U.S. Department of Health and Human Services
    url: https://www.hhs.gov/sites/default/files/ocio/eplc/EPLC%20Archive%20Documents/11%20-%20Communications%20Plan/eplc_communications_management_practices_guide.pdf
    type: government
    accessed: 2026-12-15
  - id: s2
    title: "15. Communications Planning (Project Management, 2nd Edition)"
    publisher: BCcampus
    url: https://opentextbc.ca/projectmanagement/chapter/chapter-15-communication-planning-project-management/
    type: textbook
    accessed: 2026-12-15
  - id: s3
    title: "6.1 Communications Management (Project Management: Navigating the Complexity)"
    publisher: Cleveland State University Pressbooks
    url: https://pressbooks.ulib.csuohio.edu/project-management-navigating-the-complexity/?p=443
    type: textbook
    accessed: 2026-12-15
  - id: s4
    title: "New Features Enablement and Communication (Salesforce Release Readiness Strategies)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sf_releases/sf_releases_strategy
    type: official-learning
    accessed: 2026-12-15
  - id: s5
    title: "Engage Users with New Features (Advanced Salesforce Release Readiness Strategies)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/advanced-salesforce-release-readiness-strategies/communicate-new-features-to-users
    type: official-learning
    accessed: 2026-12-15
  - id: s6
    title: "Effective Organizational Change Management (Drucker School—Organizational Change Leadership)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/drucker_org_change_leadership/manage-organizational-change
    type: official-learning
    accessed: 2026-12-15
created: 2026-12-15
---

# Communication Plan

A communication plan records what information each stakeholder group needs, when it is distributed and how it is delivered.[^s2] U.S. Department of Health and Human Services (HHS) guidance treats it as part of the project management plan and frames it as six questions: who, why, what, when, how and where.[^s1] The idea is general project management, not a Salesforce feature. On Salesforce work it has two main uses: keeping sponsors and the delivery team aligned during a project, and telling users what is changing at each release.[^s1][^s4]

## What goes in it

The core is usually a communications matrix. HHS lists these columns: target audience, purpose, frequency, owner, vehicle, and whether the message is internal or external.[^s1] Around the matrix, a plan normally settles:

- **Responsibility and release authority:** who sends each message, and who may approve the release of confidential information.[^s3]
- **Meetings and reports:** kickoff, team, sponsor and stage-gate meetings, plus status reports and the schedule.[^s1]
- **Ad hoc requests and storage:** how unplanned requests are handled, and where project information is kept.[^s1]
- **Resources:** the time and budget set aside for communication work, and whether staff know the tools chosen.[^s3]

## How to build it

The BCcampus project management textbook gives a seven-step sequence:[^s2]

1. Identify the stakeholders.[^s2]
2. Establish why each one needs to hear from the project.[^s2]
3. Decide what information each needs, such as status, scope, risks or action items.[^s2]
4. Set the timing or frequency.[^s2]
5. Choose the method, favoring the one the stakeholder prefers.[^s2]
6. Name who sends each message.[^s2]
7. Record any templates or formats the project must use.[^s2]

Cadence should follow influence and need. The Cleveland State University text uses the stakeholder power/interest grid to set priorities and channels; in its example, store managers hear weekly and customers every two weeks.[^s3] As a starting point, HHS suggests team meetings and formal status reports at least weekly, and senior management updates every two weeks.[^s1]

## Communicating Salesforce releases

Salesforce ships seasonal releases, so an admin team needs a repeatable version of the plan. Trailhead advises repeating release-readiness activities every three months and making sure users know the key dates.[^s4] Its guidance covers the same elements:

- **Message:** lead with what the user gains, and explain a feature in two minutes or less.[^s5]
- **Channels:** in-app notifications, a customized Help menu, email, newsletters, cheat sheets, lunch-and-learns and webinars.[^s4]
- **Senders:** executives can send the emails and newsletters, and power users can record videos or write one-pagers.[^s5]
- **Feedback:** give users one place to ask questions and report problems, such as a Chatter group or topic.[^s4]

Trailhead also suggests testing the chosen features with super users first and telling them how the wider announcement will happen.[^s4] For larger, transformational features it adds a roadmap of business goals, phases, milestones and key players.[^s5]

## Gotchas

- **Too much information:** stakeholders need enough to make decisions, but not so much that they are buried in it.[^s2]
- **Relying on meetings or reports:** HHS warns that neither should replace ongoing communication.[^s1]
- **Announcing once:** Trailhead's change-leadership unit calls for repeating the vision and going beyond a few mass emails.[^s6]
- **Unfamiliar tools:** a channel the team doesn't know can cause delays and raise costs.[^s2]
- **Planning in isolation:** the plan has to fit the scope, schedule, cost, risk and stakeholder plans.[^s3]
- **Letting it go stale:** update it when significant changes occur, with the core team defining what counts as significant.[^s1]

## When to use it (and how much)

HHS advises matching the effort to the project's size and complexity, so a short plan can be enough.[^s1] Trailhead takes a similar line for releases, saying that organizations with fewer than 50 users need only a minimum set of activities.[^s4] Team location, the technology available and control over confidential information are among the questions a fuller plan has to answer.[^s3]

## Connections

The plan is **part of** `kt:project-management-plan`.[^s1] It **depends on** `kt:stakeholder-mapping`, because audience analysis sets who hears what and how often.[^s3] `kt:project-status-reporting` is one of the recurring messages it schedules,[^s1] and a `kt:raci-matrix` can help settle who owns each message, a decision the plan must record.[^s2] It **enables** `kt:change-management-and-adoption`: Trailhead notes that some organizations build complete communication plans, much like internal marketing plans, to spread the vision for a change.[^s6] In `kt:release-management` it carries the key dates to users, with `kt:in-app-guidance` as one delivery channel.[^s4][^s5] The same questions of audience, timing and sender[^s2] come up again in a `kt:cutover-plan` for the go-live window.

## Sources
[^s1]: U.S. Department of Health and Human Services, "Communications Management", Enterprise Performance Life Cycle Framework Practices Guide. https://www.hhs.gov/sites/default/files/ocio/eplc/EPLC%20Archive%20Documents/11%20-%20Communications%20Plan/eplc_communications_management_practices_guide.pdf (accessed 2026-12-15)
[^s2]: Adrienne Watt et al., "15. Communications Planning", Project Management, 2nd Edition, BCcampus. https://opentextbc.ca/projectmanagement/chapter/chapter-15-communication-planning-project-management/ (accessed 2026-12-15)
[^s3]: Abdullah Oguz, "6.1 Communications Management", Project Management: Navigating the Complexity, Cleveland State University Pressbooks. https://pressbooks.ulib.csuohio.edu/project-management-navigating-the-complexity/?p=443 (accessed 2026-12-15)
[^s4]: Salesforce Trailhead, "New Features Enablement and Communication", Salesforce Release Readiness Strategies. https://trailhead.salesforce.com/content/learn/modules/sf_releases/sf_releases_strategy (accessed 2026-12-15)
[^s5]: Salesforce Trailhead, "Engage Users with New Features", Advanced Salesforce Release Readiness Strategies. https://trailhead.salesforce.com/content/learn/modules/advanced-salesforce-release-readiness-strategies/communicate-new-features-to-users (accessed 2026-12-15)
[^s6]: Salesforce Trailhead, "Effective Organizational Change Management", Drucker School—Organizational Change Leadership. https://trailhead.salesforce.com/content/learn/modules/drucker_org_change_leadership/manage-organizational-change (accessed 2026-12-15)
