---
id: kt:concurrent-session-limits
type: SecurityControl
title: Concurrent Session Limits
aliases: [concurrent user session limit, limit concurrent sessions, Concurrent User Session Limit policy, concurrent-sessions login flow, maximum sessions per user]
domain: identity
summary: >-
  Techniques for capping how many Salesforce sessions one user can hold at once, built from a login flow that counts
  the user's AuthSession records and blocks logins over the limit, or historically from a transaction security policy.
release: "Winter '27"
status: current
broader: [kt:session-management, kt:salesforce-identity]
related: [kt:login-flows, kt:transaction-security-policies, kt:session-settings, kt:login-history, kt:event-monitoring]
relations:
  - {predicate: configuredVia, object: kt:login-flows}
  - {predicate: configuredVia, object: kt:profiles}
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: mitigates, object: kt:account-takeover}
sources:
  - id: s1
    title: "Limit the Number of Concurrent Sessions with Login Flows (Salesforce Security Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.232.0.securityImplGuide.meta/securityImplGuide/security_login_flow_limit_concurrent_sessions.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "AuthSession | Object Reference for the Salesforce Platform"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_authsession.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "SessionManagement Class | Apex Reference Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_class_Auth_SessionManagement.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "Set Up Legacy Transaction Security (Salesforce Security Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.230.0.securityImplGuide.meta/securityImplGuide/security_transactions_setup.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s5
    title: "Create Transaction Security Policies (Trailhead: Enhanced Transaction Security)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/enhanced_transaction_security/enhanced_transaction_security_create
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Concurrent Session Limits

Salesforce has no single Setup checkbox that caps how many sessions a user may hold at the same time. Instead, a concurrent session limit is a control an admin assembles: the documented pattern is a login flow that counts the user's existing sessions at login and blocks the new login when the count would exceed a configured maximum.[^s1] Orgs use it to stop credential sharing, to enforce one-seat-one-person licensing intent, and to make a stolen password less useful while the real user is logged in.

## How the login-flow pattern works

Salesforce documents an unmanaged "concurrent-sessions" package that installs an Apex plug-in class named `SessionPlugin` and a flow that uses it; after installing, the admin connects the flow to one or more profiles so it runs for those users at login.[^s1]

- **Count**: the plug-in runs a SOQL query on `AuthSession` filtered by the logging-in user's `UsersId`, returning `Id`, `ParentId` and `SessionType`.[^s1]
- **Filter**: it counts only top-level sessions (`ParentId` is null) and skips temporary types such as `TempUIFrontdoor` and `InternalServiceCall`.[^s1]
- **Decide**: a Decision element compares the count to the limit, which defaults to 1 in the sample and can be changed by editing it.[^s1]
- **Block**: over the limit, the user sees a block screen and an Assignment sets the flow's `LoginFlow_ForceLogout` output to true, so the login never completes.[^s1]

`AuthSession` is the standard object that represents an individual user session in the org, available from API version 29.0; its fields include `UsersId`, `ParentId`, `SessionType`, `LoginType`, `SessionSecurityLevel`, `NumSecondsValid`, `IsCurrent` and `LoginHistoryId`.[^s2] Because it is queryable, a custom plug-in can count sessions any way the business needs, for example only UI sessions or only sessions from a given login type.[^s2]

## Limits and gotchas

- The sample blocks the *new* login; it does not offer to end the older sessions, so a user who forgot to log out elsewhere is locked out until that session ends.[^s1]
- With a limit of 1, a user whose old session was just ended or timed out may need to wait a few minutes, because obsolete session records are cleared periodically.[^s1]
- Salesforce recommends testing the flow with a dedicated test user and profile first, since a mistake can block real logins for everyone on that profile.[^s1]
- The `Auth.SessionManagement` Apex class exposes `getCurrentSession()` and login-flow helpers, but its `ignoreForConcurrentSessionLimit` method is reserved for internal Salesforce use, so custom code cannot rely on it.[^s3]
- Child sessions (for example Visualforce or content domains spawned from a UI login) share a parent; counting them would overstate how many places a user is signed in, which is why the sample excludes non-null `ParentId`.[^s1][^s2]

## The legacy transaction security policy

Enabling legacy transaction security created a sample policy called "Concurrent User Session Limit", and a preference could close the oldest session automatically when a user exceeded the maximum.[^s4] Without that preference, UI users were prompted to choose which sessions to end, while programmatic logins received a transaction security exception.[^s4] Salesforce stopped creating that sample policy in new orgs as of Spring '20, and legacy transaction security was scheduled for retirement as of Summer '20, with Enhanced Transaction Security as its replacement.[^s4]

Enhanced Transaction Security policies are built with Condition Builder or Apex and act on real-time events such as report exports, with actions like blocking the operation and emailing a chosen user.[^s5] The Trailhead unit on building them does not present a ready-made concurrent-session policy, so the login-flow pattern remains the documented way to cap sessions.[^s5][^s1]

## When to use it

Use a concurrent session limit when policy or licensing requires one human per login and other controls (MFA, login IP ranges, login hours) are already in place. Keep the limit above 1 if users legitimately work from a laptop and a phone at once, and pair it with clear messaging on the block screen. For investigating who held which sessions, query `AuthSession` alongside login history rather than relying on the flow.[^s1][^s2]

## Connections

- **Broader:** a specialization of `kt:session-management` (sessions are `AuthSession` records) within the `kt:salesforce-identity` toolset.[^s2]
- **configuredVia → Login Flows and Profiles:** the control is a login flow with an Apex plug-in, connected to the profiles whose users it should govern.[^s1]
- **queriedWith → SOQL:** the plug-in counts the user's sessions with a SOQL query over `AuthSession`.[^s1]
- **mitigates → Account Takeover:** blocking extra logins reduces how useful a stolen password is while the real user is signed in.[^s1]
- **related → Transaction Security Policies and Event Monitoring:** the legacy transaction security sample policy was the earlier way to cap sessions; Enhanced Transaction Security now acts on monitored events.[^s4][^s5]
- **related → Session Settings and Login History:** neighbouring controls; session timeouts end idle sessions that would otherwise count against the limit, and login history is the audit trail.[^s1][^s2]

## Sources

[^s1]: Salesforce Developers, "Limit the Number of Concurrent Sessions with Login Flows" (Salesforce Security Guide). https://developer.salesforce.com/docs/atlas.en-us.232.0.securityImplGuide.meta/securityImplGuide/security_login_flow_limit_concurrent_sessions.htm (accessed 2026-12-11)
[^s2]: Salesforce Developers, "AuthSession" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/api/sforce_api_objects_authsession.htm (accessed 2026-12-11)
[^s3]: Salesforce Developers, "SessionManagement Class" (Apex Reference Guide). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_class_Auth_SessionManagement.htm (accessed 2026-12-11)
[^s4]: Salesforce Developers, "Set Up Legacy Transaction Security" (Salesforce Security Guide). https://developer.salesforce.com/docs/atlas.en-us.230.0.securityImplGuide.meta/securityImplGuide/security_transactions_setup.htm (accessed 2026-12-11)
[^s5]: Trailhead, "Create Transaction Security Policies" (Enhanced Transaction Security). https://trailhead.salesforce.com/content/learn/modules/enhanced_transaction_security/enhanced_transaction_security_create (accessed 2026-12-11)
