---
id: kt:login-page-branding
type: Feature
title: Login Page Branding
aliases: [My Domain login page branding, branded login page, login page customization, dynamic login branding, experience ID, expid, right frame URL]
domain: identity
summary: >-
  The settings that put a company's logo, colors and side content on Salesforce login and related identity pages:
  Authentication Configuration in My Domain for the org, and Experience Builder, Login & Registration and the
  experience ID (expid) for Experience Cloud sites.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity]
related: [kt:login-flows, kt:experience-cloud-identity, kt:identity-verification, kt:password-reset, kt:phishing, kt:headless-identity]
relations:
  - {predicate: dependsOn, object: kt:my-domain}
  - {predicate: configuredVia, object: kt:experience-builder}
  - {predicate: consumedBy, object: kt:experience-cloud}
  - {predicate: queriedWith, object: kt:apex}
sources:
  - id: s1
    title: "Customize Your My Domain Login Page with Your Brand"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.domain_name_login_branding.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Brand the Login Pages"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.rss_login_background.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Set Up Dynamic URLs with Experience Workspaces"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=experience.external_identity_dynamic_set_up_reg_page.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Site Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-classes-sites.html
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "AuthConfiguration Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-class-auth-authconfiguration.html
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Configure Your Login Page"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.external_identity_login_pages_configure.htm&type=5
    type: official-docs
    accessed: 2026-12-16
created: 2026-12-16
---

# Login Page Branding

**Login page branding** replaces Salesforce's default look on the pages where users sign in. Two separate places control it. The org's own login page is branded in **My Domain**, with clicks only.[^s1] Each Experience Cloud site has its own login pages, branded in Experience Builder or from the site's Administration workspace.[^s2][^s3] Changing one does not set up the other, so an org with employees and a customer portal normally plans both.

## Org login page (My Domain)

An admin with **Customize Application** opens Setup → My Domain and clicks **Edit** under Authentication Configuration. The help page lists Group, Essentials, Professional, Enterprise, Performance, Unlimited and Developer editions.[^s1]

| Setting | What it accepts |
|---|---|
| Logo | .jpg, .gif or .png, up to 100 KB and 250 × 125 px [^s1] |
| Background color | A hexadecimal color code [^s1] |
| Right Frame URL | An `https://` page, shown in an iframe that fills about half the page [^s1] |

If the right frame is left alone, it shows Salesforce promotions.[^s1] Pointing it at your own page frees the space for content you control.[^s1]

The branding carries beyond the first screen. It also applies to identity verification pages, password reset pages and login flows, so users see one consistent look throughout sign-in.[^s1]

## Experience Cloud login pages

In Experience Builder, choose **Login** from the Go To menu, then set a background image, colors and text. These settings apply to every login page in the site unless a page overrides them.[^s2]

How much you can change depends on the **Login Page Type**, set under Administration → Login & Registration:[^s6]

- **Default Page**: the standard login page, with no custom build needed.[^s6]
- **Experience Builder Page**: a page designed in the builder. The site must be published before anyone can reach it.[^s6]
- **Login Discovery Page**: a custom page plus a customized handler, used for passwordless login.[^s6]
- **Visualforce Page**: a custom-coded page, available only for Aura sites. LWR sites that used one before Summer '23 can keep it, but can't return to it after switching away.[^s6]

## One site, several brands

A site can change its branding at run time through an **experience ID**. The admin puts the placeholder `{expid}` in the logo URL or the right-frame URL, and Salesforce fills it in when the page loads. For example, a logo at `https://www.my-cms.com/{expid}/logo.png` loads the "coffee" version when the login URL ends in `?expid=coffee`.[^s3] The same branding covers login, identity verification, password reset and self-registration pages.[^s3]

The value can arrive in a link, through a login button, or from Apex.[^s3] In code, `Site.setExperienceId()` writes it to a browser cookie and `Site.getExperienceId()` reads it back. The value must be alphanumeric and at most 30 characters.[^s4] It can also be added to supported endpoints, including the OAuth authorize endpoint, the SAML identity provider endpoints and the forgot-password page.[^s4]

Custom login pages can read the configured branding through the Apex class `Auth.AuthConfiguration`. It exposes the background color, logo URL, footer text and right-frame URL, along with the available sign-in options.[^s5]

## Limits and gotchas

- **Protocol mismatch.** Most browsers block mixed HTTP and HTTPS content, so a site's right-frame URL must use the same protocol as the site.[^s3]
- **Third-party components.** Salesforce warns against putting unvetted components or code libraries on login pages, because those pages handle sensitive data.[^s2]
- **Method name mismatch.** The Apex reference lists `getRightFrameUrl()` in its method table but documents it as `getLoginRightFrameUrl()`. Check which one compiles.[^s5]
- **Constructor change.** The `AuthConfiguration` constructor that takes a network ID is deprecated from API version 56.0. Pass the My Domain or site URL instead.[^s5]
- **External hosting.** The right frame, and any logo set by URL, load from a server you run, so an outage there shows on the login page.[^s3]

## When to use it (and when not)

Use My Domain branding for employees: it needs no code.[^s1] Use Experience Builder for a single-brand site, and add `expid` when several brands share one site.[^s2][^s3] To collect information or show terms after the password step, use a login flow, which takes on the My Domain branding.[^s1] Branding is not a security control: a logo can be copied, so it doesn't prove that a page is genuine.

## Connections

Login page branding **depends on** `kt:my-domain`, which holds the org-level settings.[^s1] For sites it is **configured via** `kt:experience-builder` and **used by** `kt:experience-cloud`.[^s2] It carries through to `kt:identity-verification`, `kt:password-reset` and `kt:login-flows`.[^s1] `kt:experience-cloud-identity` covers the wider choice of external login methods, including the page types above.[^s6] `kt:apex` reads and sets branding values at run time.[^s4][^s5] `kt:headless-identity` is the route when an app draws its own login screens, and `kt:phishing` is the threat that branding alone does not stop.

## Sources

[^s1]: Salesforce Help, "Customize Your My Domain Login Page with Your Brand". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.domain_name_login_branding.htm&type=5 (accessed 2026-12-16)
[^s2]: Salesforce Help, "Brand the Login Pages". https://help.salesforce.com/s/articleView?id=sf.rss_login_background.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s3]: Salesforce Help, "Set Up Dynamic URLs with Experience Workspaces". https://help.salesforce.com/s/articleView?id=experience.external_identity_dynamic_set_up_reg_page.htm&type=5 (accessed 2026-12-16)
[^s4]: Salesforce Developers, "Site Class (Apex Reference Guide)". https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-classes-sites.html (accessed 2026-12-16)
[^s5]: Salesforce Developers, "AuthConfiguration Class (Apex Reference Guide)". https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-class-auth-authconfiguration.html (accessed 2026-12-16)
[^s6]: Salesforce Help, "Configure Your Login Page". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.external_identity_login_pages_configure.htm&type=5 (accessed 2026-12-16)
