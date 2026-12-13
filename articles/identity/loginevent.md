---
id: kt:loginevent
type: StandardObject
title: LoginEvent
aliases: [LoginEvent object, LoginEventStream, Login Event, Login Forensics, real-time login event monitoring]
domain: identity
summary: >-
  The Real-Time Event Monitoring login event: LoginEventStream publishes each login as it happens, and the
  LoginEvent big object stores those events for SOQL investigation and Transaction Security policies. It needs
  Salesforce Shield or the Event Monitoring add-on.
release: "Winter '27"
status: current
broader: [kt:event-monitoring, kt:salesforce-identity]
related: [kt:login-history, kt:account-takeover, kt:session-management, kt:multi-factor-authentication]
relations:
  - {predicate: requiresLicense, object: kt:salesforce-shield}
  - {predicate: dependsOn, object: kt:big-objects}
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:transaction-security-policies}
  - {predicate: integratesWith, object: kt:pub-sub-api}
  - {predicate: integratesWith, object: kt:streaming-api}
sources:
  - id: s1
    title: "LoginEvent | Platform Events Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.262.0.platform_events.meta/platform_events/sforce_api_objects_loginevent.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "LoginEventStream | Platform Events Developer Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_logineventstream.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Learn the Core Concepts of Event Monitoring (Explore Core Concepts of Event Monitoring for Security)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/event-monitoring-basics/learn-the-core-concepts-of-event-monitoring
    type: official-learning
    accessed: 2026-12-13
  - id: s4
    title: "Introduction to Real-Time Event Monitoring"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2020/05/introduction-to-real-time-event-monitoring
    type: official-blog
    accessed: 2026-12-13
  - id: s5
    title: "An Introduction to Forensic Reconstruction of a Salesforce Security Incident"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/an-introduction-to-forensic-reconstruction-of-a-salesforce-security-incident/
    type: official-blog
    accessed: 2026-12-13
created: 2026-12-13
---

# LoginEvent

LoginEvent is the login record of Salesforce's Real-Time Event Monitoring. It comes as a pair. **LoginEventStream** is a streaming event that tracks user logins as they happen, available from API version 46.0.[^s2] **LoginEvent** is a big object that stores that stream's data, available from API version 36.0, and you query it for investigations.[^s1] Both need a Salesforce Shield or Event Monitoring add-on subscription, plus the View Real-Time Event Monitoring Data user permission.[^s1][^s2] Security teams use LoginEvent to investigate suspicious logins, an activity sometimes called login forensics. It complements the free Login History.

## How it works

Nothing is captured until an admin turns the event on. In Setup, Event Manager has a Login Event page with separate **Enable Streaming** and **Enable Storage** switches. An event that isn't enabled there doesn't appear in streams or in big object storage, even when the org is licensed.[^s3][^s4] Subscribers receive LoginEventStream on the `/event/LoginEventStream` channel through the Pub/Sub API or the Streaming API (CometD). Each stream message carries an EventIdentifier that matches its stored LoginEvent row.[^s2]

The stored record is rich. **EventIdentifier** is the primary key, and **EventDate** records the login time to the millisecond.[^s1] **LoginHistoryId** links the event to its LoginHistory and AuthSession records. **LoginKey** groups every event in one login session. SessionKey is often null, because the event is captured before a session exists.[^s1] Network fields include **SourceIp**, the first address to reach Salesforce, which may be a proxy. They also include **ForwardedForIp**, the X-Forwarded-For value (API 61.0+, up to 256 characters, not filled for OAuth or SSO logins).[^s1] **LoginGeoId** and the city, country, subdivision, postal code and latitude/longitude fields geolocate the IP, but Salesforce warns that their accuracy varies.[^s1] Other fields record the browser, platform, API type, TLS protocol and cipher suite, login type and URL, and the user, profile and role.[^s1]

Two fields support custom investigations. **AdditionalInfo** holds custom `x-sfdc-addinfo-*` HTTP headers as JSON: up to 30 field names, with values capped at 255 characters.[^s1] **RelatedEventIdentifier** links follow-on events when a login needs extra authentication, such as MFA.[^s1]

## Transaction Security

LoginEvent can drive a Transaction Security policy. Each evaluated event records the **PolicyId**, the **PolicyOutcome** and the **EvaluationTime** in milliseconds.[^s1] PolicyOutcome values include Block, NoAction, Notified, Error, metering outcomes, password failures and a family of TwoFA outcomes. These let you see whether a login was blocked, challenged or let through.[^s1] Salesforce's incident-reconstruction guide notes that a real-time event that triggers a policy fills in the policy outcome field.[^s5]

## Limits and gotchas

- **Querying is restricted.** LoginEvent supports only `describeSObjects()` and `query()`. WHERE filters may use EventDate alone or EventDate plus EventIdentifier, with `=`, `<`, `>`, `<=` and `>=` only.[^s1]
- **No `!=` or date functions.** Not-equals and date functions such as `CALENDAR_YEAR()` and `convertTimezone()` aren't supported, so filter by time range and then refine the results in your tool.[^s1]
- **Logins over the rate limit aren't tracked.** The LoginEvent page says this applies to all users. The LoginEventStream page says the stream also skips integration and internal users, so check both pages for your case.[^s1][^s2]
- **Retention isn't stated on the object reference.** Salesforce's 2020 introduction said stored real-time events were kept for six months, so confirm the current retention before you build a compliance process on it.[^s4]
- **Licensing.** Free editions include daily login event log files with one day of history. Real-Time Event Monitoring and Transaction Security need the add-on.[^s3]

## When to use it (and when not)

Use LoginEvent when you need to detect or block suspicious logins in real time, stream logins to a SIEM, or correlate a login with what the session did next. In Salesforce's sample investigation, a review of logins from unapproved IP addresses starts with login records. The Login Key then ties those logins to the API, report and query events that came after.[^s5] For routine troubleshooting without Shield, Login History is enough. For bulk analysis of past activity, event log files and event log objects give hourly logs and up to 30 days of history under the add-on.[^s3]

## Connections

LoginEvent is part of `kt:event-monitoring` and of the `kt:salesforce-identity` toolset, and it **requires** a `kt:salesforce-shield` or Event Monitoring licence.[^s1][^s3] Its LoginHistoryId field joins it to the free `kt:login-history`, and its LoginKey traces activity across `kt:session-management`.[^s1] Storage **depends on** `kt:big-objects`, which you query with restricted `kt:soql`.[^s1] The stream **integrates with** the `kt:pub-sub-api` and the `kt:streaming-api`.[^s2] It is **consumed by** `kt:transaction-security-policies`, which can block a login or require `kt:multi-factor-authentication`. It is the main evidence source for investigating `kt:account-takeover`.[^s1][^s5]

## Sources

[^s1]: Salesforce Developers, "LoginEvent | Platform Events Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.262.0.platform_events.meta/platform_events/sforce_api_objects_loginevent.htm (accessed 2026-12-13)
[^s2]: Salesforce Developers, "LoginEventStream | Platform Events Developer Guide". https://developer.salesforce.com/docs/atlas.en-us.platform_events.meta/platform_events/sforce_api_objects_logineventstream.htm (accessed 2026-12-13)
[^s3]: Trailhead, "Learn the Core Concepts of Event Monitoring". https://trailhead.salesforce.com/content/learn/modules/event-monitoring-basics/learn-the-core-concepts-of-event-monitoring (accessed 2026-12-13)
[^s4]: Salesforce Developers Blog, "Introduction to Real-Time Event Monitoring" (2020). https://developer.salesforce.com/blogs/2020/05/introduction-to-real-time-event-monitoring (accessed 2026-12-13)
[^s5]: Salesforce, "An Introduction to Forensic Reconstruction of a Salesforce Security Incident". https://www.salesforce.com/blog/an-introduction-to-forensic-reconstruction-of-a-salesforce-security-incident/ (accessed 2026-12-13)
