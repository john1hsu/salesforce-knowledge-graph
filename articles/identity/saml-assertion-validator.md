---
id: kt:saml-assertion-validator
type: Tool
title: SAML Assertion Validator
aliases: [Salesforce SAML Validator, SAML validator]
domain: identity
summary: >-
  A Setup tool on the Single Sign-On Settings page that checks a SAML assertion from an identity provider against the
  org's SAML SSO configuration and reports which requirement (timestamp, issuer, audience, recipient, subject,
  signature and so on) a failed login broke.
release: "Winter '27"
status: current
broader: [kt:single-sign-on-saml]
related: [kt:login-history, kt:saml-2-0, kt:federation-id, kt:certificate-and-key-management, kt:just-in-time-provisioning]
relations:
  - {predicate: partOf, object: kt:single-sign-on-saml}
sources:
  - id: s1
    title: "Troubleshoot SAML Assertion Errors"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.sso_saml_validation.htm&type=5
    type: official-docs
    accessed: 2026-12-10
  - id: s2
    title: "SAML Login Errors"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.sso_saml_validation_errors.htm&type=5
    type: official-docs
    accessed: 2026-12-10
  - id: s3
    title: "Review the Login History"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.sso_saml_login_history.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "How to Troubleshoot SSO Login Issues for a User in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005389422&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "Validate an Okta SAML Response Using the Salesforce SAML Validator"
    publisher: Okta Support
    url: https://support.okta.com/help/s/article/How-to-use-Salesforce-SAML-Validator-to-validate-your-SAML-response
    type: partner
    accessed: 2026-12-10
  - id: s6
    title: "SAML Security Cheat Sheet"
    publisher: OWASP Cheat Sheet Series
    url: https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html
    type: community
    accessed: 2026-12-10
created: 2026-12-10
---

# SAML Assertion Validator

The SAML Assertion Validator is a troubleshooting tool built into Salesforce's SAML single sign-on setup. When Salesforce acts as the service provider and a user's SSO login fails, an admin pastes the identity provider's assertion into the validator, and it walks through each requirement Salesforce enforces, reporting which ones passed and which failed.[^s1][^s2] It is reached from Setup by searching Quick Find for Single Sign-On Settings and clicking **SAML Assertion Validator**.[^s1]

## How it works

The validator accepts the assertion as plain XML, as base-64 encoded text, or deflated and then base-64 encoded.[^s1] After a recent failed login, Salesforce pre-fills the failed assertion where it can, though some errors prevent that.[^s1] If the org has more than one SAML configuration, the validator tries to detect the matching one; an admin can instead pick a configuration from the dropdown beside the auto-detect option.[^s1] Some errors halt validation early, so after fixing the first problems the admin should run it again to surface the rest.[^s1] Viewing the page requires View Setup and Configuration, and editing SSO settings requires both Customize Application and Modify All Data.[^s1]

When the assertion isn't pre-filled, it has to be captured from the browser. Okta's support guidance, for example, uses a SAML tracing browser tool to copy the SAML Response during an IdP- or SP-initiated login, then pastes it into the validator.[^s5][^s4]

## What it checks

Salesforce documents the checks in the order they appear on the results page:[^s2]

- **Status and statements**: the response status must be success, and an AuthenticationStatement must be present.[^s2]
- **Timestamps**: the assertion must arrive within five minutes of its timestamp, with three minutes of clock skew allowed either way; NotBefore and NotOnOrAfter must be defined and valid.[^s2]
- **Issuer, audience and recipient**: the issuer must match the configuration; the audience must match the configured Entity ID (default `https://saml.salesforce.com`); and the recipient must be the Salesforce login URL or the OAuth 2.0 token endpoint.[^s2]
- **Subject**: it must hold the Salesforce username or the user's Federation ID, depending on the configuration.[^s2]
- **Signature**: it must validate against the uploaded IdP certificate; the response signature is checked first, then the assertion's.[^s2]
- **Optional items**: Experience Cloud site URL, portal and organization IDs, and session security level.[^s2]

These mirror generic SAML hardening advice: OWASP recommends validating the IdP signature, keeping response lifetimes short, and detecting replayed messages.[^s6]

## Gotchas and when to use it

The validator only diagnoses assertion errors. The usual starting point is Login History, which keeps six months of logins and shows errors such as Issuer Mismatched or Assertion Invalid; that tells the admin whether to open the validator or fix the SSO configuration instead.[^s3][^s1] Login History error labels map onto validator checks, for instance Audience Invalid, Recipient Mismatched, Signature Invalid and Replay Detected, the last meaning an assertion ID was reused.[^s2]

Many failures are outside the assertion entirely. Salesforce's troubleshooting article lists a profile without Is Single Sign-On Enabled, a Federation ID that differs from the IdP identifier even in case or whitespace, and an expired IdP certificate as common causes.[^s4] Share validator results with the identity provider's admins, since most fixes happen on the IdP side.[^s1][^s4]

## Connections

- **Broader**: `kt:single-sign-on-saml`, the feature whose configuration the validator tests against; it is part of the same Setup page.[^s1]
- **Related**: `kt:login-history` is the triage step before the validator;[^s3] `kt:saml-2-0` defines the assertion elements being checked; `kt:federation-id` is one of the two accepted subject values;[^s2] `kt:certificate-and-key-management` covers the IdP certificate the signature check depends on;[^s4] and `kt:just-in-time-provisioning` relies on the same assertions to create or update users.

## Sources

[^s1]: Salesforce Help, "Troubleshoot SAML Assertion Errors." https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.sso_saml_validation.htm&type=5 (accessed 2026-12-10)
[^s2]: Salesforce Help, "SAML Login Errors." https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.sso_saml_validation_errors.htm&type=5 (accessed 2026-12-10)
[^s3]: Salesforce Help, "Review the Login History." https://help.salesforce.com/s/articleView?id=sf.sso_saml_login_history.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-10)
[^s4]: Salesforce Help, "How to Troubleshoot SSO Login Issues for a User in Salesforce." https://help.salesforce.com/s/articleView?id=005389422&language=en_US&type=1 (accessed 2026-12-10)
[^s5]: Okta Support, "Validate an Okta SAML Response Using the Salesforce SAML Validator." https://support.okta.com/help/s/article/How-to-use-Salesforce-SAML-Validator-to-validate-your-SAML-response (accessed 2026-12-10)
[^s6]: OWASP, "SAML Security Cheat Sheet." https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html (accessed 2026-12-10)
