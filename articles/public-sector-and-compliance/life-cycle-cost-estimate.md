---
id: kt:life-cycle-cost-estimate
type: ExternalConcept
title: Life-Cycle Cost Estimate
aliases: [LCCE, life cycle cost estimate, lifecycle cost estimate, life-cycle cost, program office estimate]
domain: public-sector-and-compliance
summary: >-
  A structured estimate of every cost of a program from first concept to disposal, whatever the funding source. U.S.
  federal programs, including those that buy Salesforce, use it as the basis for the program budget and for
  investment decisions.
release: "Winter '27"
status: concept
broader: [kt:project-estimation, kt:government-procurement]
related: [kt:business-case, kt:work-breakdown-structure, kt:risk-and-assumption-logs, kt:licensing-strategy, kt:build-vs-buy-decisions]
relations:
  - {predicate: contrastsWith, object: kt:rough-order-of-magnitude-estimate}
  - {predicate: contrastsWith, object: kt:total-cost-of-ownership}
  - {predicate: dependsOn, object: kt:federal-acquisition-regulation}
sources:
  - id: s1
    title: "Types of Cost Estimates (Cost Estimating and Assessment Guide, GAO-20-195G)"
    publisher: U.S. Government Accountability Office
    url: https://gaoinnovations.gov/cost-guide/types-of-cost-estimates.html
    type: government
    accessed: 2026-12-16
  - id: s2
    title: "Cost Estimating Best Practices and the Estimating Process (Cost Estimating and Assessment Guide, GAO-20-195G)"
    publisher: U.S. Government Accountability Office
    url: https://gaoinnovations.gov/cost-guide/cost-estimating-best-practices-and-the-estimating-process.html
    type: government
    accessed: 2026-12-16
  - id: s3
    title: "FAR 7.105, Contents of written acquisition plans"
    publisher: Acquisition.gov
    url: https://www.acquisition.gov/far/7.105
    type: government
    accessed: 2026-12-16
  - id: s4
    title: "FAR Overhaul - Part 7, Acquisition Planning"
    publisher: Acquisition.gov
    url: https://acquisition.gov/far-overhaul/far-part-deviation-guide/far-overhaul-part-7
    type: government
    accessed: 2026-12-16
  - id: s5
    title: "Independent Government Cost Estimate (IGCE)"
    publisher: U.S. Department of the Interior
    url: https://www.doi.gov/node/25972
    type: government
    accessed: 2026-12-16
  - id: s6
    title: "Evaluating Enterprise CRM Total Cost of Ownership"
    publisher: Salesforce
    url: https://www.salesforce.com/au/crm/crm-total-cost-of-ownership/?bc=OTH
    type: official-blog
    accessed: 2026-12-16
created: 2026-12-16
---

# Life-Cycle Cost Estimate

A **life-cycle cost estimate (LCCE)** is a structured account of all the labor, material and other effort needed to develop, produce, operate, maintain and finally dispose of a program.[^s1] It counts past (sunk), present and future costs for every part of the program, whichever budget pays for them.[^s1] The term comes from U.S. federal cost practice, not from Salesforce. Architects and consultants meet it when an agency funds a Salesforce program, because the Government Accountability Office (GAO) says the LCCE should become the program's budget baseline.[^s1]

The Federal Acquisition Regulation (FAR) defines the underlying idea, life-cycle cost, as the government's total cost of acquiring, operating, supporting and, where it applies, disposing of what it buys.[^s4]

## What it covers

GAO generally splits the life cycle into development, production, operations and maintenance, and disposal. Agencies use their own labels, such as "steady state" for operations.[^s1]

GAO doesn't give a Salesforce breakdown. Salesforce's own guide to CRM ownership cost offers a practical checklist for filling in the phases:[^s6]

- **Licenses and subscriptions**: per-user pricing, tiers, usage fees such as those for AI agents, contract length and renewal increases.[^s6]
- **Implementation**: discovery, data cleanup and migration, permission and workflow setup, integration and training.[^s6]
- **Ongoing operation**: support, security, continued training, workflow development, managed services and the time of internal staff.[^s6]

That guide is vendor marketing and doesn't list retirement as a cost component. An LCCE must include it, so add the cost of leaving the system, for example exporting data and shutting down integrations.[^s1][^s6]

## How it is built

GAO sets out 12 steps: define the purpose, plan the estimate, define the program, choose the estimating structure, set ground rules and assumptions, obtain data, develop a point estimate, test sensitivity, analyze risk and uncertainty, document, present for approval, and update with actual costs.[^s2] Steps 3 to 7 can overlap or repeat, and documentation runs throughout.[^s2]

Done well, the result is comprehensive, well documented, accurate and credible.[^s2] Two steps deserve particular care in a subscription program:

- **Sensitivity and risk.** Vary the major assumptions to get a range of costs, then state a confidence level for the point estimate.[^s2] For a CRM, seat growth and adoption are obvious assumptions to vary; Salesforce suggests testing growth scenarios and comparing license costs at years 1, 3 and 5.[^s6]
- **Updating.** GAO treats the estimate as a living document: actual costs replace estimates, and variances are explained and reviewed.[^s2]

## LCCE and neighboring estimates

| Estimate | Scope | Main use |
|---|---|---|
| Program office estimate | Full life cycle, phased by fiscal year; owned by the program manager[^s1] | The program's own LCCE[^s1] |
| Independent cost estimate | Usually the full life cycle; made outside the acquisition chain of command[^s1] | Tests whether the program office's figure is reasonable[^s1] |
| Independent government cost estimate (IGCE) | Only the part of the LCCE under contract[^s1] | Checks contractor prices and supports negotiation[^s1] |
| Rough order of magnitude | May cover only part of the life cycle[^s1] | Quick comparison of options; not budget quality[^s1] |

## Limits and gotchas

- **An IGCE is not an LCCE.** The Department of the Interior's cloud program describes the IGCE as covering licenses and labor, with a separate one for the base award and each option period.[^s5] Agency costs outside the contract need their own lines in the LCCE.[^s1]
- **Sunk costs stay in.** GAO counts money already spent, so an estimate that starts at the next contract award is incomplete.[^s1]
- **The FAR text is in transition.** FAR 7.105 says a written acquisition plan must discuss how life-cycle cost will be considered, or explain why it isn't used.[^s3] The FAR Overhaul version of Part 7 keeps the definition but marks 7.105 as reserved, so check which text and agency procedures apply.[^s3][^s4]

## When to use it

Use an LCCE when a public sector program needs a budget baseline, a milestone review or an investment decision.[^s1] For an early feasibility check, a rough order of magnitude estimate is faster: one person or a small group can produce it in hours, days or weeks.[^s1]

## Connections

The LCCE is a formal kind of `kt:project-estimation`, used within `kt:government-procurement`. It **contrasts with** `kt:rough-order-of-magnitude-estimate`, which is quick and may be partial.[^s1] It also **contrasts with** `kt:total-cost-of-ownership`: both look past the purchase price, but architects use TCO to compare solutions, while the LCCE is phased by fiscal year and feeds a budget.[^s1][^s6] It **depends on** the `kt:federal-acquisition-regulation` for its federal definition.[^s4] A `kt:work-breakdown-structure` can supply the estimating structure, and a `kt:risk-and-assumption-logs` entry can hold each ground rule and assumption.[^s2] Its totals inform the `kt:business-case`, `kt:build-vs-buy-decisions` and `kt:licensing-strategy`.[^s1][^s6]

## Sources
[^s1]: U.S. Government Accountability Office, "Types of Cost Estimates", Cost Estimating and Assessment Guide (GAO-20-195G). https://gaoinnovations.gov/cost-guide/types-of-cost-estimates.html (accessed 2026-12-16)
[^s2]: U.S. Government Accountability Office, "Cost Estimating Best Practices and the Estimating Process", Cost Estimating and Assessment Guide (GAO-20-195G). https://gaoinnovations.gov/cost-guide/cost-estimating-best-practices-and-the-estimating-process.html (accessed 2026-12-16)
[^s3]: Acquisition.gov, "FAR 7.105, Contents of written acquisition plans". https://www.acquisition.gov/far/7.105 (accessed 2026-12-16)
[^s4]: Acquisition.gov, "FAR Overhaul - Part 7". https://acquisition.gov/far-overhaul/far-part-deviation-guide/far-overhaul-part-7 (accessed 2026-12-16)
[^s5]: U.S. Department of the Interior, "Independent Government Cost Estimate (IGCE)". https://www.doi.gov/node/25972 (accessed 2026-12-16)
[^s6]: Salesforce, "Evaluating Enterprise CRM Total Cost of Ownership". https://www.salesforce.com/au/crm/crm-total-cost-of-ownership/?bc=OTH (accessed 2026-12-16)
