---
id: kt:einstein-article-recommendations
type: Feature
title: Einstein Article Recommendations
aliases: [Einstein Article Recommendation, Einstein knowledge article recommendations]
domain: data-cloud-and-ai
summary: >-
  A predictive Service Cloud Einstein feature that learns from closed cases and the Knowledge articles attached to
  them, then recommends the most relevant published articles to agents working a case in the Lightning console.
release: "Winter '27"
status: current
broader: [kt:service-cloud]
related: [kt:knowledge-base, kt:einstein-case-classification, kt:lightning-service-console, kt:natural-language-processing, kt:machine-learning]
relations:
  - {predicate: dependsOn, object: kt:case-object}
  - {predicate: dependsOn, object: kt:knowledge-base}
  - {predicate: alternativeTo, object: kt:suggested-articles}
sources:
  - id: s1
    title: "How Does Einstein Article Recommendations Work?"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=service.einstein_article_recommendations_how.htm&type=5
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "Get to Know Einstein Article Recommendations"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-article-recommendations-for-service/get-to-know-einstein-article-recommendations
    type: official-learning
    accessed: 2026-12-19
  - id: s3
    title: "Start Using Article Recommendations"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-article-recommendations-for-service/start-using-article-recommendations
    type: official-learning
    accessed: 2026-12-19
  - id: s4
    title: "Learn About Model Quality and Improve Recommendations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.einstein_article_recommendations_scorecard.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# Einstein Article Recommendations

Einstein Article Recommendations is a Service Cloud Einstein feature that suggests Knowledge articles to an agent while they work a case. It learns which articles were attached to similar cases in the past and shows only articles it judges highly relevant; the agent can attach a recommendation to the case or dismiss it.[^s1] It comes with Lightning Knowledge and the Lightning console in Enterprise, Performance and Unlimited editions, with no separate add-on named in the setup module, but it cannot be tried in a Trailhead Playground.[^s3]

## How it works

The model is trained with natural language processing on two sides of the problem. On the case side it reads Subject and Description by default, or custom text fields an admin chooses instead; on the article side it reads the Title, Summary and selected custom text fields of Knowledge article versions, plus the CaseArticle junction records that show which article resolved which case.[^s1] Only string and text-area fields can be selected, picklists are not supported, and only published article versions are ever recommended.[^s1][^s4]

Relevance is scored from several signals: language, how many terms the case and article share, how close together those terms appear, the longest common sequence of words, past attachments, and past dismissals by agents.[^s1] The model retrains periodically in the background as new cases, article versions and attachments arrive. A retrain finishes within a day, and the new model replaces the old one only if it scores better, with no admin action needed.[^s1]

In the console, recommendations appear in the Knowledge component on the case record, each with a relevance percentage above its title. Agents can hover to preview, attach an article, or mark it Not Helpful, and updating the case produces fresh recommendations.[^s3]

## Setup and data requirements

Setup runs from the Einstein Article Recommendations page in Setup: turn on Einstein, enable the feature, choose languages, choose the case fields and article fields to learn from (in order of importance), then build and activate the model and give agents access.[^s3] The Trailhead module lists the data minimums: at least three Knowledge articles and at least 1,000 closed cases are required, while 500 or more case-article attachments are recommended. With fewer attachments, the model still predicts from content overlap between cases and articles.[^s2]

After a build, a Model Scorecard reports model accuracy, a model quality rating and case field coverage. A model rated too low cannot be activated, and blank, inconsistent or very generic fields are the usual cause of weak scores.[^s4]

## Limits and gotchas

- Seven languages are supported in a single model: Dutch, English, French, German, Italian, Portuguese and Spanish.[^s1]
- If no relevant article exists in the case's language, no recommendation appears; changing the selected languages requires a model rebuild.[^s1]
- Selected languages must also be active in Knowledge settings, and changing the chosen fields also requires a rebuild.[^s3]
- Turn off keyword-based Suggested Articles, or agents see two competing lists of articles in the same component.[^s1][^s3]
- The service is hosted with Amazon Web Services as a third-party provider, which matters for data-residency reviews.[^s1]

## When to use it (and when not)

Use it when an org has a mature Knowledge base and a large history of closed cases, especially where agents regularly attach articles, because those attachments are what the model learns relevance from.[^s2] A young org with few cases does not meet the 1,000-case minimum; keyword-based Suggested Articles is the simpler choice until the history builds up.[^s1][^s2]

## Connections

Einstein Article Recommendations sits under `kt:service-cloud` and depends on `kt:case-object` records and the articles of `kt:knowledge-base`, which it joins through case-article attachments.[^s1] It is a sibling of `kt:einstein-case-classification`: both learn from closed cases, but one fills in case fields while this one surfaces articles.[^s2] Its output is shown in the `kt:lightning-service-console`, it is built on `kt:natural-language-processing` and `kt:machine-learning`, and it is the predictive alternative to keyword-only `kt:suggested-articles`.[^s1][^s3]

## Sources

[^s1]: Salesforce Help, "How Does Einstein Article Recommendations Work?". https://help.salesforce.com/s/articleView?language=en_US&id=service.einstein_article_recommendations_how.htm&type=5 (accessed 2026-12-19)
[^s2]: Trailhead, "Get to Know Einstein Article Recommendations". https://trailhead.salesforce.com/content/learn/modules/einstein-article-recommendations-for-service/get-to-know-einstein-article-recommendations (accessed 2026-12-19)
[^s3]: Trailhead, "Start Using Article Recommendations". https://trailhead.salesforce.com/content/learn/modules/einstein-article-recommendations-for-service/start-using-article-recommendations (accessed 2026-12-19)
[^s4]: Salesforce Help, "Learn About Model Quality and Improve Recommendations". https://help.salesforce.com/s/articleView?id=sf.einstein_article_recommendations_scorecard.htm&language=en_US&type=5 (accessed 2026-12-19)
