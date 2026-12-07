---
id: kt:data-360-marketing-cloud-engagement-connector
type: Feature
title: Data 360 Marketing Cloud Engagement Connector
aliases: [Marketing Cloud Engagement connector for Data 360, Data Cloud Marketing Cloud connector, MCE starter data bundles, Marketing Cloud Engagement data bundle, SFMC data bundle]
domain: data-cloud-and-ai
summary: >-
  The native Data 360 (formerly Data Cloud) connection to Marketing Cloud Engagement that ingests channel data through
  starter data bundles from selected business units and lets Data 360 activate segments back to chosen business units.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:data-streams]
related: [kt:marketing-cloud-engagement, kt:marketing-cloud-connect, kt:data-model-objects, kt:automation-studio, kt:journey-builder]
relations:
  - {predicate: integratesWith, object: kt:marketing-cloud-engagement}
  - {predicate: enables, object: kt:data-cloud-activation}
  - {predicate: dependsOn, object: kt:data-lake-objects}
  - {predicate: consumedBy, object: kt:data-cloud-segmentation}
sources:
  - id: s1
    title: "Connect Your Data Sources (Customer 360 Audiences / Data 360 for Admins module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/customer-360-audiences-for-admins/connect-your-c360-data-sources
    type: official-learning
    accessed: 2026-12-07
  - id: s2
    title: "Marketing Cloud Engagement: Contact Mappings (Data 360 DMO and Mapping Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-ref/guide/c360dm-mce-contact.html
    type: official-docs
    accessed: 2026-12-07
  - id: s3
    title: "Marketing Cloud Engagement: Campaigns and Journeys Mappings (Data 360 DMO and Mapping Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/data/data-cloud-dmo-mapping/guide/c360dm-mce-campaigns.html
    type: official-docs
    accessed: 2026-12-07
  - id: s4
    title: "Integrate Data 360 and Marketing Cloud Engagement (Data Cloud-Driven Interactions in Marketing Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-clouddriven-interactions-in-marketing-cloud/integrate-data-cloud-and-marketing-cloud
    type: official-learning
    accessed: 2026-12-07
  - id: s5
    title: "Learn About Connection Steps (Data Cloud Connectors and Integrations)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-connectors-and-integrations/learn-about-connection-steps
    type: official-learning
    accessed: 2026-12-07
created: 2026-12-07
---

# Data 360 Marketing Cloud Engagement Connector

The Marketing Cloud Engagement connector is the first-party integration that links a Data 360 org to a Marketing Cloud Engagement (MCE) account. It works in two directions: it ingests MCE channel data into Data 360 through prebuilt starter data bundles, and it registers MCE business units as places where Data 360 can activate segments.[^s1] Activation targets are how Data 360 publishes segments to MCE or to advertising platforms, while data streams control when and how often a connection pulls data.[^s5]

## How it works

Setup lives in Data Cloud Setup under Salesforce Integrations and Marketing, where the Marketing Cloud Engagement tile walks through three steps.[^s1]

1. **Enter credentials**: sign in with an MCE administrator username and password.[^s1]
2. **Data source setup**: choose starter data bundles (Email, MobileConnect, MobilePush and WhatsApp are offered) and the business units to ingest from.[^s1]
3. **Business unit activation setup**: choose which MCE business units Data 360 may activate segments into.[^s1]

All bundles are preselected, and Trailhead advises keeping only the bundles for channels you actually use.[^s1] Once its data streams deploy, the bundle maps MCE data into data model objects (DMOs) automatically, so no hand mapping is needed for the standard fields.[^s2]

The contact side of the bundle creates system-generated streams such as SFMC Subscriber and SFMC Contact Point Email, Phone, App and WhatsApp. These map to the Contact Point Email, Contact Point Phone, Contact Point App, Device and Party Identification DMOs, and the subscriber key becomes the Individual Id.[^s2] One detail matters for identity resolution. SFMC Subscriber comes from the All Contacts list and leaves out subscribers who aren't active. SFMC Contact Point Email comes from All Subscribers and keeps every subscriber status.[^s2] The campaign side ingests MCE campaigns, email publications, email, push, SMS and WhatsApp templates, journeys and journey activities. It maps them to DMOs such as Campaign, Email Publication, Marketing Journey and Marketing Journey Activity. A journey-activity run table keys each run to the contact as Individual Id.[^s3]

## Activation back to MCE

Segments activated to an MCE business unit land as data extensions in a Data Cloud Segments folder inside Shared Data Extensions. Journey Builder can then pick them as entry audiences.[^s4] Standard activations refresh on a batch or incremental schedule. When an existing segment is activated, Data 360 overwrites the whole data extension and replaces every row. A rapid-publish segment can also cause a full overwrite even when the journey evaluates new records only, so Trailhead recommends the No re-entry setting for such journeys.[^s4] Consent still applies downstream. Trailhead suggests Decision Splits for later journey steps and publication or suppression lists for email sends.[^s4]

## Prerequisites and gotchas

- The connecting user needs admin access in MCE, and the MCE account must default to the enterprise ID, the top parent business unit, so it can reach child units used for activation.[^s1]
- In Data 360, a system administrator or a user with the Data Cloud Architect permission set creates the connection.[^s1]
- The connector creates automations and activities in MCE Automation Studio to move the data. Don't edit or change them, because the integration depends on them.[^s1]
- Bundle mappings are standard: subscriber status filtering differs between the subscriber and email contact-point streams, so check which stream feeds your identity resolution rules.[^s2]

## When to use it (and when not)

Use the connector when MCE is your messaging engine and Data 360 should own unified profiles, segmentation and activation into MCE journeys.[^s1][^s4] It is a different subject from Marketing Cloud Connect, the managed-package integration between a Salesforce CRM org and MCE. The Data 360 connector instead feeds MCE engagement and contact data into Data 360 and receives segments back from it.[^s1]

## Connections

The connector is a specialised source of `kt:data-streams` inside `kt:data-cloud`. It loads `kt:data-lake-objects` that its bundle maps to `kt:data-model-objects`.[^s2][^s3] It integrates with `kt:marketing-cloud-engagement` and relies on `kt:automation-studio` automations there.[^s1] Its activation half enables `kt:data-cloud-activation` of `kt:data-cloud-segmentation` output into `kt:journey-builder` audiences.[^s4] It sits alongside, but doesn't replace, `kt:marketing-cloud-connect`.[^s1]

## Sources

[^s1]: Trailhead, "Connect Your Data Sources". https://trailhead.salesforce.com/content/learn/modules/customer-360-audiences-for-admins/connect-your-c360-data-sources (accessed 2026-12-07)
[^s2]: Salesforce Developers, "Marketing Cloud Engagement: Contact Mappings". https://developer.salesforce.com/docs/data/data-cloud-ref/guide/c360dm-mce-contact.html (accessed 2026-12-07)
[^s3]: Salesforce Developers, "Marketing Cloud Engagement: Campaigns and Journeys Mappings". https://developer.salesforce.com/docs/data/data-cloud-dmo-mapping/guide/c360dm-mce-campaigns.html (accessed 2026-12-07)
[^s4]: Trailhead, "Integrate Data 360 and Marketing Cloud Engagement". https://trailhead.salesforce.com/content/learn/modules/data-clouddriven-interactions-in-marketing-cloud/integrate-data-cloud-and-marketing-cloud (accessed 2026-12-07)
[^s5]: Trailhead, "Learn About Connection Steps". https://trailhead.salesforce.com/content/learn/modules/data-cloud-connectors-and-integrations/learn-about-connection-steps (accessed 2026-12-07)
