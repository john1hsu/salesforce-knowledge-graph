---
id: kt:salesforce-success-plans
type: Product
title: Salesforce Success Plans
aliases: [Success Plans, Salesforce support plans, Standard Success Plan, Premier Success Plan, Salesforce support tiers]
domain: devops-and-alm
summary: >-
  Salesforce's tiered customer-support and success offering (Standard, Premier and Signature) that sets each
  org's support channels, hours and target response times by severity level, plus coaching, developer support
  and proactive services at the higher tiers.
release: "Winter '27"
status: current
broader: [kt:application-lifecycle-management, kt:salesforce-governance]
related: [kt:trailhead, kt:hypercare, kt:go-live-readiness-assessment, kt:release-management]
relations:
  - {predicate: hasPart, object: kt:signature-success-plan}
  - {predicate: hasPart, object: kt:proactive-monitoring}
  - {predicate: integratesWith, object: kt:salesforce-health-insights}
sources:
  - id: s1
    title: "Premier Success Plans: Resolve Issues Fast with Premier Support"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/premier-success-plans/resolve-issues-fast-with-premier-support
    type: official-learning
    accessed: 2026-12-24
  - id: s2
    title: "Premier Success Plans: Get Started with Your Premier Success Plan"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/premier-success-plans/get-started-with-your-premier-success-plan
    type: official-learning
    accessed: 2026-12-24
  - id: s3
    title: "Salesforce Success Plans"
    publisher: Salesforce
    url: https://www.salesforce.com/services/success-plans/
    type: official-docs
    accessed: 2026-12-24
  - id: s4
    title: "Salesforce Success Plans (datasheet)"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/pricing/datasheet-all-success-plans.pdf
    type: official-docs
    accessed: 2026-12-24
  - id: s5
    title: "Standard Success Plan"
    publisher: Salesforce
    url: https://www.salesforce.com/services/success-plans/standard/
    type: official-docs
    accessed: 2026-12-24
  - id: s6
    title: "Standard Success Plan (service description, 2020-08)"
    publisher: Salesforce
    url: https://www.salesforce.com/assets/pdf/misc/salesforce_standardplan.pdf
    type: official-docs
    accessed: 2026-12-24
created: 2026-12-24
---

# Salesforce Success Plans

Salesforce Success Plans are the tiers of support and customer-success services that come with, or are bought on top of, a Salesforce subscription. There are three levels: **Standard**, **Premier** and **Signature**.[^s4] The plan an org holds decides how fast Salesforce Support answers a case, through which channels, at what hours, and which extra services (coaching, code review, monitoring) the customer can draw on.[^s1][^s3] For an architect, the plan is part of the operating model: it shapes incident response, go-live support and how much expert help the team can count on.

## The three tiers

**Standard** is included with all licenses.[^s3] It bundles self-service resources — Trailhead, the Trailblazer Community, knowledge articles, documentation, release notes and Salesforce Help — with technical support from certified engineers.[^s5] Trailhead adds that the 24/7 Help Agent is part of this baseline and that Standard comes automatically with every product.[^s2] The older Standard service description says support is provided at no additional charge for included products and runs on weekdays in local business hours.[^s6]

**Premier** is included with Core, Advanced and Max licenses, according to the current plans page.[^s3] It adds 24/7 support for business-stopping issues, a one-hour response target, 1-to-1 Expert Coaching and onboarding help.[^s3] Trailhead lists further Premier benefits: Developer Support with review of up to 200 lines of code, up to two Success Reviews a year scored on adoption, expertise and technical health, and 25% off Salesforce courses and certifications.[^s1]

**Signature** is priced through the account executive.[^s3] It layers on a designated Customer Success Manager, Proactive Monitoring, Key Event Management, Salesforce Health Insights and the fastest response times, with 24/7 help including weekends and holidays.[^s3] Its details are covered in the Signature Success Plan node.

## Severity levels and response targets

Support cases are classed into four severity levels. Level 1 is business-stopping with no acceptable workaround; Level 2 is key business-impacting with no workaround; Levels 3 and 4 cover issues with workarounds or lower impact.[^s1] Trailhead gives these target initial response times:[^s1]

- Level 1: Signature 15 minutes (updates every 30 minutes, 24x7); Premier 1 hour (24x7); Standard 2 days.[^s1]
- Level 2: Signature 1 hour (24x7); Premier 2 hours (24x7); Standard 2 days.[^s1]
- Level 3: Signature and Premier 4 hours in local business hours; Standard 2 days.[^s1]
- Level 4: Signature and Premier 8 hours in local business hours; Standard 2 days.[^s1]

Standard's two-day target is measured in local business hours at every level.[^s1] The Standard service description also asks customers to log Level 1 issues by phone and lower levels through the Help portal.[^s6]

## Pricing and how plans are bought

The current web pages give no list price for Premier or Signature; they say Premier is included with certain license editions and that Signature pricing comes from the account team.[^s3] The plans datasheet lists Standard as included and Signature as custom, and shows a figure of 30% of net for the paid Premier tier.[^s4] Because these terms vary by contract, confirm the plan and its entitlements in the order form rather than assuming them.

## Architect's view: when the tier matters

- **Go-live and hypercare:** a Level 1 incident during cutover gets a one-hour target on Premier but two business days on Standard, which changes how much in-house support the rollout plan must carry.[^s1]
- **Custom code:** Developer Support and code review come with Premier, not Standard, so teams with heavy Apex should know whether they have it.[^s1][^s4]
- **Health and monitoring:** periodic health checks and Success Reviews (Premier) and 24/7 Proactive Monitoring (Signature) feed operational governance and release planning.[^s1][^s4]
- **Skills:** Trailhead and Expert Coaching sessions give the team guided learning alongside its own delivery work.[^s2][^s3]

## Connections

Success Plans sit under **application lifecycle management** and **Salesforce governance**, because the support tier is an operational decision that frames incident handling, releases and post-launch care.[^s1][^s3] The plan family **has part** the **Signature Success Plan**, its top tier, and **Proactive Monitoring**, a Signature service.[^s3] It **integrates with** **Salesforce Health Insights**, offered at the Signature level.[^s3] It is **related** to **Trailhead**, the learning platform every tier includes, and to **hypercare**, **go-live readiness assessments** and **release management**, where response targets and coaching matter most.[^s1][^s2]

## Sources

[^s1]: Trailhead, "Premier Success Plans: Resolve Issues Fast with Premier Support". https://trailhead.salesforce.com/content/learn/modules/premier-success-plans/resolve-issues-fast-with-premier-support (accessed 2026-12-24)
[^s2]: Trailhead, "Premier Success Plans: Get Started with Your Premier Success Plan". https://trailhead.salesforce.com/content/learn/modules/premier-success-plans/get-started-with-your-premier-success-plan (accessed 2026-12-24)
[^s3]: Salesforce, "Salesforce Success Plans". https://www.salesforce.com/services/success-plans/ (accessed 2026-12-24)
[^s4]: Salesforce, "Salesforce Success Plans" datasheet. https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/pricing/datasheet-all-success-plans.pdf (accessed 2026-12-24)
[^s5]: Salesforce, "Standard Success Plan". https://www.salesforce.com/services/success-plans/standard/ (accessed 2026-12-24)
[^s6]: Salesforce, "Standard Success Plan" service description (2020-08). https://www.salesforce.com/assets/pdf/misc/salesforce_standardplan.pdf (accessed 2026-12-24)
