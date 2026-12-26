---
id: kt:education-data-architecture
type: Product
title: Education Data Architecture
aliases: [HEDA, EDA managed package, Educational Data Architecture]
domain: data-model
summary: >-
  Salesforce's managed-package data model for schools and universities, built on accounts and contacts plus
  custom objects such as affiliations, program enrollments and course connections, with its own
  settings and Table-Driven Trigger Management; new customers use Education Cloud instead.
release: "Winter '27"
status: current
broader: [kt:data-architecture]
related: [kt:junction-object, kt:lookup-vs-master-detail, kt:ferpa, kt:contacts-to-multiple-accounts]
relations:
  - {predicate: replacedBy, object: kt:education-cloud}
  - {predicate: implements, object: kt:trigger-framework-pattern}
  - {predicate: dependsOn, object: kt:junction-object}
sources:
  - id: s1
    title: "Kickstart Your Journey with Education Data Architecture (Education Data Architecture Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/highered_heda_basics/highered_heda_basics_intro
    type: official-learning
    accessed: 2026-12-26
  - id: s2
    title: "Explore EDA Settings and Understand Entity Relationship Diagrams"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/highered_heda_basics/get-comfortable-with-eda-settings-and-erd
    type: official-learning
    accessed: 2026-12-26
  - id: s3
    title: "Streamline Automation with Table-Driven Trigger Management"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/eda-configuration-and-data-import/automate-tasks-with-table-driven-trigger-management-tdtm
    type: official-learning
    accessed: 2026-12-26
  - id: s4
    title: "Connect Students to Program Enrollments and Course Connections"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/constituent-management-in-eda/connect-students-to-program-enrollments-and-course-connections
    type: official-learning
    accessed: 2026-12-26
  - id: s5
    title: "Education Data Architecture (Managed Package) Data Model"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/data-models/guide/education-data-architecture-managed-package.html
    type: official-docs
    accessed: 2026-12-26
  - id: s6
    title: "Salesforce for Higher Ed"
    publisher: University of Michigan Information and Technology Services
    url: https://www.its.umich.edu/node/436255
    type: academic
    accessed: 2026-12-26
created: 2026-12-26
---

# Education Data Architecture

**Education Data Architecture (EDA)** is a data model for educational institutions, built with Salesforce.org partners and customers. It combines standard accounts and contacts with custom objects such as relationships and affiliations, and it tracks program and course enrollments.[^s1] EDA ships as a managed package of custom objects, fields and Apex code that Salesforce maintains. The package code can't be read inside an org, but its Apex is published in a GitHub repository.[^s6] Trailhead now flags EDA as the managed-package version of Agentforce Education (formerly Education Cloud). Since March 2023, new or migrating customers use the integrated platform solution instead of managed packages.[^s1]

## How the model works

**Accounts and contacts.** Contacts hold constituents such as students, faculty and alumni. Accounts act as containers for households, institutions, departments and academic programs.[^s2] The account model, along with contact information and addresses, is set in the People and Groups section of EDA Settings.[^s2]

**Programs and courses.** An academic program is an account with the Academic Program record type. A **Program Enrollment** is a junction object that links a contact to that program account.[^s4] A **Course Offering** is a specific run of a course in a term. A **Course Connection** links a contact to a course offering, by default as a Student or Faculty record type. You can add record types such as Teaching Assistant and mark one faculty member as primary.[^s4] Creating a course connection from a program enrollment fills in the enrollment lookup automatically.[^s4]

**Object inventory.** The Developer data model gallery lists 38 objects. Besides the standard Account, Contact, Lead, Opportunity and Case, these include Affiliation, Application, Attendance Event, Course, Course Offering Schedule, Credential, Education History, Facility, Plan Requirement, Program Plan, Relationship, Term, Test, Test Score, Time Block and Trigger Handler.[^s5] The entity relationship diagram groups them into standard objects, courses and enrollments, contact information and utilities. It joins them with lookup and master-detail relationships, and master-detail relationships cascade deletes.[^s2]

**EDA Settings.** Settings has five sections. People and Groups covers accounts, contacts and addresses. Affiliations covers default roles and statuses. Relationships covers reciprocal and auto-created relationships. Courses and Enrollments covers program plans and course connections, including the Plan Requirement Hierarchy. System covers errors and system tools.[^s2]

## Table-Driven Trigger Management

EDA's automation runs through **Table-Driven Trigger Management (TDTM)**, a framework for managing Apex triggers. Rows of the **Trigger Handler** custom object control how each packaged trigger behaves.[^s3] Built-in handlers create an account when a contact is saved without one, add the reciprocal record when a relationship is created, and copy a contact's address change to its account.[^s3]

Admins can switch handlers off while loading many thousands of records, integrating with outside systems or troubleshooting. They can register their own Apex class as a new handler, keeping one trigger per object. Checking **User-Managed** lets an admin take over a packaged handler and manage it themselves.[^s3] Trailhead advises that only system administrators should see the Trigger Handler tab.[^s3]

## Gotchas and when to use it

- Plan the student information system (SIS) integration early: fields such as Eligible to Enroll on a program enrollment are often set by the SIS.[^s4]
- Consider turning off TDTM handlers before loading many thousands of records, since each handler adds automation to every save.[^s3]
- Code, reports and integrations built on the package objects are tied to that schema, and Education Cloud uses its own objects.[^s5][^s1]

For a new implementation, Salesforce points customers to the integrated Agentforce Education platform rather than this package.[^s1] EDA still matters to architects because many institutions run on it, and because its objects are the source of a migration to Education Cloud.[^s1][^s6]

## Connections

EDA is a domain-specific **data architecture** for education.[^s2] Program Enrollment and Course Connection are classic **junction objects**, and its ERD shows the **lookup vs. master-detail** choice in action.[^s4][^s2] TDTM **implements** the **trigger framework pattern**, with handler order and activation stored as records rather than in code.[^s3] EDA is **replaced by** **Education Cloud** (Agentforce Education) for new and migrating customers.[^s1] Because it stores student enrollment records, US institutions need to weigh **FERPA**.[^s4] Its contact-and-account people model invites comparison with **contacts to multiple accounts** in core Salesforce.[^s2]

## Sources
[^s1]: Trailhead, "Kickstart Your Journey with Education Data Architecture". https://trailhead.salesforce.com/content/learn/modules/highered_heda_basics/highered_heda_basics_intro (accessed 2026-12-26)
[^s2]: Trailhead, "Explore EDA Settings and Understand Entity Relationship Diagrams". https://trailhead.salesforce.com/content/learn/modules/highered_heda_basics/get-comfortable-with-eda-settings-and-erd (accessed 2026-12-26)
[^s3]: Trailhead, "Streamline Automation with Table-Driven Trigger Management". https://trailhead.salesforce.com/content/learn/modules/eda-configuration-and-data-import/automate-tasks-with-table-driven-trigger-management-tdtm (accessed 2026-12-26)
[^s4]: Trailhead, "Connect Students to Program Enrollments and Course Connections". https://trailhead.salesforce.com/content/learn/modules/constituent-management-in-eda/connect-students-to-program-enrollments-and-course-connections (accessed 2026-12-26)
[^s5]: Salesforce Developers, "Education Data Architecture (Managed Package) Data Model". https://developer.salesforce.com/docs/platform/data-models/guide/education-data-architecture-managed-package.html (accessed 2026-12-26)
[^s6]: University of Michigan ITS, "Salesforce for Higher Ed". https://www.its.umich.edu/node/436255 (accessed 2026-12-26)
