---
id: kt:hybrid-delivery
type: Concept
title: Hybrid Delivery
aliases: [hybrid project management, hybrid methodology, hybrid agile-waterfall delivery, Water-Scrum-Fall, wagile, Salesforce Adaptive Methodology]
domain: architecture-practice
summary: >-
  A delivery approach that deliberately combines plan-driven (waterfall) and agile practices in one project, typically
  fixing scope, design and sign-off up front and then building in sprints; Salesforce's own version for partner-led
  projects is the Salesforce Adaptive Methodology.
created: 2026-12-16
release: "Winter '27"
status: concept
broader: [kt:application-lifecycle-management]
related: [kt:project-management-plan, kt:solution-design-document, kt:statement-of-work, kt:user-acceptance-testing, kt:stage-gate-review]
relations:
  - {predicate: dependsOn, object: kt:scrum}
  - {predicate: alternativeTo, object: kt:waterfall-delivery}
  - {predicate: alternativeTo, object: kt:agile-delivery}
  - {predicate: coveredBy, object: kt:development-lifecycle-and-deployment-architect-certification}
sources:
  - id: s1
    title: "Get to Know the Template (Project Management Plan Lite)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/get-to-know-the-template
    type: official-learning
    accessed: 2026-12-16
  - id: s2
    title: "Salesforce Certified Platform Development Lifecycle and Deployment Architect Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298968&type=1
    type: official-learning
    accessed: 2026-12-16
  - id: s3
    title: "Hybrid project management – a systematic literature review (Reiff and Schlegel, IJISPM 10(2), 2022)"
    publisher: International Journal of Information Systems and Project Management
    url: https://revistas.uminho.pt/index.php/ijispm/article/download/4084/4295
    type: peer-reviewed
    accessed: 2026-12-16
  - id: s4
    title: "Catching up with Method and Process Practice: An Industry-Informed Baseline for Researchers (Klünder et al., ICSE-SEIP 2019)"
    publisher: arXiv / IEEE
    url: https://arxiv.org/pdf/2101.12383
    type: peer-reviewed
    accessed: 2026-12-16
  - id: s5
    title: "Agile, Traditional, and Hybrid Approaches to Project Success: Is Hybrid a Poor Second Choice? (Gemino, Reich and Serrador, 2021; abstract page)"
    publisher: Project Management Institute
    url: https://www.pmi.org/learning/library/methodology-project-success-12977
    type: peer-reviewed
    accessed: 2026-12-16
  - id: s6
    title: "Agile Assessment Guide, exposure draft (GAO-20-590G, September 2020)"
    publisher: U.S. Government Accountability Office
    url: https://www.gao.gov/assets/710/709711.pdf
    type: government
    accessed: 2026-12-16
---

# Hybrid Delivery

**Hybrid delivery** runs one project with a deliberate mix of plan-driven and agile practices. A 2022 systematic review of 34 papers found two definitions in use: a mix of both traditions (20 papers), and agile methods inserted into an existing traditional process (14 papers).[^s3] On Salesforce projects the usual shape is to agree scope and design first, then configure and build in sprints.[^s1]

## The Salesforce Adaptive Methodology

Trailhead's project-plan module describes Salesforce's own blend, the **Salesforce Adaptive Methodology**. The waterfall part confirms that the customer understands and approves the solution's scope and design. The agile part lets development teams pick the most important work first.[^s1]

The module divides the work into four stages: Prepare; Plan and Architect; Construct, Validate, Deploy, and Support; and Monitor and Control. Customer sign-off falls in the second stage. Sprint deliverables, and a sprint review or user acceptance test, fall in the third.[^s1]

Trailhead's worked example gives construction 10 weeks, split into five two-week sprints. Partners set expectations with the customer at the start and revisit them at the start of each sprint. The stated limitation is that people need training in the methodology.[^s1]

## Common patterns

The review maps which tradition covers which phase:[^s3]

| Pattern | Requirements and planning | Design and build | Integration and test |
|---|---|---|---|
| Water-Scrum-Fall | Waterfall | Scrum | Waterfall[^s3] |
| Waterfall-Agile | Waterfall | Agile | Agile[^s3] |
| Hybrid V-model | V-model | Scrum, including unit tests | V-model[^s3] |
| Agile-Stage-Gate | Stage gates steer every stage | Scrum runs the work inside each stage | Same split[^s3] |

In practice, the first two rows differ in when testing happens. Waterfall-Agile tests alongside the build, while Water-Scrum-Fall leaves integration and testing to a final phase.[^s3] On a Salesforce program, that choice decides whether integration defects can surface during the sprints or only near cutover.

## Evidence

- **Prevalence:** in a 2017 software survey, 76.8% of the 732 usable responses reported hybrid methods; respondents were a convenience sample from 46 countries.[^s4]
- **Origin:** 78.5% of respondents said their method evolved from lessons on past projects, against 37.8% who designed it through a planned improvement program.[^s4]
- **Results:** a 2021 study in *Project Management Journal* found hybrid approaches about as effective as fully agile ones.[^s5]
- **Gaps:** the 2022 review warns that few papers evaluate the success of hybrid projects systematically.[^s3]

## Limits and gotchas

- **More overhead.** The review lists extra reporting and documentation, a heavy need for communication, and the need for people who know both traditions.[^s3]
- **Governance can break the cadence.** GAO's 2020 draft guide warns that oversight which cannot be tailored may disrupt an agile team's rhythm.[^s6]
- **Planning every sprint up front defeats the purpose.** In one GAO case study, a program office had its contractor plan all work across every build, which GAO called inefficient in Agile.[^s6]
- **Contracts need to match.** GAO advises asking for frequent deliverables instead of milestones several months apart, and lining up oversight reviews with agile practice.[^s6]

## When to use it (and when not)

Hybrid suits organizations that already have structured processes and milestones, and the review considers it unnecessary for very small projects.[^s3] Consider it when a customer must approve scope and design before build but can still reprioritize work sprint by sprint.[^s1] Trailhead points simple, predictable work toward waterfall, and complex work that depends on feedback and innovation toward agile.[^s1]

Choosing is an architect's job as well as a project manager's. The Platform Development Lifecycle and Deployment Architect exam guide expects knowledge of agile, waterfall and hybrid delivery. It also asks candidates to weigh the benefits and risks of development methodologies and recommend governance that fits the customer's maturity. The guide still describes itself as aligned to Spring '23.[^s2]

## Connections

- **Broader:** `kt:application-lifecycle-management`. The exam guide places the choice of methodology under this topic.[^s2]
- **Alternative to:** `kt:waterfall-delivery` and `kt:agile-delivery`, the two approaches it draws on.[^s3]
- **Depends on:** `kt:scrum`, which supplies the build phase in three of the four patterns above.[^s3]
- **Covered by:** `kt:development-lifecycle-and-deployment-architect-certification`, through its methodology objective.[^s2]
- **Related artifacts:** `kt:project-management-plan` holds the four stages, `kt:solution-design-document` can record the design the customer signs off, and `kt:user-acceptance-testing` appears in the construct stage.[^s1]
- **Related controls:** `kt:statement-of-work` should set a delivery rhythm that fits the sprints,[^s6] and `kt:stage-gate-review` is the steering half of the Agile-Stage-Gate pattern.[^s3]

## Sources

[^s1]: Trailhead, "Get to Know the Template (Project Management Plan Lite)". https://trailhead.salesforce.com/content/learn/modules/project-management-plan-lite/get-to-know-the-template (accessed 2026-12-16)
[^s2]: Salesforce Help, "Salesforce Certified Platform Development Lifecycle and Deployment Architect Exam Guide". https://help.salesforce.com/s/articleView?id=005298968&type=1 (accessed 2026-12-16)
[^s3]: Reiff and Schlegel, "Hybrid project management – a systematic literature review", IJISPM 10(2), 2022. https://revistas.uminho.pt/index.php/ijispm/article/download/4084/4295 (accessed 2026-12-16)
[^s4]: Klünder et al., "Catching up with Method and Process Practice", ICSE-SEIP 2019. https://arxiv.org/pdf/2101.12383 (accessed 2026-12-16)
[^s5]: Gemino, Reich and Serrador, "Agile, Traditional, and Hybrid Approaches to Project Success", Project Management Journal 52(2), 2021 (abstract page). https://www.pmi.org/learning/library/methodology-project-success-12977 (accessed 2026-12-16)
[^s6]: U.S. GAO, "Agile Assessment Guide", exposure draft GAO-20-590G, September 2020. https://www.gao.gov/assets/710/709711.pdf (accessed 2026-12-16)
