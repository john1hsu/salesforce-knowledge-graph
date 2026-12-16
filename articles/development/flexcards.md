---
id: kt:flexcards
type: Feature
title: Omnistudio Flexcards
aliases: [Flexcard, Flexcards, FlexCard, OmniStudio FlexCards, OmniUiCard, Flexcard Designer, child Flexcard]
domain: development
summary: >-
  Declarative, reusable Omnistudio UI cards that show contextual data and quick actions from sources such as Data
  Mappers and Integration Procedures, and that activate into Lightning web components for Lightning pages,
  Experience Cloud sites and Omniscripts.
release: "Winter '27"
status: current
broader: [kt:omnistudio]
related: [kt:lightning-app-builder, kt:experience-cloud, kt:custom-permissions, kt:omnistudio-developer-certification, kt:omnistudio-consultant-certification]
relations:
  - {predicate: dependsOn, object: kt:lightning-web-components}
  - {predicate: dependsOn, object: kt:field-level-security}
  - {predicate: integratesWith, object: kt:omnistudio-integration-procedures}
  - {predicate: integratesWith, object: kt:omnistudio-data-mappers}
  - {predicate: integratesWith, object: kt:omniscripts}
  - {predicate: configuredVia, object: kt:metadata-api}
sources:
  - id: s1
    title: "Get to Know Omnistudio Flexcards (Omnistudio Flexcard Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcard-fundamentals/get-to-know-omnistudio-flexcards
    type: official-learning
    accessed: 2026-12-16
  - id: s2
    title: "Explore Key Flexcard Features (Omnistudio Flexcard Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcard-fundamentals/explore-key-flexcard-features
    type: official-learning
    accessed: 2026-12-16
  - id: s3
    title: "Test and Activate Flexcards (Omnistudio Flexcard Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/es/content/learn/modules/omnistudio-flexcard-fundamentals/test-and-activate-flexcards
    type: official-learning
    accessed: 2026-12-16
  - id: s4
    title: "Configure Flexcard Settings"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.os_set_up_a_flexcard_in_the_flexcard_designer_37646.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "Activate and Publish Flexcards (Omnistudio for Managed Packages)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcards-building-and-publishing/activate-and-publish-flexcards
    type: official-learning
    accessed: 2026-12-16
  - id: s6
    title: "Enable Omnistudio Metadata API Support"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.os_enable_omnistudio_metadata_api_support.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s7
    title: "Omnistudio Flexcard (Lightning Component Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-omnistudio-flexcard.html
    type: official-docs
    accessed: 2026-12-16
  - id: s8
    title: "Migrate From Managed Package Runtime to the Omnistudio Standard Runtime"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/08/migrate-from-managed-package-runtime-to-the-omnistudio-standard-runtime
    type: official-blog
    accessed: 2026-12-16
  - id: s9
    title: "Meet the Data Source Wizard (Omnistudio for Managed Packages)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcards/meet-the-data-source-wizard
    type: official-learning
    accessed: 2026-12-16
  - id: s10
    title: "Work with Child Flexcards (Omnistudio for Managed Packages)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcards-building-and-publishing/work-with-child-flexcards
    type: official-learning
    accessed: 2026-12-16
created: 2026-12-16
---

# Omnistudio Flexcards

Flexcards are Omnistudio's declarative, reusable UI components for showing contextual information with quick actions, built without code.[^s1] A card might summarize a customer's policy or subscription on a record page and offer a button that starts an Omniscript. Cards can sit on Lightning pages, Experience Cloud pages and external sites, or inside an Omniscript.[^s1]

## How a card is built

- **Data source.** The wizard offers Data Mapper, Integration Procedure, Apex REST, Apex Remote, SOQL, SOSL, Streaming API, SDK and Custom (sample JSON) types, or none when a parent card passes the data in.[^s9]
- **States.** One card can hold several layouts and switch between them, for example for active, past-due and nonexistent subscriptions.[^s2]
- **Conditions.** These control the visibility of states, blocks and individual fields, and can draw on the user's profile.[^s2]
- **Actions and flyouts.** A flyout opens a child Flexcard, an Omniscript or a custom LWC in a modal or popover; its data source runs only when it opens.[^s2]
- **Child Flexcards.** A parent passes data through the Data Node, using `{record}` for the current record or `{records}` for all of them. The child must be activated before it can be embedded.[^s10]
- **Event listeners.** A card can react to Pubsub events, custom events and record changes.[^s4]

## Activation, publishing and runtime

Preview lets you add test parameters, switch device sizes, inspect the data JSON and debug actions.[^s3] Activating the card generates a Lightning web component, and an active card's elements cannot be edited.[^s5] Publish Options then set where it appears: App, Home, Record or Community page targets. Child cards have no targets by default.[^s5]

There are two runtimes. Standard Flexcards run natively in the org with no Omnistudio package, while custom Flexcard components run from an installed managed package.[^s5] Standard definitions live in `OmniUiCard`, which replaces the legacy `VlocityCard__c` object, and the standard runtime works only with the standard data model.[^s8] Salesforce reports averages of 2,112 ms on the standard runtime and 5,061 ms on the managed package one, from internal testing.[^s8]

Developers can place a card in their own LWC with the `lightning-omnistudio-flexcard` wrapper, passing the card's unique name in `flexcard-name`.[^s7]

## Limits and gotchas

- **Visibility is not security.** Custom permissions on a card only hide it in the UI, and a blank setting shows it to everyone. Field-level security is what governs access to the data.[^s4]
- **Late failures.** If `flexcard-name` matches no active card, deployment still succeeds and the error appears only when the page runs.[^s7]
- **Naming.** Trailhead allows underscores in card names,[^s3] but Omnistudio Metadata API support requires alphanumeric names without spaces or underscores. Avoid underscores from the start.[^s6]
- **One-way switch.** Omnistudio Metadata API support cannot be turned off once enabled, and its configuration tables must be emptied first.[^s6]
- **Delayed updates.** Salesforce Help says to allow 15–20 minutes for changes to an updated card to show up.[^s4]
- **Repeated output.** Repeat Records is on by default; turn it off for data tables, multi-record charts and containers whose children have their own data sources.[^s3][^s4]
- **Child count.** Trailhead states no limit on child cards per parent,[^s10] but advises against giving each child its own data source. Consolidate the calls in one Integration Procedure on the parent.[^s3]

## When to use it (and when not)

Use a Flexcard when users need data from several places summarized with next steps beside it, especially in an org that already uses Omniscripts and Integration Procedures.[^s1] Choose states rather than many conditional elements when the layouts really differ, and skip a child card that would hold only one text block.[^s3] For step-by-step data entry, the card should launch an Omniscript instead of trying to be the form.[^s1] If the need goes beyond the designer's elements, a custom LWC can open in a flyout, or the card can be wrapped in an LWC.[^s2][^s7]

## Connections

Flexcards are the display layer of Omnistudio (`broader`). They integrate with Data Mappers and Integration Procedures for server-side data, and with Omniscripts, which they can launch or be embedded in.[^s1][^s2] They depend on Lightning web components because activation compiles to one,[^s5] and on field-level security for data access; custom permissions only affect display.[^s4] Lightning App Builder and Experience Cloud are where admins place them,[^s5] and the Metadata API setting makes them deployable.[^s6] The two Omnistudio certifications are linked as related credentials.

## Sources

[^s1]: Trailhead, "Get to Know Omnistudio Flexcards (Omnistudio Flexcard Fundamentals)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcard-fundamentals/get-to-know-omnistudio-flexcards (accessed 2026-12-16)
[^s2]: Trailhead, "Explore Key Flexcard Features (Omnistudio Flexcard Fundamentals)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcard-fundamentals/explore-key-flexcard-features (accessed 2026-12-16)
[^s3]: Trailhead, "Test and Activate Flexcards (Omnistudio Flexcard Fundamentals)". https://trailhead.salesforce.com/es/content/learn/modules/omnistudio-flexcard-fundamentals/test-and-activate-flexcards (accessed 2026-12-16)
[^s4]: Salesforce Help, "Configure Flexcard Settings". https://help.salesforce.com/s/articleView?id=sf.os_set_up_a_flexcard_in_the_flexcard_designer_37646.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s5]: Trailhead, "Activate and Publish Flexcards (Omnistudio for Managed Packages)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcards-building-and-publishing/activate-and-publish-flexcards (accessed 2026-12-16)
[^s6]: Salesforce Help, "Enable Omnistudio Metadata API Support". https://help.salesforce.com/s/articleView?id=sf.os_enable_omnistudio_metadata_api_support.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s7]: Salesforce Developers, "Omnistudio Flexcard (Lightning Component Reference)". https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-omnistudio-flexcard.html (accessed 2026-12-16)
[^s8]: Salesforce Developers Blog, "Migrate From Managed Package Runtime to the Omnistudio Standard Runtime". https://developer.salesforce.com/blogs/2026/08/migrate-from-managed-package-runtime-to-the-omnistudio-standard-runtime (accessed 2026-12-16)
[^s9]: Trailhead, "Meet the Data Source Wizard (Omnistudio for Managed Packages)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcards/meet-the-data-source-wizard (accessed 2026-12-16)
[^s10]: Trailhead, "Work with Child Flexcards (Omnistudio for Managed Packages)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-flexcards-building-and-publishing/work-with-child-flexcards (accessed 2026-12-16)
