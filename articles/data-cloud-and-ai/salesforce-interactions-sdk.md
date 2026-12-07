---
id: kt:salesforce-interactions-sdk
type: Tool
title: Salesforce Interactions SDK
aliases: [Salesforce Interactions Web SDK, Data 360 Web SDK, Data Cloud Web SDK, Unified Web SDK, Salesforce Web SDK, SalesforceInteractions]
domain: data-cloud-and-ai
summary: >-
  Salesforce's JavaScript framework for capturing website interactions, identity and consent and sending them to
  Data 360 (through a website connector) and Salesforce Personalization, driven by an uploaded event schema and a sitemap.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:data-streams]
related: [kt:identity-resolution, kt:data-lake-objects, kt:data-model-objects, kt:data-cloud-segmentation]
relations:
  - {predicate: dependsOn, object: kt:consent-management-in-data-cloud}
  - {predicate: configuredVia, object: kt:data-spaces}
  - {predicate: alternativeTo, object: kt:ingestion-api}
  - {predicate: consumedBy, object: kt:salesforce-personalization}
sources:
  - id: s1
    title: "Capture Web Interactions (Salesforce Interactions SDK Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/data/salesforce-interactions-sdk/guide
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Data 360 Module of the Salesforce Interactions SDK"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/data/salesforce-interactions-sdk/guide/c360a-api-salesforce-cdp-module-of-the-salesforce-web-sdk.html
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "Sitemap (Salesforce Interactions SDK API Reference)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/data/salesforce-interactions-sdk/guide/c360a-api-sitemap.html
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "Set Up the Salesforce Interactions SDK (Data 360 Integration Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-admin-web-sdk-setup.html
    type: official-docs
    accessed: 2026-12-07
  - id: s5
    title: "Understanding the Data 360 Web SDK: From Website Event to Data Model"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/06/understanding-the-data-360-web-sdk
    type: official-blog
    accessed: 2026-12-07
  - id: s6
    title: "Integrate the Salesforce Interactions SDK (Salesforce Personalization)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/marketing/einstein-personalization/guide/integrate-salesforce-interactions-sdk.html
    type: official-docs
    accessed: 2026-12-07
  - id: s7
    title: "Integrate Website Engagement Data into Data 360 Effectively"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/ko/content/learn/modules/web-engagement-data-in-data-cloud/ingest-web-engagement-data
    type: official-learning
    accessed: 2026-12-07
created: 2026-12-07
---

# Salesforce Interactions SDK

The Salesforce Interactions SDK is an extensible JavaScript framework that captures how visitors interact with a website and sends those events to Salesforce, where they feed behavior profiles, audience segmentation and other integrations.[^s1] It consists of a base SDK plus modules for Data 360 and Marketing Cloud Personalization that share one event data model, all exposed through the `SalesforceInteractions` namespace, and it requires browsers that run ES6-compatible code.[^s1] Salesforce material also calls it the Data 360 Web SDK or Unified Web SDK; Data Cloud itself was renamed Data 360 in October 2025 without functional change.[^s1][^s4][^s5]

## How it works

A site loads the SDK from a content delivery network (CDN) script, calls `SalesforceInteractions.init()` (optionally passing consent entries with a provider, purpose and opt-in status) and then records interactions with `sendEvent()`, giving each event a name, required values such as a catalog object, and custom attributes.[^s1][^s6] The SDK manages anonymous and known identity through first-party cookies prefixed `_sfid` or through identity the site passes in, and it emits events only while consent is granted, stopping immediately when consent is revoked.[^s1]

The **Data 360 module** converts SDK events into the format Data 360 ingestion expects and delivers them over authenticated HTTP to the Data 360 web connector; it is included automatically by the script generated when the connector is set up.[^s2] Salesforce publishes a recommended JSON schema covering cart, catalog, order and consent engagement events plus contact point email, contact point phone, identity and party identification profile events.[^s2][^s6] One `sendEvent()` call can therefore yield both an engagement event and a profile event.[^s5]

The **sitemap** is a configuration layer, deployed with the SDK, that maps a site's business objects to interaction events. It is initialized after `init()` through `initSitemap()`, with a required `global` section, a list of `pageTypes` (each with a unique name and an `isMatch` test) and an optional default page type, plus listeners and resolvers such as `fromJsonLd`, `fromMeta` and `fromSelector` that extract values from the page.[^s1][^s3]

## Setting it up

Setup is shared between a Data 360 architect and a web developer: register the site under Websites & Mobile Apps in Data 360 Setup, upload the JSON event schema, hand the CDN script to the developer, then upload the developer's `sitemap.js`; events then flow into Data 360 data streams and become available for segmentation.[^s4] A Trailhead unit describes the same three parts as event definitions, data capture rules and a JavaScript beacon embedded on every tracked page.[^s7] For Salesforce Personalization, the integration guide adds creating a data space first, building the sitemap with a Chrome extension's Sitemap Editor, creating a website data stream and mapping its data lake objects to data model objects.[^s6]

## Limits and gotchas

- **Schema changes are additive.** After the first upload you can only add events and fields, and every earlier event and field must remain.[^s4][^s6]
- **Non-conforming events vanish.** The SDK silently drops events that don't match the schema, and field names must be lowerCamelCase without underscores.[^s5]
- **Identity is per browser.** The anonymous `deviceId` persists only in one browser and isn't shared across browsers or domains; party identification (for example a CRM ID) links it to a known person for identity resolution.[^s5]
- **Consent comes first.** Without a recorded opt-in, tracking is suppressed, so missing data is often a consent problem.[^s5]
- **Refresh mode.** The Personalization guide offers Incremental or Partial for website streams, while a Salesforce architect's blog advises always using Partial.[^s5][^s6]
- **Don't double-capture.** Use either sitemap-driven or tag-manager-driven capture for a given interaction, not both, or events are duplicated.[^s5]

## When to use it (and when not)

Use the SDK when the source is browser behavior on a site you control and you want consent-aware, schema-mapped events in Data 360 or real-time web personalization; the sitemap is required for Salesforce Personalization because it sets page state.[^s5][^s6] Because the SDK is built for capturing website interactions, server-side or system-to-system loads are better served by a non-browser path such as the Ingestion API.[^s1]

## Connections

The SDK sits under Data 360 and feeds data streams: engagement events consolidate into one stream while each profile event gets its own, landing in data lake objects mapped to data model objects.[^s6] Its identity and party identification events anchor identity resolution, and consent events depend on Data 360 consent management.[^s5] Setup for personalization is configured within a data space, and Salesforce Personalization consumes the resulting events.[^s6] Captured behavior ultimately powers Data 360 segmentation, while the Ingestion API is the alternative for sources outside the browser.[^s4]

## Sources
[^s1]: Salesforce, "Capture Web Interactions (Salesforce Interactions SDK Developer Guide)". https://developer.salesforce.com/docs/data/salesforce-interactions-sdk/guide (accessed 2026-12-07)
[^s2]: Salesforce, "Data 360 Module of the Salesforce Interactions SDK". https://developer.salesforce.com/docs/data/salesforce-interactions-sdk/guide/c360a-api-salesforce-cdp-module-of-the-salesforce-web-sdk.html (accessed 2026-12-07)
[^s3]: Salesforce, "Sitemap (Salesforce Interactions SDK API Reference)". https://developer.salesforce.com/docs/data/salesforce-interactions-sdk/guide/c360a-api-sitemap.html (accessed 2026-12-07)
[^s4]: Salesforce, "Set Up the Salesforce Interactions SDK (Data 360 Integration Guide)". https://developer.salesforce.com/docs/data/data-cloud-int/guide/c360-a-admin-web-sdk-setup.html (accessed 2026-12-07)
[^s5]: Salesforce Developers Blog, "Understanding the Data 360 Web SDK: From Website Event to Data Model" (June 2026). https://developer.salesforce.com/blogs/2026/06/understanding-the-data-360-web-sdk (accessed 2026-12-07)
[^s6]: Salesforce, "Integrate the Salesforce Interactions SDK (Salesforce Personalization)". https://developer.salesforce.com/docs/marketing/einstein-personalization/guide/integrate-salesforce-interactions-sdk.html (accessed 2026-12-07)
[^s7]: Trailhead, "Integrate Website Engagement Data into Data 360 Effectively". https://trailhead.salesforce.com/ko/content/learn/modules/web-engagement-data-in-data-cloud/ingest-web-engagement-data (accessed 2026-12-07)
