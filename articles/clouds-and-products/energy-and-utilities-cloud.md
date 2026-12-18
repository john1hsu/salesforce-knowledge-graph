---
id: kt:energy-and-utilities-cloud
type: Product
title: Energy and Utilities Cloud
aliases: [Energy & Utilities Cloud, E&U Cloud, Salesforce Energy and Utilities Cloud, Clean Energy Program Management]
domain: clouds-and-products
summary: >-
  Salesforce's industry cloud for electric, gas and water utilities and energy retailers, which adds a utility data
  model (premises, service points, billing accounts, service agreements, outages and programs), a contact-center
  console, self-service and contractor portals, and clean energy program management to the Salesforce platform.
release: "Winter '27"
status: current
broader: [kt:salesforce-industries]
related: [kt:service-cloud, kt:field-service, kt:net-zero-cloud, kt:experience-cloud, kt:marketing-cloud-account-engagement]
relations:
  - {predicate: dependsOn, object: kt:omnistudio}
  - {predicate: integratesWith, object: kt:mulesoft-anypoint-platform}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: hasPart, object: kt:identity-verification}
sources:
  - id: s1
    title: "Energy and Utilities Cloud Standard Objects (Energy and Utilities Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.eu_developer_guide.meta/eu_developer_guide/eu_objects_overview.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "ServicePoint (Energy and Utilities Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.eu_developer_guide.meta/eu_developer_guide/sforce_api_objects_servicepoint.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Tackle Industry Challenges with Salesforce (Energy & Utilities Cloud Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/energy-utilities-cloud-basics/tackle-industry-challenges-with-salesforce
    type: official-learning
    accessed: 2026-12-18
  - id: s4
    title: "Manage Programs and Operations Efficiently (Energy & Utilities Cloud Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/energy-utilities-cloud-basics/manage-programs-and-operations-efficiently
    type: official-learning
    accessed: 2026-12-18
  - id: s5
    title: "Discover How Data Integration Enhances Energy & Utilities Cloud Operations"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/legacy-data-systems-integration-for-utility-admins/discover-how-data-integration-enhances-energy-utilities-cloud-operations
    type: official-learning
    accessed: 2026-12-18
  - id: s6
    title: "Salesforce Announces Clean Energy Program Management to Help Utilities Build a Sustainable Future"
    publisher: Salesforce
    url: https://www.salesforce.com/uk/news/stories/salesforce-announces-clean-energy-program-management-to-help-utilities-build-a-sustainable-future/
    type: news
    accessed: 2026-12-18
created: 2026-12-18
---

# Energy and Utilities Cloud

**Energy and Utilities Cloud** (E&U Cloud) is Salesforce's industry cloud for utilities and energy companies. Trailhead presents it as a purpose-built solution that tackles four industry challenges: running operations on a shared data model with integrated tools and Agentforce, serving customers, staying compliant, and modernizing legacy systems.[^s3] It serves electric, gas and water utilities, and in February 2024 Salesforce added **Clean Energy Program Management** to it for efficiency, conservation, electrification and EV-charging programs.[^s6]

## How it works

The product extends standard objects such as Account, Contact, Contract and Product with a utility data model.[^s1] Its object list includes billing accounts and their contacts, energy service agreements and agreement items, locations, programs and program enrollments, service outages and outage incidents, and service points.[^s1] A **ServicePoint** is the entry point for a service to a premises that is separately metered or measured, with a service type of Electricity, Gas or Water and a lookup to the Location that represents the premises.[^s2] Service points carry operational detail such as status (Active, Disconnected or Abolished), activation, disconnect and reconnect dates and reasons, installation type, load profile, voltage level and average monthly usage.[^s2]

Program objects support clean energy work. Usage Impact Factors and Usage Impact Groups, with versioned groups and junctions to programs and products, let a utility set up impact calculations across jurisdictions and programs.[^s1] An ApplicationFormTemplate object captures metadata for tracking and processing applications.[^s1]

On top of the model, Trailhead groups the main features by challenge:[^s3]

- **Customer service**: a Smart Contact Center Console, a self-service portal for viewing bills and resolving disputes, an Action Launcher and Interest Tags.[^s3]
- **Compliance**: Energy & Utilities Cloud Intelligence, audit trails and identity verification inside Salesforce.[^s3]
- **Digital transformation**: OmniStudio for low-code guided processes, plus MuleSoft Direct and an API suite for connecting outside systems.[^s3]

For programs, a **Program Management Console** tracks clean energy programs, participation, progress and issues in one dashboard; a **Contractor Portal** handles partner onboarding, compliance and performance; and a Short Cycle Work app built on Field Service for Energy and Utilities tracks appointments and technician jobs.[^s4] The launch announcement added that the console covers residential, commercial and industrial programs, that customers can search for rebates and apply through the self-service portal, and that contractors can bulk-upload work and automate rebates and invoices.[^s6]

## Limits and gotchas

- E&U Cloud is not a billing engine. Trailhead positions it as a layer that connects existing billing, metering, customer information (CIS), outage and asset systems rather than replacing them, so integration design is a core part of every project.[^s5]
- Many objects need a recent API version: ServicePoint is available in API 62.0 and later, Usage Impact objects in 58.0 and later, and ApplicationFormTemplate in 59.0 and later.[^s2][^s1]
- Some features are separate add-ons. Trailhead describes Marketing Cloud Account Engagement as an add-on for segmenting program customers by usage and preference.[^s4]

## When to use it (and when not)

Use Energy and Utilities Cloud when the premises and service point, not just the customer account, drive service: move-in and move-out, outage communication, high-volume contact-center work, or rebate and efficiency programs run with contractors.[^s2][^s4] Keep the CIS as the system of record for billing and meter data, and use E&U Cloud for engagement and process on top of it.[^s5] A company that mainly needs to track its own carbon footprint fits Net Zero Cloud better, and a general service operation with no metered premises fits Service Cloud alone.

## Connections

Energy and Utilities Cloud is one of the **Salesforce Industries** clouds and builds on **Service Cloud** contact-center patterns.[^s3] It depends on **OmniStudio** for guided processes and integrates with outside systems through MuleSoft (**MuleSoft Anypoint Platform**) and APIs.[^s3] Its AI features run on **Agentforce**, and it uses **Identity Verification** for compliance checks.[^s3] Program work draws on **Field Service** for short-cycle jobs, **Experience Cloud** (Community Cloud) for customer and contractor portals, and **Marketing Cloud Account Engagement** for program outreach.[^s4] Clean energy programs make it a neighbour of **Net Zero Cloud**, which focuses on sustainability reporting rather than customer programs.[^s6]

## Sources
[^s1]: Salesforce, "Energy and Utilities Cloud Standard Objects". https://developer.salesforce.com/docs/atlas.en-us.eu_developer_guide.meta/eu_developer_guide/eu_objects_overview.htm (accessed 2026-12-18)
[^s2]: Salesforce, "ServicePoint". https://developer.salesforce.com/docs/atlas.en-us.eu_developer_guide.meta/eu_developer_guide/sforce_api_objects_servicepoint.htm (accessed 2026-12-18)
[^s3]: Trailhead, "Tackle Industry Challenges with Salesforce". https://trailhead.salesforce.com/content/learn/modules/energy-utilities-cloud-basics/tackle-industry-challenges-with-salesforce (accessed 2026-12-18)
[^s4]: Trailhead, "Manage Programs and Operations Efficiently". https://trailhead.salesforce.com/content/learn/modules/energy-utilities-cloud-basics/manage-programs-and-operations-efficiently (accessed 2026-12-18)
[^s5]: Trailhead, "Discover How Data Integration Enhances Energy & Utilities Cloud Operations". https://trailhead.salesforce.com/content/learn/modules/legacy-data-systems-integration-for-utility-admins/discover-how-data-integration-enhances-energy-utilities-cloud-operations (accessed 2026-12-18)
[^s6]: Salesforce, "Salesforce Announces Clean Energy Program Management to Help Utilities Build a Sustainable Future". https://www.salesforce.com/uk/news/stories/salesforce-announces-clean-energy-program-management-to-help-utilities-build-a-sustainable-future/ (accessed 2026-12-18)
