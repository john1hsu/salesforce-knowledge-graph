---
id: kt:identity-strategy
type: Concept
title: Identity Strategy
aliases: [Salesforce identity strategy, identity and access strategy, IAM strategy for Salesforce, authentication strategy]
domain: architecture-practice
summary: >-
  The architect's plan for how each audience of a Salesforce solution (employees, partners, customers) proves who it
  is and reaches the apps it needs: which system is the identity provider, which protocols carry single sign-on,
  how user accounts are created and kept in sync, and how strongly each audience is authenticated.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs]
related: [kt:salesforce-identity, kt:single-sign-on-saml, kt:salesforce-as-identity-provider, kt:social-sign-on, kt:identity-connect, kt:experience-cloud-identity]
relations:
  - {predicate: dependsOn, object: kt:my-domain}
  - {predicate: dependsOn, object: kt:multi-factor-authentication}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Learn the Language of Identity (Identity Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_protocols
    type: official-learning
    accessed: 2027-01-01
  - id: s2
    title: "Salesforce Identity Users Benefits (Identity Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_users
    type: official-learning
    accessed: 2027-01-01
  - id: s3
    title: "How to Use Identity (Identity Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.identityImplGuide.meta/%20identityImplGuide/identity_how_to.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s4
    title: "Single Sign-On from an External Identity Provider (Identity Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.identityImplGuide.meta/%20identityImplGuide/identity_sso_id_provider.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s5
    title: "Start with Accounts: Design Identity and Access That Scales"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/experience-cloud-identity-access-account/
    type: official-blog
    accessed: 2027-01-01
created: 2027-01-01
---

# Identity Strategy

An **identity strategy** is the part of a Salesforce solution design that decides how people prove who they are and which apps they can reach. It answers a short list of questions for each audience: which system authenticates the user, which protocol carries that proof to Salesforce and other apps, how user records are created and kept current, and how much assurance each login needs. Salesforce can sit on either side of a login, acting as the service provider that accepts an identity from another system or as the identity provider that vouches for users to other apps,[^s1][^s4] so the strategy has to pick a role for every connection rather than leave it to each project.

## Core decisions

- **Who is the identity provider.** The identity provider authenticates the user, and the service provider asks for that authenticated identity.[^s1] Salesforce can accept logins from external providers such as ADFS, PingFederate or Shibboleth, or provide single sign-on to other apps itself.[^s1]
- **Inbound and outbound SSO.** Inbound SSO lets users reach Salesforce without signing in again, and outbound SSO lets signed-in Salesforce users open third-party apps without another login.[^s4]
- **Protocol per connection.** SAML carries an assertion about the authenticated user for SSO; OAuth 2.0 shares data between apps; OpenID Connect adds authentication on top of OAuth 2.0 and powers social-style logins.[^s1]
- **Account lifecycle.** Salesforce's worked example uses Identity Connect so admins manage Salesforce users from Active Directory, with directory changes flowing into Salesforce.[^s3]
- **Assurance and control.** The same example adds multi-factor authentication, controls which apps each user sees in the App Launcher and sets session length.[^s3]

## Different audiences, different designs

Salesforce Identity serves both employees and external users, and the needs differ. For employees the emphasis is convenience, control and security: one App Launcher, manager approval for app access and multi-factor authentication.[^s2] For customers and partners the emphasis shifts to self-registration, brand control, social sign-on and a seamless web experience, and Trailhead cautions against giving them the privileged access employees get.[^s2] Customer-facing designs can use OpenID Connect providers, custom authentication provider plug-ins for other OAuth providers and automatic registration through social sign-on.[^s2]

An identity strategy for Experience Cloud sites often has to route many partner or customer organizations to their own identity providers. A Salesforce technical architect recommends anchoring that routing on the Account: Login Discovery asks for something familiar such as an email address, then follows the User to Contact to Account path to find the right SSO configuration instead of showing one login button per provider.[^s5] The same article ties identity to sharing, advising the most restrictive external default access and noting that sharing sets work with Customer Community licenses while standard and Apex-managed sharing need Customer Community Plus or Partner Community.[^s5]

## Gotchas

- **My Domain first.** Salesforce's implementation example sets up a My Domain subdomain before Salesforce can act as the SSO identity provider.[^s3]
- **Branding by audience.** Experience Cloud sites can brand the login page dynamically by user type, so employee, customer, partner and guest journeys need separate design decisions.[^s3]
- **Plan for auditing.** Salesforce suggests reports and dashboards on login history and app usage, which means the strategy should say who reviews them.[^s3]

## Building the strategy

A practical approach is an identity matrix built during discovery: list each audience, its authoritative directory, the apps it needs, the protocol for each connection and the required assurance level. Keep the corporate directory as the provider for employees where one exists, use Salesforce as the provider for apps that have no better source,[^s1][^s3] and design external identity around registration and account relationships rather than copying the employee model.[^s2][^s5]

## Connections

The strategy sits under `kt:solution-design-tradeoffs`, since every choice trades user convenience against control and assurance.[^s2] It is delivered mostly through `kt:salesforce-identity` and chooses between `kt:single-sign-on-saml` from an external provider and `kt:salesforce-as-identity-provider`.[^s1][^s4] External audiences bring in `kt:social-sign-on` and `kt:experience-cloud-identity`, and employee provisioning from Active Directory uses `kt:identity-connect`.[^s2][^s3][^s5] It depends on `kt:my-domain` and `kt:multi-factor-authentication`, and is owned by the `kt:salesforce-architect`.[^s3]

## Sources

[^s1]: Trailhead, "Learn the Language of Identity", Identity Basics. https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_protocols (accessed 2027-01-01)
[^s2]: Trailhead, "Salesforce Identity Users Benefits", Identity Basics. https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_users (accessed 2027-01-01)
[^s3]: Salesforce Developers, "How to Use Identity", Identity Implementation Guide. https://developer.salesforce.com/docs/atlas.en-us.identityImplGuide.meta/%20identityImplGuide/identity_how_to.htm (accessed 2027-01-01)
[^s4]: Salesforce Developers, "Single Sign-On from an External Identity Provider", Identity Implementation Guide. https://developer.salesforce.com/docs/atlas.en-us.identityImplGuide.meta/%20identityImplGuide/identity_sso_id_provider.htm (accessed 2027-01-01)
[^s5]: Salesforce, "Start with Accounts: Design Identity and Access That Scales" (Iuliia Kolisnyk, 2026). https://www.salesforce.com/blog/experience-cloud-identity-access-account/ (accessed 2027-01-01)
