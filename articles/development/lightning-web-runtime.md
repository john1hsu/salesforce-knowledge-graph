---
id: kt:lightning-web-runtime
type: Feature
title: Lightning Web Runtime
aliases: [LWR, Lightning Web Runtime (LWR), LWR on Node.js, LWR sites runtime]
domain: development
summary: >-
  Salesforce's runtime for serving Lightning Web Components as fast, largely static web apps: components and framework
  are compiled and frozen at publish or build time and served from cache, while data stays dynamic. It powers LWR sites
  in Experience Cloud (GA) and Lightning Out 2.0, and is also offered for Node.js as a developer preview.
release: "Winter '27"
status: current
broader: [kt:lightning-web-components]
related: [kt:experience-builder, kt:lightning-out, kt:content-delivery-network, kt:salesforce-lightning-design-system]
relations:
  - {predicate: dependsOn, object: kt:lightning-web-security}
  - {predicate: alternativeTo, object: kt:aura-components}
  - {predicate: consumedBy, object: kt:experience-cloud}
  - {predicate: consumedBy, object: kt:lightning-out}
  - {predicate: queriedWith, object: kt:user-interface-api}
sources:
  - id: s1
    title: "What Are LWR Sites for Experience Cloud? (LWR Sites for Experience Cloud)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/exp-cloud-lwr/guide/intro-overview.html
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Differences in Behavior in LWR Sites (LWR Sites for Experience Cloud)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/exp-cloud-lwr/guide/template-differences.html
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "LWR Template Limitations (LWR Sites for Experience Cloud)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.exp_cloud_lwr.meta/exp_cloud_lwr/template_limitations.htm
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "Get Started with Lightning Web Runtime on Node.js"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwr/guide/lwr-intro.html
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Guide to Lightning Web Runtime: Get Started with Lightning Web Runtime"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-web-runtime-for-experience-cloud/get-started-with-lightning-web-runtime
    type: official-learning
    accessed: 2026-12-07
created: 2026-12-07
---

# Lightning Web Runtime

Lightning Web Runtime (LWR) is the Salesforce runtime that serves Lightning Web Components (LWC) as high-performance web experiences. Trailhead describes it as the underlying technology for the next generation of Experience Cloud sites.[^s5] Inside Salesforce it powers the Build Your Own (LWR) and Microsite (LWR) templates, which let teams build websites, portals and microsites with the LWC programming model.[^s1] Outside the core platform, Salesforce ships LWR as an npm package for Node.js that can run anywhere from a local runtime to a standalone Heroku instance; that distribution is a developer preview, while Experience Cloud offers the generally available version, and Lightning Out 2.0 is also built on LWR.[^s4]

## How it works

LWR's defining idea is that the code layer is fixed ahead of time. When an LWR site is published, the framework and UI layer are compiled into static resources and stored on the Salesforce CDN; only the data layer stays dynamic.[^s5] The developer guide calls this a publishing model in which components are frozen at publish time and served statically at runtime.[^s2] As a result, LWR leans heavily on caching: apart from the initial document request and data API calls, every request made during page load is HTTP cacheable.[^s2] Data still flows at runtime through Apex and User Interface API, both of which LWR sites support.[^s1]

On Node.js the same principle shows up as build-time page generation, which Salesforce credits with subsecond full-page loads, and the runtime is positioned as a non-opinionated way to configure and load modules, services and dependency providers for static sites and single-page applications.[^s4]

Security runs on Lightning Web Security (LWS) rather than Lightning Locker. LWS also allows cross-namespace use of components, so an LWC can import and compose or extend components from another namespace.[^s2]

## LWR vs. Aura sites

- **Publishing**: Aura serves components dynamically, so changes appear without republishing; LWR requires a publish before any change shows, including Salesforce updates to standard components.[^s5]
- **URLs**: LWR supports custom URL paths with no `/s` segment, such as a page at the root of a custom domain.[^s1]
- **Head markup and accessibility**: the default head markup is visible and editable, and LWR adds F6 region navigation and improved screen reader behaviour.[^s2]
- **Breadth**: LWR has fewer templates and out-of-the-box components; Trailhead suggests Aura when prebuilt components matter most and LWR for speed and custom components.[^s5]

New LWR sites have the enhanced sites and content platform turned on automatically (since Winter '23), adding partial deployment, expression-based visibility and site content search.[^s1]

## Limits and gotchas (verified for Winter '27)

The LWR template limitations page lists, among others:[^s3]

- Up to 500 routes (unique URLs) per LWR site; Salesforce advises staying under 250 for performance.[^s3]
- Dynamic imports must be statically analyzable: `import("c/analyzable")` works, but building the specifier from a variable does not.[^s3]
- No app-level events (use a standard `CustomEvent`), no progressive rendering, no default themes or theme management, and no Undo/Redo in Experience Builder.[^s3]
- Some default components (such as Chatter feeds), some base components, `$Browser` and other value providers, and session timeout alerts are unavailable.[^s3]
- Under LWS, `document.domain`, `document.location`, `window.location` and `window.top` are not supported in LWR sites.[^s3]
- In Developer and Developer Pro sandboxes asset files aren't supported, so a `@salesforce/contentAsset` reference blocks publishing.[^s3]

Because the code is frozen, a frequent surprise is a site that "ignores" a deployed component fix until someone republishes it.[^s5] The Node.js distribution is a developer preview whose commands and features can change at any time, so Salesforce advises against building production functionality on it.[^s4]

## When to use it

Choose LWR for performance-sensitive, highly branded experiences built mostly from custom LWCs, such as a design system without SLDS or a short-lived event microsite.[^s1] Choose an Aura template when the site depends on Aura-only standard components or features in the limitations list.[^s3] Custom LWCs work in both kinds of site, which eases migration.[^s5]

## Connections

LWR is a runtime for **Lightning Web Components** (its broader node) and the modern **alternative to Aura components** for Experience Cloud sites.[^s5] It is consumed by **Experience Cloud** through LWR templates built in **Experience Builder**, and by **Lightning Out** 2.0.[^s1][^s4] It depends on **Lightning Web Security** instead of Lightning Locker, reads data via **User Interface API** and Apex, and relies on the **content delivery network** and HTTP caching for speed.[^s2][^s5] Dropping **SLDS** for a custom design system is one of its headline use cases.[^s1]

## Sources

[^s1]: Salesforce Developers, "What Are LWR Sites for Experience Cloud?". https://developer.salesforce.com/docs/platform/exp-cloud-lwr/guide/intro-overview.html (accessed 2026-12-07)
[^s2]: Salesforce Developers, "Differences in Behavior in LWR Sites". https://developer.salesforce.com/docs/platform/exp-cloud-lwr/guide/template-differences.html (accessed 2026-12-07)
[^s3]: Salesforce Developers, "LWR Template Limitations". https://developer.salesforce.com/docs/atlas.en-us.exp_cloud_lwr.meta/exp_cloud_lwr/template_limitations.htm (accessed 2026-12-07)
[^s4]: Salesforce Developers, "Get Started with Lightning Web Runtime on Node.js". https://developer.salesforce.com/docs/platform/lwr/guide/lwr-intro.html (accessed 2026-12-07)
[^s5]: Trailhead, "Guide to Lightning Web Runtime: Get Started with Lightning Web Runtime". https://trailhead.salesforce.com/content/learn/modules/lightning-web-runtime-for-experience-cloud/get-started-with-lightning-web-runtime (accessed 2026-12-07)
