---
id: kt:einstein-discovery-rest-api
type: API
title: Einstein Discovery REST API
aliases: [Einstein Prediction Service, Einstein Prediction Service REST API, Smart Data Discovery REST API, smartdatadiscovery API]
domain: integration
summary: >-
  The REST API (also called Einstein Prediction Service) under /services/data/vXX.X/smartdatadiscovery/ that returns
  Einstein Discovery predictions, top factors and suggested improvements for records or raw rows, and manages
  prediction definitions, models, bulk scoring jobs, model refresh jobs and prediction history.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis, kt:rest-api]
related: [kt:einstein-discovery, kt:crm-analytics, kt:einstein-prediction-builder, kt:reports-and-dashboards-rest-api, kt:connect-api]
relations:
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: dependsOn, object: kt:connected-apps}
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: consumedBy, object: kt:apex}
sources:
  - id: s1
    title: "Get Predictions (Einstein Discovery REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/einstein-discovery/guide/bi-edd-prediction-service-predict.html
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Einstein Discovery REST API Examples (Einstein Discovery REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/einstein-discovery/guide/einstein-discovery-examples.html
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Get Predictions with REST Requests (Einstein Prediction Service)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-prediction-service/get-predictions-with-rest-requests
    type: official-learning
    accessed: 2026-12-08
  - id: s4
    title: "Get to Know Einstein Prediction Service (Einstein Prediction Service)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-prediction-service/get-to-know-einstein-prediction-service
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# Einstein Discovery REST API

The Einstein Discovery REST API, which Trailhead presents as Einstein Prediction Service, is the programmatic front door to models built with Einstein Discovery in CRM Analytics. Trailhead describes it as "a public REST API service that lets you programmatically interact with Einstein Discovery–powered models", and lists its jobs: get predictions, get suggested actions that improve a predicted outcome, manage the prediction definitions and models deployed in Salesforce, and manage bulk scoring and model refresh jobs.[^s4] The developer guide organizes its examples the same way: getting predictions, managing prediction definitions, models, prediction (bulk scoring) jobs and model refresh jobs, and querying prediction history.[^s2]

## How it works

Every model lives inside a container called a prediction definition. A definition can hold a single model or several models that each score a different segment of the data, such as one model per sales region.[^s4] Models are produced by building and deploying them in CRM Analytics Studio; the API is on the consuming side, turning a deployed model into predictions and improvements.[^s4]

Predictions come from a POST to `/smartdatadiscovery/predict`.[^s1] Trailhead's walkthrough calls it at `<instance URL>/services/data/v55.0/smartdatadiscovery/predict`, so it sits on the standard versioned REST path.[^s3] The request names a prediction definition and supplies input in one of three shapes:[^s1]

- **Records**: Salesforce record IDs of the definition's subscribed object, which the service reads and scores.[^s1]
- **RawData**: a `columnNames` array plus rows of values, for scoring data that is not stored in Salesforce.[^s1]
- **RecordOverrides**: record IDs with optional override rows, for "what if" scoring that changes some field values.[^s1]

An optional `settings` block controls the explanation that comes back: `maxMiddleValues` returns 1 to 3 top predictors, `maxPrescriptions` returns 1 to 3 improvements, and `prescriptionImpactPercentage` filters out improvements below a minimum percentage gain.[^s1] In the response, each prediction carries the model ID, a `total` that is the predicted value, the `middleValues` top factors, any `prescriptions` and a status, and predictions are returned in the order the inputs were sent.[^s1] Since API version 50.0, the endpoint returns a single prediction value by default.[^s1]

## Limits and gotchas

- A Records request accepts up to 200 record IDs, and a RecordOverrides request up to 200 entries counting records and override rows together.[^s1] For larger volumes, use the bulk scoring (prediction jobs) resources instead of looping over the predict call.[^s2]
- A request can carry either a JSON or XML body or URL-encoded request parameters, but not both at once.[^s2]
- Callers authenticate with OAuth through a connected app; Trailhead's example grants the `wave_api` (Analytics REST API) and `api` scopes, and the calling user needs the View Einstein Discovery Recommendations permission.[^s3]
- It is a paid capability: Trailhead lists a CRM Analytics Plus or Einstein Predictions license as a prerequisite.[^s3]
- Programmatic prediction requests are counted in Setup under the daily prediction API call usage, alongside other programmatic prediction requests.[^s3]

## When to use it (and when not)

Use the API when an external system, middleware or custom code needs a prediction and its explanation at the moment of a transaction, or when model lifecycle work (bulk scoring, refresh) should be automated.[^s4] Inside Salesforce, the declarative routes usually cover the need without code: automatic prediction fields, the `PREDICT` function in formulas, the Discovery Predict transformation in Data Prep recipes, the Einstein Discovery action in Flow, Einstein Discovery in Tableau, and Apex.[^s4]

## Connections

The API is a member of `kt:salesforce-apis` and an instance of `kt:rest-api`, serving the models of `kt:einstein-discovery`, which belongs to `kt:crm-analytics`.[^s4] It depends on `kt:oauth-2-0` through `kt:connected-apps` and shares the org's `kt:api-request-limits`.[^s3] Like `kt:reports-and-dashboards-rest-api`, it is an analytics-specific API on the versioned `/services/data` path, a sibling of the `kt:connect-api` resources.[^s3] `kt:apex` is the other programmatic route to the same predictions.[^s4] `kt:einstein-prediction-builder` is linked as a neighboring Einstein prediction feature.

## Sources

[^s1]: Salesforce Developers, "Get Predictions", Einstein Discovery REST API Developer Guide. https://developer.salesforce.com/docs/platform/einstein-discovery/guide/bi-edd-prediction-service-predict.html (accessed 2026-12-08)
[^s2]: Salesforce Developers, "Einstein Discovery REST API Examples", Einstein Discovery REST API Developer Guide. https://developer.salesforce.com/docs/platform/einstein-discovery/guide/einstein-discovery-examples.html (accessed 2026-12-08)
[^s3]: Trailhead, "Get Predictions with REST Requests", Einstein Prediction Service module. https://trailhead.salesforce.com/content/learn/modules/einstein-prediction-service/get-predictions-with-rest-requests (accessed 2026-12-08)
[^s4]: Trailhead, "Get to Know Einstein Prediction Service", Einstein Prediction Service module. https://trailhead.salesforce.com/content/learn/modules/einstein-prediction-service/get-to-know-einstein-prediction-service (accessed 2026-12-08)
