---
id: kt:salesforce-administrator
type: Role
title: Salesforce Administrator
aliases: [Salesforce Admin, Salesforce admin role, Salesforce system administrator role]
domain: architecture-practice
summary: >-
  The operational Salesforce ecosystem role that builds and manages solutions on the Salesforce Platform with
  clicks-not-code configuration: it owns users, data, security, analytics and the org as a product, acting as the bridge
  between business needs and platform capabilities; the role is validated by the Platform Administrator credentials.
release: "Winter '27"
status: current
broader: [kt:salesforce-ecosystem-roles]
related: [kt:platform-administrator-ii-certification, kt:business-analyst, kt:salesforce-architect, kt:user-management, kt:data-management, kt:reports-and-dashboards, kt:release-management]
relations:
  - {predicate: coveredBy, object: kt:platform-administrator-certification}
sources:
  - id: s1
    title: "Salesforce Admin Quick Look: Learn About the Salesforce Admin Role"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-admin-quick-look/learn-about-the-salesforce-admin-role
    type: official-learning
    accessed: 2026-12-18
  - id: s2
    title: "Salesforce Administrator Career Path"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/career-path/admin
    type: official-learning
    accessed: 2026-12-18
  - id: s3
    title: "What Is a Salesforce Admin?"
    publisher: Salesforce (Rebecca Saar)
    url: https://www.salesforce.com/blog/what-is-a-salesforce-admin/
    type: official-blog
    accessed: 2026-12-18
  - id: s4
    title: "Essential Habits for Salesforce Admins: Learn About Admin Core Responsibilities"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/essential-habits-for-salesforce-admins/learn-about-admin-habits
    type: official-learning
    accessed: 2026-12-18
  - id: s5
    title: "Introducing the New Salesforce Admin Skills Kit"
    publisher: Salesforce Admins (Gillian Bruce)
    url: https://admin.salesforce.com/blog/2022/introducing-the-new-salesforce-admin-skills-kit
    type: official-blog
    accessed: 2026-12-18
  - id: s6
    title: "Administrator Certification Prep: Get Started with Administrator Certification Prep"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/administrator-certification-prep-setup-and-objects/get-started-with-administrator-certification-prep
    type: official-learning
    accessed: 2026-12-18
  - id: s7
    title: "Build Your Admin Skills: Project Management, Business Analysis, and Product Management"
    publisher: Salesforce Admins (Gillian Bruce)
    url: https://admin.salesforce.com/blog/2023/build-your-admin-skills-project-management-business-analysis-and-product-management
    type: official-blog
    accessed: 2026-12-18
created: 2026-12-18
---

# Salesforce Administrator

A Salesforce administrator (admin) is the operational role that builds and manages trusted solutions on the Salesforce Platform. Trailhead describes the job as configuring, automating and optimizing Salesforce so the org stays healthy and keeps delivering value, mostly through declarative setup rather than code.[^s1] Salesforce's own career material calls admins "the backbone of every Salesforce org", responsible for users, data and automation and, increasingly, for configuring AI-powered workflows.[^s2] The admin is also the day-to-day bridge between what the business needs and what the platform can do.[^s3]

## Core responsibilities

Trailhead groups the job into five recurring areas of responsibility.[^s1][^s4]

- **User management**: creating users, assigning access and supporting people as they work in the org.[^s1]
- **Data management**: keeping data clean and secure, and managing how it is loaded and maintained.[^s1][^s3]
- **Security**: controlling who can see and change what, and protecting the org's data.[^s1]
- **Actionable analytics**: building reports and dashboards that help the business make decisions.[^s1][^s3]
- **Product management**: treating the org as a product, preparing users for each release and evaluating new features.[^s1]

Salesforce's longer list adds automation, user training and support, and customizing fields, page layouts and processes, plus keeping up with new features in each release.[^s3] The Trailhead habits module frames these as best practices that admins should repeat on a schedule that suits their organization, rather than as one-off tips or hacks; it also tells admins to keep track of AI and Agentforce capabilities.[^s4]

## Skills

The Salesforce Admins team published the Admin Skills Kit after more than a year of surveys, focus groups and stakeholder feedback, because job postings did not match what admins actually did.[^s5] The kit names 14 core skills: product, user, data, change, project and security management; business analysis; process automation; designer's mindset; data analysis; problem solving; communication; learner's mindset; and attention to detail.[^s5] The Trailhead role overview uses a shorter sample of the same list and notes that some admins also use Flow, formula fields or basic Apex and JavaScript.[^s1]

Several of these skills overlap with other roles. For example, the Admins blog defines the admin's business analysis work as regular process analysis and documentation, using process maps, requirements elicitation and user stories, and describes the admin's product management work as owning both Salesforce strategy and daily administration so the business gets a return on its investment.[^s7]

## Credentials and career path

The entry credential is the Salesforce Certified Platform Administrator. As checked for Winter '27, its Trailhead prep module lists the exam outline as Configuration and Setup 15%, Object Manager and Lightning App Builder 15%, Sales and Marketing Applications 10%, Service and Support Applications 10%, Productivity and Collaboration 10%, Data and Analytics Management 17%, Automation 15% and Agentforce 8%.[^s6] Certified admins must complete release maintenance modules once a year, or the credential expires.[^s6] Salesforce's admin overview also points to related credentials, including the advanced administrator and Platform App Builder certifications, and suggests 6 months to a year of hands-on experience before sitting the exam.[^s3]

## Admin versus neighbouring roles

The admin role is operational and continuous: it keeps users, data, security and analytics working day to day, and it is the main contact for the operational side of Salesforce.[^s1][^s7] Business analysis is one of the admin's 14 core skills, but in larger programs it is often a separate project-based role; experienced admins commonly move on to platform manager, consultant or solution architect roles.[^s3][^s5]

## Connections

- **broader → `kt:salesforce-ecosystem-roles`**: the admin is one of the ecosystem's main career roles, with its own Trailhead career path.[^s2]
- **related → `kt:user-management`, `kt:data-management`, `kt:reports-and-dashboards`**: three of the five core areas of responsibility.[^s1][^s4]
- **related → `kt:release-management`**: product management includes preparing users for each Salesforce release.[^s1]
- **related → `kt:business-analyst`, `kt:salesforce-architect`**: neighbouring roles that share business analysis skills and common career moves.[^s3][^s7]
- **coveredBy → `kt:platform-administrator-certification`**: the core admin credential that validates the role.[^s6]
- **related → `kt:platform-administrator-ii-certification`**: the advanced administrator credential named in Salesforce's admin certification list.[^s3]

## Sources

[^s1]: Trailhead, "Salesforce Admin Quick Look: Learn About the Salesforce Admin Role". https://trailhead.salesforce.com/content/learn/modules/salesforce-admin-quick-look/learn-about-the-salesforce-admin-role (accessed 2026-12-18)
[^s2]: Trailhead, "Salesforce Administrator Career Path". https://trailhead.salesforce.com/career-path/admin (accessed 2026-12-18)
[^s3]: Salesforce (Rebecca Saar), "What Is a Salesforce Admin?". https://www.salesforce.com/blog/what-is-a-salesforce-admin/ (accessed 2026-12-18)
[^s4]: Trailhead, "Essential Habits for Salesforce Admins: Learn About Admin Core Responsibilities". https://trailhead.salesforce.com/content/learn/modules/essential-habits-for-salesforce-admins/learn-about-admin-habits (accessed 2026-12-18)
[^s5]: Salesforce Admins (Gillian Bruce), "Introducing the New Salesforce Admin Skills Kit". https://admin.salesforce.com/blog/2022/introducing-the-new-salesforce-admin-skills-kit (accessed 2026-12-18)
[^s6]: Trailhead, "Administrator Certification Prep: Get Started with Administrator Certification Prep". https://trailhead.salesforce.com/content/learn/modules/administrator-certification-prep-setup-and-objects/get-started-with-administrator-certification-prep (accessed 2026-12-18)
[^s7]: Salesforce Admins (Gillian Bruce), "Build Your Admin Skills: Project Management, Business Analysis, and Product Management". https://admin.salesforce.com/blog/2023/build-your-admin-skills-project-management-business-analysis-and-product-management (accessed 2026-12-18)
