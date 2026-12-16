---
id: kt:project-estimation
type: Concept
title: Project Estimation
aliases: [project estimating, effort estimation, estimation techniques, implementation estimating]
domain: architecture-practice
summary: >-
  The discipline of forecasting the effort, duration and cost of a project from its scope, using methods such as analogy,
  parametric models, bottom-up build-up and three-point ranges, then managing those figures as the work changes. On
  Salesforce implementations it links the work breakdown structure to the statement of work, schedule and budget.
release: "Winter '27"
status: concept
broader: [kt:project-management-plan]
related: [kt:rough-order-of-magnitude-estimate, kt:story-point-estimation, kt:life-cycle-cost-estimate, kt:risk-and-assumption-logs, kt:change-order-process, kt:lessons-learned-retrospective]
relations:
  - {predicate: dependsOn, object: kt:work-breakdown-structure}
  - {predicate: dependsOn, object: kt:requirements-gathering}
  - {predicate: enables, object: kt:statement-of-work}
sources:
  - id: s1
    title: "Plan the Activities, Schedule, and Cost (Best Practices for Project Management)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/plan-the-activities-schedule-and-cost
    type: official-learning
    accessed: 2026-12-16
  - id: s2
    title: "Build a Statement of Work (Statement of Work Best Practices)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sow-best-practices/build-a-sow
    type: official-learning
    accessed: 2026-12-16
  - id: s3
    title: "Cost Estimating and Assessment Guide: Cost Estimating Methods (GAO-20-195G)"
    publisher: U.S. Government Accountability Office
    url: https://gaoinnovations.gov/cost-guide/cost-estimating-methods.html
    type: government
    accessed: 2026-12-16
  - id: s4
    title: "Leveraging the new practice standard for project estimating"
    publisher: Project Management Institute (Kanabar and Warburton)
    url: https://www.pmi.org/learning/library/leveraging-new-practice-standard-project-estimating-6222
    type: community
    accessed: 2026-12-16
  - id: s5
    title: "Execute the Project and Manage Your Budget (Technical Project Manager Responsibilities)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/execute-the-project-and-manage-your-budget
    type: official-learning
    accessed: 2026-12-16
  - id: s6
    title: "Plan the B2C Commerce Implementation"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/de/content/learn/modules/cc-project-mgmt/cc-plan
    type: official-learning
    accessed: 2026-12-16
created: 2026-12-16
---

# Project Estimation

Project estimation forecasts the resources, duration and cost that a defined scope will need.[^s4] It is general project management practice, not a Salesforce feature, but Salesforce teaches it in its own project training. Trailhead opens its planning unit with a cautionary case: a CEO fixes the start, the end and a $100,000 cost before anyone understands the scope.[^s1] The sound order is the reverse: gather requirements, break them into a work breakdown structure (WBS), then estimate each activity.[^s1]

## Estimating as a process

A 2011 PMI conference paper on the *Practice Standard for Project Estimating* describes four stages. It observes that managers tend to ignore the preparation and management stages.[^s4]

1. **Prepare to estimate:** choose the approach, the techniques and the team, and note the constraints.[^s4]
2. **Create estimates:** estimate activity resources, durations and costs.[^s4]
3. **Manage estimates:** compare actuals with the baseline, and re-estimate once significant changes are formally approved.[^s4]
4. **Improve the process:** apply lessons learned and recalibrate the models for next time.[^s4]

## Main techniques

| Technique | How it works | Best fit | Main weakness |
|---|---|---|---|
| Analogy (top-down) | Adjusts the cost of a similar past project | Early, with little detail | Relies on one data point and subjective adjustments[^s3] |
| Parametric | Applies a statistical relationship between cost and project parameters | Budgetary estimates and cross-checks | Only as good as its data, and weak outside the data's range[^s3] |
| Bottom-up (engineering build-up) | Estimates the lowest WBS level and sums the pieces | Detailed, stable scope, including software development | Slow, and small errors can add up[^s3] |
| Expert opinion | Asks experienced people | No data exists | Lacks objectivity; GAO advises using it sparingly[^s3] |

**Three-point estimating** adds a range to a single figure. From optimistic (O), most likely (L) and pessimistic (P) values, the PERT mean is (P + 4L + O) / 6 and the standard deviation is (P − O) / 6.[^s4] In an illustrative case using that formula, a data load judged at 4, 6 and 14 days has a mean of 7 days and a standard deviation of about 1.7 days, which says more than "6 days" does.[^s4]

The methods work best together. GAO expects a program to use several over its life, and treats analogy and parametric models as useful cross-checks on a more detailed estimate.[^s3] The PMI paper says bottom-up is generally considered more accurate, but it can miss cost elements, so it recommends comparing the result with a top-down figure.[^s4]

## On a Salesforce implementation

Trailhead's planning unit estimates a duration for each WBS activity after asking what expertise is needed, whether the organization has it and whether those people are free. Predecessors then determine the total duration, because activities cannot all start at once.[^s1] Cost depends on staff rates, which the unit suggests setting with HR or operations.[^s1]

In a partner engagement, the estimate surfaces in the statement of work as roles, timelines, a rate table and a pricing model, either fixed rate or time and materials.[^s2] The same document should list assumptions as thoroughly as possible, such as how quickly the customer must answer questions.[^s2]

Some work is easy to leave out. Trailhead's B2C Commerce guidance says two rounds of specification review are not uncommon, and advises allowing time for every agreed design review round and for repeat load tests if the first one fails.[^s6]

## Gotchas

- **Cutting hours to win the deal:** if the customer wants a lower price, Trailhead suggests reducing scope, lowering the rate or giving a discount, and warns against trimming hours while scope stays the same.[^s2]
- **Padding:** the PMI paper lists "just in case" padding as an error. Estimate for normal conditions and add risk allowances separately.[^s4]
- **Optimism:** people doing the work should estimate it, but the paper says programmers tend to be optimistic, so the project manager should temper their figures.[^s4]
- **Omissions:** work missing from the WBS is a systematic error, so it skews every figure built on that WBS.[^s4]
- **Weak analogies:** analogous estimates are reliable only when the earlier project was very similar, and they suit innovative work poorly.[^s4]
- **Frozen estimates:** when a client adds functionality midway, assess the cost and explain the tradeoffs so the client can decide.[^s5]

## Choosing a method

Match the method to what is known. Before detailed requirements exist, use analogy to give a rough range.[^s3] Once the scope is broken down and stable, build the estimate bottom-up and check it against a top-down figure.[^s3][^s4] Use parametric models only where you hold enough relevant historical data to calibrate them.[^s3]

## Connections

Project estimation is one part of the `kt:project-management-plan`. It **depends on** `kt:requirements-gathering` for scope and on the `kt:work-breakdown-structure` for the items to estimate.[^s1] It **enables** the `kt:statement-of-work`, which presents the timeline and fees.[^s2] Narrower practices include the `kt:rough-order-of-magnitude-estimate`, which GAO pairs with analogy,[^s3] `kt:story-point-estimation` for agile teams, and the `kt:life-cycle-cost-estimate` for public-sector budgets. Assumptions belong in `kt:risk-and-assumption-logs`, later scope additions go through the `kt:change-order-process`,[^s2] and the `kt:lessons-learned-retrospective` feeds the improvement stage.[^s4]

## Sources
[^s1]: Salesforce Trailhead, "Plan the Activities, Schedule, and Cost", Best Practices for Project Management. https://trailhead.salesforce.com/content/learn/modules/best-practices-for-project-management/plan-the-activities-schedule-and-cost (accessed 2026-12-16)
[^s2]: Salesforce Trailhead, "Build a Statement of Work", Statement of Work Best Practices. https://trailhead.salesforce.com/content/learn/modules/sow-best-practices/build-a-sow (accessed 2026-12-16)
[^s3]: U.S. Government Accountability Office, "Cost Estimating Methods", Cost Estimating and Assessment Guide (GAO-20-195G). https://gaoinnovations.gov/cost-guide/cost-estimating-methods.html (accessed 2026-12-16)
[^s4]: Vijay Kanabar and Roger D. H. Warburton, "Leveraging the new practice standard for project estimating", PMI Global Congress 2011. https://www.pmi.org/learning/library/leveraging-new-practice-standard-project-estimating-6222 (accessed 2026-12-16)
[^s5]: Salesforce Trailhead, "Execute the Project and Manage Your Budget", Technical Project Manager Responsibilities. https://trailhead.salesforce.com/content/learn/modules/technical-project-manager-responsibilities/execute-the-project-and-manage-your-budget (accessed 2026-12-16)
[^s6]: Salesforce Trailhead, "Plan the B2C Commerce Implementation". https://trailhead.salesforce.com/de/content/learn/modules/cc-project-mgmt/cc-plan (accessed 2026-12-16)
