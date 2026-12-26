---
id: kt:agentforce-nonprofit-consultant-certification
type: Certification
title: Agentforce Nonprofit Consultant Certification
aliases: [Salesforce Certified Agentforce Nonprofit Consultant, Nonprofit Cloud Consultant certification, Salesforce Certified Nonprofit Cloud Consultant (NPC), NP-Con-102]
domain: architecture-practice
summary: >-
  Salesforce's consultant-level credential for designing and implementing Nonprofit Cloud (marketed as Agentforce
  Nonprofit), published on Trailhead as the Salesforce Certified Agentforce Nonprofit Consultant, with the Platform
  Administrator credential as its prerequisite; distinct from the Nonprofit Success Pack Consultant credential.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program, kt:agentforce-nonprofit]
related: [kt:nonprofit-success-pack-consultant-certification, kt:nonprofit-success-pack, kt:person-accounts, kt:experience-cloud]
relations:
  - {predicate: dependsOn, object: kt:platform-administrator-certification}
  - {predicate: contrastsWith, object: kt:nonprofit-success-pack-consultant-certification}
sources:
  - id: s1
    title: "Certification - Salesforce Certified Agentforce Nonprofit Consultant"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/credentials/agfnonprofitconsultant
    type: official-learning
    accessed: 2026-12-26
  - id: s2
    title: "Certification - Nonprofit Cloud Consultant (legacy nonprofitcloudconsultantnpc URL)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/credentials/nonprofitcloudconsultantnpc
    type: official-learning
    accessed: 2026-12-26
  - id: s3
    title: "Prepare for Your Agentforce Nonprofit Consultant Certification (trailmix)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/users/strailhead/trailmixes/prepare-for-your-salesforce-nonprofit-cloud-consultant-npc-cred
    type: official-learning
    accessed: 2026-12-26
  - id: s4
    title: "Introduction to Salesforce for Nonprofits and CRM Benefits (Nonprofit Cloud Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/nonprofit-cloud-basics/learn-about-salesforceorg-nonprofit-cloud
    type: official-learning
    accessed: 2026-12-26
  - id: s5
    title: "Nonprofit Cloud for Programs: Plan, Track, Deliver"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/nonprofit-cloud-for-programs-quick-look/meet-nonprofit-cloud-for-programs
    type: official-learning
    accessed: 2026-12-26
  - id: s6
    title: "Salesforce Nonprofit Cloud (product page)"
    publisher: Salesforce
    url: https://www.salesforce.com/nonprofit/cloud/
    type: official-docs
    accessed: 2026-12-26
created: 2026-12-26
---

# Agentforce Nonprofit Consultant Certification

The Salesforce Certified Agentforce Nonprofit Consultant is the consultant credential for Salesforce's built-in nonprofit industry solution. Trailhead describes holders as people with experience designing and implementing the Nonprofit Cloud industry solution.[^s1] It is the nonprofit counterpart of the other product consultant credentials, and it validates design work on the platform-native product rather than on a managed package.[^s1][^s4]

## Name and history

The credential was earlier published as the Nonprofit Cloud Consultant (NPC). Its old Trailhead address, `credentials/nonprofitcloudconsultantnpc`, still serves the same page, and that page's canonical link points to the Agentforce-branded `agfnonprofitconsultant` address.[^s2] The page's booking link goes to a Trailhead Academy exam whose address carries the code NP-Con-102.[^s1] Salesforce's own exam-prep trailmix keeps its old `nonprofit-cloud-consultant-npc` address but is now titled for the Agentforce Nonprofit Consultant.[^s3] Study material, résumés and partner profiles that say "Nonprofit Cloud Consultant" refer to this same credential.

Don't confuse it with the **Nonprofit Success Pack Consultant**. The Agentforce Nonprofit page lists that credential separately, under related certifications, and describes it as covering nonprofit managed-package solutions.[^s1] The split mirrors the products: Trailhead presents Nonprofit Cloud as the built-in Salesforce solution and the Nonprofit Success Pack (NPSP) as one of several managed packages an organization can choose instead.[^s4]

## Prerequisites and exam details

The credential page lists one prerequisite: the Salesforce Certified Platform Administrator.[^s1] The Trailhead page doesn't publish the exam length, question count, passing score or fees; its exam section is a single sentence about the target candidate, and booking happens on Trailhead Academy.[^s1] Take those figures from the Trailhead Academy exam page when you register rather than from prep vendors. Maintenance follows Trailhead's general certification release-maintenance schedule, which the page links to.[^s1] Salesforce curates a trailmix for exam preparation.[^s3]

## What the role covers

A Nonprofit Cloud consultant maps a nonprofit's fundraising and service delivery onto the product's standard objects and apps. Trailhead lists fundraising, program management, case management and outcome management as the core tool areas of Nonprofit Cloud, with Nonprofit Cloud for Grantmaking adding the grant lifecycle for funders.[^s4] Salesforce's product page groups the product into these areas:[^s6]

- Fundraising: high-touch portfolio work, mass-market segments and source codes, and operations such as gift entry, commitments, designations and soft credits.[^s6]
- Volunteer management: events, roles, shifts and locations, with a volunteer portal built on Experience Cloud.[^s6]
- Program management: enrollment and attendance tracking with a participant portal; outcome management tracks indicators and results over time periods.[^s6]
- AI agents for fundraising, volunteer coverage and program participants, which is why the product and credential now carry the Agentforce name.[^s6]

The data model starts with people. In Nonprofit Cloud for Programs, tracking starts with the Person Account object, each person account acting as a participant profile that can be grouped into households.[^s5] Program work then uses standard objects such as Program, Program Enrollment, Program Cohort, Benefit, Benefit Assignment, Benefit Disbursement and Care Plan.[^s5] A consultant who knows only NPSP's managed-package objects will find this model different, which is the practical reason the two credentials are separate.[^s4][^s5]

## Using the credential

For an architect on a nonprofit project, the credential signals that someone can design on person accounts and the Nonprofit Cloud standard objects, and can advise on when the built-in product fits better than a managed package such as NPSP.[^s4][^s5] Because Trailhead doesn't publish the exam outline on the credential page, check the current exam page and trailmix before relying on any third-party study guide.[^s1][^s3]

## Connections

- **broader → `kt:salesforce-certification-program`**: one of Salesforce's product consultant credentials on Trailhead.[^s1]
- **broader → `kt:agentforce-nonprofit`**: the product (Nonprofit Cloud) whose design and implementation the credential validates.[^s1][^s4]
- **dependsOn → `kt:platform-administrator-certification`**: the prerequisite listed on the credential page.[^s1]
- **contrastsWith → `kt:nonprofit-success-pack-consultant-certification`**: the separate credential for nonprofit managed-package solutions.[^s1]
- **related → `kt:nonprofit-success-pack`**: the managed-package alternative to Nonprofit Cloud.[^s4]
- **related → `kt:person-accounts`, `kt:experience-cloud`**: person accounts anchor the participant data model, and Experience Cloud hosts the volunteer portal.[^s5][^s6]

## Sources

[^s1]: Trailhead, "Certification - Salesforce Certified Agentforce Nonprofit Consultant". https://trailhead.salesforce.com/en/credentials/agfnonprofitconsultant (accessed 2026-12-26)
[^s2]: Trailhead, "Certification - Nonprofit Cloud Consultant (legacy nonprofitcloudconsultantnpc URL)". https://trailhead.salesforce.com/en/credentials/nonprofitcloudconsultantnpc (accessed 2026-12-26)
[^s3]: Trailhead, "Prepare for Your Agentforce Nonprofit Consultant Certification". https://trailhead.salesforce.com/users/strailhead/trailmixes/prepare-for-your-salesforce-nonprofit-cloud-consultant-npc-cred (accessed 2026-12-26)
[^s4]: Trailhead, "Introduction to Salesforce for Nonprofits and CRM Benefits". https://trailhead.salesforce.com/content/learn/modules/nonprofit-cloud-basics/learn-about-salesforceorg-nonprofit-cloud (accessed 2026-12-26)
[^s5]: Trailhead, "Nonprofit Cloud for Programs: Plan, Track, Deliver". https://trailhead.salesforce.com/content/learn/modules/nonprofit-cloud-for-programs-quick-look/meet-nonprofit-cloud-for-programs (accessed 2026-12-26)
[^s6]: Salesforce, "Salesforce Nonprofit Cloud (product page)". https://www.salesforce.com/nonprofit/cloud/ (accessed 2026-12-26)
