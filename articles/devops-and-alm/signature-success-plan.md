---
id: kt:signature-success-plan
type: Product
title: Signature Success Plan
aliases: [Signature Success, Salesforce Signature Success, Signature Support, Signature Success Plans]
domain: devops-and-alm
summary: >-
  Salesforce's top-tier Success Plan, bought on top of Premier, that adds a designated Customer Success Manager,
  24/7 Proactive Monitoring with Smart Alerts, Key Event Management, architect reviews and the fastest support
  response times for business-stopping issues.
release: "Winter '27"
status: current
broader: [kt:salesforce-success-plans]
related: [kt:hypercare, kt:go-live-readiness-assessment, kt:release-management, kt:dora]
relations:
  - {predicate: hasPart, object: kt:proactive-monitoring}
  - {predicate: integratesWith, object: kt:salesforce-health-insights}
  - {predicate: contrastsWith, object: kt:trust-and-status-site}
sources:
  - id: s1
    title: "Explore the Signature Success Plan (Proactive Expertise for Improved Success)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/premier-success-plans/learn-about-success-managers-accelerators-and-admin-assist
    type: official-learning
    accessed: 2026-12-22
  - id: s2
    title: "Signature Success Plan"
    publisher: Salesforce
    url: https://www.salesforce.com/services/success-plans/overview/signature-success/
    type: official-docs
    accessed: 2026-12-22
  - id: s3
    title: "Salesforce Success Plans (datasheet)"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/pricing/datasheet-all-success-plans.pdf
    type: official-docs
    accessed: 2026-12-22
  - id: s4
    title: "Salesforce Success Plans: Support Levels & Options"
    publisher: Salesforce
    url: https://salesforce.com/ca/services/success-plans/compare-plans
    type: official-docs
    accessed: 2026-12-22
  - id: s5
    title: "See What's New with Customer Success (Winter '24 Release Highlights)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/ko/content/learn/modules/winter-24-release-highlights/see-whats-new-with-customer-success-winter-24
    type: official-learning
    accessed: 2026-12-22
  - id: s6
    title: "Introducing 24x7 Proactive Monitoring"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/introducing-proactive-monitoring-blog/
    type: official-blog
    accessed: 2026-12-22
created: 2026-12-22
---

# Signature Success Plan

Signature Success is the highest of Salesforce's three Success Plans. Standard comes with every license, Premier
adds expert guidance and faster support, and Signature includes everything in Premier and Standard plus a proactive
partnership with Salesforce experts.[^s1][^s4] Salesforce does not publish a list price: the Signature page says to
contact an account executive, and the plans datasheet describes Signature as an add-on on top of Premier.[^s2][^s3]
It can be bought for a subset of a customer's products, and some Signature-only services are available only for
select clouds.[^s2][^s3]

For an architect, the plan matters less as a contract and more as an operating capability: it supplies monitoring,
review and escalation paths that otherwise have to be designed and staffed by the customer or a partner.[^s1][^s2]

## What it includes

- **Customer Success Manager (CSM).** A designated CSM acts as a single point of contact and advocate, and Trailhead calls this the key difference between the three plans.[^s1]
- **Success Path and Success Reviews.** Signature gets up to four Success Reviews per year, against up to two for Premier, plus a Customer Success Score in the Help portal.[^s1][^s3][^s5]
- **Annual Technical Health Review.** A yearly analysis of the environment; since Winter '24 it covers architecture risk areas for Sales, Service and Platform.[^s1][^s5]
- **Specialized Architect Reviews.** Architect Design Reviews and Reliability Reviews, with Salesforce architects examining a design before or after it ships.[^s1][^s3]
- **Proactive Monitoring.** 24/7 monitoring of more than 50 implementation health metrics, with customized Smart Alerts and automatic support case creation.[^s2]
- **Key Event Management.** A team that prepares for and supports high-volume or high-risk moments such as holidays, go-lives and Salesforce releases.[^s1][^s2]
- **Developer Support.** Code reviews of up to 5,000 lines of custom code, against 200 lines in Premier.[^s1][^s3]
- **Training and other services.** Instructor-led courses at no extra cost, 35% off certifications, Agentforce Assist with a designated Agentforce Architect, and help with DORA incident obligations.[^s1][^s2]

## Support response times

All plans give case and incident support, but target response times differ by plan.[^s4] Standard responds within
two days during local business hours; Premier offers 24/7/365 support with a one-hour response for
business-stopping issues; Signature gives 24/7/365 support with 15-minute response times for business-stopping
issues and a dedicated emergency hotline.[^s3][^s2] Signature customers can also classify their own urgent cases as
Sev1.[^s1]

## How Proactive Monitoring works

Proactive Monitoring Engineers watch the customer's implementation, analyse the root cause when a Smart Alert fires,
and send diagnostics and prescriptive recommendations.[^s2] The service began in 2018 as a Success Cloud offering;
its launch post stressed that it diagnoses and advises rather than fixing the customer's code, and that
platform-wide incidents are reported on the Trust site instead.[^s6] Typical early examples were custom code
timeouts, stopped Marketing Cloud automations and slow batch jobs.[^s6] Coverage has grown since: Winter '24 added
an alert for degraded or long-running searches in Sales, Service and Platform clouds and opened Signature to
Marketing Cloud Personalization customers.[^s5]

## When to use it (and when not)

Signature fits orgs where downtime has a direct business cost: high-volume service centres, commerce peaks, regulated
firms that must show operational resilience, or programs with big go-lives.[^s1][^s2] It does not replace the
customer's own observability, release process or architecture governance. Monitoring covers selected health metrics,
and the engineers advise rather than change code, so teams still need their own logging, alerting and
release discipline.[^s2][^s6] Premier may be enough when one-hour response for critical issues and health checks
with expert coaching meet the need.[^s3][^s4]

## Connections

Signature Success is the top tier of `kt:salesforce-success-plans`.[^s1] It **has part** `kt:proactive-monitoring`,
the 24/7 alerting service.[^s2] It **integrates with** `kt:salesforce-health-insights`, which the Signature page
lists among its benefits for adoption and implementation health.[^s2][^s4] Its monitoring **contrasts with**
`kt:trust-and-status-site`, which reports platform-wide incidents rather than issues in one customer's
implementation.[^s6] Key Event Management relates it to `kt:go-live-readiness-assessment`, `kt:hypercare` and
`kt:release-management`, since it supports go-lives and Salesforce releases.[^s1][^s2] Its DORA support relates it
to `kt:dora`, the EU operational resilience regulation.[^s2]

## Sources

[^s1]: Trailhead, "Explore the Signature Success Plan". https://trailhead.salesforce.com/content/learn/modules/premier-success-plans/learn-about-success-managers-accelerators-and-admin-assist (accessed 2026-12-22)
[^s2]: Salesforce, "Signature Success Plan". https://www.salesforce.com/services/success-plans/overview/signature-success/ (accessed 2026-12-22)
[^s3]: Salesforce, "Salesforce Success Plans" datasheet. https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/pricing/datasheet-all-success-plans.pdf (accessed 2026-12-22)
[^s4]: Salesforce, "Salesforce Success Plans: Support Levels & Options". https://salesforce.com/ca/services/success-plans/compare-plans (accessed 2026-12-22)
[^s5]: Trailhead, "See What's New with Customer Success" (Winter '24). https://trailhead.salesforce.com/ko/content/learn/modules/winter-24-release-highlights/see-whats-new-with-customer-success-winter-24 (accessed 2026-12-22)
[^s6]: Salesforce Blog, "Introducing 24x7 Proactive Monitoring" (2018). https://www.salesforce.com/blog/introducing-proactive-monitoring-blog/ (accessed 2026-12-22)
