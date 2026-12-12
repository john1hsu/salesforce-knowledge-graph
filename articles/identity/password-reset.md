---
id: kt:password-reset
type: Feature
title: Password Reset
aliases: [Salesforce password reset, Reset Password button, forgot password, Forgot Your Password, self-service password reset, Expire All Passwords, System.resetPassword]
domain: identity
summary: >-
  The ways a Salesforce user's password gets reset: an admin's Reset Password action in Setup, the user's own
  forgot-password link on the login page, an org-wide Expire All Passwords switch, and programmatic resets
  through Apex System methods and the SOAP API resetPassword() call.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity, kt:user-management]
related: [kt:password-policies, kt:multi-factor-authentication, kt:experience-cloud-identity, kt:single-sign-on-saml, kt:identity-verification]
relations:
  - {predicate: dependsOn, object: kt:password-policies}
  - {predicate: queriedWith, object: kt:soap-api}
  - {predicate: queriedWith, object: kt:apex}
  - {predicate: consumedBy, object: kt:experience-cloud-identity}
  - {predicate: mitigates, object: kt:account-takeover}
sources:
  - id: s1
    title: "Reset Passwords for Your Users"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.resetting_and_expiring_passwords.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "Reset Your Forgotten Password"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.retrieving_forgotten_passwords.htm&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Expire Passwords for All Users"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.expiring_passwords.htm&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "Troubleshoot Password Reset Issues in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000386502&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "System Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-methods-system-system.html
    type: official-docs
    accessed: 2026-12-12
  - id: s6
    title: "resetPassword() (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/apexcode/sforce_api_calls_resetpassword.htm
    type: official-docs
    accessed: 2026-12-12
created: 2026-12-12
---

# Password Reset

**Password reset** covers every route by which a Salesforce user ends up with a new password. There are four: an admin resets one or more users from Setup, users reset their own password through the forgot-password link, an admin expires every password in the org at once, or code resets a password through Apex or the SOAP API.[^s1][^s2][^s3][^s5][^s6] The rules on what a valid password looks like live in **password policies**. This article covers the reset mechanics themselves.

## Admin reset

Admins need the **Reset User Passwords and Unlock Users** permission, or the right to edit the user through the UI or API. In Setup they open Users, select one user (or every user shown), and click **Reset Password**.[^s1] The user gets an email with a link and instructions. A password set this way does not expire, but the user must change it at first login.[^s1] Some other effects are easy to miss:[^s1]

- Resetting a locked-out user's password also unlocks the account.[^s1]
- Only an admin can reset the password of a single sign-on user, and users may need to activate their device again afterwards.[^s1]
- A reset also replaces the user's security token and emails the new one. For API-only users it does not, unless the admin moves them briefly to a profile without the API-only permission.[^s1]
- Admin resets cannot be done from the Salesforce mobile app, and admins face no limit on how often they reset.[^s1]
- For internal users the reset verifies the email address; for external Experience Cloud users it does not.[^s1]

## Self-service: the forgot-password link

The self-service flow works in all editions. The user clicks the forgot-password link on the login page and enters a username, and Salesforce emails a reset link to the address in the user's personal settings.[^s2] The link expires within 24 hours of the request. After clicking it, the user proves their identity, through a multi-factor authentication challenge if they use MFA or a security question if not, and then sets a new password.[^s2] A missing or wrong security answer blocks the reset.[^s1]

Salesforce caps the flow: a user can request a reset through the link at most 10 times in an hour, and change the password through it at most 5 times in an hour, counting the whole procedure.[^s1]

## Expire All Passwords

**Expire All Passwords** in Setup makes every affected user reset at their next login. It needs the same Reset User Passwords and Unlock Users permission and is available in Professional, Enterprise, Performance, Unlimited, Developer and Database.com editions.[^s3] It reaches internal users and external Experience Cloud users, but not Self-Service portal users or users whose profiles have the Password Never Expires permission.[^s3] Users may also be asked to complete device activation.[^s3]

## Programmatic resets

In Apex, `System.resetPassword(userId, sendUserEmail)` resets a password and returns a `ResetPasswordResult`. When `sendUserEmail` is true, the user gets an email with a sign-on link, and at next login they must choose a new password.[^s5] `System.resetPasswordWithEmailTemplate` does the same with a named email template and is the documented choice for Experience Cloud external users.[^s5] `System.setPassword` sets a specific value without the forced change. Salesforce warns against exposing these methods to end users.[^s5]

The SOAP API `resetPassword()` call replaces a User's or SelfServiceUser's password with a temporary random value and returns it. The caller needs enough access rights to change that user's password, and the user is asked for a new password at login.[^s6]

## Gotchas

- **"Your password cannot be reset at this time"** usually means the one-day minimum password lifetime policy is on. Only one change is allowed per 24 hours, so wait or turn the policy off.[^s4]
- **Email link scanners** can open and use up the single-use reset link before the user does. Admins can enable the profile policy that stops forgot-password links expiring immediately.[^s4]
- A user who forgot their security answer cannot use the forgot-password link and must ask an admin.[^s4]

## Connections

Password reset is part of **Salesforce Identity** and of everyday **user management**.[^s1] It **depends on password policies**, which set the lifetime, lockout and link-expiry rules that shape every reset.[^s4] Its verification step uses **multi-factor authentication** and relates to **identity verification**.[^s2] Single sign-on users fall outside self-service, as described under **SAML single sign-on**.[^s1] **Experience Cloud identity** uses the template-based Apex reset for external users.[^s5] Resets are reached programmatically through **Apex** and the **SOAP API**.[^s5][^s6] Forcing org-wide expiry helps contain an **account takeover**.[^s3]

## Sources

[^s1]: Salesforce Help, "Reset Passwords for Your Users". https://help.salesforce.com/s/articleView?id=xcloud.resetting_and_expiring_passwords.htm&language=en_US&type=5 (accessed 2026-12-12)
[^s2]: Salesforce Help, "Reset Your Forgotten Password". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.retrieving_forgotten_passwords.htm&type=5 (accessed 2026-12-12)
[^s3]: Salesforce Help, "Expire Passwords for All Users". https://help.salesforce.com/s/articleView?language=en_US&id=sf.expiring_passwords.htm&type=5 (accessed 2026-12-12)
[^s4]: Salesforce Help, "Troubleshoot Password Reset Issues in Salesforce". https://help.salesforce.com/s/articleView?id=000386502&language=en_US&type=1 (accessed 2026-12-12)
[^s5]: Salesforce Developers, "System Class (Apex Reference Guide)". https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-methods-system-system.html (accessed 2026-12-12)
[^s6]: Salesforce Developers, "resetPassword() (SOAP API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api.meta/apexcode/sforce_api_calls_resetpassword.htm (accessed 2026-12-12)
