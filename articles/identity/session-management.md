---
id: kt:session-management
type: SecurityControl
title: Session Management
aliases: [Session Management page, AuthSession, AuthSession object, active user sessions, end user sessions, Auth.SessionManagement]
domain: identity
summary: >-
  The Setup page and underlying AuthSession object through which Salesforce exposes every active user session in
  an org, letting admins inspect session type, login type, source IP, parent session and expiry, and end a session
  so the user has to authenticate again.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity]
related: [kt:session-settings, kt:session-security-levels, kt:login-history, kt:login-flows, kt:oauth-token-revocation-and-introspection]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: instanceOf, object: kt:standard-objects}
  - {predicate: mitigates, object: kt:account-takeover}
  - {predicate: contrastsWith, object: kt:login-history}
  - {predicate: configuredVia, object: kt:session-settings}
sources:
  - id: s1
    title: "View User Session Information on the Session Management Page"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.security_user_session_info.htm&type=5
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "AuthSession | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_authsession.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "SessionManagement Class | Apex Reference Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apex/apex_class_Auth_SessionManagement.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s4
    title: "Session Security"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.security_overview_sessions.htm&amp=&type=5
    type: official-docs
    accessed: 2026-12-08
created: 2026-12-08
---

# Session Management

**Session Management** is the Salesforce Setup page (Setup > Quick Find > Session Management) that lists the active user sessions in an org, available in Lightning Experience and Salesforce Classic across all editions.[^s1] Admins can see every active session, while non-admin users see only their own.[^s1][^s4] The same data is exposed programmatically as the **AuthSession** standard object, which represents one individual user session and is available from API version 29.0.[^s2] Where **Session Settings** decides how long sessions live and how they are protected, Session Management is the operational view of the sessions that exist right now.

## What a session record shows

Each row on the page describes one session. The documented columns include the username and user type, the session type (for example UI, Content, API or Visualforce), the login type (for example Application, SAML or Portal), the source IP, created and updated timestamps, a Valid Until expiry, and geolocation fields such as city, country, subdivision, latitude and longitude.[^s1] A **Parent Session ID** links child sessions to the session that spawned them; Salesforce describes it as the parent's unique ID when the session has one.[^s1] Admins can build custom list views to filter sessions and add the geographic fields.[^s1] The page also lists sessions associated with JWT-based access tokens.[^s1]

On the AuthSession object, the matching fields include SessionType, LoginType, SessionSecurityLevel, ParentId, UsersId, SourceIp, LoginHistoryId, NumSecondsValid and IsCurrent, and the object supports query, retrieve, describe and delete calls but not updates.[^s2] Expiry is derived from the last modified time plus NumSecondsValid, and LoginHistoryId points to the most recent login that used or reused the session, which is how a session ties back to **Login History**.[^s2]

## Ending sessions

Selecting a session and clicking **Remove** ends it, and the user must log in again.[^s1] For most services the associated token is revoked immediately, but Salesforce warns that for some services revocation can take up to 30 minutes.[^s1] Because AuthSession supports delete, the same action can be scripted, for example to terminate every session belonging to a user whose credentials are suspected to be compromised.[^s2] Removal only forces a fresh login, so after a credential compromise it is typically paired with a password reset or with freezing the user.[^s1]

## Sessions from Apex

The `Auth.SessionManagement` Apex class works with the current session rather than the whole org. Its `getCurrentSession()` method returns a map of attributes for the running session (keys such as SessionId, SessionType, LoginType, ParentId, SourceIp and SessionSecurityLevel), and other methods finish login flows, raise the session to a higher security level, and check whether an IP address falls within a profile's or the org's allowed ranges.[^s3] Calls to `getCurrentSession()` from Apex test methods fail because no current session exists, so code that depends on it needs a test-time branch.[^s3]

## Limits and gotchas

- Closing a browser tab does not end a session; users must log out explicitly, otherwise the session lives until timeout.[^s4]
- The default session timeout is two hours of inactivity, configurable in Session Settings, and sessions can also expire when a major release takes effect.[^s4]
- Some token revocations after Remove can lag by up to 30 minutes, so do not assume instant cut-off for every service.[^s1]
- When a login flow enforces a concurrent-session limit of 1, a user whose session was just removed may need to wait a few minutes before logging in again.[^s1]
- AuthSession records cannot be edited; to change a session's security level, use step-up authentication or `Auth.SessionManagement.setSessionLevel`.[^s2][^s3]

## When to use it

Use Session Management for incident response (kill an attacker's live session after a credential compromise), for verifying where a user is signed in from, and for diagnosing why an integration or embedded app holds an unexpected child session.[^s1][^s2] For historical analysis of who logged in and when, Login History is the better tool, because AuthSession only holds sessions that are still active.[^s2]

## Connections

Session Management sits under **Salesforce Identity** as the runtime counterpart to **Session Settings**, which configures timeouts and protections, and to **Session Security Levels**, whose Standard or High Assurance value is recorded on each session.[^s4][^s2] It **contrasts with Login History**: one records past login attempts, the other the sessions those logins produced, linked through LoginHistoryId.[^s2] AuthSession is a **standard object queried with SOQL** and deleted through the API.[^s2] **Login flows** use the same Apex class to finish logins and set session levels.[^s3] Ending sessions **mitigates account takeover**, complementing **OAuth token revocation** for connected-app tokens.[^s1]

## Sources
[^s1]: Salesforce Help, "View User Session Information on the Session Management Page". https://help.salesforce.com/s/articleView?language=en_US&id=sf.security_user_session_info.htm&type=5 (accessed 2026-12-08)
[^s2]: Salesforce Developers, "AuthSession | Object Reference for the Salesforce Platform". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_authsession.htm (accessed 2026-12-08)
[^s3]: Salesforce Developers, "SessionManagement Class | Apex Reference Guide". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apex/apex_class_Auth_SessionManagement.htm (accessed 2026-12-08)
[^s4]: Salesforce Help, "Session Security". https://help.salesforce.com/s/articleView?language=en_US&id=sf.security_overview_sessions.htm&amp=&type=5 (accessed 2026-12-08)
