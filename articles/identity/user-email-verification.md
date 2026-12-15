---
id: kt:user-email-verification
type: SecurityControl
title: User Email Verification
aliases: [user-level email verification, User Verified Email, Email Change Verification, async email verification]
domain: identity
summary: >-
  Salesforce's requirement that each user prove they own the email address on their user record, normally by
  clicking a link sent to it. Unverified users can't send email from Salesforce, and a changed address takes
  effect only after it is confirmed.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity]
related: [kt:user-management, kt:email-administration, kt:experience-cloud-identity, kt:password-reset, kt:sandbox-refresh]
relations:
  - {predicate: contrastsWith, object: kt:email-domain-verification}
  - {predicate: contrastsWith, object: kt:identity-verification}
  - {predicate: mitigates, object: kt:account-takeover}
  - {predicate: consumedBy, object: kt:organization-wide-email-addresses}
sources:
  - id: s1
    title: "Requirements to Send Email from Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.security_email_verification_requirements.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Email Verification Updates for Winter '26 Major Release"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005134857&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Disable 'Email Change Verification'"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000385107&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Summer '26: Changes to Email Verification and Password Reset Behavior After Sandbox Refresh"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005390303&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "UserManagement Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-class-system-usermanagement.html
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Experience Cloud: How to Verify the Email Address of an External User"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005237176&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# User Email Verification

**User email verification** is the check that a Salesforce user controls the email address on their user record. Every user must pass it before sending email from Salesforce, including users provisioned through single sign-on.[^s1] It is one of two layers: Salesforce also requires the *domain* of the address to be verified, and passing one layer does not satisfy the other.[^s1]

## How it works

Salesforce emails a verification link to the address, and the user clicks it to prove ownership.[^s5] The same idea protects later edits. With **email change verification**, a new address must be confirmed before the change takes effect.[^s3] If the user sets a separate return email address, that address needs its own verification.[^s1]

Admins have two ways to send the link:

- **One user at a time.** On the Users page in Setup, select the user and click **Verify** next to the email address.[^s2]
- **In bulk, with Apex.** `System.UserManagement.sendAsyncEmailConfirmation()` takes a user ID, an email template ID, an Experience Cloud site ID and a start URL. A null template sends Salesforce's default email, and a null site ID is for internal users. The user lands on the start URL with a success or error message in the query string.[^s5]

To see who is verified, check the **User Verified Email** field on the user detail page, add it to a Users list view, or query the `TwoFactorMethodsInfo` object.[^s5][^s6]

## Who must verify

The rule used to skip users created before November 1, 2016. Winter '26 extended it to them, so long-standing accounts can't send email until they verify.[^s2] Other account types differ:

- **Integration User, Security User and Platform Integration User** accounts are exempt and need no action.[^s2]
- **Automated Process and Guest User** accounts are covered by setting up an organization-wide email address for them.[^s2]
- **Shared senders** need verification too: organization-wide addresses, Email-to-Case routing addresses and Experience Cloud site senders.[^s1]

External users can verify in several ways. They can finish password setup from the site's welcome email, change their own address when the site requires confirmation, enter an emailed code at login, or click a link sent with Apex. An external user whose address stays unverified can face a code prompt at every login.[^s6] Customers and partners must also have a verified address before they can use passwordless login with an emailed one-time code.[^s5]

## Limits and gotchas

- **A live session is now required.** Since Summer '26, email changes complete only in a valid session, so clicking the link sends a logged-out user to the login page. SSO users should log in through their identity provider first, then click.[^s4]
- **Users without a password can get stuck.** For SSO-only users who can't start a session, Salesforce's steps are to set a password with `System.setPassword()`, have the user log in, change the address, then verify.[^s4]
- **Sandbox refreshes trigger it.** Removing the `.invalid` suffix from a user's address starts verification. Add key admins to the public group that preserves email addresses before you refresh.[^s4]
- **The Support opt-out has ended.** Salesforce set December 1, 2026 as the date to stop accepting cases to disable email change verification and to remove existing Support-configured settings. Admins manage the exception in Setup through Authorized Email Domains instead.[^s3]

## When to bypass it (and when not)

Leave verification on by default; Salesforce advises against turning off email change verification permanently.[^s3] The supported exception is an **authorized email domain** that bypasses user-level verification, meant for orgs where an admin or trusted integration already manages user emails. It affects only sending email from Salesforce, not account verification or login.[^s1] When many users are simply unverified, the bulk Apex method clears the backlog and keeps the control in place.[^s5]

## Connections

User email verification is part of **Salesforce Identity** and a routine task in **user management**, where admins send links and check status.[^s2] It **contrasts with** **email domain verification**, which proves that the org may send for a domain and not that a person owns a mailbox; both are prerequisites under **email administration**.[^s1] It also differs from **identity verification**, which challenges a person at login, although a verified address is what makes emailed codes usable for external users.[^s5] Confirming a new address before it takes effect helps **mitigate account takeover**: editing the field alone isn't enough to redirect a user's email to an address nobody has proven they own.[^s3] **Organization-wide email addresses** go through the same address check.[^s1] **Sandbox refresh** and **Experience Cloud identity** both have their own verification steps.[^s4][^s6]

## Sources

[^s1]: Salesforce Help, "Requirements to Send Email from Salesforce". https://help.salesforce.com/s/articleView?id=xcloud.security_email_verification_requirements.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-15)
[^s2]: Salesforce Help, "Email Verification Updates for Winter '26 Major Release". https://help.salesforce.com/s/articleView?id=005134857&language=en_US&type=1 (accessed 2026-12-15)
[^s3]: Salesforce Help, "Disable 'Email Change Verification'". https://help.salesforce.com/s/articleView?id=000385107&language=en_US&type=1 (accessed 2026-12-15)
[^s4]: Salesforce Help, "Summer '26: Changes to Email Verification and Password Reset Behavior After Sandbox Refresh". https://help.salesforce.com/s/articleView?id=005390303&language=en_US&type=1 (accessed 2026-12-15)
[^s5]: Salesforce Developers, "UserManagement Class (Apex Reference Guide)". https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-class-system-usermanagement.html (accessed 2026-12-15)
[^s6]: Salesforce Help, "Experience Cloud: How to Verify the Email Address of an External User". https://help.salesforce.com/s/articleView?id=005237176&language=en_US&type=1 (accessed 2026-12-15)
