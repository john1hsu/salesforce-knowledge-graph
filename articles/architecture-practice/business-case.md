---
id: kt:business-case
type: Concept
title: Business Case
aliases: [business justification, project business case, investment case, five case model]
domain: architecture-practice
summary: >-
  The structured argument, usually a document backed by a financial model, that explains why a Salesforce project or
  other investment is worth doing: the problem, the options, the expected costs and benefits, the risks and the plan
  for delivering the value.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance, kt:requirements-gathering]
related: [kt:total-cost-of-ownership, kt:build-vs-buy-decisions, kt:capability-maps, kt:architecture-roadmaps, kt:rough-order-of-magnitude-estimate, kt:stakeholder-mapping]
relations:
  - {predicate: usedBy, object: kt:business-analyst}
  - {predicate: dependsOn, object: kt:risk-and-assumption-logs}
sources:
  - id: s1
    title: "Build Your Business Case and Roadmap"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/innovation_solution/innovation_solution_build_business
    type: official-learning
    accessed: 2026-11-28
  - id: s2
    title: "Identify and Document a Business Problem"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-skills-and-experience-building/identify-and-document-a-business-problem
    type: official-learning
    accessed: 2026-11-28
  - id: s3
    title: "The Ultimate Guide To Writing A Business Case"
    publisher: Salesforce
    url: https://www.salesforce.com/eu/blog/write-a-business-case/
    type: official-blog
    accessed: 2026-11-28
  - id: s4
    title: "Guidance on developing business cases for projects and programmes"
    publisher: HM Treasury (GOV.UK)
    url: https://www.gov.uk/government/publications/guidance-on-developing-business-cases/guidance-on-developing-business-cases-for-projects-and-programmes
    type: government
    accessed: 2026-11-28
created: 2026-11-28
---

# Business Case

A business case is the structured explanation of why a project deserves money, people and attention. Salesforce's own guide defines it as a document that sets out why a project is worth pursuing and answers one question for decision makers: is this worth it?[^s3] In Salesforce programmes the business case usually comes before design work starts. It ties a proposed org change, new cloud or Agentforce rollout to measurable value, and it gives the sponsor something concrete to approve, fund or reject.[^s1][^s3]

## What goes in it

Salesforce's guide lists seven components: an executive summary, a problem statement, the proposed solution, benefits and return on investment, risks and mitigation, an implementation plan, and a budget breakdown.[^s3] The Trailhead unit on documenting business problems suggests a lighter variant built around who, what, how, when and why, with sections for the current process, the proposed process, recommendations, a timeline and the financial impact, including budget by department and estimated savings.[^s2] Either way, the core is a cost-benefit argument: the expected benefit has to exceed the cost of the change.[^s1][^s2]

Trailhead's innovation module groups the benefits into four value levers: increasing revenue, reducing cost, improving productivity and adding strategic capabilities.[^s1] Its worked example builds a financial model from explicit assumptions, such as transaction fees, fulfilment cost per order and customer acquisition cost, with finance, marketing and operations each supplying inputs.[^s1] Writing those assumptions down is what makes the case reviewable, because a sceptical executive can challenge one number without rejecting the whole proposal.[^s1]

## The five case model

The most widely used formal structure comes from HM Treasury, whose guidance splits a business case into five linked views.[^s4]

- **Strategic case**: why the proposal is needed at all, the case for change.[^s4]
- **Economic case**: the costs, benefits and risks of the options, ending with the preferred option that offers best value.[^s4]
- **Commercial case**: how goods and services will be sourced, procured and contracted, and how risk is allocated.[^s4]
- **Financial case**: whether the preferred option is affordable and how it will be funded.[^s4]
- **Management case**: how delivery, governance, change, benefits, risks and evaluation will be managed.[^s4]

The same guidance develops a case in stages: a Strategic Outline Case scopes the change and produces a shortlist, an Outline Business Case picks the preferred option, and a Full Business Case follows procurement.[^s4] It also insists on proportionality, so a small, low-risk purchase can use a single short justification instead of the full sequence.[^s4] Public-sector Salesforce buyers often meet this structure directly; private-sector teams can borrow it as a checklist.[^s4]

## How to build one

Salesforce's guide walks through identifying the business problem, defining possible solutions, gathering a team and support, analysing financials and ROI, assessing risks, showing how the plan will be delivered, writing and reviewing the document, and then launching and following up.[^s3] Trailhead pairs the business case with a roadmap made of three deliverables: a business capability map, a technical architecture, and an implementation plan, often starting from a minimum lovable product and delivered in phases.[^s1]

## Gotchas

- **Vague claims.** Generic benefits with no numbers behind them are the first thing reviewers reject.[^s3]
- **Missing financial detail.** A case that skips costs or ROI rarely survives a budget discussion.[^s3]
- **Unanticipated objections.** Trailhead suggests preparing answers to typical pushback: prove day-one impact when the plan feels too big, show the market opportunity when it looks too expensive, and show the cost of waiting when sponsors want more time.[^s1]
- **Misalignment with company goals.** A case that does not connect to stated strategy struggles to win sponsorship.[^s3]
- **Over-engineering.** Effort on the case should match the scale, cost and risk of the decision.[^s4]

## Connections

A business case sits **broader** under Salesforce governance, because it is the artefact sponsors use to approve, fund or reject an investment, and under requirements gathering, since it starts from a documented business problem.[^s2][^s3] It is **used by** the business analyst, who Trailhead shows documenting the problem, the user stories and the case together.[^s2] It **depends on** risk and assumption logs, because its financial model is only as credible as its recorded assumptions and mitigations.[^s1][^s3] It is **related** to total cost of ownership and build-vs-buy decisions, which feed the economic and commercial views of the options;[^s4] to capability maps and architecture roadmaps, which Trailhead treats as the roadmap that accompanies the case;[^s1] to rough order of magnitude estimates, which can supply the early figures behind the budget breakdown;[^s3] and to stakeholder mapping, since the case has to win over finance, marketing, operations and sceptical sponsors.[^s1]

## Sources

[^s1]: Trailhead, "Build Your Business Case and Roadmap". https://trailhead.salesforce.com/content/learn/modules/innovation_solution/innovation_solution_build_business (accessed 2026-11-28)
[^s2]: Trailhead, "Identify and Document a Business Problem". https://trailhead.salesforce.com/content/learn/modules/salesforce-skills-and-experience-building/identify-and-document-a-business-problem (accessed 2026-11-28)
[^s3]: Salesforce, "The Ultimate Guide To Writing A Business Case". https://www.salesforce.com/eu/blog/write-a-business-case/ (accessed 2026-11-28)
[^s4]: HM Treasury, "Guidance on developing business cases for projects and programmes". https://www.gov.uk/government/publications/guidance-on-developing-business-cases/guidance-on-developing-business-cases-for-projects-and-programmes (accessed 2026-11-28)
