---
id: kt:life-sciences-cloud
type: Product
title: Life Sciences Cloud
aliases: [Salesforce Life Sciences Cloud, Agentforce Life Sciences, LSC, Life Sciences Cloud for Customer Engagement, Agentforce 360 for Life Sciences]
domain: clouds-and-products
summary: >-
  Salesforce's industry cloud for pharmaceutical, biotech and medical device companies, covering clinical trial
  recruitment, field engagement with healthcare professionals, patient services programs and MedTech sales on
  industry data models built into the platform.
release: "Winter '27"
status: current
broader: [kt:salesforce-industries]
related: [kt:health-cloud, kt:life-sciences-cloud-consultant-certification, kt:experience-cloud]
relations:
  - {predicate: integratesWith, object: kt:data-cloud}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: implements, object: kt:fhir}
  - {predicate: dependsOn, object: kt:enterprise-territory-management}
  - {predicate: hasPart, object: kt:pharmacy-benefits-verification}
sources:
  - id: s1
    title: "Meet Life Sciences Cloud (Life Sciences Cloud: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/life-sciences-cloud-quick-look/meet-life-sciences-cloud
    type: official-learning
    accessed: 2026-12-15
  - id: s2
    title: "Life Sciences Cloud Data Models (Life Sciences Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.life_sciences_dev_guide.meta/life_sciences_dev_guide/lsc_data_models_overview.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Participant Management (Life Sciences Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/industries/life-sciences-dev-guide/guide/lsc-participant-management-data-model.html
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Patient Engagement (Life Sciences Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/industries/life-sciences-dev-guide/guide/life-sciences-patient-engagement-data-model.html
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Visit Management (Life Sciences Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.life_sciences_dev_guide.meta/life_sciences_dev_guide/life_sciences_provider_visit_management.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Life Sciences Cloud for Customer Engagement"
    publisher: Salesforce
    url: https://www.salesforce.com/au/life-sciences/cloud/customer-engagement/
    type: news
    accessed: 2026-12-15
  - id: s7
    title: "Life Sciences Cloud: June 2026 Newsletter"
    publisher: Salesforce
    url: https://salesforce.com/blog/agentforce-life-sciences-june-2026-newsletter
    type: official-blog
    accessed: 2026-12-15
  - id: s8
    title: "The Life Sciences Cloud Consultant Certification"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/agentforce-life-sciences-consultant-certification/
    type: official-blog
    accessed: 2026-12-15
  - id: s9
    title: "Life Sciences Cloud — Product Overview and FAQ"
    publisher: Salesforce
    url: https://salesforce.com/products/life-sciences-cloud/overview
    type: news
    accessed: 2026-12-15
  - id: s10
    title: "Clinical Engagement (Life Sciences Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.life_sciences_dev_guide.meta/life_sciences_dev_guide/life_sciences_clinical_engagement.htm
    type: official-docs
    accessed: 2026-12-15
  - id: s11
    title: "Guide Patients from Access to Adherence (Life Sciences Cloud: Foundations)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/life-sciences-cloud-foundations/guide-patients-from-access-to-adherence
    type: official-learning
    accessed: 2026-12-15
created: 2026-12-15
---

# Life Sciences Cloud

Life Sciences Cloud is Salesforce's industry cloud for pharmaceutical, biotech and medical device companies. It serves clinical research, medical affairs, commercial and patient services teams, adding purpose-built apps, data models and automation to the standard sales, service, marketing and analytics tools, with Agentforce and Data 360 underneath.[^s1] Salesforce's naming is inconsistent: the product page and Trailhead say Life Sciences Cloud, while the certification announcement also uses "Agentforce 360 for Life Sciences".[^s1][^s8][^s9]

## How it is organized

The developer guide divides the data model into four product areas, each built on standard Salesforce objects:[^s2]

- **Clinical Engagement** covers participant management, site management and adverse events. Study managers can search for sites and investigators, send them assessments and score the responses.[^s10]
- **Customer Engagement** is the commercial product for sales representatives, key account managers and medical science liaisons who work with healthcare professionals (HCPs).[^s6]
- **Patient Engagement** groups care programs, advanced therapy scheduling, pharmacy benefits verification, financial assistance, electronic signatures and program outcomes.[^s4]
- **MedTech Commercial Engagement** is the area for medical device sales. The product page describes sales planning, inventory alerts and kit and lot tracking for these teams.[^s2][^s9]

## Key data models

**Clinical trials.** Participant Management stores data for care programs and research studies and is aligned with USCDI and FHIR R4. It combines Care Program Management objects with Discovery Framework objects, which hold prescreening forms and eligibility questions, and it reuses the standard consent objects to tie consent documents to a care program.[^s3]

**Field visits.** Visit Management supports planning and carrying out calls that happen face to face, by phone or remotely. Provider Visit records carry the products discussed, messages delivered, marketing items left and samples requested. The model also covers sample eligibility, limits and allocations, plus signature capture, and it uses Territory2 from Sales Territories.[^s5]

**Patient services.** Pharmacy benefits verification uses a model aligned with the FHIR-based CARIN and NCPDP standards. Separate models describe health insurance coverage, financial assistance and patient program outcomes.[^s4]

## Licensing and gotchas

- **Customer Engagement is an add-on.** It is sold on top of Life Sciences Cloud Enterprise and Unlimited Editions and the Agentforce 1 Editions, and has been generally available since October 2025.[^s6]
- **Participant Management has its own license needs.** The guide requires Lightning Experience and Enterprise or Unlimited Edition with Life Sciences or Health Cloud. It names the Health Cloud Starter and Participant Enrollment Add-On licenses, and API version 61.0 or later.[^s3]
- **Plan the org strategy early.** Salesforce's June 2026 guidance recommends installing Customer Engagement in its own org, which makes integration with an existing sales or service org a design decision.[^s7]
- **Offline is broad, not total.** Salesforce says most commercial capabilities, rather than all of them, work both online and offline, so test each field scenario on the iPad app.[^s6]
- **Check availability feature by feature.** The same newsletter listed Store Checks and the Microsoft Teams integration as pilots beside generally available features, and the product page still shows a roadmap.[^s6][^s7]
- **Validation remains a project task.** GxP validation is offered through a partner, so the license alone should not be treated as evidence of a validated system.[^s6]

## When to use it

Life Sciences Cloud fits manufacturers that need HCP engagement with sample controls, trial recruitment, or patient support programs such as copay assistance.[^s1][^s5] Health Cloud is a separate, related product on Salesforce's own page.[^s9] The two overlap in their objects: Participant Management accepts either product, so compare licenses and data models before buying both.[^s3] A company that sells to ordinary business accounts and has no samples, trials or patient programs gains little from the added model and can stay on Sales Cloud; that is a design judgment based on what the model contains.[^s2][^s5]

Teams staffing a rollout can look for the consultant certification. Its exam is centered on Customer Engagement: administration, engagement planning, engagement execution and sample inventory management.[^s8]

## Connections

Life Sciences Cloud has the **broader** node `kt:salesforce-industries`, the family of industry clouds. It **integrates with** `kt:data-cloud` and `kt:agentforce`, which supply unified data and AI summaries.[^s1] It **implements** `kt:fhir` in its participant and pharmacy benefit models.[^s3][^s4] It **depends on** `kt:enterprise-territory-management`, because visits use Territory2.[^s5] It **has part** `kt:pharmacy-benefits-verification`.[^s4] It is **related** to `kt:health-cloud`, which shares the participant objects,[^s3] to `kt:experience-cloud`, which hosts the portal where patients can enroll in a support program,[^s11] and to `kt:life-sciences-cloud-consultant-certification`, the matching credential.[^s8]

## Sources
[^s1]: Trailhead, "Meet Life Sciences Cloud (Life Sciences Cloud: Quick Look)". https://trailhead.salesforce.com/content/learn/modules/life-sciences-cloud-quick-look/meet-life-sciences-cloud (accessed 2026-12-15)
[^s2]: Salesforce, "Life Sciences Cloud Data Models (Life Sciences Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.life_sciences_dev_guide.meta/life_sciences_dev_guide/lsc_data_models_overview.htm (accessed 2026-12-15)
[^s3]: Salesforce, "Participant Management (Life Sciences Cloud Developer Guide)". https://developer.salesforce.com/docs/industries/life-sciences-dev-guide/guide/lsc-participant-management-data-model.html (accessed 2026-12-15)
[^s4]: Salesforce, "Patient Engagement (Life Sciences Cloud Developer Guide)". https://developer.salesforce.com/docs/industries/life-sciences-dev-guide/guide/life-sciences-patient-engagement-data-model.html (accessed 2026-12-15)
[^s5]: Salesforce, "Visit Management (Life Sciences Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.life_sciences_dev_guide.meta/life_sciences_dev_guide/life_sciences_provider_visit_management.htm (accessed 2026-12-15)
[^s6]: Salesforce, "Life Sciences Cloud for Customer Engagement". https://www.salesforce.com/au/life-sciences/cloud/customer-engagement/ (accessed 2026-12-15)
[^s7]: Salesforce, "Life Sciences Cloud: June 2026 Newsletter". https://salesforce.com/blog/agentforce-life-sciences-june-2026-newsletter (accessed 2026-12-15)
[^s8]: Salesforce, "The Life Sciences Cloud Consultant Certification". https://www.salesforce.com/blog/agentforce-life-sciences-consultant-certification/ (accessed 2026-12-15)
[^s9]: Salesforce, "Life Sciences Cloud — Product Overview and FAQ". https://salesforce.com/products/life-sciences-cloud/overview (accessed 2026-12-15)
[^s10]: Salesforce, "Clinical Engagement (Life Sciences Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.life_sciences_dev_guide.meta/life_sciences_dev_guide/life_sciences_clinical_engagement.htm (accessed 2026-12-15)
[^s11]: Trailhead, "Guide Patients from Access to Adherence (Life Sciences Cloud: Foundations)". https://trailhead.salesforce.com/content/learn/modules/life-sciences-cloud-foundations/guide-patients-from-access-to-adherence (accessed 2026-12-15)
