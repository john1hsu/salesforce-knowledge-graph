---
id: kt:use-any-api-auth-permission
type: SecurityControl
title: Use Any API Auth Permission
aliases: [Use Any API Auth, Use Any API Auth user permission, SOAP API login() restriction, Enable restricting SOAP API login() access]
domain: integration
summary: >-
  A Salesforce system permission that, once the org restricts SOAP API login(), decides which users may still
  authenticate with that username-and-password call; users without it get INSUFFICIENT_ACCESS. It is a stopgap
  for legacy integrations while login() heads to retirement in Summer '27.
release: "Winter '27"
status: current
broader: [kt:integration-security, kt:soap-api]
related: [kt:api-enabled-permission, kt:api-only-user-permission, kt:login-scope-header, kt:session-header, kt:external-client-apps, kt:oauth-2-0]
relations:
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: configuredVia, object: kt:profiles}
  - {predicate: contrastsWith, object: kt:use-any-api-client-permission}
  - {predicate: implements, object: kt:principle-of-least-privilege}
sources:
  - id: s1
    title: "login() (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login.html
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "Spring '26 Release Architect Highlights: Security, Stability, and Agents"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/spring-26-release-architect-highlights/
    type: official-blog
    accessed: 2026-12-28
  - id: s3
    title: "Authorization Through External Client Apps or Connected Apps and OAuth 2.0 (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-oauth-and-connected-apps.html
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "Salesforce Platform: Security Updates to the \"Use Any API Client\" Permission"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005228838&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-28
  - id: s5
    title: "Security and the API (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-concepts-security.html
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# Use Any API Auth Permission

**Use Any API Auth** is a system permission that gates the legacy SOAP API `login()` call. `login()` takes a username and password and returns a session ID, which made it the classic way for scripts and older integrations to sign in. Starting with API version 62.0 (Summer '26), an org can restrict `login()` to users who hold Use Any API Auth. Once that restriction is on, a `login()` attempt by anyone else fails with an `INSUFFICIENT_ACCESS` error.[^s1] The permission adds a control on top of the basic API gate: a user still needs **API Enabled** to call the API at all.[^s5]

## How it works

Two checkboxes on the **User Interface** page in Setup control the call. **Enable SOAP API login()** turns the call itself on or off. A second checkbox, *Enable restricting SOAP API login() access to users with the Use Any API Auth user permission*, limits the call to permission holders.[^s1] The developer guide says the restriction is on by default in new orgs. Existing orgs have to turn it on themselves.[^s1]

To let a user keep calling `login()`, an admin enables Use Any API Auth under **System Permissions** in a permission set and assigns the set to that user. A profile works too. The permission is required in new orgs, and in existing orgs only once the restriction is on.[^s1] It can be assigned only to users whose license supports it. The guide doesn't list which licenses qualify.[^s1]

This permission sits inside a broader retirement plan. For orgs created in Winter '26 or later, `login()` is disabled by default, and it is available only in API version 64.0 and earlier.[^s1] Salesforce says it is retiring SOAP API `login()` in the Summer '27 release.[^s1] Salesforce's Spring '26 architect highlights say the call won't be supported or available in versions 31.0 through 64.0 from Summer '27. They also note it is off by default in new orgs, including scratch orgs and sandboxes.[^s2]

## Limits and gotchas (Winter '27)

- Without the permission, a restricted `login()` returns `INSUFFICIENT_ACCESS` instead of a session.[^s1]
- Permission holders are still subject to the login rate limit of 3,600 `login()` calls per user per hour. Going over it returns "Login Rate Exceeded" and blocks the user for an hour.[^s1]
- A `login()` request body is limited to 10 KB.[^s1]
- The permission only buys time. Once `login()` retires in Summer '27, granting Use Any API Auth won't keep a password-based integration working.[^s1][^s2]
- Scripts that call `login()` in a new org, scratch org or sandbox fail unless an admin turns the call back on, which Salesforce discourages.[^s2]

## When to use it (and when not)

Grant Use Any API Auth only to the few integration or admin users whose legacy jobs still depend on `login()`, and only while you migrate them. That keeps the password-based sign-in path narrow, which follows least privilege.[^s1] For new work, Salesforce points clients to OAuth 2.0 through an **external client app** or a **connected app**.[^s3] The guide says creating new connected apps has been restricted since Spring '26 and recommends external client apps instead. Existing connected apps keep working.[^s3] The architect highlights also advise moving legacy integrations to OAuth-based sign-in and requiring external client apps for new ones.[^s2]

Don't confuse this permission with **Use Any API Client**. That permission concerns OAuth client apps: it bypasses API Access Control's allowlist of connected apps. Since December 2025, in orgs that use the allowlist, it no longer lets users self-authorize uninstalled connected apps.[^s4] Salesforce's guidance on Use Any API Client also warns against new integrations that rely on `login()`, and repeats the Summer '27 retirement.[^s4]

## Connections

Use Any API Auth is part of **integration security** and narrows how clients sign in to the **SOAP API**.[^s1] It is **configured via** **permission sets** and **profiles**, the two ways the guide gives for granting it.[^s1] It sits next to **API Enabled**, which every API user needs, and the **API Only User** permission.[^s5] It is related to the **LoginScopeHeader**, which changes how `login()` behaves, and the **SessionHeader**, which carries the session ID that `login()` returns.[^s1] It **contrasts with** **Use Any API Client**, a different permission for OAuth client apps.[^s4] Its replacements are **OAuth 2.0** with **external client apps**.[^s3] Granting it narrowly **implements** least privilege during the migration.[^s1]

## Sources

[^s1]: Salesforce Developers, "login()" (SOAP API Developer Guide). https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-login.html (accessed 2026-12-28)
[^s2]: Salesforce, "Spring '26 Release Architect Highlights: Security, Stability, and Agents". https://www.salesforce.com/blog/spring-26-release-architect-highlights/ (accessed 2026-12-28)
[^s3]: Salesforce Developers, "Authorization Through External Client Apps or Connected Apps and OAuth 2.0" (SOAP API Developer Guide). https://developer.salesforce.com/docs/platform/api/guide/sforce-api-oauth-and-connected-apps.html (accessed 2026-12-28)
[^s4]: Salesforce Help, "Salesforce Platform: Security Updates to the 'Use Any API Client' Permission". https://help.salesforce.com/s/articleView?id=005228838&language=en_US&type=1 (accessed 2026-12-28)
[^s5]: Salesforce Developers, "Security and the API" (SOAP API Developer Guide). https://developer.salesforce.com/docs/platform/api/guide/sforce-api-concepts-security.html (accessed 2026-12-28)
