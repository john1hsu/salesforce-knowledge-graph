---
id: kt:experience-cloud-consultant-certification
type: Certification
title: Experience Cloud Consultant Certification
aliases: [Salesforce Certified Experience Cloud Consultant, EX-Con-101]
domain: clouds-and-products
summary: >-
  Salesforce's consultant-tier credential for implementing and advising on Experience Cloud sites (portals, help
  centers and partner sites); it requires the Platform Administrator credential and is booked through the
  EX-Con-101 exam, with sharing, licensing and site setup carrying the most weight.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program]
related: [kt:experience-cloud, kt:experience-builder, kt:customer-community-licenses, kt:partner-community-licenses, kt:experience-cloud-identity, kt:service-cloud-consultant-certification]
relations:
  - {predicate: dependsOn, object: kt:platform-administrator-certification}
sources:
  - id: s1
    title: "Certification - Salesforce Certified Experience Cloud Consultant"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/credentials/experiencecloudconsultant
    type: official-learning
    accessed: 2026-12-10
  - id: s2
    title: "Create a Partner Portal, Enable Partner Account and Users, and Add Members"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data/create_portal_and_users
    type: official-learning
    accessed: 2026-12-10
  - id: s3
    title: "The Salesforce Certification Lifecycle: How we build, maintain, and evolve our certification portfolio"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-certification-lifecycle/
    type: official-blog
    accessed: 2026-12-10
  - id: s4
    title: "Maintain Your Salesforce Certifications"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/trails/maintain-your-salesforce-certifications
    type: official-learning
    accessed: 2026-12-10
  - id: s5
    title: "Experience Cloud Consultant Certification Guide & Tips"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/experience-cloud-consultant-certification-guide-tips/
    type: news
    accessed: 2026-12-10
created: 2026-12-10
---

# Experience Cloud Consultant Certification

The **Salesforce Certified Experience Cloud Consultant** credential is Salesforce's consultant-tier certification for Experience Cloud, the product for building CRM-connected sites for customers, partners and other external users. Trailhead describes holders as skilled at implementing and consulting on Experience Cloud in a customer-facing role, and as experts at recommending which platform features to use inside an Experience Cloud site.[^s1]

## Prerequisite and exam

The credential page lists **Salesforce Certified Platform Administrator** as the prerequisite to earn first.[^s1] It does not print an exam format. Instead it links to a Trailhead Academy exam page whose identifier is EX-Con-101, which is where to confirm the current question count, duration, fee and passing score before booking.[^s1] A practitioner guide last updated in April 2025 also recommends at least six months of hands-on experience implementing digital experiences, and warns that questions often ask where a particular setting lives.[^s5]

Unlike several sibling consultant credentials, this one kept its name through the 2026 rename wave. Salesforce announced in June 2026 that 16 certifications would be renamed effective July 24, 2026, and the Experience Cloud Consultant page still carries its original title, while related credentials such as Agentforce Sales Consultant and Agentforce Service Consultant now use Agentforce names.[^s1][^s3]

## Exam scope

The April 2025 guide lists eight weighted sections. Treat the weights as secondary and check them against the official exam guide before studying:[^s5]

- **Administration, Setup and Configuration (25%)**: the largest single section of the outline.[^s5]
- **Sharing, Visibility, and Licensing (17%)**: who can see what on a site and which external licenses fit.[^s5]
- **Branding, Personalization, and Content (15%)**: how a site looks, what each visitor sees and the content it serves.[^s5]
- **User Creation and Authentication (13%)**: how external users are created and how they log in.[^s5]
- **Templates and Themes (10%)**, **Experience Cloud Basics (8%)**, **Customization Considerations and Limitations (7%)** and **Adoption and Analytics (5%)** make up the rest.[^s5]

## Hands-on practice

Because so much of the exam is setup, practical projects help. A Trailhead project walks through the core flow: turn on Digital Experiences in Setup, create a site from the Partner Central template, enable accounts and contacts as partner users, and assign them the Partner Community license and profile.[^s2] It then adds the partner and customer community profiles as site members, publishes the site in Experience Builder and activates it.[^s2] That sequence touches licensing, user creation and administration, three of the most heavily weighted areas.[^s2][^s5] Trailhead also links an official prep trailmix from the credential page.[^s1]

## Maintenance

Salesforce credentials need annual Trailhead maintenance badges, released in Spring, Summer and Winter cycles.[^s3] The **Maintain Your Salesforce Certifications** trail lists modules for the Spring, Summer and Winter '26 cycles, and none of them is named for Experience Cloud Consultant.[^s4] Check your Trailhead profile to see which module and due date apply rather than assuming a dedicated badge exists.[^s3][^s4]

## Gotchas

- **Older guides use older names.** The 2025 guide calls the prerequisite Certified Salesforce Administrator; the live page says Platform Administrator.[^s1][^s5]
- **Licensing is a design skill, not trivia.** The exam expects you to pick external license types for a scenario, which drives cost and sharing options.[^s5]
- **Setup location matters.** Expect questions on where a setting is configured, so practise in a real org.[^s5]

## Connections

- **broader → `kt:salesforce-certification-program`**: one of the consultant-tier credentials in Salesforce's catalogue, governed by the published certification lifecycle.[^s3]
- **dependsOn → `kt:platform-administrator-certification`**: the prerequisite listed on the credential page.[^s1]
- **related → `kt:experience-cloud`**, **`kt:experience-builder`**: the product the credential validates and the builder used to brand, publish and activate sites.[^s1][^s2]
- **related → `kt:customer-community-licenses`**, **`kt:partner-community-licenses`**: the external license types covered by the sharing and licensing section, used in the Trailhead partner-portal project.[^s2][^s5]
- **related → `kt:experience-cloud-identity`**: external user creation and authentication is a weighted exam area.[^s5]
- **related → `kt:service-cloud-consultant-certification`**: a sibling consultant credential Trailhead lists as related, with the same prerequisite.[^s1]

## Sources
[^s1]: Trailhead, "Certification - Salesforce Certified Experience Cloud Consultant". https://trailhead.salesforce.com/credentials/experiencecloudconsultant (accessed 2026-12-10)
[^s2]: Trailhead, "Create a Partner Portal, Enable Partner Account and Users, and Add Members". https://trailhead.salesforce.com/content/learn/projects/communities_share_crm_data/create_portal_and_users (accessed 2026-12-10)
[^s3]: Salesforce, "The Salesforce Certification Lifecycle: How we build, maintain, and evolve our certification portfolio". https://www.salesforce.com/blog/salesforce-certification-lifecycle/ (accessed 2026-12-10)
[^s4]: Trailhead, "Maintain Your Salesforce Certifications". https://trailhead.salesforce.com/content/learn/trails/maintain-your-salesforce-certifications (accessed 2026-12-10)
[^s5]: Salesforce Ben, "Experience Cloud Consultant Certification Guide & Tips". https://www.salesforceben.com/experience-cloud-consultant-certification-guide-tips/ (accessed 2026-12-10)
