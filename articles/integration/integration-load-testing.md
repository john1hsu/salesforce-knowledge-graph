---
id: kt:integration-load-testing
type: Pattern
title: Integration Load Testing
aliases: [load testing Salesforce integrations, API load testing, integration performance testing, integration throughput testing]
domain: integration
summary: >-
  The practice of driving production-like API, event and middleware traffic at a Salesforce sandbox to prove that
  integrations meet throughput and response-time targets within platform limits, run under Salesforce's
  pre-approval rules for performance and scale tests.
release: "Winter '27"
status: concept
broader: [kt:testing-strategy, kt:integration-patterns]
related: [kt:scale-test, kt:scale-center, kt:sandbox-types, kt:integration-monitoring-and-alerting, kt:client-credentials-flow]
relations:
  - {predicate: governedBy, object: kt:api-request-limits}
  - {predicate: dependsOn, object: kt:multitenancy}
  - {predicate: dependsOn, object: kt:event-monitoring}
  - {predicate: mitigates, object: kt:record-locking}
  - {predicate: integratesWith, object: kt:mulesoft-anypoint-platform}
sources:
  - id: s1
    title: "Salesforce Performance and Scale Test FAQs (Knowledge Article)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000230841
    type: official-docs
    accessed: 2026-12-31
  - id: s2
    title: "Introduction to Performance Testing"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/09/introduction-to-performance-testing
    type: official-blog
    accessed: 2026-12-31
  - id: s3
    title: "Performance Testing on the Lightning Platform"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/09/performance-testing-on-the-lightning-platform
    type: official-blog
    accessed: 2026-12-31
  - id: s4
    title: "Load Test on the Salesforce Platform Using Scalability Tools"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2025/02/load-test-on-the-salesforce-platform-using-scalability-tools
    type: official-blog
    accessed: 2026-12-31
created: 2026-12-31
---

# Integration Load Testing

Integration load testing checks that the APIs, event streams and middleware connected to a Salesforce org keep up
with peak business volume. Instead of clicking through pages, the test fires scripted API requests at a sandbox and
measures throughput (units of work per time, such as records created per minute) and response time (time per
request).[^s2] Salesforce treats it as a controlled exercise on shared infrastructure: tests run within the same
platform limits as any customization, and pushing shared resources to find their breaking point is not
allowed.[^s2]

## Rules of engagement

Salesforce's Performance and Scale Test FAQs set the guardrails, measured in requests per second (RPS) of inbound
traffic.[^s1]

- **Sandbox only.** Scale tests are permitted only in sandboxes, and the 2020 guidance names a Full Copy sandbox as the place for performance tests.[^s1][^s2]
- **Two tiers.** Tests at or below 120 RPS are requested through Support's Limit, Activation, Permissions (LAP) process; tests above 120 RPS need the paid Scale Test add-on.[^s1]
- **Lead time.** File the LAP request at least one week before the test; requests without advance notice are denied unless marked urgent.[^s1]
- **What to submit.** The request lists the test plan, start and end times, sandbox Org ID, a tester contact, and the business case and justification.[^s1]
- **Small baselines.** Runs of 50 users or fewer, such as a 30-minute baseline, usually do not need case approval.[^s1]
- **Enforcement.** Unapproved tests can be throttled or blocked, and even approved tests can be throttled if they degrade the instance.[^s1]

Support monitors for service issues during the window but does not validate scripts, interpret results or provide
server logs for the test period.[^s1]

## How to build the test

**Workload model.** Start from real peak data. Scale Test's plan creation looks at 30 days of production peak
hours, and the 2025 guidance converts a peak "requests per 10 minutes" figure to RPS by dividing by 600.[^s4]
Little's Law then sizes virtual users from response, think and wait times multiplied by transactions per second;
the FAQ also suggests a five-second think time between requests.[^s4][^s1] A worked example sets the target at ten
times normal case volume with no errors and no slower responses.[^s4]

**Authentication.** Get an OAuth access token once before the run and reuse it, rather than logging in on every
call, which skews timings and can lock the user; run the traffic as a dedicated integration user, never a personal
login.[^s3] The FAQ adds that test users should have SSO turned off and no login IP range restrictions.[^s1]

**Scripts and data.** API tools such as JMeter must expose response codes, headers and payloads. Keep URLs and
credentials in one config file, and assert on the HTTP status plus a few key payload elements.[^s3] Reuse the same
data set across runs, and keep sandbox data volumes within an order of magnitude of production so query plans
behave alike.[^s3] Test users should carry realistic permissions, because sharing enforcement has a real cost.[^s3]

**External systems.** Map each integration touchpoint. Stub downstream APIs with responses built from real
production payloads. In a chained flow such as Salesforce to MuleSoft to a third party, mock at the layer that
talks to Salesforce directly. Size sandbox gateways and proxies like production so they are not the
bottleneck.[^s4]

## Reading the results

Run each scenario several times and report the mean, median and 95th percentile; take a single-user median as the
baseline, with no other traffic on the org.[^s2] Event Monitoring fields such as RUN_TIME, CPU_TIME and
DB_TOTAL_TIME, joined on REQUEST_ID, show where server time goes.[^s2] Scale Center's org performance views surface
row-lock, concurrent Apex and connection-pool errors. Row locks clustered on one or two records often point to a
script that reuses one record ID instead of a real platform problem.[^s4]

## Gotchas

- Platform and API limits still apply in a test, and exceeding them can trigger throttling, so check the Developer Limits reference first.[^s1][^s2]
- Approval does not mean the scripts are valid; correlation and parameterization errors are the tester's to find.[^s1][^s4]
- Don't automate a heavy test and declare a scalability verdict from one run; establish baselines and repeat.[^s2]

## Connections

Integration load testing is one tier of a `kt:testing-strategy` and applies the volume side of
`kt:integration-patterns`.[^s2] It is **governed by** `kt:api-request-limits` and **depends on**
`kt:multitenancy`, since shared infrastructure is why Salesforce requires pre-approval and throttles abusive
tests.[^s1][^s2] Above 120 RPS it is run with `kt:scale-test`, and `kt:scale-center` diagnoses the errors a run
exposes.[^s1][^s4] It runs in the Full Copy tier of `kt:sandbox-types` and **depends on** `kt:event-monitoring`
for server-side timings.[^s2] It **mitigates** `kt:record-locking` problems by surfacing row-lock hot spots before
go-live, and it **integrates with** `kt:mulesoft-anypoint-platform`, where downstream systems are mocked.[^s4] The
get-a-token-once guidance relates it to server-to-server OAuth such as `kt:client-credentials-flow`.[^s3] It is
also related to `kt:integration-monitoring-and-alerting`, which watches live traffic with the same Event Monitoring
data these tests read.[^s2]

## Sources

[^s1]: Salesforce Help, "Salesforce Performance and Scale Test FAQs" (Knowledge Article 000387059). https://help.salesforce.com/HTViewSolution?id=000230841 (accessed 2026-12-31)
[^s2]: Salesforce Developers Blog, "Introduction to Performance Testing" (2020). https://developer.salesforce.com/blogs/2020/09/introduction-to-performance-testing (accessed 2026-12-31)
[^s3]: Salesforce Developers Blog, "Performance Testing on the Lightning Platform" (2020). https://developer.salesforce.com/blogs/2020/09/performance-testing-on-the-lightning-platform (accessed 2026-12-31)
[^s4]: Salesforce Developers Blog, "Load Test on the Salesforce Platform Using Scalability Tools" (2025). https://developer.salesforce.com/blogs/2025/02/load-test-on-the-salesforce-platform-using-scalability-tools (accessed 2026-12-31)
