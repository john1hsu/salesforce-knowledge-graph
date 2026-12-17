---
id: kt:einstein-case-classification
type: Feature
title: Einstein Case Classification
aliases: [Einstein Classification Apps, Einstein Classification, Einstein Case Wrap-Up, Einstein Case Routing]
domain: data-cloud-and-ai
summary: >-
  A predictive Service Cloud Einstein feature that learns from an org's closed cases to recommend, preselect or
  automatically save picklist, checkbox and lookup values on new cases, and can then rerun assignment rules.
release: "Winter '27"
status: current
broader: [kt:service-cloud]
related: [kt:assignment-rules, kt:omni-channel, kt:machine-learning, kt:record-triggered-flow, kt:field-dependencies]
relations:
  - {predicate: dependsOn, object: kt:case-object}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
  - {predicate: alternativeTo, object: kt:einstein-prediction-builder}
sources:
  - id: s1
    title: "Learn About Einstein Classification Apps"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service_case_class/learn-about-einstein-case-classification
    type: official-learning
    accessed: 2026-12-17
  - id: s2
    title: "Prepare Your Data for Classification Apps"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service_case_class/prepare-your-data-for-case-classification
    type: official-learning
    accessed: 2026-12-17
  - id: s3
    title: "Turn on Einstein Classification Apps"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service_case_class/turn-on-einstein-case-classification
    type: official-learning
    accessed: 2026-12-17
  - id: s4
    title: "Considerations for Choosing Fields to Predict"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.cc_service_field_considerations.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "Automate Classification"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=cc_automate_classification.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Add Case Classification to a Flow"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.cc_service_add_to_flow.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
created: 2026-12-17
---

# Einstein Case Classification

Einstein Case Classification predicts field values on new cases, such as Case Reason, Priority or Escalated, so service reps spend less time on data entry and triage.[^s1] It uses machine learning on the org's own closed cases rather than hand-written rules.[^s2] It is one of two Einstein Classification Apps. Its sibling, **Einstein Case Wrap-Up**, learns from chat transcripts and makes its predictions on demand or when a chat ends, while Case Classification predicts once, right after a case is created.[^s1][^s2][^s3]

## How it works

An admin turns on Einstein and Einstein Classification in Setup, then creates a model. The model defines which new cases get predictions (optionally a narrower segment), which closed cases serve as examples, and which fields to predict.[^s3] Building can take a few hours or longer. After that the admin sets the prediction options, gives reps the Einstein Case Classification User permission set, and activates the model.[^s3]

Each predicted field can use one of three automation levels:

- **Recommend only.** Einstein shows its top three values for the field, and the rep chooses one.[^s3][^s5]
- **Select Best Value.** Einstein preselects its best value when confidence passes a minimum threshold, and the rep confirms and saves it.[^s3]
- **Automate Value.** Einstein saves the value with no review. Its threshold must be higher than the Select Best Value threshold, and Case Wrap-Up doesn't offer this level.[^s3]

If a prediction misses one threshold, Einstein falls back to the next, less automated level.[^s1] Reps see the results through the Einstein Field Recommendations component, which the admin adds to the case page in Lightning App Builder.[^s3]

## Routing and flow

When values are saved automatically, Einstein Case Routing can apply the org's existing case assignment logic to the updated case.[^s5] For finer control, a record-triggered flow can call the `ApplyCaseClassificationRecommendations` action. It takes a case ID and returns a case record with recommendations applied, but **not saved**, so the flow still needs an update step.[^s6] The action needs an active model with Automate Value enabled for each field it should predict. Place it before any Route Work action, and add a fault path so the case survives if the action fails.[^s6]

## Limits and gotchas

- **Training volume:** a model needs at least 400 closed cases created in the past six months, and 1,000 or more is ideal. Each predicted field also needs 400 closed cases with a value.[^s2]
- **Segments:** only cases that match the model's segment and example filters count toward that minimum, so narrow models can fail to build.[^s2][^s3]
- **Input fields:** a Case Classification model accepts up to 30, including at least one text field. Case Wrap-Up uses only Subject and Description.[^s4]
- **Field types:** picklist, checkbox and lookup fields can be predicted. Multi-select picklists can't, and neither can Status, Origin or the case owner.[^s4]
- **Large value lists:** for a picklist or lookup with more than 1,000 values, only the first 1,000 are considered.[^s4]
- **Encryption:** encrypted fields can't be used to build a model, so the case subject and description must stay unencrypted.[^s2]
- **Dependent picklists:** include the controlling field in the model. A prediction that conflicts with the controlling value is hidden from the rep.[^s4]
- **Page layout:** predicted fields must be on the console case page layout, or reps can't see the predictions.[^s4]
- **Licensing:** the Try Einstein version allows one model per app and can't save or route automatically. The Service Cloud Einstein add-on allows five models per app and unlocks both.[^s3][^s5]

When a case matches several models, only the highest-priority model makes recommendations, so check the order as models are added.[^s3]

## When to use it (and when not)

It suits teams with steady case volume and consistently completed fields. Predictions copy past behavior, so clean the history first: Trailhead advises merging near-duplicate values, splitting overloaded catch-all values, and checking the data for bias.[^s2] Avoid predicting fields that change during a case's life.[^s2] Start with recommendations only, then use the model's performance dashboard, which shows how often the top value and the top three matched the final value, to decide which fields deserve automation.[^s3]

Where a clear condition already determines the answer, plain assignment rules or a flow are simpler, and they need no training data. For predictions on other objects, look at Einstein Prediction Builder instead; this feature works only on cases.[^s1]

## Connections

Einstein Case Classification is **part of** `kt:service-cloud` and **depends on** the history held in the `kt:case-object`.[^s2] Its output feeds `kt:assignment-rules`,[^s5] and through a `kt:record-triggered-flow` it can enrich a case before `kt:omni-channel` routes the work.[^s6] Its rep-facing component is **configured via** `kt:lightning-app-builder`.[^s3] `kt:field-dependencies` affect which predictions appear,[^s4] and the technique underneath is `kt:machine-learning`.[^s2] It is an **alternative to** `kt:einstein-prediction-builder`, with a packaged, case-only model in place of a custom one.[^s1]

## Sources
[^s1]: Trailhead, "Learn About Einstein Classification Apps". https://trailhead.salesforce.com/content/learn/modules/service_case_class/learn-about-einstein-case-classification (accessed 2026-12-17)
[^s2]: Trailhead, "Prepare Your Data for Classification Apps". https://trailhead.salesforce.com/content/learn/modules/service_case_class/prepare-your-data-for-case-classification (accessed 2026-12-17)
[^s3]: Trailhead, "Turn on Einstein Classification Apps". https://trailhead.salesforce.com/content/learn/modules/service_case_class/turn-on-einstein-case-classification (accessed 2026-12-17)
[^s4]: Salesforce Help, "Considerations for Choosing Fields to Predict". https://help.salesforce.com/s/articleView?id=sf.cc_service_field_considerations.htm&language=en_US&type=5 (accessed 2026-12-17)
[^s5]: Salesforce Help, "Automate Classification". https://help.salesforce.com/s/articleView?id=cc_automate_classification.htm&language=en_US&type=5 (accessed 2026-12-17)
[^s6]: Salesforce Help, "Add Case Classification to a Flow". https://help.salesforce.com/s/articleView?id=sf.cc_service_add_to_flow.htm&language=en_US&type=5 (accessed 2026-12-17)
