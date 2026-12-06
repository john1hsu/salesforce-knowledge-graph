---
id: kt:social-sign-on
type: Feature
title: Social Sign-On
aliases: [social login, social single sign-on, log in with Facebook or Google, social SSO]
domain: identity
summary: >-
  The Salesforce Identity capability that lets users, usually customers on an Experience Cloud site, log in with an
  existing account from a provider such as Google, Facebook, LinkedIn or X, by configuring an authentication provider
  that makes Salesforce trust the provider's verification and map the login to a Salesforce user.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity, kt:experience-cloud-identity]
related: [kt:openid-connect-authentication-providers, kt:custom-authentication-providers, kt:headless-identity, kt:external-identity-license, kt:proof-key-for-code-exchange]
relations:
  - {predicate: dependsOn, object: kt:registration-handler}
  - {predicate: dependsOn, object: kt:my-domain}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: contrastsWith, object: kt:single-sign-on-saml}
  - {predicate: integratesWith, object: kt:multi-factor-authentication}
sources:
  - id: s1
    title: "Set Up Social Sign-On | Identity for Customers"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/identity/identity_external/identity_external_social
    type: official-learning
    accessed: 2026-12-06
  - id: s2
    title: "Authentication Provider SSO with Salesforce as the Relying Party | Mobile SDK Development Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/sso-authentication-providers.html
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "Configure a Facebook Authentication Provider | Mobile SDK Development Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/mobile-sdk/guide/sso-provider-facebook.html
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "Salesforce Identity Features | Identity Basics"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/identity_basics/identity_basics_product
    type: official-learning
    accessed: 2026-12-06
  - id: s5
    title: "Set Up an Authentication Provider for Single Sign-On | Headless Identity Implementation Guide"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.headless_identity.meta/headless_identity/headless_identity_auth_provider.htm
    type: official-docs
    accessed: 2026-12-06
created: 2026-12-06
---

# Social Sign-On

**Social sign-on** lets people log in to a Salesforce org or Experience Cloud site with an account they already have at a social or consumer identity provider instead of creating a new Salesforce username and password. Trailhead names Facebook, X, LinkedIn and Google as providers that take only a few clicks to set up, and notes that others such as PayPal and Amazon can be added with more work.[^s4] Its main use is customer-facing: a site visitor picks a social login button, is redirected to the provider, signs in there, and Salesforce trusts that verification and logs the person in.[^s1] Salesforce Identity treats this as distinct from outbound single sign-on, where Salesforce users reach other apps such as Google Apps, Office 365 or Box without separate logins.[^s4]

## How it works

Under the hood, social sign-on is an **authentication provider** (Auth. Provider) in which Salesforce acts as the relying party. Auth providers give users SSO into an org or site with third-party credentials and can also give Salesforce access to the third party's data; most providers do both, so after a Facebook login Facebook sends Salesforce an access token that can be used to fill in profile data.[^s2] Salesforce groups providers into four kinds: predefined providers, Salesforce-managed providers, OpenID Connect providers and custom providers.[^s2] A My Domain is a prerequisite for configuring auth providers such as Google and Facebook for social logins.[^s4]

Configuring a predefined provider such as Facebook follows a fixed sequence: create an app at the provider, define the auth provider in Setup with the app's ID and secret as consumer key and secret, copy the Salesforce-generated callback URL back into the provider's app, test the connection, and add the provider to the login page.[^s3] Salesforce-managed providers let an admin skip the first two steps, because Salesforce supplies the consumer key and secret.[^s3][^s1] Each provider gets a URL suffix that becomes part of its SSO endpoint, of the form `/services/auth/sso/<suffix>` on the My Domain or site URL.[^s3] The detail page then lists generated URLs: a test-only initialization URL, the single sign-on initialization URL, an existing-user linking URL, an OAuth-only initialization URL and the callback URL.[^s3]

Every provider needs a registration handler, an Apex class that creates or updates the Salesforce user from the provider's identity data; Setup can generate a template, and a handler is required before the SSO initialization URL is produced.[^s3] Finally, the admin enables the provider under the site's **Login & Registration** settings so its icon appears on the Experience Cloud login page.[^s1] For headless or native apps, a single `sso_provider` parameter in the OAuth web server or user-agent flow links an auth provider to the app for a native-feeling experience.[^s5]

## Limits and gotchas

- **Run-as user:** the Execute Registration As user runs the handler; Trailhead warns against using your own user in production, because the flow breaks if that user is disabled, and recommends a service account.[^s1][^s3]
- **Stale handler templates:** the auto-generated Facebook handler in the Trailhead exercise fails because Facebook changed its requirements, so the class must be replaced with a working implementation.[^s1]
- **Secrets in metadata:** since November 2022 the consumer secret is replaced with a placeholder in Metadata API responses, so deployments must supply the real secret again.[^s3]
- **Icons and login pages:** the Icon URL field applies only to Experience Cloud login pages, not the org's own login page.[^s3]
- **Refresh tokens:** keeping refresh tokens flowing from some providers needs extra authorize-endpoint parameters such as `approval_prompt=force`.[^s3]
- **Editions and permissions:** auth providers are available in Enterprise, Performance, Unlimited and Developer editions; editing them needs Customize Application and Manage Auth. Providers.[^s2]

## When to use it (and when not)

Use social sign-on when external customers should reach a site without managing yet another password, which is where Trailhead says it is especially useful.[^s4] For workforce SSO from a corporate identity provider, SAML or an OpenID Connect provider pointed at the enterprise IdP is the usual fit, and a custom authentication provider covers sites that speak neither standard.[^s2] Auth providers can also require Salesforce MFA after the social login through the provider's Use Salesforce MFA setting.[^s3]

## Connections

Social sign-on is part of `kt:salesforce-identity` and the customer-facing `kt:experience-cloud-identity` toolset.[^s4][^s1] It `dependsOn` `kt:registration-handler` to map logins to users, on `kt:my-domain` for its endpoints, and on `kt:oauth-2-0` for the provider exchange, which can add `kt:proof-key-for-code-exchange`.[^s3][^s4] It `contrastsWith` `kt:single-sign-on-saml`, and is a sibling of `kt:openid-connect-authentication-providers` and `kt:custom-authentication-providers`, the other auth provider kinds.[^s2] It `integratesWith` `kt:multi-factor-authentication` through the Use Salesforce MFA option, and underpins the native SSO option in `kt:headless-identity`.[^s3][^s5] It relates to `kt:external-identity-license` because the people who use it are typically external site users rather than employees.

## Sources
[^s1]: Trailhead, "Set Up Social Sign-On". https://trailhead.salesforce.com/identity/identity_external/identity_external_social (accessed 2026-12-06)
[^s2]: Salesforce Developers, "Authentication Provider SSO with Salesforce as the Relying Party". https://developer.salesforce.com/docs/platform/mobile-sdk/guide/sso-authentication-providers.html (accessed 2026-12-06)
[^s3]: Salesforce Developers, "Configure a Facebook Authentication Provider". https://developer.salesforce.com/docs/platform/mobile-sdk/guide/sso-provider-facebook.html (accessed 2026-12-06)
[^s4]: Trailhead, "Salesforce Identity Features". https://trailhead.salesforce.com/identity_basics/identity_basics_product (accessed 2026-12-06)
[^s5]: Salesforce Developers, "Set Up an Authentication Provider for Single Sign-On". https://developer.salesforce.com/docs/atlas.en-us.headless_identity.meta/headless_identity/headless_identity_auth_provider.htm (accessed 2026-12-06)
