---
id: kt:field-service-consultant-certification
type: Certification
title: Agentforce Field Service and Operations Consultant Certification
aliases: [Salesforce Certified Agentforce Field Service and Operations Consultant, Field Service Consultant Certification, Salesforce Certified Field Service Consultant, Field Service Lightning Consultant certification, FS-Con-101]
domain: architecture-practice
summary: >-
  Salesforce's consultant-level credential for designing and configuring Field Service (now marketed as Field Service
  and Operations), published on Trailhead as the Salesforce Certified Agentforce Field Service and Operations Consultant;
  Trailhead lists the Agentforce Service Consultant and Platform Administrator credentials as its prerequisites.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program, kt:field-service]
related: [kt:service-cloud-consultant-certification, kt:work-orders, kt:service-appointments, kt:dispatcher-console, kt:field-service-mobile-app, kt:field-service-scheduling-policies]
relations:
  - {predicate: dependsOn, object: kt:service-cloud-consultant-certification}
  - {predicate: dependsOn, object: kt:platform-administrator-certification}
  - {predicate: contrastsWith, object: kt:service-cloud-consultant-certification}
sources:
  - id: s1
    title: "Certification - Salesforce Certified Agentforce Field Service and Operations Consultant"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/credentials/agffieldserviceandoperationsconsultant
    type: official-learning
    accessed: 2026-12-25
  - id: s2
    title: "Certification - Field Service Consultant (legacy fieldserviceconsultant URL)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/credentials/fieldserviceconsultant
    type: official-learning
    accessed: 2026-12-25
  - id: s3
    title: "Consultant Certifications (overview)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/credentials/consultantoverview/
    type: official-learning
    accessed: 2026-12-25
  - id: s4
    title: "Field Service and Operations: Overview and Key Roles (Field Service Basics module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/content/learn/modules/field_service_basics/field_service_basics_intro
    type: official-learning
    accessed: 2026-12-25
  - id: s5
    title: "Field Service Core Data Model (Field Service Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/field-service-dev/guide/fsl-dev-soap-core.html
    type: official-docs
    accessed: 2026-12-25
  - id: s6
    title: "Field Service and Operations (product page)"
    publisher: Salesforce
    url: https://www.salesforce.com/ap/products/service-cloud/field-service-lightning/
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# Agentforce Field Service and Operations Consultant Certification

The Salesforce Certified Agentforce Field Service and Operations Consultant is the consultant credential for Salesforce's field service product. Trailhead describes holders as people with proven experience administering and configuring the Salesforce Platform, plus a solid grasp of both field service and customer service processes.[^s1] It appears in Trailhead's list of consultant certifications alongside the other product consultant credentials.[^s3]

## Name and history

The credential used to be called the Field Service Consultant (and, earlier still, was tied to the Field Service Lightning product name). The old Trailhead address, `credentials/fieldserviceconsultant`, still serves the same page, and that page's canonical link points to the new Agentforce-branded address.[^s2] The rename follows the product: Trailhead's Field Service Basics module now calls the product Field Service and Operations, and uses Agentforce Field Service and Operations for the mobile app and managed package.[^s4] Salesforce's product page also markets it as Field Service and Operations, with Agentforce features such as a scheduling agent and AI-guided dispatch.[^s6] Older study material, prep courses and résumés use the former names, so treat them as the same credential.

## Prerequisites and exam details

The credential page lists two prerequisite credentials: the Salesforce Certified Agentforce Service Consultant and the Salesforce Certified Platform Administrator.[^s1] The Service Consultant prerequisite reflects the profile's stress on customer service processes as well as field work.[^s1] The Trailhead page does not publish exam length, question count, passing score or fees; it links out to a Trailhead Academy exam page for booking, so take those figures from that page at the time you register rather than from prep vendors.[^s1] Trailhead also maintains a curated trailmix for exam preparation, linked from the credential page.[^s1]

## What the role covers

A Field Service consultant designs how an organization sends workers to do in-person work for customers. Trailhead defines field service management as coordinating those mobile workers, who are tracked as service resources.[^s4] The product has three main parts: the Service Console for work orders, cases and assets; the Scheduling Console, delivered by a managed package, for scheduling and optimization; and a mobile app for technicians.[^s4] The roles a consultant designs for are administrator, service rep, dispatcher and mobile worker.[^s4]

Much of the work is data modeling on the Field Service core objects:[^s5]

- Work orders describe the work to be done and can link to assets, cases, accounts, contacts, entitlements and service contracts.[^s5]
- Service appointments are the actual field visits, with arrival windows, scheduled times and duration; one work order can have several.[^s5]
- Work types are templates with a duration and skill requirements, and can create appointments automatically.[^s5]
- Service resources and crews are the people (or groups) assigned, linked to appointments through assigned resources.[^s5]
- Service territories and operating hours define where and when work can happen, with time slots making up operating hours.[^s5]

Beyond the core objects, the Field Service Basics feature list includes shifts, time sheets, maintenance plans, product items, product requests and transfers, return orders and service report templates, all of which a consultant may need to configure.[^s4]

## Using the credential

For an architect, the credential signals that someone can turn field operations requirements into territories, scheduling policies and a mobile workflow, and can judge where the managed package and its optimization engine fit. The product's newer Agentforce features, such as scheduling agents and AI help in the dispatcher console, are part of what a current consultant is expected to understand.[^s6] Because the exam outline is held on Trailhead Academy, check its current sections before relying on any study guide.[^s1]

## Connections

- **broader → `kt:salesforce-certification-program`**: one of the consultant credentials Trailhead lists in its consultant certification catalogue.[^s3]
- **broader → `kt:field-service`**: the product, now Field Service and Operations, whose design and configuration the credential validates.[^s1][^s4]
- **dependsOn → `kt:service-cloud-consultant-certification`, `kt:platform-administrator-certification`**: the two prerequisite credentials listed on the credential page.[^s1]
- **contrastsWith → `kt:service-cloud-consultant-certification`**: that credential covers Service Cloud design; this one adds on-site work, scheduling and mobile workers.[^s1][^s4]
- **related → `kt:work-orders`, `kt:service-appointments`**: the core objects that model the work and the field visits.[^s5]
- **related → `kt:field-service-scheduling-policies`, `kt:dispatcher-console`, `kt:field-service-mobile-app`**: the scheduling, dispatch and mobile parts of the product a consultant configures.[^s4]

## Sources

[^s1]: Trailhead, "Certification - Salesforce Certified Agentforce Field Service and Operations Consultant". https://trailhead.salesforce.com/credentials/agffieldserviceandoperationsconsultant (accessed 2026-12-25)
[^s2]: Trailhead, "Certification - Field Service Consultant (legacy fieldserviceconsultant URL)". https://trailhead.salesforce.com/credentials/fieldserviceconsultant (accessed 2026-12-25)
[^s3]: Trailhead, "Consultant Certifications (overview)". https://trailhead.salesforce.com/en/credentials/consultantoverview/ (accessed 2026-12-25)
[^s4]: Trailhead, "Field Service and Operations: Overview and Key Roles". https://trailhead.salesforce.com/en/content/learn/modules/field_service_basics/field_service_basics_intro (accessed 2026-12-25)
[^s5]: Salesforce Developers, "Field Service Core Data Model". https://developer.salesforce.com/docs/service/field-service-dev/guide/fsl-dev-soap-core.html (accessed 2026-12-25)
[^s6]: Salesforce, "Field Service and Operations (product page)". https://www.salesforce.com/ap/products/service-cloud/field-service-lightning/ (accessed 2026-12-25)
