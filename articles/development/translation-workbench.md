---
id: kt:translation-workbench
type: Feature
title: Translation Workbench
aliases: [Translation Language Settings, Salesforce Translation Workbench, translation workbench, Translations metadata type]
domain: development
summary: >-
  The Salesforce Setup feature for localizing an org's customizations: admins pick the languages to support,
  assign translators, and maintain translated labels for metadata such as custom labels, fields, picklists,
  flows and reports, either one by one or in bulk via export and import.
release: "Winter '27"
status: current
broader: [kt:salesforce-platform]
related: [kt:custom-labels, kt:flow-translation, kt:picklist-fields, kt:b2b-commerce, kt:web-to-case, kt:second-generation-managed-packages]
relations:
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: queriedWith, object: kt:connect-api}
  - {predicate: consumedBy, object: kt:salesforce-surveys}
sources:
  - id: s1
    title: "Enable or Disable Translation Workbench"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=customize_wbench.htm&type=0
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Metadata API Developer Guide: Translations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_translations.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Translate Your Survey (Salesforce Surveys for Admins)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-surveys-for-admins/translate-your-surveys
    type: official-learning
    accessed: 2026-12-05
  - id: s4
    title: "Connect REST API Developer Guide: Translation Workbench Resources (Beta)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.262.0.chatterapi.meta/chatterapi/connect_resources_translation_workbench_resources.htm
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "Enable Translation Workbench (B2B Commerce)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.comm_translation_workbench.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---
# Translation Workbench

Translation Workbench is the Salesforce Setup feature that localizes an org's own customizations. It lets an admin choose which languages to translate into, assign translators to each language, and manage translated values either in the workbench screens or through bulk translation.[^s1] It is available in Professional, Enterprise, Performance, Unlimited and Developer editions, in both Lightning Experience and Salesforce Classic.[^s1] Salesforce translates its own standard UI; Translation Workbench covers the labels you created, such as custom labels, custom fields, picklist values, flows, reports and apps.[^s1][^s2]

## How it works

An admin with the Customize Application permission turns the feature on from Setup by searching for **Translation Language Settings** and clicking **Enable**; the same page has a **Disable** button.[^s1] The admin then adds each language, marks it **Active**, and names the users who may translate it.[^s3][^s5] The ability to manage translations is also available through permission sets, so translator access can be granted without a profile change.[^s1]

Once the workbench is on, any customized component with no translation for a user's language falls back to the org's default language. Deactivating a language keeps its translations stored in the workbench, but users who selected that language see default-language values until it is reactivated.[^s1] Enabling it also adds language choices elsewhere in the UI: reports gain a filter-language selector, import files a language picker, and Web-to-Lead and Web-to-Case forms a language option before their HTML is generated.[^s1]

Feature-specific translation UIs sit on top of the same setup. Salesforce Surveys, for example, requires Translation Workbench to be enabled and a language activated with translators identified; the survey owner then translates the survey name, questions, answer choices and closing messages from the survey's Languages tab.[^s3] B2B Commerce uses the workbench to localize store information, and Salesforce tells store admins to add every language their stores need.[^s5]

## Translations as metadata

In source control, translations are carried by the `Translations` metadata type, introduced in API version 14.0, which Salesforce describes as part of Translation Workbench.[^s2] Each language is a file named by its locale code, such as `de.translation`, while translations that belong to a managed package carry the namespace as a prefix; object-level translations live in an `objectTranslations` folder.[^s2] The type contains subtypes for many translatable components, including custom applications, custom labels, tabs, dashboards, reports, report types, flows and flow definitions, global quick actions and prompts.[^s2] Language support is tied to API version, and the guide groups languages into fully supported, end-user and platform-only tiers, each identified by a two- or five-character code such as `en` or `en_AU`.[^s2]

For programmatic bulk work, the Connect REST API documents beta Translation Workbench resources that create asynchronous export and import jobs and report each job's status; an admin must enable the beta option on the Translation Language Settings page first.[^s4]

## Limits and gotchas

- Picklist values can't be mass-edited after creation; you must edit existing values individually, though new values can be added in bulk.[^s1]
- In a Developer Edition org that contains a managed package with translations, Translation Workbench can't be disabled after it's enabled.[^s1]
- A deactivated language silently shows default-language text to users who still have it selected, so check user language settings before deactivating.[^s1]
- The Connect REST translation resources are a beta service governed by Salesforce's Beta Services Terms; don't build a production pipeline on them without accepting that risk.[^s4]
- Survey translators on custom profiles also need Read access on the Survey object, beyond the translation permission itself.[^s3]

## When to use it

Use Translation Workbench whenever users work in more than one language and see your customizations: it is the prerequisite for translating custom labels, flows, surveys and store content.[^s1][^s3][^s5] Keep translations in source control through the `Translations` and object translation files so they deploy with the components they describe, and reserve the bulk export and import path for large translation passes handled by external translators.[^s2][^s4]

## Connections

Translation Workbench is a core platform capability (`broader: kt:salesforce-platform`).[^s1] Custom labels and flow translation both depend on it, which is why `kt:custom-labels` and `kt:flow-translation` point here; it also affects picklist values and Web-to-Case forms.[^s1][^s2] Its translations are deployed as metadata through the Metadata API (`configuredVia kt:metadata-api`), and its beta bulk export and import jobs are reached through the Connect REST API (`queriedWith kt:connect-api`).[^s2][^s4] Salesforce Surveys consumes it for survey translation, B2B Commerce uses it for localized stores, and managed packages ship translations under their namespace.[^s2][^s3][^s5]

## Sources

[^s1]: Salesforce Help, "Enable or Disable Translation Workbench". https://help.salesforce.com/s/articleView?language=en_US&id=customize_wbench.htm&type=0 (accessed 2026-12-05)
[^s2]: Salesforce Developers, "Metadata API Developer Guide: Translations". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_translations.htm (accessed 2026-12-05)
[^s3]: Trailhead, "Translate Your Survey (Salesforce Surveys for Admins)". https://trailhead.salesforce.com/content/learn/modules/salesforce-surveys-for-admins/translate-your-surveys (accessed 2026-12-05)
[^s4]: Salesforce Developers, "Connect REST API Developer Guide: Translation Workbench Resources (Beta)". https://developer.salesforce.com/docs/atlas.en-us.262.0.chatterapi.meta/chatterapi/connect_resources_translation_workbench_resources.htm (accessed 2026-12-05)
[^s5]: Salesforce Help, "Enable Translation Workbench (B2B Commerce)". https://help.salesforce.com/s/articleView?id=sf.comm_translation_workbench.htm&language=en_US&type=5 (accessed 2026-12-05)
