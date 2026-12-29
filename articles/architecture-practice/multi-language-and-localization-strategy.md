---
id: kt:multi-language-and-localization-strategy
type: Concept
title: Multi-Language and Localization Strategy
aliases: [localization strategy, multilingual strategy, multi-language org design, internationalization strategy, globalization strategy]
domain: architecture-practice
summary: >-
  The architect's plan for running one Salesforce solution across languages and regions: which languages users
  and customers get and at what support level, how org and user locale, time zone and currency are set, how
  metadata labels, site content and data are translated and deployed, and who maintains translations over time.
release: "Winter '27"
status: concept
broader: [kt:solution-design-tradeoffs, kt:org-strategy]
related: [kt:translation-workbench, kt:custom-labels, kt:multiple-currencies, kt:flow-translation, kt:experience-cloud, kt:picklist-fields]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: configuredVia, object: kt:metadata-api}
sources:
  - id: s1
    title: "Regional Settings and Company Information (Company-Wide Org Settings)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/company_wide_org_settings/org_settings_regional
    type: official-learning
    accessed: 2026-12-29
  - id: s2
    title: "Metadata API Developer Guide: Translations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_translations.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s3
    title: "Create a Multilingual LWR Site (LWR Sites for Experience Cloud)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.exp_cloud_lwr.meta/exp_cloud_lwr/multilingual_lwr.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s4
    title: "Automatic Language Detection for Multilingual LWR Sites"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.exp_cloud_lwr.meta/exp_cloud_lwr/multilingual_lwr_automatic_language_detection.htm
    type: official-docs
    accessed: 2026-12-29
  - id: s5
    title: "Explore Translation and Localization (B2C Commerce Localization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/b2c-localization/b2c-explore-translation-localization
    type: official-learning
    accessed: 2026-12-29
created: 2026-12-29
---

# Multi-Language and Localization Strategy

A multi-language and localization strategy is the set of design decisions that lets one Salesforce solution serve users and customers in several languages and regions. Salesforce's own training draws the line clearly: translation changes content from one language to another, while localization also adapts currency, time zones, taxes and other regional conventions, so translation is only one part of the work.[^s5] For an architect, the strategy answers four questions early: which languages, at what support level, how regional formats are set, and how translations are produced, deployed and kept current.

## Choosing languages and support levels

Salesforce groups languages into three tiers. Fully supported languages, such as French, German, Japanese, Spanish and Simplified Chinese, get Salesforce's own translations of the standard interface.[^s2] End-user languages, such as Arabic, Polish and Turkish, translate standard labels but leave Help and untranslated labels in English, and Salesforce advises against using them as the corporate language.[^s2] Platform-only languages cover cases where Salesforce provides no default translations, so the org supplies every label itself.[^s2] Arabic and Hebrew carry right-to-left limitations, which matters for both the internal app and sites.[^s2] The tier of each target language largely sets the translation workload, so record it in the solution design.

## Locale, time zone and currency

Language and locale are separate settings. The company default locale controls date and number formats, name order, address and phone formats, and the org also has a default language and time zone.[^s1] Users outside headquarters can pick their own language, locale and time zone in their personal settings, and with multicurrency enabled they can also choose a personal currency.[^s1] Trailhead warns that time zone settings may be off by an hour around daylight-saving changes, and that changing a user's language changes the whole interface for that user.[^s1]

## Translating metadata

Labels for custom fields, picklists, tabs, reports, dashboards, flows, bots, prompts and custom labels are translated through Translation Workbench and stored in the Translations and CustomObjectTranslation metadata, one file per language code.[^s2] That makes translations deployable like any other metadata, with two gotchas: a blank translation is skipped silently during deployment, and a blank value cannot delete an existing translation.[^s2] Only Flow and autolaunched flow types support flow translation, and screen components that need the Lightning runtime cannot be translated.[^s2] Hard-coded text in Apex or Lightning components bypasses all of this, so the strategy should require custom labels for user-facing strings.

## Sites and customer channels

Experience Cloud LWR sites are translated separately from org metadata. A site can carry up to 40 languages including its default, which starts as English (US) and should be changed soon after creation.[^s3] Content can be translated in Experience Builder or exported as an XLIFF (.xlf) file and imported back, and custom component properties are translatable only when marked so in their configuration file.[^s3] Standard components have limited right-to-left support, and the Google Cloud Translation API cannot be used with LWR sites.[^s3] Visitors are routed by URL locale prefix, then a preference cookie, then their user profile, then the browser, and fall back to the site default when their language is missing.[^s4]

## Data and governance

Metadata translation does not translate record data, so the strategy must say how multilingual data such as product names or knowledge content is held, for example in per-language records or fields. B2C Commerce shows a typical fallback pattern: look for the country locale, then the language, then the default locale.[^s5] Finally, assign owners: who translates new labels each release, how translation files move through environments, and how missing translations are caught before go-live.[^s2]

## Connections

This strategy sits **under** `kt:solution-design-tradeoffs` and `kt:org-strategy`, because org-wide defaults for locale, language, time zone and currency are shared by everyone in an org, and it is **used by** the `kt:salesforce-architect`.[^s1] Metadata labels are maintained in `kt:translation-workbench` and moved with the `kt:metadata-api`, including `kt:custom-labels`, `kt:picklist-fields` and `kt:flow-translation`.[^s2] Regional money handling relies on `kt:multiple-currencies`.[^s1] Customer-facing language support runs through `kt:experience-cloud` sites.[^s3][^s4]

## Sources

[^s1]: Trailhead, "Regional Settings and Company Information", Company-Wide Org Settings module. https://trailhead.salesforce.com/content/learn/modules/company_wide_org_settings/org_settings_regional (accessed 2026-12-29)
[^s2]: Salesforce Developers, "Translations", Metadata API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_translations.htm (accessed 2026-12-29)
[^s3]: Salesforce Developers, "Create a Multilingual LWR Site", LWR Sites for Experience Cloud. https://developer.salesforce.com/docs/atlas.en-us.exp_cloud_lwr.meta/exp_cloud_lwr/multilingual_lwr.htm (accessed 2026-12-29)
[^s4]: Salesforce Developers, "Automatic Language Detection for Multilingual LWR Sites", LWR Sites for Experience Cloud. https://developer.salesforce.com/docs/atlas.en-us.exp_cloud_lwr.meta/exp_cloud_lwr/multilingual_lwr_automatic_language_detection.htm (accessed 2026-12-29)
[^s5]: Trailhead, "Explore Translation and Localization", B2C Commerce Localization module. https://trailhead.salesforce.com/content/learn/modules/b2c-localization/b2c-explore-translation-localization (accessed 2026-12-29)
