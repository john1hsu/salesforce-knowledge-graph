---
id: kt:mobile-publisher
type: Product
title: Mobile Publisher
aliases: [Salesforce Mobile Publisher, Mobile Publisher for Experience Cloud, Mobile Publisher for Community Cloud, Mobile Publisher for the Salesforce App, branded mobile app, Publisher Playground]
domain: platform-architecture
summary: >-
  A licensed, low-code Salesforce offering that turns an Experience Cloud site or a branded copy of the Salesforce
  mobile app into a native iOS and Android app with its own store listing, built and maintained by Salesforce from
  assets and settings the customer submits in Setup.
release: "Winter '27"
status: current
broader: [kt:salesforce-mobile-app, kt:experience-cloud]
related: [kt:apple-authentication-provider, kt:experience-cloud-identity, kt:push-notification-limits, kt:mobile-app-security-policies, kt:health-cloud]
relations:
  - {predicate: dependsOn, object: kt:experience-cloud}
  - {predicate: alternativeTo, object: kt:mobile-sdk}
sources:
  - id: s1
    title: "Enhance Mobile Strategy (Branded Mobile Apps with Mobile Publisher)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce1_branded_apps/salesforce1_branded_apps_intro
    type: official-learning
    accessed: 2026-12-28
  - id: s2
    title: "Create a Branded Mobile App"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce1_branded_apps/salesforce1_branded_apps_create
    type: official-learning
    accessed: 2026-12-28
  - id: s3
    title: "Test and Submit the App"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce1_branded_apps/test-and-submit-the-app
    type: official-learning
    accessed: 2026-12-28
  - id: s4
    title: "Updating Branded Apps for Mobile Transformation"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce1_branded_apps/salesforce1_branded_apps_maintain
    type: official-learning
    accessed: 2026-12-28
  - id: s5
    title: "Release Your Patient or Member Experience Cloud Site as an App (Health Cloud Administration)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.health_cloud.meta/null/admin_community_mobile.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s6
    title: "How To Be Your Own Mobile Publisher (Without a Developer)"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/introducing-mobile-publisher-community-cloud/
    type: official-blog
    accessed: 2026-12-28
created: 2026-12-28
---

# Mobile Publisher

Mobile Publisher is Salesforce's low-code route to a native mobile app that carries a company's own name, icon and colours instead of the generic Salesforce branding. It comes in two forms: an app built from an **Experience Cloud site**, aimed at customers, partners or members, and a **branded version of the Salesforce mobile app** for internal users.[^s1] Either way the result gets its own listing in the Apple App Store and Google Play.[^s1] Salesforce's launch blog for the Experience Cloud variant stressed that no third-party integration or Mobile SDK work is required, because the app is generated from what the admin already built on the desktop site.[^s6]

## How it works

Mobile Publisher is a paid add-on: a company signs up through its Salesforce account representative, and can first preview its site in the Publisher Playground app before buying any licences.[^s1] Trailhead lays out the process in order: pick the app type, sign up, design the branded assets, choose how the app is distributed, create verified corporate developer accounts with Apple and Google, submit the app details and assets through Setup, get and test a beta, and approve it for store submission.[^s2] The assets include the app name, store and device icons, header colour, loading screen colour and image, and the store listing text and screenshots.[^s2]

Two choices shape who does what. The **distribution method** is either *binary upload*, where Salesforce builds the app and uploads it to the customer's store account while the customer handles the listing and release, or *fully managed*, where Salesforce builds, releases and runs the app lifecycle.[^s2] The **distribution type** is either public, through the App Store and Google Play, or private, through the company's mobile device management catalog.[^s2]

For Experience Cloud apps, Trailhead lists native features that the site alone lacks, including push notifications, biometric login, barcode and QR scanning, location services, contact import and calendar integration.[^s1] The launch blog also highlights persistent login and both authenticated and guest modes.[^s6]

## Testing, submission and updates

Salesforce produces a managed package for the iOS and Android apps; admins request it under Mobile Publisher in Setup and install it in every licensed org, sandbox and production alike, and push notifications don't work without it.[^s3] A beta is then requested from Setup; testers check the look on different screen sizes and try push notifications against both production and sandbox orgs.[^s3] Privately distributed Android apps don't support the beta step.[^s3] Under binary upload the customer submits the final build; under fully managed the customer approves it in Setup and Salesforce submits it. Store review can take from 1 day to 2 weeks, and nothing can be changed while it runs.[^s3]

Admins can edit the app as often as they like.[^s2] Changing the logo, name or icon, or turning on a new Mobile Publisher feature, means creating a new version in Setup, submitting it, and going through beta and approval again.[^s4] Salesforce may also resubmit the app itself, with advance email notice, when it ships a new version of the underlying Salesforce or Experience Cloud app or when Apple or Google change their submission forms. Changes to push notification components or the connected app's name or icon bring a new managed package that must be reinstalled in each org.[^s4]

## Limits and gotchas

- **Store accounts are the customer's.** Both stores require verified corporate developer accounts before submission, so allow time for that paperwork.[^s2]
- **Package hygiene.** Forgetting the managed package in an org, or skipping a package upgrade there, breaks push notifications for that org.[^s3][^s4]
- **Release lead time.** Plan launches around a store review window of up to two weeks, during which the build is frozen.[^s3]
- **Industry templates.** Health Cloud offers a patient and member app template package plus a site template, then hands off to the standard Mobile Publisher steps; it requires Enterprise or Unlimited Edition with Health Cloud.[^s5]

## When to use it (and when not)

Choose Mobile Publisher when a branded store presence and a few native features matter more than custom native screens: the app reuses the site or Salesforce app configuration, so admins keep working in familiar builders.[^s1][^s6] Choose `kt:mobile-sdk` when the app needs custom native code, its own offline data design or a UI unlike any Salesforce app; the Mobile Publisher blog positions the product precisely as the no-SDK path.[^s6] When neither branding nor a separate listing matters, the stock `kt:salesforce-mobile-app` is simpler still.[^s1]

## Connections

Mobile Publisher sits **under** `kt:salesforce-mobile-app` and `kt:experience-cloud`, the two apps it can brand, and it **depends on** `kt:experience-cloud` for site-based apps.[^s1] It is an **alternative to** `kt:mobile-sdk` for teams that want a native app without writing one.[^s6] It also relies on a Salesforce-supplied managed package that carries the push notification components each org needs.[^s3] It is **related** to `kt:push-notification-limits`, which bound the notifications such apps receive, to `kt:experience-cloud-identity` and `kt:apple-authentication-provider` for app logins, to `kt:mobile-app-security-policies` for device controls, and to `kt:health-cloud`, whose patient app template builds on it.[^s1][^s5]

## Sources

[^s1]: Trailhead, "Enhance Mobile Strategy (Branded Mobile Apps with Mobile Publisher)". https://trailhead.salesforce.com/content/learn/modules/salesforce1_branded_apps/salesforce1_branded_apps_intro (accessed 2026-12-28)
[^s2]: Trailhead, "Create a Branded Mobile App". https://trailhead.salesforce.com/content/learn/modules/salesforce1_branded_apps/salesforce1_branded_apps_create (accessed 2026-12-28)
[^s3]: Trailhead, "Test and Submit the App". https://trailhead.salesforce.com/content/learn/modules/salesforce1_branded_apps/test-and-submit-the-app (accessed 2026-12-28)
[^s4]: Trailhead, "Updating Branded Apps for Mobile Transformation". https://trailhead.salesforce.com/content/learn/modules/salesforce1_branded_apps/salesforce1_branded_apps_maintain (accessed 2026-12-28)
[^s5]: Salesforce Developers, "Release Your Patient or Member Experience Cloud Site as an App (Health Cloud Administration)". https://developer.salesforce.com/docs/atlas.en-us.health_cloud.meta/null/admin_community_mobile.htm (accessed 2026-12-28)
[^s6]: Salesforce, "How To Be Your Own Mobile Publisher (Without a Developer)". https://www.salesforce.com/blog/introducing-mobile-publisher-community-cloud/ (accessed 2026-12-28)
