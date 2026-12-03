---
id: kt:flow-translation
type: Feature
title: Flow Translation
aliases: [translating flows, flow translations, multilingual flows, FlowTranslation, FlowDefinitionTranslation]
domain: automation
summary: >-
  Localizing the user-facing labels of a flow (definition and version names, screens, screen fields, choices, stages)
  through Translation Workbench and the Translations metadata type, with custom labels via $Label as the fallback
  for screen components the workbench can't translate.
release: "Winter '27"
status: current
broader: [kt:flow-builder, kt:translation-workbench]
related: [kt:screen-flow, kt:custom-labels, kt:flow-choice-resources, kt:flow-stages, kt:data-table-screen-component, kt:flow-orchestrator]
relations:
  - {predicate: dependsOn, object: kt:translation-workbench}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: alternativeTo, object: kt:custom-labels}
  - {predicate: integratesWith, object: kt:flow-text-templates}
sources:
  - id: s1
    title: "Considerations for Translating Flows"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?language=en_US&id=workbench_flow_considerations.htm&type=0
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Translate Flow Screen Components"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?id=sf.flow_translate.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Translations (Metadata API Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-translations.html
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Translate Your Survey (Salesforce Surveys for Admins, Trailhead)"
    publisher: Salesforce
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-surveys-for-admins/translate-your-surveys
    type: official-learning
    accessed: 2026-12-03
created: 2026-12-03
---

# Flow Translation

**Flow translation** is how an org shows the same flow to users in several languages. Instead of cloning a flow per language, an admin keeps one flow whose labels are written in the org's primary language and adds translations for them in **Translation Workbench**; Salesforce recommends the workbench for multilingual labels on most flow screen components.[^s2] Flow label translation is offered in Professional, Enterprise, Performance, Unlimited and Developer Editions, in both Lightning Experience and Salesforce Classic.[^s1]

## How it works

Translation Workbench is switched on from **Translation Language Settings** in Setup. An admin then activates each target language and assigns the users who will act as its translators.[^s4] Translators can work directly in the workbench, or **export** translation files, hand them to a translation team and **import** the results, which helps with long text.[^s1]

Under the hood, flow translations are part of the **Translations** metadata type, which carries Translation Workbench data for each supported language, so they can be retrieved and deployed like other metadata.[^s3] Two levels exist:

- A **flow definition translation** holds the translated name of the flow as a whole plus a list of version translations; by default a definition inherits the active version's label, and setting one ends that inheritance.[^s3]
- A **flow version translation** holds translated labels for the version's choices, screens, stages, text templates and custom error messages, and since API 63.0 for Flow Orchestrator stages and steps too.[^s3]
- Screen translations cover each screen's fields (label, help text, validation error message) and, from API 54.0, the Back, Next/Finish and Pause button labels.[^s3]

The metadata reference states that only the `Flow` (screen) and `AutolaunchedFlow` process types support translation, and that text-template translation is available only in flows created through Salesforce Surveys.[^s3] Retrieved files are named per locale, for example `de.translation`, and a packaged translation carries its namespace prefix.[^s3]

At runtime, if a label has no translation in the user's language, Salesforce uses the fallback language's translation, and if that is missing too, the primary label.[^s1]

## Limits and gotchas

- Translated flow definition and version names can be up to 255 characters; other flow label translations up to 1,000.[^s1]
- A translation can only reference a merge field that appears in the primary label's first 1,000 characters, and each merge field counts as 66 characters against that limit.[^s1]
- Text templates and merge field values aren't translated, and right-to-left languages aren't supported.[^s1]
- Translation Workbench loads the Flow list only when a flow type has 1,000 or fewer flows, active and inactive combined.[^s1]
- Saving a new version (or saving as a new flow) copies as many translations as Salesforce can, matched by each label's unique name, so renaming a label's API name orphans its translations.[^s1]
- Labels removed from a flow don't carry their translations forward, and deleting a flow deletes its translations.[^s1]
- In managed-package flows the Master Definition Name isn't shown on the Translate or Override pages; edit the flow label and then update the translation.[^s1]
- Exported files truncate primary labels after 1,000 characters.[^s1]
- Deploying a blank label skips it silently rather than deleting an existing translation.[^s3]
- Screen components that need the Lightning runtime aren't supported by version translations.[^s3]

## When to use it (and when not)

Use Translation Workbench whenever a screen flow serves users who work in different languages and the components support it.[^s2] Beta screen components and some generally available ones don't, so for those, create **custom labels** first and reference them through the `$Label` global variable; Salesforce also recommends custom labels for translated Data Table column headers.[^s2] Because the workbench matches translations by unique name, settle element API names before translating, so each new version inherits translations instead of starting over.[^s1]

## Connections

Flow translation is a capability of **Flow Builder** that **depends on Translation Workbench**, where languages and translators are set up.[^s4][^s2] Its translations travel as **Translations** metadata, so it is configured via the **Metadata API** like other workbench data.[^s3] **Custom labels** are the documented alternative for components the workbench can't reach, including **Data Table** headers.[^s2] The translatable parts mirror other automation nodes: **screen flows**, **choice resources**, **flow stages** and **Flow Orchestrator** stages and steps, plus survey **text templates**.[^s3]

## Sources
[^s1]: Salesforce Help, "Considerations for Translating Flows". https://help.salesforce.com/s/articleView?language=en_US&id=workbench_flow_considerations.htm&type=0 (accessed 2026-12-03)
[^s2]: Salesforce Help, "Translate Flow Screen Components". https://help.salesforce.com/s/articleView?id=sf.flow_translate.htm&language=en_US&type=5 (accessed 2026-12-03)
[^s3]: Salesforce Developers, "Translations", Metadata API Developer Guide. https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-translations.html (accessed 2026-12-03)
[^s4]: Trailhead, "Translate Your Survey", Salesforce Surveys for Admins. https://trailhead.salesforce.com/content/learn/modules/salesforce-surveys-for-admins/translate-your-surveys (accessed 2026-12-03)
