---
id: kt:threat-detection
type: SecurityControl
title: Threat Detection
aliases: [Salesforce Threat Detection, Threat Detection app, anomaly detection events, SessionHijackingEvent, CredentialStuffingEvent, ReportAnomalyEvent, ApiAnomalyEvent, GuestUserAnomalyEvent, LoginAnomalyEvent, UniversalAnomalyEvent]
domain: security-and-sharing
summary: >-
  The Real-Time Event Monitoring capability that uses statistical and machine-learning methods to flag session
  hijacking, credential stuffing and unusual report, API, login or guest user activity, publishing each finding as
  an event that teams can stream, store and triage. Needs Salesforce Shield or the Event Monitoring add-on.
release: "Winter '27"
status: current
broader: [kt:event-monitoring, kt:salesforce-shield]
related: [kt:loginevent, kt:session-management, kt:guest-user-record-access, kt:continuous-monitoring]
relations:
  - {predicate: requiresLicense, object: kt:salesforce-shield}
  - {predicate: dependsOn, object: kt:event-monitoring}
  - {predicate: mitigates, object: kt:account-takeover}
  - {predicate: mitigates, object: kt:data-breach-risk}
  - {predicate: integratesWith, object: kt:pub-sub-api}
  - {predicate: consumedBy, object: kt:transaction-security-policies}
  - {predicate: consumedBy, object: kt:security-center}
sources:
  - id: s1
    title: "View Events and Provide Feedback"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.real_time_em_td_ui_view_and_feedback.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Review Threat Detection Events"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.security_center_threat_detection_events.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "An Architect's Guide to Event Monitoring"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/architect-guide-event-monitoring/
    type: official-blog
    accessed: 2026-12-17
  - id: s4
    title: "SessionHijackingEvent (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_sessionhijackingevent.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "CredentialStuffingEvent (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_credentialstuffingevent.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "ReportAnomalyEvent (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_reportanomalyevent.htm
    type: official-docs
    accessed: 2026-12-17
  - id: s7
    title: "UniversalAnomalyEvent (Platform Events Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/platform-events/guide/sforce-api-objects-universalanomalyevent.html
    type: official-docs
    accessed: 2026-12-17
  - id: s8
    title: "Get to Know Real-Time Events and Transaction Security"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/realtime-event-monitoring/get-to-know-realtime-events-and-transaction-security
    type: official-learning
    accessed: 2026-12-17
created: 2026-12-17
---

# Threat Detection

Threat Detection is the analytical layer of Real-Time Event Monitoring. Ordinary events record what a user did; Threat Detection applies statistical and machine-learning methods to that activity and raises a separate event when something looks like an attack.[^s2] Salesforce's architect guide counts six anomaly events alongside 14 user-activity events in the real-time stream.[^s3] It is a detective control: in most cases it tells you where to look, and your team decides what to do next.

## What it detects

- **Session hijacking.** Compares browser fingerprints within one session to infer whether someone else is using a stolen session identifier. A deviation score of 0.8 or more indicates two different browsers active in the same session.[^s4]
- **Credential stuffing.** Records a successful login made during an identified attack that replays stolen credentials at scale. Its score is always 1, so it can't be used for ranking.[^s5]
- **Report anomaly.** Flags unusual report runs or exports, including unsaved reports, using features such as row count, column count, day of week and user agent.[^s6] The guide describes a 90-day baseline of each user's reporting activity.[^s3]
- **API, login and guest user anomalies.** Each publishes its own event: `ApiAnomalyEvent`, `LoginAnomalyEvent` and `GuestUserAnomalyEvent`.[^s3]

A newer object, `UniversalAnomalyEvent` (API version 66.0 and later), puts these separate anomalies into one schema, with an `AnomalySubType` picklist naming the kind of threat.[^s7]

## How it works

**Reading a finding.** For report anomalies, `Score` runs from 0 to 1, where a high value means activity unlike the user's norm. `SecurityEventData` holds JSON that lists the contributing features and each one's percentage contribution, and `Summary` states the finding in words.[^s6] For session hijacking, the JSON instead pairs previous and current values, such as user agent, IP address, platform and screen.[^s4]

**Streaming and storage.** Flows, Pub/Sub API and the CometD-based Streaming API can subscribe to channels such as `/event/SessionHijackingEvent`; Apex triggers are not among the listed subscribers.[^s4] Admins turn on storage per event in Event Manager. Threat Detection events are then kept in standard objects for six months, whereas other real-time events go to big objects.[^s3]

**Triage.** The Threat Detection app lists stored events by type. Reviewers open an event to see its date, score and summary, then record feedback as Malicious, Suspicious, Not a Threat or Unknown.[^s1]

**Response.** The guide says credential stuffing leads to an identity challenge and a required password reset, and that session hijacking leads to a terminated session and required MFA. Report anomalies get no automated remediation, so the customer must investigate.[^s3]

## Limits and gotchas

- **Licence and permissions.** The event objects need the Shield or Event Monitoring add-on plus the View Real-Time Event Monitoring Data user permission.[^s4] The app uses a separate View Threat Detection Events permission.[^s1]
- **Hidden app.** The Threat Detection app isn't visible by default; an admin must expose it to users first.[^s1]
- **Not instant.** The models need processing time, so an event's creation date trails its detection date.[^s4] In Security Center, the gap between occurrence and observation can be up to one day.[^s2]
- **One feedback record.** An event accepts a single feedback entry and a second attempt fails; edit the existing one if your assessment changes.[^s1]
- **Asynchronous reports.** Session fields such as `SessionKey`, `LoginKey` and `SourceIp` aren't captured for reports run through asynchronous operations, which weakens correlation.[^s6]

## When to use it (and when not)

Use Threat Detection when fixed thresholds miss the risk: a large export may be routine for one analyst and alarming for another. Where the rule is clear in advance, a transaction security policy is the better fit, because it can block the operation or demand two-factor authentication in near real time.[^s8] The two combine, since Trailhead lists several threat events, including report anomaly and session hijacking, as usable in policies.[^s8] Given the processing delay, don't rely on a threat event to stop the first suspicious action.[^s4]

For several orgs, Security Center's Threat Detection page aggregates findings from connected tenants and can alert when event counts rise. It needs its own add-on licence, requires streaming to be enabled for the events, and keeps the information for six months.[^s2]

## Connections

Threat Detection is **part of Event Monitoring** and **requires** a Shield or Event Monitoring licence.[^s1] It **mitigates account takeover** by surfacing stolen credentials and sessions,[^s4][^s5] and **data breach risk** by surfacing unusual report activity.[^s6] Its events **integrate with Pub/Sub API**, which can carry them to external monitoring tools,[^s4] and are **consumed by transaction security policies** and **Security Center**.[^s2][^s8] It relates to **LoginEvent**, **session management** and **guest user record access**, because logins, sessions and guest activity are what its models watch.[^s3]

## Sources

[^s1]: Salesforce Help, "View Events and Provide Feedback". https://help.salesforce.com/s/articleView?id=xcloud.real_time_em_td_ui_view_and_feedback.htm&type=5 (accessed 2026-12-17)
[^s2]: Salesforce Help, "Review Threat Detection Events". https://help.salesforce.com/s/articleView?id=xcloud.security_center_threat_detection_events.htm&language=en_US&type=5 (accessed 2026-12-17)
[^s3]: Salesforce Blog, "An Architect's Guide to Event Monitoring". https://www.salesforce.com/blog/architect-guide-event-monitoring/ (accessed 2026-12-17)
[^s4]: Salesforce Developers, "SessionHijackingEvent (Platform Events Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_sessionhijackingevent.htm (accessed 2026-12-17)
[^s5]: Salesforce Developers, "CredentialStuffingEvent (Platform Events Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_credentialstuffingevent.htm (accessed 2026-12-17)
[^s6]: Salesforce Developers, "ReportAnomalyEvent (Platform Events Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_reportanomalyevent.htm (accessed 2026-12-17)
[^s7]: Salesforce Developers, "UniversalAnomalyEvent (Platform Events Developer Guide)". https://developer.salesforce.com/docs/platform/platform-events/guide/sforce-api-objects-universalanomalyevent.html (accessed 2026-12-17)
[^s8]: Trailhead, "Get to Know Real-Time Events and Transaction Security". https://trailhead.salesforce.com/content/learn/modules/realtime-event-monitoring/get-to-know-realtime-events-and-transaction-security (accessed 2026-12-17)
