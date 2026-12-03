---
id: kt:embedded-login
type: Feature
title: Embedded Login
aliases: [Salesforce Embedded Login, External Identity Embedded Login, login widget, servlet.loginwidgetcontroller]
domain: identity
summary: >-
  A Salesforce Customer Identity feature that drops an Experience Cloud site's login form into an external web page
  through a JavaScript widget configured with meta tags, signing visitors in with OAuth and handing the page an access
  token and user info; it depends on third-party cookies and has been disabled by default since Summer '24 in favour of
  redirect-based OAuth flows.
release: "Winter '27"
status: deprecated
broader: [kt:experience-cloud-identity]
related: [kt:user-agent-flow, kt:external-identity-license, kt:my-domain, kt:single-sign-on-saml, kt:experience-cloud]
relations:
  - {predicate: replacedBy, object: kt:web-server-flow}
  - {predicate: alternativeTo, object: kt:headless-identity}
  - {predicate: dependsOn, object: kt:external-client-apps}
  - {predicate: dependsOn, object: kt:cross-origin-resource-sharing}
sources:
  - id: s1
    title: "Implement Embedded Login"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.external_identity_login_all_steps.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Embedded Login"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.external_identity_embedded_login_use_cases.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Salesforce Customer Identity"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.identity_about_customers_partners.htm&type=5
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Salesforce External Identity Implementation Guide (Winter '19), chapter: Embedded Login"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/216/latest/en-us/sfdc/pdf/salesforce_external_identity_implementation_guide.pdf
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Prepare for the Google Chrome Privacy Sandbox Initiative"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/05/prepare-for-the-google-chrome-privacy-sandbox-initiative
    type: official-blog
    accessed: 2026-12-03
created: 2026-12-03
---

# Embedded Login

**Embedded Login** lets a company put Salesforce login onto a web page it hosts outside Salesforce. The visitor never navigates to the Experience Cloud site: a JavaScript widget served by the site renders the login form on the external page, authenticates the visitor against the site's users, and returns an OAuth access token and user information to the page.[^s2][^s4] Salesforce positions it for two use cases: gating access to a website that does not support single sign-on (or as an alternative to SSO), and requiring login at a specific point such as a shopping cart before purchase.[^s2] It is part of Salesforce Customer Identity, which needs an External Identity or Community license, and sits in that product's documentation next to passwordless login, self-registration, SSO and Headless Identity.[^s3] Help lists it for Professional, Enterprise, Unlimited and Developer editions in both Classic and Lightning Experience.[^s2]

## Lifecycle: disabled by default

Embedded Login has been **disabled by default since Summer '24**. It relies on third-party cookies, which most browsers now block or restrict, and Salesforce Help says it works only in Google Chrome and only while Chrome allows third-party cookies by default. Help recommends the web server flow, the user-agent flow or another redirect-based OAuth 2.0 flow instead.[^s1][^s2] This fits a wider Salesforce move away from cross-site cookies: the developer blog announced that the My Domain setting requiring first-party use of Salesforce cookies would be switched on by a Winter '25 release update, and steered developers toward OAuth-secured REST APIs and same-origin designs.[^s5] For that reason the node is marked deprecated, with the web server flow as its migration path.

## How it works

Setup has five steps. First, an admin adds the external website's domain to the org's CORS allowlist so the site will answer cross-origin requests from it. Second, an Embedded Login external client app is created from the Experience Cloud site. Third, meta tags in the web page's `<head>` switch the widget on. Fourth, the page supplies JavaScript login and optional logout functions for the onLogin and onLogout events. Fifth, a callback page handles the result, on the client or on the server.[^s1] Older documentation used a connected app with the `openid` scope and admin-approved users, the app's consumer key serving as the client ID.[^s4]

The widget script is loaded from the site's `servlet.loginwidgetcontroller` endpoint, with a matching CSS file that you can replace with your own styling.[^s4][^s1] Required meta tags name the site (`salesforce-community`), the client ID, the redirect (callback) URI, the display mode, the HTML element that hosts the form, and the login and logout handler functions. Optional tags turn on forgot-password and self-registration links, mask redirects, and decide whether to save the access token.[^s4] The mode can be `modal`, `popup` or `inline`, and the callback page declares the same mode with `-callback` appended.[^s4]

On a **client-side callback** the callback page receives the access token directly and, with user info fetched using that token, can keep both in the browser's local storage. A **server-side callback** receives a one-time authorization code and exchanges it at the token endpoint, which keeps the token off the client and can also return a refresh token.[^s4][^s1] Extra user attributes come from custom attributes on the app, set declaratively or in Apex.[^s4]

## Gotchas and alternatives

- If the external domain is missing from CORS, the browser blocks the widget's requests; browsers cache the script and CORS responses for 24 hours by default.[^s4]
- Even when re-enabled, the cookie dependency means behaviour varies by browser and is likely to keep worsening.[^s1][^s5]
- For new builds, use a redirect-based OAuth flow, or Headless Identity when you need a fully custom login UI.[^s2][^s3]

## Connections

Embedded Login is a feature of **Experience Cloud Identity** (`broader`), and it runs on an Experience Cloud site whose external users usually hold an **External Identity license**.[^s3] It needs an **external client app** and a **CORS** allowlist entry (`dependsOn`).[^s1] Its recommended successor is the **web server flow** (`replacedBy`), with the **user-agent flow** also named as an option.[^s2] **Headless Identity** (`alternativeTo`) covers the same goal of keeping users on your own front end, but through APIs instead of a cross-site widget.[^s3] It competes with **SAML single sign-on** as a way to protect external sites, and **My Domain** cookie settings affect how it behaves.[^s2][^s5]

## Sources
[^s1]: Salesforce Help, "Implement Embedded Login". https://help.salesforce.com/s/articleView?id=sf.external_identity_login_all_steps.htm&language=en_US&type=5 (accessed 2026-12-03)
[^s2]: Salesforce Help, "Embedded Login". https://help.salesforce.com/s/articleView?id=xcloud.external_identity_embedded_login_use_cases.htm&language=en_US&type=5 (accessed 2026-12-03)
[^s3]: Salesforce Help, "Salesforce Customer Identity". https://help.salesforce.com/s/articleView?id=xcloud.identity_about_customers_partners.htm&type=5 (accessed 2026-12-03)
[^s4]: Salesforce, "Salesforce External Identity Implementation Guide" (Winter '19), Embedded Login chapter. https://resources.docs.salesforce.com/216/latest/en-us/sfdc/pdf/salesforce_external_identity_implementation_guide.pdf (accessed 2026-12-03)
[^s5]: Salesforce Developers Blog, "Prepare for the Google Chrome Privacy Sandbox Initiative" (May 2024). https://developer.salesforce.com/blogs/2024/05/prepare-for-the-google-chrome-privacy-sandbox-initiative (accessed 2026-12-03)
