---
id: kt:machine-learning
type: ExternalConcept
title: Machine Learning
aliases: [ML, predictive machine learning, supervised learning, unsupervised learning]
domain: data-cloud-and-ai
summary: >-
  The branch of artificial intelligence in which systems learn patterns from historical data to make
  predictions, instead of following hand-written rules; in Salesforce it powers predictive features such as
  Einstein Discovery and the no-code predictive models built in Data 360 AI Models (formerly Einstein Studio).
release: "Winter '27"
status: concept
broader: [kt:artificial-intelligence]
related: [kt:einstein-prediction-builder, kt:generative-ai, kt:einstein-case-classification, kt:einstein-lead-scoring]
relations:
  - {predicate: partOf, object: kt:artificial-intelligence}
  - {predicate: consumedBy, object: kt:einstein-discovery}
  - {predicate: consumedBy, object: kt:ai-models}
  - {predicate: enables, object: kt:natural-language-processing}
sources:
  - id: s1
    title: "Turn Data into Models (Artificial Intelligence Fundamentals)"
    publisher: "Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/artificial-intelligence-fundamentals/turn-data-into-models
    type: official-learning
    accessed: 2026-12-18
  - id: s2
    title: "Explore Machine Learning Predictions (Machine Learning Predictions Quick Look)"
    publisher: "Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/machine-learning-predictions-quick-look/explore-machine-learning-predictions
    type: official-learning
    accessed: 2026-12-18
  - id: s3
    title: "Machine Learning (ML) - Glossary"
    publisher: "NIST Computer Security Resource Center"
    url: https://csrc.nist.gov/glossary/term/ml
    type: standards-body
    accessed: 2026-12-18
  - id: s4
    title: "Machine Learning and Random Forest Classification"
    publisher: "Salesforce Developers Blog"
    url: https://developer.salesforce.com/blogs/2023/12/machine-learning-and-random-forest-classification
    type: official-blog
    accessed: 2026-12-18
  - id: s5
    title: "Build a Predictive Model in Model Builder (Predictive Outputs from Model Builder)"
    publisher: "Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/predictive-outputs-from-model-builder/build-a-predictive-model-in-model-builder
    type: official-learning
    accessed: 2026-12-18
  - id: s6
    title: "Get to Know Einstein Discovery (Einstein Discovery Basics)"
    publisher: "Trailhead"
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-discovery-basics/get-to-know-einstein-discovery
    type: official-learning
    accessed: 2026-12-18
created: 2026-12-18
---

# Machine Learning

Machine learning (ML) is the part of AI in which a computer learns from data rather than following rules a programmer wrote. NIST defines it as building and using systems that adapt and learn from data to become more accurate.[^s3] Trailhead puts it in practical terms: large amounts of data train a model to make predictions, instead of someone hand-crafting the algorithm.[^s1]

## Rules versus learning

Classic programming takes an input, applies fixed rules and returns an output, which works when the rules are known. Many real tasks, such as estimating how long an errand will take, depend on too many interacting factors to write down.[^s1] ML flips the approach: you supply historical examples, and the model works out how much each input matters.[^s1]

Trailhead describes training as a loop of guess and check. Each input starts with an equal weight. The model estimates an outcome, compares it with the real historical result, adjusts the weights, keeps changes that improve the estimate, and repeats until it stops improving.[^s1] The trained model is then tested on new cases, and it earns trust only after it is right often enough.[^s1] In Trailhead's errand example, training showed that time of day mattered most and rain made little difference, an insight that falls out of the data rather than being assumed.[^s1]

## Main kinds of learning

- **Supervised learning** trains on labeled data, where every example has a known, verifiable answer, such as whether a lead converted.[^s1][^s4]
- **Unsupervised learning** gets data with no instructions about the answer and finds structure on its own; the Salesforce Developers Blog notes it is also called clustering.[^s4]
- **Classification and regression** are the two common supervised tasks. A random forest, for example, combines many decision trees: it votes for classification and averages for regression.[^s4]

Trailhead separates **predictive AI**, which finds something new in existing data (such as the likelihood of churn or fraud), from **generative AI**, which creates new content that resembles its training data.[^s2]

## Machine learning in Salesforce

Business uses cluster around predictions on CRM data: churn risk and handle time in service, win probability in sales, revenue forecasting in finance, and inventory planning in operations.[^s2]

- **Einstein Discovery** adds statistical modeling and supervised ML to CRM Analytics without code. It handles regression, binary classification, and multiclass classification with 3 to 10 text outcomes, and it requires a CRM Analytics Plus or Einstein Predictions license.[^s6]
- **AI Models in Data 360** (formerly Einstein Studio) lets teams build no-code predictive models on harmonized data or connect models hosted elsewhere, such as Amazon SageMaker.[^s2][^s5]
- **Custom models** can also be trained outside Salesforce on data exported from it; the Developers Blog walks through a product-recommendation model built with scikit-learn's random forest classifier.[^s4]

Building a model in Model Builder follows the supervised pattern. You pick a data model object as training data, filter it to records with a known outcome, choose the outcome field and whether to maximize or minimize it, pick predictor fields, and let automatic selection choose the algorithm before training.[^s5]

## Limits and gotchas

- **Too-good scores are a warning.** Model Builder flags performance as performant, too low or too high; too high can mean data leakage or overfitting.[^s5]
- **Read the right metric.** Binary models report an AUC score from 0 to 1, and regression models report R-squared.[^s5]
- **Quality in, quality out.** Training data should be high-quality historical records with a known outcome.[^s5]
- **Predictions must reach decisions.** Trailhead cites research that data scientists rank unused results among their top challenges, so plan where predictions will surface before you build.[^s2]

## When to use it

Use ML when a decision depends on many factors, you have enough labeled history, and the outcome can be checked later. When the rule is simple and known, a formula, flow or decision table is easier to test and explain.[^s1] When the job is to write text rather than score a record, generative AI is usually the better fit.[^s2]

## Connections

Machine learning is **part of** `kt:artificial-intelligence`.[^s3] It **enables** `kt:natural-language-processing`, whose modern methods are built on learned models. It is **consumed by** `kt:einstein-discovery` and `kt:ai-models`, Salesforce's main tools for building predictive models.[^s5][^s6] Related predictive features include `kt:einstein-prediction-builder`, `kt:einstein-lead-scoring` and `kt:einstein-case-classification`. `kt:generative-ai` is the sibling branch that creates content rather than predicting outcomes.[^s2]

## Sources

[^s1]: Trailhead, "Turn Data into Models (Artificial Intelligence Fundamentals)". https://trailhead.salesforce.com/content/learn/modules/artificial-intelligence-fundamentals/turn-data-into-models (accessed 2026-12-18)
[^s2]: Trailhead, "Explore Machine Learning Predictions (Machine Learning Predictions Quick Look)". https://trailhead.salesforce.com/content/learn/modules/machine-learning-predictions-quick-look/explore-machine-learning-predictions (accessed 2026-12-18)
[^s3]: NIST Computer Security Resource Center, "Machine Learning (ML) - Glossary". https://csrc.nist.gov/glossary/term/ml (accessed 2026-12-18)
[^s4]: Salesforce Developers Blog, "Machine Learning and Random Forest Classification". https://developer.salesforce.com/blogs/2023/12/machine-learning-and-random-forest-classification (accessed 2026-12-18)
[^s5]: Trailhead, "Build a Predictive Model in Model Builder (Predictive Outputs from Model Builder)". https://trailhead.salesforce.com/content/learn/modules/predictive-outputs-from-model-builder/build-a-predictive-model-in-model-builder (accessed 2026-12-18)
[^s6]: Trailhead, "Get to Know Einstein Discovery (Einstein Discovery Basics)". https://trailhead.salesforce.com/content/learn/modules/einstein-discovery-basics/get-to-know-einstein-discovery (accessed 2026-12-18)
