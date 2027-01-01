---
id: kt:performance-and-scalability-strategy
type: Concept
title: Performance and Scalability Strategy
aliases: [Salesforce performance strategy, scalability strategy, performance engineering strategy, scale strategy]
domain: architecture-practice
summary: >-
  The architect's plan for keeping a Salesforce solution fast as users, records and transactions grow: setting
  measurable performance targets, designing data and automation to avoid skew, locking and unselective work,
  proving the design with approved load tests in a full sandbox, and watching production with Scale Center.
release: "Winter '27"
status: concept
broader: [kt:non-functional-requirements, kt:solution-design-tradeoffs]
related: [kt:large-data-volumes, kt:data-skew, kt:record-locking, kt:lightning-experience-performance, kt:testing-strategy, kt:archiving-strategy]
relations:
  - {predicate: dependsOn, object: kt:scale-test}
  - {predicate: dependsOn, object: kt:scale-center}
  - {predicate: dependsOn, object: kt:integration-load-testing}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Introduction (Best Practices for Deployments with Large Data Volumes)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-introduction.html
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "General (Best Practices for Deployments with Large Data Volumes)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-best-practices-general.html
    type: official-docs
    accessed: 2027-01-01
  - id: s3
    title: "Salesforce Performance and Scale Test FAQs"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000230841
    type: official-docs
    accessed: 2027-01-01
  - id: s4
    title: "View and Compare Org Performance Metrics with Scale Center (Scale Center: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/scale-center-quick-look/view-and-compare-org-performance-metrics-with-scale-center
    type: official-learning
    accessed: 2027-01-01
  - id: s5
    title: "Load Test on the Salesforce Platform Using Scalability Products"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/02/load-test-on-the-salesforce-platform-using-scalability-tools
    type: official-blog
    accessed: 2027-01-01
  - id: s6
    title: "Empowering Admins: Build Org Scalability With New Scale Center Features"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2026/empowering-admins-build-org-scalability-with-new-scale-center-features
    type: official-blog
    accessed: 2027-01-01
created: 2027-01-01
---

# Performance and Scalability Strategy

A **performance and scalability strategy** is the part of a Salesforce solution design that says how fast the system must be, how much growth it must absorb, and how the team will prove and keep both. On a multitenant platform the architect cannot add hardware, so the strategy works on the levers the customer controls: how much data each operation touches, how records and ownership are distributed, when business rules and sharing run, and how the design is tested before go-live.[^s1][^s5] Salesforce describes large data volume as tens of thousands of users, tens of millions of records, or hundreds of gigabytes of record storage, and that scale is where weak designs first show.[^s1]

## Set measurable targets

Start from the non-functional requirements and turn them into numbers a test can check. Salesforce's load-testing guidance begins by agreeing on goals with stakeholders and choosing a repeatable, business-critical use case, then defining throughput and concurrency.[^s5] Its worked example sets a target of ten times normal throughput, such as moving from 5,000 to 50,000 cases per hour with no errors and no slowdown in response time.[^s5] Little's Law links the pieces: the user count needed equals total response, think and wait time multiplied by transactions per second.[^s5]

## Design for scale

- **Touch fewer records.** The large-data-volume guidance centers on reducing the records each process handles, through selective queries and by archiving or discarding data as fast as it arrives.[^s1]
- **Avoid skew.** Keep any one user from owning more than 10,000 records, and spread children so no parent has more than 10,000, to avoid heavy sharing calculations and slow deployments.[^s2]
- **Tier the data.** Spread data across objects and pull it on demand from another object or an external store; move long-term history into big objects, which keep steady performance from millions to billions of rows.[^s1][^s2]
- **Control bulk work.** Slow processes are usually bulk loads, integration updates and large extracts, so plan to defer or bypass business rules and sharing during loads and pick the most efficient operation.[^s1]
- **Cut unused overhead.** Scale Center's Search Insights flags objects that are indexed for search but never used, and turning that indexing off can speed up SOQL, DML, API and UI work.[^s6]

## Prove it before go-live

Load tests run only in sandboxes. A test at or below 120 requests per second needs approval from Salesforce Support at least one week ahead, while a test above 120 requests per second goes through the paid Scale Test add-on for full sandboxes.[^s3] A baseline of 50 users for at least 30 minutes usually needs no approval case.[^s3] Support advises parameterized URLs and credentials, no single sign-on or IP restrictions on test users, and five seconds of think time between requests.[^s3]

The developer blog adds practical steps: refresh the full-copy sandbox from production first, check the script with the Trial Accuracy Checker, and mock external systems at the top layer that calls Salesforce, such as the MuleSoft tier.[^s5] A row-lock storm on one or two records often means the script reuses a single record ID.[^s5] Salesforce Support does not design tests or interpret results, so the project team owns the analysis.[^s3]

## Watch it in production

Scale Center gives real-time metrics such as request time, app and database CPU time, concurrent Apex and UI errors, row-lock errors and callout errors, and lets teams compare two time windows, for example before and after a deployment.[^s4] Its Performance Analysis reports cover Apex, flows, governor limits, list views and reports, integrations and row locks.[^s4] The Trailhead module lists Unlimited Edition production and full-copy sandboxes, and a 2026 Salesforce blog says access has widened to Enterprise and Professional Editions and added on-demand insight reports.[^s4][^s6]

## Gotchas

- Unapproved tests may be throttled or blocked, and even approved ones can be throttled if they hurt the instance.[^s3]
- Salesforce does not hand over instance-wide metrics or server logs for a test window, so plan your own measurement.[^s3]
- An under-provisioned integration layer in the sandbox can fail the test for reasons unrelated to the org.[^s5]

## Connections

This strategy sits under `kt:non-functional-requirements` and `kt:solution-design-tradeoffs`, because speed and capacity are quality attributes traded against cost and complexity, and it is a task of the `kt:salesforce-architect`.[^s1] It draws on `kt:large-data-volumes`, `kt:data-skew` and `kt:archiving-strategy` for data design, and on `kt:record-locking` for concurrency.[^s1][^s2] It **depends on** `kt:scale-test` and `kt:integration-load-testing` for proof, and on `kt:scale-center` for diagnosis, which also feeds `kt:lightning-experience-performance` work.[^s3][^s5][^s6] Load tests belong in the wider `kt:testing-strategy`.[^s5]

## Sources

[^s1]: Salesforce Developers, "Introduction (Best Practices for Deployments with Large Data Volumes)". https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-introduction.html (accessed 2027-01-01)
[^s2]: Salesforce Developers, "General (Best Practices for Deployments with Large Data Volumes)". https://developer.salesforce.com/docs/platform/salesforce-large-data-volumes-bp/guide/ldv-deployments-best-practices-general.html (accessed 2027-01-01)
[^s3]: Salesforce Help, "Salesforce Performance and Scale Test FAQs", 2026. https://help.salesforce.com/HTViewSolution?id=000230841 (accessed 2027-01-01)
[^s4]: Trailhead, "View and Compare Org Performance Metrics with Scale Center". https://trailhead.salesforce.com/content/learn/modules/scale-center-quick-look/view-and-compare-org-performance-metrics-with-scale-center (accessed 2027-01-01)
[^s5]: Anand Vardhan, "Load Test on the Salesforce Platform Using Scalability Products", Salesforce Developers Blog, 2025. https://developer.salesforce.com/blogs/2025/02/load-test-on-the-salesforce-platform-using-scalability-tools (accessed 2027-01-01)
[^s6]: Ravi Raina, "Empowering Admins: Build Org Scalability With New Scale Center Features", Salesforce Admins Blog, 2026. https://admin.salesforce.com/blog/2026/empowering-admins-build-org-scalability-with-new-scale-center-features (accessed 2027-01-01)
