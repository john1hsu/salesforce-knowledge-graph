---
id: kt:einstein-prediction-builder
type: Feature
title: Einstein Prediction Builder
aliases: [EPB, Prediction Builder, Try Einstein Prediction Builder]
domain: data-cloud-and-ai
summary: >-
  A point-and-click Setup tool that trains a machine-learning model on the records of one standard or custom
  Salesforce object to answer a yes/no or numeric question, then writes each record's score to an AI prediction
  field that list views, reports, automation and Next Best Action can use.
release: "Winter '27"
status: current
broader: [kt:salesforce-platform]
related: [kt:flow-builder, kt:process-builder, kt:validation-rules]
relations:
  - {predicate: dependsOn, object: kt:custom-fields}
  - {predicate: dependsOn, object: kt:field-level-security}
  - {predicate: consumedBy, object: kt:einstein-next-best-action}
  - {predicate: alternativeTo, object: kt:einstein-discovery}
  - {predicate: alternativeTo, object: kt:ai-models}
sources:
  - id: s1
    title: "Set Up Einstein Prediction Builder"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.custom_ai_prediction_builder_setup.htm&type=5
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Upgrade to the Paid Version of Einstein Prediction Builder"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sales.custom_ai_prediction_builder_upgrade.htm&type=5
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "Considerations for AI Prediction Fields"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.custom_field_set_prediction_ai.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Einstein Prediction Builder: How to Turn Your Idea Into a Prediction"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2020/einstein-prediction-builder-how-to-turn-your-idea-into-a-prediction
    type: official-blog
    accessed: 2026-12-02
  - id: s5
    title: "Einstein Prediction Builder: Understanding Your Scorecard Metrics and Prediction Quality"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2020/einstein-prediction-builder-understanding-your-scorecard-metrics-and-prediction-quality
    type: official-blog
    accessed: 2026-12-02
  - id: s6
    title: "AI for Admins: How to Choose the Right Einstein Builder for Your Business Needs"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2022/how-to-choose-the-right-einstein-builder-for-your-business-needs
    type: official-blog
    accessed: 2026-12-02
created: 2026-12-02
---

# Einstein Prediction Builder

Einstein Prediction Builder (EPB) is the admin-facing, no-code way to add predictive AI to core Salesforce data. You pick one standard or custom object, describe the records Einstein should learn from and the records it should score, and the builder trains a model and surfaces a prediction on each record; a built-in Data Checker tells you whether the object holds enough records to build a model.[^s6] It is set up from Setup by searching for Einstein Prediction Builder, clicking Get Started and accepting the terms, and it is available in Enterprise, Performance, Unlimited and Developer Editions.[^s1]

## What it predicts

A prediction answers one of two shapes of question: a yes/no question, such as whether an invoice will be paid late, or a numeric one, such as a deal amount or days to close.[^s4][^s6] The question is framed with three record sets on the chosen object. A **segment** narrows the object to the records that matter, the **example set** contains historical records whose outcome is known (positive and negative examples), and the **prediction set** holds the records still waiting for an outcome, which are the ones Einstein scores.[^s4] The guided wizard then asks for the label field (or explicit Yes/No conditions), which fields to include or exclude, and the name of the field that will store the score.[^s4]

## Where scores live

Scores are written to an **AI prediction field**, a custom field the builder creates or that an admin creates beforehand as a Number field with the AI Prediction option selected.[^s3] Each AI prediction field serves exactly one prediction, its value changes only when Einstein scores again, and the field cannot be converted to another type or deleted while a prediction still references it.[^s3] Because the score is a normal field, it can drive list views sorted by score, reports, the Einstein Predictions Lightning component, process automation and Einstein Next Best Action strategies.[^s4]

## Model quality and the scorecard

After training, the scorecard estimates accuracy on a held-out sample. Prediction Quality runs from 50 to 100 for yes/no predictions, where 50 is no better than chance, and from 0 to 100 for numeric ones.[^s5] Salesforce's guidance is to treat a quality above 95 as possibly too good to be true, usually a sign of hindsight bias from fields that are only filled in after the outcome is known.[^s4][^s5] The Predictors and Details tabs rank fields by correlation and by impact, and Salesforce suggests sorting by impact and sanity-checking the top 10–20 predictors before enabling the prediction.[^s4][^s5] Under the hood, yes/no models use random forests or logistic regression and numeric ones use linear regression or random forests, chosen by comparing variants.[^s5]

Once enabled, Salesforce described re-scoring new and updated records in the prediction set hourly and retraining the model monthly; real accuracy can only be judged after deployment by comparing predictions to actual outcomes over a couple of months.[^s4]

## Licensing

The free Try Einstein version allows up to 10 predictions with one enabled at a time. The Einstein Predictions license raises this to 20 built and 10 enabled, and CRM Analytics Plus to 45 built and 35 enabled; upgrading requires the Einstein Predictions, CRM Analytics Plus or Platform Plus license.[^s2]

## Limits and gotchas

- Changes to an AI prediction field's value do not fire Process Builder, Apex triggers or workflow rules, so react to scores on a schedule or on other record changes.[^s3]
- Roll-up summary fields cannot summarize AI prediction fields, and prediction fields are not uploaded in packages.[^s3]
- Avoid using a prediction field in a validation rule: a score that violates the rule can block the record save.[^s3]
- If you create the prediction field yourself, grant field-level security so Einstein can write scores to it; the setup flow runs only in Lightning Experience.[^s3]
- Watch for leaky fields that make quality look excellent in training but fail in production.[^s5]

## When to use it vs. alternatives

Use EPB when the question concerns a single Salesforce object and an admin needs a score on the record with minimal setup.[^s6] Einstein Discovery, part of CRM Analytics, handles multi-object and external data and adds narrated insights and recommended improvements.[^s6]

## Connections

EPB sits on the **Salesforce Platform** and **depends on custom fields** (the AI prediction field) and **field-level security** for storing scores. Its scores are **consumed by Einstein Next Best Action** and are commonly acted on in **Flow Builder** or legacy **Process Builder**, with care around **validation rules**. It is an **alternative to Einstein Discovery** and to **Data 360 AI Models** for predictive use cases.[^s3][^s4][^s6]

## Sources

[^s1]: Salesforce Help, "Set Up Einstein Prediction Builder". https://help.salesforce.com/s/articleView?language=en_US&id=sales.custom_ai_prediction_builder_setup.htm&type=5 (accessed 2026-12-02)
[^s2]: Salesforce Help, "Upgrade to the Paid Version of Einstein Prediction Builder". https://help.salesforce.com/s/articleView?language=en_US&id=sales.custom_ai_prediction_builder_upgrade.htm&type=5 (accessed 2026-12-02)
[^s3]: Salesforce Help, "Considerations for AI Prediction Fields". https://help.salesforce.com/s/articleView?id=sf.custom_field_set_prediction_ai.htm&language=en_US&type=5 (accessed 2026-12-02)
[^s4]: Salesforce Admins, "Einstein Prediction Builder: How to Turn Your Idea Into a Prediction". https://admin.salesforce.com/blog/2020/einstein-prediction-builder-how-to-turn-your-idea-into-a-prediction (accessed 2026-12-02)
[^s5]: Salesforce Admins, "Einstein Prediction Builder: Understanding Your Scorecard Metrics and Prediction Quality". https://admin.salesforce.com/blog/2020/einstein-prediction-builder-understanding-your-scorecard-metrics-and-prediction-quality (accessed 2026-12-02)
[^s6]: Salesforce Admins, "AI for Admins: How to Choose the Right Einstein Builder for Your Business Needs". https://admin.salesforce.com/blog/2022/how-to-choose-the-right-einstein-builder-for-your-business-needs (accessed 2026-12-02)
