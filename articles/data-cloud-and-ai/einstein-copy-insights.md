---
id: kt:einstein-copy-insights
type: Feature
title: Einstein Copy Insights
aliases: [Einstein Subject Line Tester, Copy Insights Performance Tester, Subject Line Groups]
domain: data-cloud-and-ai
summary: >-
  An Einstein feature in Marketing Cloud Engagement that analyzes the language of past commercial email subject lines,
  shows which phrases, tones and factors drive engagement, and predicts how a new subject line will perform.
release: "Winter '27"
status: current
broader: [kt:marketing-cloud-engagement]
related: [kt:einstein-send-time-optimization, kt:einstein-engagement-scoring, kt:einstein-engagement-frequency, kt:natural-language-processing]
relations:
  - {predicate: integratesWith, object: kt:generative-ai}
sources:
  - id: s1
    title: "Einstein Copy Insights"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_copy_insights.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Activate Einstein Copy Insights"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-copy-insights-quick-look/activate-einstein-copy-insights
    type: official-learning
    accessed: 2026-12-16
  - id: s3
    title: "Test a Subject Line Before You Send"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_copy_insights_test_subject_line.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Einstein Subject Line Tester Model Card"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=mktg.mc_anb_einstein_subject_line_tester_model_card.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "Subject Line Groups"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_copy_insights_subject_line_groups.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Overview of Einstein in Marketing Cloud"
    publisher: University of Colorado
    url: https://cu.edu/crm/integrated-online-services/posts/overview-einstein-marketing-cloud
    type: community
    accessed: 2026-12-16
created: 2026-12-16
---

# Einstein Copy Insights

Einstein Copy Insights is a Marketing Cloud Engagement feature that applies text analytics and natural language processing to a business unit's commercial email subject lines.[^s1] It has two main jobs: explaining which wording has worked in past sends, and predicting how a draft subject line will perform before it goes out.[^s2][^s3] Where generative AI is turned on, it can also draft subject lines and body copy.[^s1]

## How it works

Einstein reviews a rolling 90 days of email engagement and refreshes its insights once a week.[^s1][^s2] Transactional sends, test sends and bounced messages are left out.[^s2]

Before analysis, identical or similar subject lines are combined into **subject line groups**, which are the main input to all the Copy Insights models. Each group gets one unweighted average performance rate.[^s5] Personalized parts are ignored, so "Happy Birthday, Jane" counts as "Happy Birthday", and the dashboard shows the variable part as underscores.[^s4][^s2]

The dashboard has these sections:[^s2]

- **Subject Line Analytics** lists each line with emails delivered and whether engagement was above or below average.[^s2]
- **Language Factor Insights and Emotional Tone Insights** show how traits of the wording, and the feeling it conveys, relate to engagement.[^s2][^s6]
- **Top Performing Phrases and Most Frequently Used Phrases** break subject lines into clusters of one to three words.[^s2]

## Testing a subject line

In the tester, a marketer enters a draft of up to 80 characters, or compares up to 10 drafts side by side.[^s3] Einstein returns a predicted range and a single most likely engagement rate. It plots them against the 90-day average and the results of similar past groups.[^s2][^s3] It also names the five factors that mattered most for that line, such as emoji, uppercase ratio, punctuation, personalization, length or time-sensitive words.[^s3]

The tester's model is a set of gradient-boosted regression trees. It uses sends, bounces, opens, clicks, unsubscribes and spam complaints, together with the subject line text. It does not use demographic or third-party data.[^s4]

## Setup

An admin opens Einstein in Marketing Cloud Engagement Setup, selects Einstein Copy Insights and clicks Activate for the business unit.[^s2] After that, all users in the business unit can view the insights.[^s1] The University of Colorado's guide says data can take up to 72 hours to appear.[^s6] Two parts need their own opt-in:

- **Subject line tester:** the enterprise must opt in to global models. Accounts start opted out, and the tester stays hidden until that changes.[^s1]
- **Generative AI:** this is a separate setting in Copy Insights Setup, and it stays off by default even when Copy Insights is on.[^s1]

## Limits and gotchas

- **Minimum history:** Salesforce Help asks for at least 10 different subject lines, each sent to at least 30 subscribers, within a 30-day period. All 10 must share the same two- or three-word phrase.[^s1]
- **Editions:** the tester's model card lists Enterprise, Enterprise+, Corporate, and Professional with the Journey Builder for Pro Edition SKU. It also says the Einstein Send Time Optimization SKU is required.[^s4]
- **Languages:** copy generation supports English, French, German, Italian, Japanese, Portuguese and Spanish, but generative AI insights are English only.[^s1]
- **Raw personalization code:** Einstein can't see fully rendered subject lines from before activation, so AMPscript can show up in dashboards for up to 90 days.[^s5]
- **Naming:** Salesforce uses both Subject Line Tester and Performance Tester for the same tool.[^s1][^s3]
- **Unweighted averages:** a group's rate doesn't weight sends by size, so it can differ from a rate you calculate per delivered email.[^s5]

## When to use it (and when not)

Use Copy Insights when a team sends enough varied commercial email to learn from and wants evidence for its wording. It suits choosing between drafts and spotting overused phrases.[^s2][^s6] Treat each prediction as specific to that line: the University of Colorado guide warns against turning its factors into general best practices.[^s6] It is a poor fit for low-volume senders, who may not meet the minimum history, and for transactional email, which it doesn't analyze.[^s1][^s2]

It addresses *what to say*. For *when* to send, use Einstein Send Time Optimization. For *how often*, use Einstein Engagement Frequency, and for *who* is likely to respond, use Einstein Engagement Scoring.[^s6]

## Connections

Copy Insights is a feature of `kt:marketing-cloud-engagement` and sits beside `kt:einstein-send-time-optimization`, `kt:einstein-engagement-frequency` and `kt:einstein-engagement-scoring`, which tune timing, volume and audience.[^s6] Its analysis is an applied case of `kt:natural-language-processing`.[^s1] It integrates with `kt:generative-ai` so that marketers can generate a subject line and then score it in the tester, provided both generative AI and global models are enabled.[^s1]

## Sources

[^s1]: Salesforce Help, "Einstein Copy Insights". https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_copy_insights.htm&type=5 (accessed 2026-12-16)
[^s2]: Trailhead, "Activate Einstein Copy Insights". https://trailhead.salesforce.com/content/learn/modules/einstein-copy-insights-quick-look/activate-einstein-copy-insights (accessed 2026-12-16)
[^s3]: Salesforce Help, "Test a Subject Line Before You Send". https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_copy_insights_test_subject_line.htm&type=5 (accessed 2026-12-16)
[^s4]: Salesforce Help, "Einstein Subject Line Tester Model Card". https://help.salesforce.com/s/articleView?id=mktg.mc_anb_einstein_subject_line_tester_model_card.htm&type=5 (accessed 2026-12-16)
[^s5]: Salesforce Help, "Subject Line Groups". https://help.salesforce.com/s/articleView?id=sf.mc_anb_einstein_copy_insights_subject_line_groups.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s6]: University of Colorado, "Overview of Einstein in Marketing Cloud". https://cu.edu/crm/integrated-online-services/posts/overview-einstein-marketing-cloud (accessed 2026-12-16)
