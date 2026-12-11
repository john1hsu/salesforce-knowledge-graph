---
id: kt:einstein-opportunity-scoring
type: Feature
title: Einstein Opportunity Scoring
aliases: [Opportunity Scoring, Opportunity Score field, EOS]
domain: data-cloud-and-ai
summary: >-
  A predictive Sales Cloud Einstein feature that scores each open opportunity from 1 to 99 on how likely it is to
  close, using a model trained on the org's past closed deals (or a global model when data is thin), and lists the
  factors that push each score up or down.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:pipeline-inspection, kt:revenue-intelligence, kt:collaborative-forecasts, kt:einstein-lead-scoring]
relations:
  - {predicate: consumedBy, object: kt:pipeline-inspection}
  - {predicate: dependsOn, object: kt:field-level-security}
  - {predicate: dependsOn, object: kt:einstein-activity-capture}
  - {predicate: alternativeTo, object: kt:einstein-prediction-builder}
  - {predicate: configuredVia, object: kt:permission-sets}
sources:
  - id: s1
    title: "Set Up Sales Cloud Einstein (Sales Cloud Einstein Implementation Guide)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/sales_einstein_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Understand Deal Health with Insights and Scores"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sell-smarter-with-pipeline-inspection/understand-deal-health-with-insights-and-scores
    type: official-learning
    accessed: 2026-12-11
  - id: s3
    title: "Close More Deals"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/ai_sales/units/ai_sales_deals
    type: official-learning
    accessed: 2026-12-11
  - id: s4
    title: "Start Using Sales Cloud Einstein"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sales-cloud-einstein-rollout-strategies/start-using-sales-cloud-einstein
    type: official-learning
    accessed: 2026-12-11
  - id: s5
    title: "AI for Admins: What You Can Do with Einstein Opportunity Scoring"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2021/what-you-can-do-with-einstein-opportunity-scoring
    type: official-blog
    accessed: 2026-12-11
created: 2026-12-11
---

# Einstein Opportunity Scoring

Einstein Opportunity Scoring is the Sales Cloud Einstein feature that predicts how likely each opportunity is to be won. Einstein builds a predictive model from a sales team's past opportunities and related data, and writes the result to an Opportunity Score field on each record.[^s3] Scores run from 1 to 99, and each score comes with the factors that contributed most to it.[^s1] The admin blog frames the score as an objective prediction based on patterns in previously closed deals.[^s5]

## How it works

The model looks at standard opportunity fields, opportunity record history, tasks and activities, and automatically synced email and calendar data. Einstein reanalyzes the data and refreshes the model weekly, while new insights are generated several times a day.[^s2] Factors explain the score in both directions: for example, a deal moving through stages faster than comparable deals can score relatively high.[^s3][^s2]

Win rate is central. Einstein computes it as closed-won opportunities over the past two years divided by all closed opportunities in that period, using the standard Stage field. Renamed stage values must still map to the right stage type (Open, Closed/Won or Closed/Lost).[^s1] When an org lacks enough history, Einstein falls back to a global model trained on anonymized data from many customers. Once enough org data exists, it builds an org-specific model and uses whichever performs better.[^s1]

Admins can score all opportunities or only a subset defined by conditions, and can include or exclude custom fields. The implementation guide suggests a subset when some opportunities are created externally and close almost at once, because they do not follow the normal lifecycle.[^s1] The admin blog gives the same advice to consider a subset when building the model.[^s5]

## Where scores appear

In Lightning Experience the score sits on the opportunity compact layout; reps hover over it to see the top factors. The field can also be added to list views, where Lightning shows factors on hover but Classic does not.[^s3] Einstein fields are added automatically to applicable default page layouts and list views.[^s4] The guide also lists the forecast page's opportunity list and reports; model factors are reportable only through custom report types.[^s1] In Pipeline Inspection, numeric scores are replaced by tiers: High (67–99), Medium (34–66) and Low (1–33), with arrows showing tier changes.[^s2]

## Requirements, limits and gotchas

The requirements below come from Salesforce's Spring '23 implementation guide, the most recent full requirements document opened this run; confirm them in current Help before relying on them.[^s1]

- Data: at least 200 closed-won and 200 closed-lost opportunities in the last 24 months, each open for at least 2 days.[^s1]
- History: opportunity history should average one update per closed opportunity.[^s1]
- Licensing: included with Sales Cloud Einstein in Performance and Unlimited, extra cost in Enterprise, and free for eligible customers.[^s1]
- First scores can take up to 48 hours after enabling; if analysis stalls, turn the feature off and on.[^s1]
- Reps see only factors tied to fields they can access, and factors show field names but never values.[^s1]
- An unusually high win rate, such as above 90%, skews scores upward, and wrong closed stages distort them.[^s1]
- Sandboxes need Performance, Unlimited or Sales Cloud Einstein licenses and roughly 6 months of data.[^s1]
- Sales Cloud Einstein is not supported with platform encryption or in Government Cloud.[^s1]

The Sales Cloud Einstein permission set grants access to all Sales Cloud Einstein features; admins can clone it to narrow scope.[^s4]

## When to use it (and when not)

Use the score to triage pipeline: the admin blog flags late-stage deals scoring under 30 as needing attention, and early-stage deals above 80 as possible quick wins. Low scores early in a cycle are normal, and reps carrying only a few deals benefit less.[^s5] The score is only as good as the opportunity data behind it.[^s5] When a team needs to predict a different outcome or object, a custom model in Einstein Prediction Builder is the alternative.[^s1][^s5]

## Connections

Einstein Opportunity Scoring is **part of** `kt:sales-cloud` and is **consumed by** `kt:pipeline-inspection`, which turns scores into tiers and side-panel deal insights.[^s2] It is related to `kt:revenue-intelligence`, which bundles Pipeline Inspection,[^s2] and to `kt:collaborative-forecasts`, whose opportunity list can show the score.[^s1] It **depends on** `kt:einstein-activity-capture` for synced email and calendar signals[^s2] and on `kt:field-level-security`, which filters the factors each rep sees.[^s1] Access is **configured via** `kt:permission-sets`.[^s4] It is an **alternative to** `kt:einstein-prediction-builder` for custom predictions,[^s5] and a sibling of `kt:einstein-lead-scoring`, which applies the same approach to leads.[^s4]

## Sources
[^s1]: Salesforce, "Set Up Sales Cloud Einstein" (Spring '23). https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/sales_einstein_implementation_guide.pdf (accessed 2026-12-11)
[^s2]: Trailhead, "Understand Deal Health with Insights and Scores". https://trailhead.salesforce.com/content/learn/modules/sell-smarter-with-pipeline-inspection/understand-deal-health-with-insights-and-scores (accessed 2026-12-11)
[^s3]: Trailhead, "Close More Deals". https://trailhead.salesforce.com/modules/ai_sales/units/ai_sales_deals (accessed 2026-12-11)
[^s4]: Trailhead, "Start Using Sales Cloud Einstein". https://trailhead.salesforce.com/content/learn/modules/sales-cloud-einstein-rollout-strategies/start-using-sales-cloud-einstein (accessed 2026-12-11)
[^s5]: Salesforce Admins, "AI for Admins: What You Can Do with Einstein Opportunity Scoring". https://admin.salesforce.com/blog/2021/what-you-can-do-with-einstein-opportunity-scoring (accessed 2026-12-11)
