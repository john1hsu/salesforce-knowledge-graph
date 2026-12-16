---
id: kt:education-cloud
type: Product
title: Education Cloud
aliases: [Agentforce Education, Salesforce Education Cloud]
domain: clouds-and-products
summary: >-
  Salesforce's industry solution for schools, colleges and universities, also branded Agentforce Education, which
  adds standard objects and apps for recruitment and admissions, academic operations, student success and alumni
  relations, succeeding the Education Data Architecture managed package for new customers.
release: "Winter '27"
status: current
broader: [kt:salesforce-industries]
related: [kt:agentforce-nonprofit, kt:ferpa, kt:action-plans, kt:agentforce]
relations:
  - {predicate: dependsOn, object: kt:person-accounts}
  - {predicate: dependsOn, object: kt:contacts-to-multiple-accounts}
  - {predicate: dependsOn, object: kt:data-processing-engine}
  - {predicate: replaces, object: kt:education-data-architecture}
  - {predicate: integratesWith, object: kt:omnistudio}
  - {predicate: integratesWith, object: kt:business-rules-engine}
  - {predicate: integratesWith, object: kt:experience-cloud}
sources:
  - id: s1
    title: "Set Up Your Org (Education Cloud)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sfdo.ec_set_up_your_org.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Turn On Education Cloud"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sfdo.ec_enable_education_cloud.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Education Cloud Standard Objects (Education Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.edu_cloud_dev_guide.meta/edu_cloud_dev_guide/edu_cloud_standard_objects.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Explore Education Cloud Data Model and Apps (Education Cloud Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/it/content/learn/modules/education-cloud-basics/education-cloud-tools-and-benefits
    type: official-learning
    accessed: 2026-12-16
  - id: s5
    title: "Discover Learner Objects (Learning Data Model Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/it/content/learn/modules/learning-data-model-fundamentals/discover-learner-objects
    type: official-learning
    accessed: 2026-12-16
  - id: s6
    title: "Get Started with EDA (Education Data Architecture Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/highered_heda_basics/highered_heda_basics_intro
    type: official-learning
    accessed: 2026-12-16
  - id: s7
    title: "Data Migration to Education Cloud"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sfdo.EC_Migrate_Your_Data_to_Education_Cloud.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s8
    title: "LearnerProgram (Education Cloud Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/industries/edu-cloud-dev-guide/guide/sforce-api-objects-learnerprogram.html
    type: official-docs
    accessed: 2026-12-16
  - id: s9
    title: "What Is Education Cloud?"
    publisher: Salesforce
    url: https://www.salesforce.com/education/cloud/guide/
    type: official-docs
    accessed: 2026-12-16
created: 2026-12-16
---

# Education Cloud

**Education Cloud** is Salesforce's industry solution for educational institutions. It combines a learner-centered CRM, student information system (SIS) capabilities and AI agents on the core platform.[^s9] Its modules cover recruitment and admissions, academic operations, student success, and advancement and alumni relations.[^s4][^s9]

**The name is unsettled.** Salesforce's product guide and Trailhead say Education Cloud is now called **Agentforce Education**, while the Help setup articles and the developer guide still say Education Cloud.[^s2][^s3][^s6][^s9] Treat the two names as one product and search for both.

## How it works

**Built in, not a package.** The older offering was the **Education Data Architecture (EDA)**, a managed package that combines standard accounts and contacts with custom objects such as relationships and affiliations. Since March 2023, new and migrating customers have used the integrated platform solution instead of managed packages.[^s6] Education Cloud therefore ships its own API objects, most of the core ones available since API version 57.0.[^s3]

**Academic model.** The catalog side and the student side are separate:

- `LearningProgram` describes the training needed for a credential, `LearningProgramPlan` is a plan for carrying it out, and `LearningProgramPlanRqmt` holds its requirements.[^s3]
- `LearnerProgram` ties one student to one plan. A student with a major and a minor has two records.[^s5] It can look up to an Account, a Contact and an Opportunity, and its status is Not Started, Active, Paused, Completed or Abandoned.[^s8]
- `AcademicTermEnrollment` tracks a student in a term. `CourseOfferingParticipant` records enrollment in a course offering, and a related result object stores the outcome, such as a grade.[^s5]
- `LearnerPathway` and its items hold the student's planned route to completion, which the Intelligent Degree Planner edits by drag and drop.[^s5]

**Apps by stage.** Admissions teams get an applicant portal built from an Experience Cloud template, review consoles, scoring rubrics and recommendation requests.[^s4] Academic operations staff get tools to build programs and plans, handle prerequisites and registration, and apply holds. Student success teams get cases, care plans, action plans, pulse checks, alerts and appointments.[^s4] Advancement teams get fundraising, gift planning and an alumni community.[^s4]

**Shared industry tools.** Omnistudio supplies guided experiences through Omniscripts and Flexcards, and Business Rules Engine handles scoring, routing and eligibility logic without code.[^s4]

## Setup, limits and gotchas

- **Enabling is permanent.** An admin with the Education Cloud Full Access permission set turns it on in Setup, and it can't be turned off afterward.[^s2] Try it in a sandbox or trial org first.
- **Editions.** The objects need Lightning Experience in Performance, Enterprise, Developer or Unlimited Edition with Education Cloud enabled.[^s3]
- **Account model.** Org setup for migration includes turning on person accounts and letting a contact relate to multiple accounts.[^s1]
- **Check API versions.** Objects arrive in waves: `WatchlistedLearner` needs API 62.0 and `AttendancePolicy` needs 68.0, so older integrations won't see them.[^s3]
- **Sensitive fields.** `ContactProfile` stores details such as ethnicity, race, citizenship and birthplace, so plan field access before loading data.[^s3]

## Migrating from the managed packages

The **Data Migration Kit** moves data from EDA, Admissions Connect and Student Success Hub into Education Cloud.[^s7] Preparation includes enabling Data Pipelines, assigning Data Processing Engine permissions and granting edit access on source and target objects.[^s1] Source objects include `hed__Program_Enrollment__c` and `hed__Course_Enrollment__c`; targets include `LearnerProgram` and `CourseOfferingParticipant`.[^s1] Because the target objects differ, code, reports and integrations that name the `hed__` objects need rework, so run the move as a migration project rather than an upgrade.[^s1]

## When to use it (and when not)

Choose Education Cloud for a new education implementation, since Salesforce directs new customers there rather than to EDA.[^s6] An institution already on EDA should weigh the admissions, degree-planning and agent features against the cost of remapping its data.[^s1][^s4] If the need is limited to general sales or service work, the one-way switch and the specialized objects may add complexity without much return.[^s2][^s3]

## Connections

Education Cloud is one of the **Salesforce Industries** solutions and draws on the shared **Omnistudio** and **Business Rules Engine** tools.[^s4] It `dependsOn` **person accounts** and **contacts to multiple accounts** for its people model, and on **Data Processing Engine** for package migration.[^s1] It `replaces` the **Education Data Architecture** for new customers.[^s6] **Experience Cloud** hosts its portals, **action plans** support student success work, and **Agentforce** supplies agents for tasks such as recruitment and advising.[^s4][^s9] **Agentforce Nonprofit** is a sibling industry solution, with fundraising as common ground.[^s4] **FERPA** matters to US institutions because the academic objects hold grades and enrollment records.[^s5]

## Sources

[^s1]: Salesforce Help, "Set Up Your Org (Education Cloud)". https://help.salesforce.com/s/articleView?id=sfdo.ec_set_up_your_org.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s2]: Salesforce Help, "Turn On Education Cloud". https://help.salesforce.com/s/articleView?language=en_US&id=sfdo.ec_enable_education_cloud.htm&type=5 (accessed 2026-12-16)
[^s3]: Salesforce, "Education Cloud Standard Objects (Education Cloud Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.edu_cloud_dev_guide.meta/edu_cloud_dev_guide/edu_cloud_standard_objects.htm (accessed 2026-12-16)
[^s4]: Trailhead, "Explore Education Cloud Data Model and Apps (Education Cloud Basics)". https://trailhead.salesforce.com/it/content/learn/modules/education-cloud-basics/education-cloud-tools-and-benefits (accessed 2026-12-16)
[^s5]: Trailhead, "Discover Learner Objects (Learning Data Model Fundamentals)". https://trailhead.salesforce.com/it/content/learn/modules/learning-data-model-fundamentals/discover-learner-objects (accessed 2026-12-16)
[^s6]: Trailhead, "Get Started with EDA (Education Data Architecture Basics)". https://trailhead.salesforce.com/content/learn/modules/highered_heda_basics/highered_heda_basics_intro (accessed 2026-12-16)
[^s7]: Salesforce Help, "Data Migration to Education Cloud". https://help.salesforce.com/s/articleView?id=sfdo.EC_Migrate_Your_Data_to_Education_Cloud.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s8]: Salesforce, "LearnerProgram (Education Cloud Developer Guide)". https://developer.salesforce.com/docs/industries/edu-cloud-dev-guide/guide/sforce-api-objects-learnerprogram.html (accessed 2026-12-16)
[^s9]: Salesforce, "What Is Education Cloud?". https://www.salesforce.com/education/cloud/guide/ (accessed 2026-12-16)
