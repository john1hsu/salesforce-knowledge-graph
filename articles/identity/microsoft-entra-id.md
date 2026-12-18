---
id: kt:microsoft-entra-id
type: ExternalConcept
title: Microsoft Entra ID
aliases: [Entra ID, Azure Active Directory, Azure AD, AAD, ME-ID, Microsoft Entra]
domain: identity
summary: >-
  Microsoft's cloud identity and access management service, formerly Azure Active Directory; in Salesforce
  projects it most often acts as the SAML identity provider for single sign-on and as the source system that
  provisions and updates Salesforce users.
release: "Winter '27"
status: concept
broader: [kt:integration-security]
related: [kt:federation-id, kt:just-in-time-provisioning, kt:user-provisioning, kt:multi-factor-authentication, kt:identity-connect, kt:microsoft-graph]
relations:
  - {predicate: integratesWith, object: kt:single-sign-on-saml}
  - {predicate: implements, object: kt:saml-2-0}
  - {predicate: configuredVia, object: kt:my-domain}
  - {predicate: dependsOn, object: kt:soap-api}
sources:
  - id: s1
    title: "New name for Azure Active Directory"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/entra/fundamentals/new-name
    type: partner
    accessed: 2026-12-18
  - id: s2
    title: "Tutorial: Microsoft Entra single sign-on (SSO) integration with Salesforce"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/en-us/entra/identity/saas-apps/salesforce-tutorial
    type: partner
    accessed: 2026-12-18
  - id: s3
    title: "Tutorial: Configure Salesforce for automatic user provisioning"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/sk-sk/entra/identity/saas-apps/salesforce-provisioning-tutorial
    type: partner
    accessed: 2026-12-18
  - id: s4
    title: "Set Up Single Sign-On for Your Internal Users (User Authentication module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/modules/identity_login/units/identity_login_sso
    type: official-learning
    accessed: 2026-12-18
  - id: s5
    title: "login() (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_login.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s6
    title: "Discover What's New with Platform Integration for Winter '27"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/de/content/learn/modules/salesforce-architect-certification-maintenance-winter-27/discover-whats-new-with-platform-integration-for-winter-27
    type: official-learning
    accessed: 2026-12-18
created: 2026-12-18
---

# Microsoft Entra ID

**Microsoft Entra ID** is Microsoft's cloud identity and access management service. It is the new name for Azure Active Directory: Microsoft announced the rename in July 2023 and rolled it out from August 2023, saying it wanted to signal multicloud reach and to stop confusion with on-premises Windows Server Active Directory.[^s1] The rename changed no licensing, pricing, features, login URLs or APIs, and the editions became Entra ID Free, P1 and P2.[^s1] Entra ID sits in the wider Microsoft Entra family, alongside products such as Entra ID Governance, Entra External ID and Entra Connect (formerly Azure AD Connect).[^s1]

For a Salesforce architect, Entra ID matters because many enterprises already keep their workforce identities there. It usually plays two roles toward Salesforce: the **identity provider (IdP)** for inbound single sign-on, and the **source system** that creates, updates and disables Salesforce users.[^s2][^s3]

## Single sign-on with Salesforce

In inbound SSO, a user authenticates with another system and then reaches Salesforce without a second login. Salesforce acts as the service provider and must be told about the identity provider, and SAML is the protocol Salesforce Identity uses for this.[^s4] Microsoft publishes a gallery app for Salesforce. Its tutorial configures SAML with the org's My Domain URL (`https://<subdomain>.my.salesforce.com`) as identifier, reply URL and sign-on URL, and it states that Salesforce supports SP-initiated SSO.[^s2]

On the Salesforce side, the admin enables SAML in Single Sign-On Settings, creates the configuration from Entra's federation metadata XML, and then selects the new service under My Domain's authentication configuration. If several services are ticked, users must pick one on the login page.[^s2] The SAML identity type decides how the assertion maps to a user: either the Salesforce username, or the **Federation ID** on the User record.[^s2] Trailhead describes the Federation ID as the unique attribute linking a Salesforce user to the IdP, so it must be unique in the org.[^s4]

The tutorial also covers **just-in-time (JIT) provisioning**: with User Provisioning Enabled and Federation ID as the identity type, a user who does not yet exist is created on first sign-in, provided Entra sends the extra SAML attributes Salesforce requires.[^s2] Sandboxes use a separate "Salesforce Sandbox" gallery app.[^s2]

## Automatic user provisioning

Entra's Salesforce provisioning connector pushes assigned users and groups into Salesforce and keeps their attributes in sync.[^s3] It does not use SCIM. It signs in through the SOAP API `login()` call with a System Administrator's username, password and security token.[^s3] Salesforce profiles are imported into Entra as app roles, each user can hold only one app role, and the "Default Access" role does not work.[^s3] Language, locale and time zone need source attributes, and the default mapping turns the Entra user principal name into the Salesforce username, a common cause of duplicate-username errors.[^s3]

## Limits and gotchas

- **SOAP `login()` is off in new orgs.** Salesforce disables it by default for orgs created in Winter '26 and later; an admin enables it in Setup under User Interface.[^s5] Microsoft adds that turning it on cannot be undone.[^s3]
- **Use Any API Auth.** Trailhead's Winter '27 integration unit says every user who calls `login()` needs this permission, enforced in all orgs from December 1, 2026.[^s6] Microsoft asks for it, with API Enabled and Manage Users, on the integration profile itself.[^s3]
- **`login()` is being retired.** SOAP API versions 31.0 to 64.0 lose `login()` in Summer '27, and apps must move to external client apps for authentication.[^s6] Because Microsoft's connector still authenticates this way, plan for that change before Summer '27.[^s3][^s6]
- **Lock down local logins.** Microsoft recommends Conditional Access with phishing-resistant MFA for Salesforce admins and disabling local Salesforce credentials after rollout, so that its policies always apply.[^s2]
- **Security token rules.** A `login()` from an unrecognised IP address must append the user's security token to the password unless the IP is trusted.[^s5]

## When to use it (and when not)

Use Entra ID as the IdP when the organisation already runs Microsoft 365 or Entra-managed workforce identities; one SAML configuration gives employees SSO and lets Entra's MFA and Conditional Access govern Salesforce sign-ins.[^s2] Use JIT when you only need users created at first login, and the provisioning connector when you also need updates and deprovisioning driven from the directory.[^s2][^s3]

## Connections

Entra ID **implements** SAML 2.0 and **integrates with** Salesforce [single sign-on](kt:single-sign-on-saml), which is configured via [My Domain](kt:my-domain).[^s2][^s4] Assertions map to users through the [Federation ID](kt:federation-id), and new users can arrive by [just-in-time provisioning](kt:just-in-time-provisioning) or by connector-based [user provisioning](kt:user-provisioning), which today **depends on** the [SOAP API](kt:soap-api) `login()` call.[^s2][^s3][^s5] It supplies the MFA that [multi-factor authentication](kt:multi-factor-authentication) policies may accept, it is the cloud counterpart of the Active Directory that the deprecated [Identity Connect](kt:identity-connect) synchronised, and its data is reached by API through [Microsoft Graph](kt:microsoft-graph).[^s1][^s2]

## Sources
[^s1]: Microsoft Learn, "New name for Azure Active Directory". https://learn.microsoft.com/en-us/entra/fundamentals/new-name (accessed 2026-12-18)
[^s2]: Microsoft Learn, "Tutorial: Microsoft Entra single sign-on (SSO) integration with Salesforce". https://learn.microsoft.com/en-us/entra/identity/saas-apps/salesforce-tutorial (accessed 2026-12-18)
[^s3]: Microsoft Learn, "Tutorial: Configure Salesforce for automatic user provisioning". https://learn.microsoft.com/sk-sk/entra/identity/saas-apps/salesforce-provisioning-tutorial (accessed 2026-12-18)
[^s4]: Trailhead, "Set Up Single Sign-On for Your Internal Users". https://trailhead.salesforce.com/en/modules/identity_login/units/identity_login_sso (accessed 2026-12-18)
[^s5]: Salesforce Developers, "login() (SOAP API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_login.htm (accessed 2026-12-18)
[^s6]: Trailhead, "Discover What's New with Platform Integration for Winter '27". https://trailhead.salesforce.com/de/content/learn/modules/salesforce-architect-certification-maintenance-winter-27/discover-whats-new-with-platform-integration-for-winter-27 (accessed 2026-12-18)
