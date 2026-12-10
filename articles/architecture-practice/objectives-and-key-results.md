---
id: kt:objectives-and-key-results
type: ExternalConcept
title: Objectives and Key Results
aliases: [OKRs, OKR, OKR framework, objectives and key results framework]
domain: architecture-practice
summary: >-
  A goal-setting framework that pairs a small number of qualitative objectives with two to four measurable key
  results per objective, reset on a short (usually quarterly) cycle; Salesforce programmes meet it when a customer
  runs on OKRs rather than, or alongside, Salesforce's own V2MOM.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:v2mom, kt:success-metrics-and-kpis, kt:architecture-roadmaps, kt:agile-delivery, kt:steering-committee]
relations:
  - {predicate: enables, object: kt:benefits-realization}
  - {predicate: contrastsWith, object: kt:v2mom}
sources:
  - id: s1
    title: "Objectives and Key Results in Software Teams: Challenges, Opportunities and Impact on Development"
    publisher: arXiv (Jenna Butler, Thomas Zimmermann, Christian Bird; Microsoft Research)
    url: https://ar5iv.labs.arxiv.org/html/2311.00236
    type: academic
    accessed: 2026-12-10
  - id: s2
    title: "Introduction to OKRs, Chapter 2: An Extremely Short History of OKRs"
    publisher: O'Reilly Media (Christina Wodtke)
    url: https://oreilly.com/library/view/introduction-to-okrs/9781491971475/ch02.html
    type: textbook
    accessed: 2026-12-10
  - id: s3
    title: "What Are Objectives and Key Results (OKRs)?"
    publisher: IBM Think
    url: https://www.ibm.com/think/topics/okrs
    type: partner
    accessed: 2026-12-10
  - id: s4
    title: "Objectives and key results (OKR)"
    publisher: GitLab Docs
    url: https://docs.gitlab.com/ee/user/okrs
    type: partner
    accessed: 2026-12-10
  - id: s5
    title: "Achieve Organizational Alignment with V2MOM"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/manage_the_sfdc_organizational_alignment_v2mom/msfw_oav2m_creating_org_alignment_v2mom
    type: official-learning
    accessed: 2026-12-10
created: 2026-12-10
---

# Objectives and Key Results

Objectives and Key Results (OKRs) is a goal-setting framework that splits every goal into two parts. The objective is a short, qualitative statement of what a team wants to achieve; the key results are the quantitative measures that will show, without argument, whether it got there.[^s1][^s3] IBM describes objectives as aspirational goals and key results as specific, measurable outcomes used to track progress toward them.[^s3] For Salesforce practitioners OKRs are an external management practice, not a product feature, but they shape how many customers fund, prioritise and judge a Salesforce programme, so architects and consultants regularly have to map roadmaps and success measures onto a customer's OKRs.

## Origins

OKRs descend from management by objectives (MBO), which Peter Drucker set out in *The Practice of Management*; Christina Wodtke calls MBOs the clear forerunner of OKRs.[^s2][^s1] Microsoft researchers trace the next step to Andy Grove at Intel, whose version paired each objective with key results, reviewed them every quarter, shared them openly and allowed them to be aspirational; John Doerr encountered the system at Intel and gave it the OKR name.[^s1] Doerr introduced the methodology to Google in 1999, which is where its wider popularity began.[^s2] Wodtke also notes that the results-focused, time-bound elements of SMART goals carried over into OKRs.[^s2]

## How the framework works

- **Few objectives**: a common rule is one to three objectives per quarter; IBM's looser guidance is three to five objectives at most.[^s1][^s3]
- **Two to four key results per objective**, each a number that provably shows whether the objective was met.[^s1][^s3]
- **Short cycle**: objectives are set quarterly within longer annual planning, with weekly or fortnightly team check-ins and monthly reviews that flag at-risk results.[^s1][^s3]
- **Scoring at the end of the cycle**: key results are scored as met or missed, on a traffic-light scale, or on a 0–1 numeric scale, and unmet objectives can carry forward.[^s1][^s3]
- **Committed versus aspirational**: committed OKRs are expected to land in full, while aspirational (stretch) OKRs count as a success at about 60–70% of target.[^s3]

Transparency is part of the design. OKRs are meant to align organisation, team and individual goals and to be visible across teams, and tools reflect this: GitLab's OKR feature makes OKRs public by default, nests child objectives under parents, and rolls parent progress up as the average of its children.[^s1][^s4] GitLab also offers a sentence template that links an objective, a date and the metrics that prove it.[^s4]

## Gotchas

IBM lists recurring failure modes: sandbagged targets, too many objectives, key results that are really tasks, unclear ownership and infrequent check-ins. It also advises keeping OKRs separate from performance reviews, because tying them to appraisal encourages safe targets.[^s3] Microsoft's study of software teams, built on 47 interviews and a survey with 512 responses, found that more than half of managers felt they were not very effective at turning company OKRs into team goals, and recommended more transparency and a structured roll-out.[^s1] The same study notes the older MBO criticisms OKRs try to avoid: goals set without input from the people doing the work, then forgotten or reduced to numbers.[^s1]

## Connections

- **Broader: Salesforce governance**, where a programme's goals are agreed.
- **Contrasts with V2MOM.** Salesforce's own V2MOM also cascades from company to individual and tracks progress against its Measures to keep people aligned and accountable.[^s5] It wraps those measures in vision, values, methods and obstacles, whereas OKRs keep only the objective and its measurable results, on a shorter cycle.[^s5][^s1]
- **Related: success metrics and KPIs.** IBM separates KPIs, monitored continuously against set targets, from OKRs, set per period to drive change; KPIs can be used as key results.[^s3]
- **Enables benefits realization.** Key results give a programme the agreed, measurable targets that benefits tracking needs after go-live.[^s3]
- **Related: architecture roadmaps, agile delivery and steering committees.**

OKRs sit in the governance layer of a programme because they align organisation, team and individual goals on a quarterly cycle, which is the same rhythm at which roadmaps, backlogs and steering decisions are reviewed.[^s1][^s3]

## Sources

[^s1]: Butler, Zimmermann and Bird, "Objectives and Key Results in Software Teams: Challenges, Opportunities and Impact on Development", arXiv 2311.00236. https://ar5iv.labs.arxiv.org/html/2311.00236
[^s2]: Christina Wodtke, *Introduction to OKRs*, Chapter 2, O'Reilly Media, 2016. https://oreilly.com/library/view/introduction-to-okrs/9781491971475/ch02.html
[^s3]: IBM Think, "What Are Objectives and Key Results (OKRs)?" https://www.ibm.com/think/topics/okrs
[^s4]: GitLab Docs, "Objectives and key results (OKR)". https://docs.gitlab.com/ee/user/okrs
[^s5]: Trailhead, "Achieve Organizational Alignment with V2MOM". https://trailhead.salesforce.com/content/learn/modules/manage_the_sfdc_organizational_alignment_v2mom/msfw_oav2m_creating_org_alignment_v2mom
