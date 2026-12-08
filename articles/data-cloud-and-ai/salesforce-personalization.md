---
id: kt:salesforce-personalization
type: Product
title: Salesforce Personalization
aliases: [Einstein Personalization, Personalization as a Service, Salesforce Personalization in Marketing Cloud Next]
domain: data-cloud-and-ai
summary: >-
  Salesforce's Data 360-native personalization application, which uses recommenders, personalization points and
  decisions to return AI-based recommendations and targeted content to web, mobile, email and batch channels in real time.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:marketing-cloud-next]
related: [kt:data-graphs, kt:calculated-insights, kt:data-cloud-segmentation, kt:einstein-next-best-action]
relations:
  - {predicate: dependsOn, object: kt:data-360-real-time-layer}
  - {predicate: configuredVia, object: kt:data-spaces}
  - {predicate: integratesWith, object: kt:salesforce-interactions-sdk}
  - {predicate: integratesWith, object: kt:marketing-cloud-engagement}
  - {predicate: consumedBy, object: kt:flow-builder}
sources:
  - id: s1
    title: "Overview (Salesforce Personalization Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/marketing/einstein-personalization/guide/overview.html
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Get to Know Salesforce Personalization"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-personalization-quick-look/get-to-know-einstein-personalization
    type: official-learning
    accessed: 2026-12-08
  - id: s3
    title: "Explore Recommenders: Build Real-Time Personalized Results"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-personalization-recommenders-with-agentforce-marketing/explore-salesforce-recommenders
    type: official-learning
    accessed: 2026-12-08
  - id: s4
    title: "Use Recommenders to Deliver Personalized Experiences"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-personalization-recommenders-with-agentforce-marketing/use-recommenders-to-deliver-personalized-experiences
    type: official-learning
    accessed: 2026-12-08
  - id: s5
    title: "Decisioning API (Salesforce Personalization)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/marketing/einstein-personalization/guide/decisioning-api-reference.html
    type: official-docs
    accessed: 2026-12-08
  - id: s6
    title: "Get Personalization Decision Invocable Action"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/marketing/einstein-personalization/guide/invocable-actions.html
    type: official-docs
    accessed: 2026-12-08
created: 2026-12-08
---

# Salesforce Personalization

Salesforce Personalization is a Customer 360 application built on Data 360 (still called Data Cloud on some developer pages) that delivers AI-based experiences such as product recommendations and customized content to users or site visitors.[^s1] It combines product recommendations with goal-based and rule-based content targeting, and Salesforce also offers it as "Personalization as a Service," a real-time decisioning capability that works across channels.[^s1] Trailhead now presents it as part of Marketing Cloud Next, combining predictive analytics, recommendation systems and audience targeting, while documentation URLs keep the older "einstein-personalization" slug from its Einstein Personalization name.[^s1][^s2]

## How it works

Personalization reads customer context from Data 360 rather than keeping its own profile store. Data is organized in data spaces, each holding data graphs built from data model objects, and Personalization adds its own DMOs for eligibility and content decisions.[^s1] Web events captured by the Salesforce Interactions SDK land in both a real-time layer and a standard layer; identity resolution runs, the real-time profile data graph updates, segments and insights are calculated, and at decision time Personalization calls the Data 360 profile API.[^s1]

The main building blocks in the Personalization app are:[^s3]

- **Recommenders** pick items, either rule-based (sorting, or a calculated insight such as top sellers) or objective-based (a deep learning model).[^s3]
- **Personalization content schemas**, formerly called response templates, define the shape of the content a point returns.[^s3]
- **Personalization points** are channel endpoints that combine a recommendation strategy, a content schema and optional targeting rules.[^s3][^s4]
- **Decisions** decide who is eligible for a given personalization response; a point needs either an experiment or one or more decisions.[^s2][^s4]
- **Experiments, batch personalizations, engagement signals and attributions** cover A/B testing, segment-level bulk decisions and reporting.[^s3]

Objective-based recommenders optimize toward goals such as Maximize Revenue, Maximize Clicks or Maximize Revenue with Promotions, or a custom objective; filters can use the decision context, static values or the profile data graph, and a fallback recommender can be set.[^s3] A Recommender Simulator lets builders test output before go-live.[^s3]

## Channels and APIs

Salesforce positions recommenders as logic built once and deployed to web, mobile, email and batch channels.[^s4] Web uses include homepage carousels and product-detail recommendations; mobile apps send a server request and render the JSON response; Marketing Cloud email uses a recommender as a data source and calls the decision service per recipient at send time; batch personalizations compute decisions for a Data 360 segment and activate them to Marketing Cloud Engagement.[^s3][^s4]

Developers call the Decisioning API, whose single operation is a POST to `/personalization/decisions` on the Data 360 tenant-specific endpoint.[^s5] Inside the Salesforce platform, the Get Personalization Decisions invocable action (API version 63.0 and later, in orgs with the Personalization license) returns recommendations for a personalization point and individual, and accepts Flow invocation types.[^s6]

## Limits and gotchas

- Objective-based recommenders need a real-time profile data graph with engagement history and at least three recorded engagement activities before they can train.[^s3]
- Rule-based recommenders, by contrast, need no model training, which suits sites without enough engagement history yet.[^s3]
- The invocable action requires the Personalization license and its own user permissions; it is not available below API version 63.0.[^s6]
- Viewing counts of personalization points and decision requests requires an admin to add the Pipeline Analytics dashboard.[^s2]

## When to use it (and when not)

Use Salesforce Personalization when real-time, profile-aware content or product recommendations must be consistent across web, app and email, and the customer data already lives in Data 360.[^s1][^s4] When only outbound, segment-level targeting is needed, batch personalizations already compute decisions per Data 360 segment rather than per request, and plain segmentation and activation may be enough without real-time decisioning.[^s3][^s4]

## Connections

Salesforce Personalization sits under `kt:data-cloud`, which it depends on for profiles, and under `kt:marketing-cloud-next`, where Trailhead now packages it.[^s1][^s2] It depends on `kt:data-360-real-time-layer` for in-session profile updates and is configured within `kt:data-spaces`, reading `kt:data-graphs` and `kt:calculated-insights` for item and profile data.[^s1][^s3] It integrates with `kt:salesforce-interactions-sdk` for web capture and with `kt:marketing-cloud-engagement` for batch activation, relates to `kt:data-cloud-segmentation` for segment-based decisions, and is consumed by `kt:flow-builder` flows through its invocable action.[^s1][^s3][^s6] It is also linked to `kt:einstein-next-best-action`, the graph's other Salesforce recommendation feature, as a related node rather than a typed dependency.

## Sources

[^s1]: Salesforce, "Overview (Salesforce Personalization Developer Guide)". https://developer.salesforce.com/docs/marketing/einstein-personalization/guide/overview.html (accessed 2026-12-08)
[^s2]: Salesforce Trailhead, "Get to Know Salesforce Personalization". https://trailhead.salesforce.com/content/learn/modules/einstein-personalization-quick-look/get-to-know-einstein-personalization (accessed 2026-12-08)
[^s3]: Salesforce Trailhead, "Explore Recommenders: Build Real-Time Personalized Results". https://trailhead.salesforce.com/content/learn/modules/salesforce-personalization-recommenders-with-agentforce-marketing/explore-salesforce-recommenders (accessed 2026-12-08)
[^s4]: Salesforce Trailhead, "Use Recommenders to Deliver Personalized Experiences". https://trailhead.salesforce.com/content/learn/modules/salesforce-personalization-recommenders-with-agentforce-marketing/use-recommenders-to-deliver-personalized-experiences (accessed 2026-12-08)
[^s5]: Salesforce, "Decisioning API (Salesforce Personalization)". https://developer.salesforce.com/docs/marketing/einstein-personalization/guide/decisioning-api-reference.html (accessed 2026-12-08)
[^s6]: Salesforce, "Get Personalization Decision Invocable Action". https://developer.salesforce.com/docs/marketing/einstein-personalization/guide/invocable-actions.html (accessed 2026-12-08)
