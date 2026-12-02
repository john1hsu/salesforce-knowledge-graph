---
id: kt:v2mom
type: Concept
title: V2MOM
aliases: [Vision Values Methods Obstacles Measures, V2MOM framework, personal V2MOM]
domain: architecture-practice
summary: >-
  Salesforce's planning and alignment framework, Vision, Values, Methods, Obstacles and Measures, written first by the
  company and then cascaded to every function, team and employee so that priorities and success measures line up.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:salesforce-inc, kt:success-metrics-and-kpis, kt:salesforce-center-of-excellence, kt:architecture-roadmaps, kt:agentexchange]
relations:
  - {predicate: enables, object: kt:benefits-realization}
  - {predicate: contrastsWith, object: kt:business-case}
sources:
  - id: s1
    title: "Create Organizational Alignment Through the V2MOM"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/manage_the_sfdc_organizational_alignment_v2mom/msfw_oav2m_creating_org_alignment_v2mom
    type: official-learning
    accessed: 2026-12-02
  - id: s2
    title: "Write a V2MOM"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/manage_the_sfdc_organizational_alignment_v2mom/msfw_oav2m_writing_a_v2mom
    type: official-learning
    accessed: 2026-12-02
  - id: s3
    title: "Create Strategic Company Alignment With a V2MOM"
    publisher: Salesforce (Marc Benioff)
    url: https://www.salesforce.com/blog/how-to-create-alignment-within-your-company/
    type: official-blog
    accessed: 2026-12-02
  - id: s4
    title: "Get Focused with Your Personal V2MOM"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/selfmotivation/get-focused-with-your-personal-v2mom
    type: official-learning
    accessed: 2026-12-02
created: 2026-12-02
---

# V2MOM

The V2MOM is the management process Salesforce uses to set direction and keep the company aligned. The acronym stands for Vision, Values, Methods, Obstacles and Measures, and Marc Benioff frames them as five questions: what you want to achieve, what matters to you, how you will get it, what stands in the way, and how you will know you have it.[^s3] Trailhead presents it as a tool for company-wide alignment, prioritisation and accountability, with progress tracked against the Measures.[^s1] For Salesforce practitioners it matters beyond Salesforce's own HR practice: it is a compact way to state a programme's goals and success measures, and the same template can be used for projects and team initiatives.[^s2]

## Origin

Benioff describes the V2MOM as a process he developed years before founding Salesforce, and Trailhead says he developed it while working at Oracle.[^s3][^s1] The first Salesforce V2MOM was written in the company's first weeks on the back of an American Express envelope; co-founder Parker Harris kept it and later had it framed, and Benioff says it became the original business plan.[^s3][^s1] Its vision aimed to rapidly build a world-class internet site for sales force automation, and its values included time to market and usability.[^s2]

## The five components

- **Vision**: one to three sentences on what you want to accomplish and the impact it will have.[^s2]
- **Values**: the principles that guide pursuit of the vision; Trailhead advises choosing the three that matter most and defining them so everyone reads them the same way.[^s2]
- **Methods**: the actions and steps to take, typically five to eight, listed in priority order and aligned to the corporate and manager V2MOMs.[^s2]
- **Obstacles**: the challenges that make the vision and methods hard, each paired with a concrete plan to overcome it.[^s2]
- **Measures**: measurable outcomes rather than day-to-day activity; Trailhead distinguishes progress measures (a target number or percentage) from completion measures (whether an activity is done).[^s2]

Measures are expected to be SMART: specific, measurable, achievable, relevant to the manager's and company's measures, and time-bound.[^s2] Benioff makes the same point bluntly, saying a subjective yes-or-no judgment is not enough and measures need data behind them.[^s3]

## How it cascades

The corporate V2MOM is drafted at the top: Benioff works with his direct reports, gathers feedback through focus groups and company kick-off meetings, and then the document cascades down to functions, teams and individuals.[^s1] Every department and every employee drafts their own each year, and all of them are published internally so employees can look up one another's V2MOMs.[^s3][^s1] The drafting cycle is draft, share with manager, peers and team, revise, then publish; new hires get 90 days before they must publish, and someone who changes role writes a new one.[^s2] Salesforce treats the result as a living document that teams monitor and update through the year rather than a once-a-year exercise.[^s1][^s3]

## Practical guidance and gotchas

Trailhead's main advice is brevity and ranking: keep the document short, order values, methods and measures by priority, and avoid copying a manager's V2MOM wholesale.[^s2] It contrasts a SMART measure, such as reaching 30% US market share by fiscal year-end, with an unmeasurable slogan like dominating the market.[^s2] Outside Salesforce, Trailhead points to the myV2MOM app on AgentExchange and a downloadable template pack, and a separate Self-Motivation unit adapts the framework to personal goals such as work-life balance, with measures like a daily 15-minute meditation.[^s2][^s4] The personal version keeps the same five components and the same five-to-eight prioritised methods.[^s4]

## Connections

The V2MOM sits under `kt:salesforce-governance` because it is how direction and accountability are set before projects are funded and run; the ranked methods and measures connect it to `kt:success-metrics-and-kpis`, and a programme's Measures section gives `kt:benefits-realization` the agreed outcomes to baseline and track.[^s2][^s1] It contrasts with `kt:business-case`: a business case justifies a single investment, whereas a V2MOM aligns ongoing priorities across a whole organisation from company level down to individuals.[^s1][^s3] It complements `kt:architecture-roadmaps` and a `kt:salesforce-center-of-excellence` as a lightweight statement of what a programme is trying to achieve, links to `kt:salesforce-inc` as the company's founding planning practice, and to `kt:agentexchange`, where the public myV2MOM app is listed.[^s2][^s3]

## Sources
[^s1]: Trailhead, "Create Organizational Alignment Through the V2MOM". https://trailhead.salesforce.com/content/learn/modules/manage_the_sfdc_organizational_alignment_v2mom/msfw_oav2m_creating_org_alignment_v2mom (accessed 2026-12-02)
[^s2]: Trailhead, "Write a V2MOM". https://trailhead.salesforce.com/content/learn/modules/manage_the_sfdc_organizational_alignment_v2mom/msfw_oav2m_writing_a_v2mom (accessed 2026-12-02)
[^s3]: Marc Benioff, "Create Strategic Company Alignment With a V2MOM", Salesforce blog, 11 December 2024 (originally published 2013). https://www.salesforce.com/blog/how-to-create-alignment-within-your-company/ (accessed 2026-12-02)
[^s4]: Trailhead, "Get Focused with Your Personal V2MOM". https://trailhead.salesforce.com/content/learn/modules/selfmotivation/get-focused-with-your-personal-v2mom (accessed 2026-12-02)
