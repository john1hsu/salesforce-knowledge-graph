---
id: kt:canvas-apps
type: Feature
title: Canvas Framework
aliases: [Canvas apps, Salesforce Canvas, Force.com Canvas, Canvas SDK, canvas app, Canvas App Previewer]
domain: integration
summary: >-
  Salesforce's UI-integration framework of tools and JavaScript APIs that surfaces an existing third-party web
  application inside Salesforce as a "canvas app", authenticated by a signed request or OAuth 2.0 and registered
  through an external client app or connected app.
release: "Winter '27"
status: current
broader: [kt:integration-patterns]
related: [kt:lightning-out, kt:visualforce, kt:salesforce-mobile-app, kt:page-layouts, kt:quick-actions]
relations:
  - {predicate: configuredVia, object: kt:external-client-apps}
  - {predicate: configuredVia, object: kt:connected-apps}
  - {predicate: dependsOn, object: kt:oauth-2-0}
  - {predicate: integratesWith, object: kt:aura-components}
  - {predicate: integratesWith, object: kt:open-cti}
sources:
  - id: s1
    title: "Introducing Canvas (Canvas Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/canvas-framework/guide/canvas-framework-intro.html
    type: official-docs
    accessed: 2026-12-11
  - id: s2
    title: "Canvas SDK (Canvas Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.262.0.platform_connect.meta/platform_connect/canvas_framework_using_sdk.htm
    type: official-docs
    accessed: 2026-12-11
  - id: s3
    title: "Signed Request Authentication (Canvas Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/canvas-framework/guide/canvas-app-signed-req-authentication.html
    type: official-docs
    accessed: 2026-12-11
  - id: s4
    title: "Where Canvas Apps Appear (Canvas Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/canvas-framework/guide/canvas-apps-where-they-appear.html
    type: official-docs
    accessed: 2026-12-11
  - id: s5
    title: "Set the Canvas App Location for External Client Apps (Canvas Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/canvas-framework/guide/quick-start-simple-set-app-location-eca.html
    type: official-docs
    accessed: 2026-12-11
  - id: s6
    title: "Prerequisites, Quick Start—Advanced (Canvas Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/canvas-framework/guide/quick-start-prereqs.html
    type: official-docs
    accessed: 2026-12-11
created: 2026-12-11
---

# Canvas Framework

Canvas is a set of tools and JavaScript APIs that lets you expose an existing third-party web application inside the Salesforce user interface, where it runs as a *canvas app*. The external app can be written in any language; the one hard requirement is that it is served from a secure HTTPS URL. Salesforce positions Canvas as a richer option than simply framing a site with a Web tab or a plain HTML iframe, because the app gets authentication, context and a messaging channel back to the org.[^s1]

## How it works

A canvas app is registered in Salesforce as an app definition that holds the canvas URL, the access method and the locations where the app may render. The app itself stays on its own server and is loaded into an iframe on its own domain.[^s1][^s2]

The Canvas SDK, a JavaScript library, gives the embedded app five main capabilities:[^s1][^s2]

- **Authentication**: signed request or OAuth 2.0, chosen when the canvas app is created.[^s2]
- **Context**: information about the running environment, such as the user, org and where the app is displayed.[^s1]
- **Cross-domain XHR**: a client-side JavaScript proxy that relays calls back to Salesforce APIs, because the iframe cannot call Salesforce domains directly.[^s2]
- **Resizing**: methods that let the app grow or shrink its frame to fit its content.[^s1]
- **Events**: JavaScript publish/subscribe messaging between canvas apps on the same page.[^s1]

The SDK is versioned with the platform API; the guide gives the current SDK version as 68.0, and the source is published on GitHub.[^s2]

### Signed request authentication

Signed request is the default access method. Salesforce sends the app a string made of an HMAC SHA-256 signature, computed with the app's consumer secret, followed by a period and a Base64-encoded JSON payload carrying the context and an OAuth token; the app's server verifies the signature with its secret before trusting the payload.[^s3] Two permitted-user modes change the flow. With admin-approved users pre-authorized, Salesforce POSTs the signed request (including a refresh token) straight to the app URL and users are never asked to approve.[^s3] With self-authorization, users are prompted the first time, after token revocation, or when a token time limit lapses; in that case Salesforce first issues a GET, the app looks for the `_sfdc_canvas_authvalue` parameter, runs the approval flow, and then calls `repost()` to receive the signed request.[^s3]

## Where canvas apps can appear

In both Lightning Experience and Salesforce Classic, a canvas app can be shown in the Canvas App Previewer, the Chatter feed, the Salesforce mobile app navigation menu, the publisher and mobile action bar (as a quick action), a Visualforce page, or a standard or custom object page layout (record detail or mobile card).[^s4] Some locations are Classic-only (the Chatter tab, the profile page's Chatter apps list, the Salesforce Console and the Open CTI call-control tool), and canvas apps defined through external client apps do not support those Classic-only locations.[^s4] In Lightning Experience the common pattern is to set the location to *Lightning Component* and wrap the app in an Aura component with `<force:canvasApp developerName="...">`, then place that component on a record page with Lightning App Builder.[^s5]

## Limits and gotchas

- **Connected apps are off by default for new work.** Since Spring '26, creating new connected apps is disabled by default, and Salesforce recommends external client apps for all new Canvas integrations.[^s6]
- **Setup permissions.** Seeing the Canvas App Previewer and creating canvas apps requires Customize Application and Modify All Data.[^s6]
- **Avoid `#` in the canvas URL.** The fragment and everything after it is stripped during the authorization flow.[^s3]
- **Browser storage.** Because the app runs in a third-party iframe, browsers may block its cookies and local storage; the SDK guide advises not relying on them for user tracking.[^s2]
- **Visualforce parameter limits.** The `<apex:canvasApp>` component has a documented limitation on how parameters are serialized.[^s1]

## When to use it (and when not)

Use Canvas when an existing web application, built on any stack and hosted elsewhere, must appear inside Salesforce with authentication and record context handed to it, without rebuilding it on the platform.[^s1] For a page that only needs to be displayed, the guide points to Web tabs or a plain HTML iframe as simpler alternatives that offer less integration.[^s1] Because every canvas app lives in a third-party iframe, weigh the browser storage restrictions and the extra round trip through the SDK's XHR proxy against rebuilding the screen natively.[^s2]

## Connections

Canvas is a user-interface flavour of the broader [[integration-patterns]]: data stays in the external system while the screen is mashed into Salesforce.[^s1] Its app definition is configured through [[external-client-apps]] (the recommended path) or legacy [[connected-apps]], and its authentication rests on [[oauth-2-0]] tokens delivered either by signed request or an OAuth flow.[^s3][^s6] It renders through [[aura-components]] via `force:canvasApp`, [[visualforce]], [[page-layouts]], [[quick-actions]] in the publisher, the [[salesforce-mobile-app]] and, in Classic, Open CTI.[^s4][^s5]

## Sources
[^s1]: Salesforce Developers, "Introducing Canvas (Canvas Developer Guide)". https://developer.salesforce.com/docs/platform/canvas-framework/guide/canvas-framework-intro.html (accessed 2026-12-11)
[^s2]: Salesforce Developers, "Canvas SDK (Canvas Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.262.0.platform_connect.meta/platform_connect/canvas_framework_using_sdk.htm (accessed 2026-12-11)
[^s3]: Salesforce Developers, "Signed Request Authentication (Canvas Developer Guide)". https://developer.salesforce.com/docs/platform/canvas-framework/guide/canvas-app-signed-req-authentication.html (accessed 2026-12-11)
[^s4]: Salesforce Developers, "Where Canvas Apps Appear (Canvas Developer Guide)". https://developer.salesforce.com/docs/platform/canvas-framework/guide/canvas-apps-where-they-appear.html (accessed 2026-12-11)
[^s5]: Salesforce Developers, "Set the Canvas App Location for External Client Apps (Canvas Developer Guide)". https://developer.salesforce.com/docs/platform/canvas-framework/guide/quick-start-simple-set-app-location-eca.html (accessed 2026-12-11)
[^s6]: Salesforce Developers, "Prerequisites, Quick Start—Advanced (Canvas Developer Guide)". https://developer.salesforce.com/docs/platform/canvas-framework/guide/quick-start-prereqs.html (accessed 2026-12-11)
