---
id: kt:security-token
type: SecurityControl
title: Security Token
aliases: [user security token, Salesforce security token, Reset My Security Token, API security token, password plus security token]
domain: identity
summary: >-
  A case-sensitive alphanumeric key that Salesforce generates for each user and emails to them; API and desktop
  client logins from outside trusted IP ranges append it to the password unless the user has MFA for API logins.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity]
related: [kt:password-reset, kt:username-password-flow, kt:integration-security, kt:login-history, kt:user-management]
relations:
  - {predicate: dependsOn, object: kt:login-ip-ranges-and-trusted-ip-ranges}
  - {predicate: alternativeTo, object: kt:multi-factor-authentication}
  - {predicate: consumedBy, object: kt:soap-api}
sources:
  - id: s1
    title: "Security and the API (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_concepts_security.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Reset Your Security Token"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000003783
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Unable to see the Reset Security Token option"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewSolution?id=000182450
    type: official-docs
    accessed: 2026-12-13
created: 2026-12-13
---

# Security Token

A **security token** is a key that Salesforce generates for a user and uses as an extra secret on logins that do not go through the browser.[^s1] Salesforce Help describes it as a case-sensitive alphanumeric code.[^s2] A user who connects through a desktop client or the API from an IP address outside the company's trusted IP range adds the token to the end of the password, or types it into a separate field when the client app offers one.[^s2] For example, a user whose password is `mypassword` and whose token is `XXXXXXXXXX` enters `mypasswordXXXXXXXXXX` in the password field.[^s1]

## How it works

Salesforce never displays the token in the UI. A user gets a new one by changing their password or by running **Reset My Security Token** from their personal settings, and Salesforce then emails the new token to the address on the user record.[^s1] The token stays valid until the user resets it, changes the password, or has the password reset by an admin.[^s1] Because a password change automatically resets the token, integrations that log in with a stored "password plus token" string break after every password change until the new token is added.[^s1]

When an API or client login arrives, Salesforce runs its checks in order. Login hours come first. Then, if the user has the **Multi-Factor Authentication for API Logins** permission and a connected authenticator app, the user must add a time-based code from that app instead of the token. Sending the standard token in that case returns an error.[^s1] Next come any profile login IP range restrictions. Only if the profile has none does Salesforce check whether the IP address is on the org's trusted list or the device is recognised, and the token requirement applies to logins that pass neither check.[^s1] Salesforce advises getting a token from a trusted network before you first log in from a new IP address.[^s1]

## Limits and gotchas

- **Hidden reset option.** The Reset My Security Token page does not appear when the user's profile has login IP ranges. Admins must remove the profile's IP ranges to bring the option back.[^s3]
- **API-only users.** When an admin resets the password of a user with the API Only User permission, no new token is emailed. The fix is to move the user briefly to a profile without that permission, reset the token, and move them back.[^s1]
- **Licenses that can't reset.** Users with Chatter External or Chatter Free licenses cannot reset a security token at all.[^s3]
- **Network Access missing.** If Network Access doesn't show under Security Controls, Salesforce Support must turn on the org's login challenge and API-token login settings.[^s3]

## When to use it (and when not)

The token is a legacy safeguard for clients that send a username and password directly, such as API logins and desktop client apps.[^s1][^s2] Storing a password plus token in an integration ties that integration to one user's password, and any password change silently breaks it.[^s1] Most new integrations should avoid this pattern. Trusted IP ranges remove the token requirement for fixed corporate networks, and MFA for API logins replaces the token with a one-time code from an authenticator app.[^s1][^s2]

## Connections

The token is part of **Salesforce Identity** login security.[^s1] It **depends on login IP ranges and trusted IP ranges**: trusted ranges decide when the token is needed, and profile ranges hide the reset option.[^s1][^s3] It is an **alternative to multi-factor authentication** codes for API logins, which take its place when the MFA for API Logins permission is set.[^s1] It is consumed by **SOAP API** logins, and the **OAuth username-password flow** likewise expects it appended to the password.[^s1] A **password reset** or password change also resets the token, and **user management** choices such as the API Only permission or Chatter licenses change whether a user can get a new one.[^s1][^s3] The related **integration security** and **login history** nodes cover hardening and auditing these logins.

## Sources
[^s1]: Salesforce Developers, "Security and the API (SOAP API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_concepts_security.htm (accessed 2026-12-13)
[^s2]: Salesforce Help, "Reset Your Security Token". https://help.salesforce.com/HTViewSolution?id=000003783 (accessed 2026-12-13)
[^s3]: Salesforce Help, "Unable to see the Reset Security Token option". https://help.salesforce.com/HTViewSolution?id=000182450 (accessed 2026-12-13)
