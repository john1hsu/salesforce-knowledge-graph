---
id: kt:identity-only-license
type: Product
title: Identity Only License
aliases: [Identity user license, Identity Only user license, Identity for Employees, Salesforce Identity license for employees]
domain: identity
summary: >-
  The internal Salesforce user license for employees who need only identity services such as single sign-on,
  the App Launcher and Salesforce acting as an identity provider, without Sales Cloud, Service Cloud or other CRM
  apps; it comes with a cloneable Identity User profile.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity, kt:user-licenses]
related: [kt:app-launcher, kt:single-sign-on-saml, kt:identity-connect, kt:profiles, kt:salesforce-licensing]
relations:
  - {predicate: enables, object: kt:salesforce-as-identity-provider}
  - {predicate: enables, object: kt:app-launcher}
  - {predicate: alternativeTo, object: kt:external-identity-license}
  - {predicate: dependsOn, object: kt:multi-factor-authentication}
  - {predicate: consumedBy, object: kt:marketing-cloud-account-engagement}
sources:
  - id: s1
    title: "Salesforce Identity Features (Trailhead, Identity Basics module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_product
    type: official-learning
    accessed: 2026-12-11
  - id: s2
    title: "Salesforce Identity Licenses"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.identity_licenses.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "OEM User License Guide (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/oem-user-license-comparison.html
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "Setting Different Roles in Account Engagement for Salesforce Identity License Users"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000389098&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-11
  - id: s5
    title: "What Is Salesforce Identity? (Identity Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.identityImplGuide.meta/%20identityImplGuide/identity_overview.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s6
    title: "How to Use Identity (Identity Implementation Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.identityImplGuide.meta/%20identityImplGuide/identity_how_to.htm
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
---

# Identity Only License

The Identity Only license (shown on user records as the Identity user license) is the internal-user license Salesforce sells for employees who need identity services but not the CRM. Salesforce Identity itself is already part of standard user licenses; the Identity Only license exists for people who want features such as single sign-on without needing other parts of Salesforce such as Sales Cloud or Service Cloud.[^s1] Salesforce's licensing page frames it the same way: the identity services built into the platform come with every paid license in Enterprise, Unlimited, Performance and Developer Editions, and the Identity Only license extends those services to additional employees.[^s2]

## What it gives a user

An Identity Only user gets the identity layer of the org rather than its business apps. Salesforce's own license guide for partners describes the Identity for Employees SKU as an Identity Only license providing single sign-on and identity provider features, aimed at customers who manage access to their applications through Salesforce.[^s3] In practice that means the user signs in to Salesforce once and is passed to other applications through SSO, with Salesforce acting as the identity provider for connected apps and external client apps.[^s1][^s5]

The App Launcher is the user's home page in this model. It shows tiles for standard apps, custom apps and external client apps, and administrators decide which users see which tiles.[^s1] Salesforce's example implementation uses the App Launcher to control which apps each employee sees and how long their sessions last, combines it with multi-factor authentication, and uses Identity Connect to keep Salesforce users in step with Microsoft Active Directory.[^s6][^s5]

## The Identity User profile

The license ships with a standard Identity User profile. That profile can be cloned and customized, and the clone keeps the Identity user license, so admins can create several variants with different permissions without buying a different license.[^s4] Account Engagement (Pardot) uses exactly this pattern: an Account Engagement-only user is created on the Identity license, the Identity User profile is cloned, and the custom profile is mapped to an Account Engagement role on the connector's user sync settings. Custom profiles map to an Account Engagement Marketing role by default, so any other role has to be mapped explicitly.[^s4]

## Limits and gotchas

- MFA still applies: Salesforce requires multi-factor authentication for every user who logs in directly to the Salesforce UI, whatever their license.[^s1]
- SSO with an external identity vendor needs My Domain configured first, which is true for Identity Only users as for any other user.[^s1]
- Licenses resold by OEM partners can only be used to reach the partner's solution, so an OEM Identity for Employees seat is not a general-purpose org license.[^s3]
- Complimentary license counts, edition differences and add-ons such as identity verification credits are documented on the Salesforce Identity Licenses page; confirm current allocations there and in your contract before planning a rollout.[^s2]

## When to use it (and when not)

Use Identity Only when Salesforce is the company's identity provider or app portal and some employees only need to sign in and be routed to other systems, or when a product such as Account Engagement needs a Salesforce user record that should not consume a full CRM license.[^s1][^s4] If those employees also need to work records in Sales Cloud, Service Cloud or custom apps, they need a full or platform license instead.[^s1] For customers, partners and other external people, the counterpart is the External Identity license, which is built for Experience Cloud sign-up and sign-in rather than employee SSO.[^s2]

## Connections

The license is the employee-facing commercial form of `kt:salesforce-identity` and one of the `kt:user-licenses` covered by broader `kt:salesforce-licensing`.[^s1][^s2] It enables `kt:salesforce-as-identity-provider` and the `kt:app-launcher` portal, and it typically sits behind `kt:single-sign-on-saml` and `kt:identity-connect` deployments.[^s3][^s5][^s6] Its users are still subject to `kt:multi-factor-authentication`.[^s1] Its default profile is managed like other `kt:profiles`, and `kt:marketing-cloud-account-engagement` consumes it for marketing-only users.[^s4] `kt:external-identity-license` is the alternative for external audiences.[^s2]

## Sources

[^s1]: Trailhead, "Salesforce Identity Features", Identity Basics module. https://trailhead.salesforce.com/content/learn/modules/identity_basics/identity_basics_product (accessed 2026-12-11)
[^s2]: Salesforce Help, "Salesforce Identity Licenses". https://help.salesforce.com/s/articleView?id=sf.identity_licenses.htm&language=en_US&type=5 (accessed 2026-12-11)
[^s3]: Salesforce Developers, "OEM User License Guide", ISVforce Guide. https://developer.salesforce.com/docs/platform/isvforce/guide/oem-user-license-comparison.html (accessed 2026-12-11)
[^s4]: Salesforce Help, "Setting Different Roles in Account Engagement for Salesforce Identity License Users". https://help.salesforce.com/s/articleView?id=000389098&language=en_US&type=1 (accessed 2026-12-11)
[^s5]: Salesforce Developers, "What Is Salesforce Identity?", Identity Implementation Guide. https://developer.salesforce.com/docs/atlas.en-us.identityImplGuide.meta/%20identityImplGuide/identity_overview.htm (accessed 2026-12-11)
[^s6]: Salesforce Developers, "How to Use Identity", Identity Implementation Guide. https://developer.salesforce.com/docs/atlas.en-us.identityImplGuide.meta/%20identityImplGuide/identity_how_to.htm (accessed 2026-12-11)
