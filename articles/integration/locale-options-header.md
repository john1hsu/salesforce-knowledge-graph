---
id: kt:locale-options-header
type: Feature
title: LocaleOptions Header
aliases: [LocaleOptions, LocaleOptions SOAP header, Locale Options Header, setLocaleOptions]
domain: integration
summary: >-
  The SOAP API header that names the locale (for example de_DE) in which label text comes back from four
  describe calls: describeSObject(), describeSObjects(), describeDataCategoryGroups() and
  describeDataCategoryGroupStructures(). It has a single string field, language, and lets one integration user
  fetch metadata labels in several languages without switching the user's own language setting.
release: "Winter '27"
status: current
broader: [kt:salesforce-apis]
related: [kt:session-header, kt:sforce-call-options-header, kt:translation-workbench, kt:data-categories, kt:apex-schema-describe-methods]
relations:
  - {predicate: consumedBy, object: kt:soap-api}
  - {predicate: alternativeTo, object: kt:user-interface-api}
sources:
  - id: s1
    title: "LocaleOptions (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_localeheader.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s2
    title: "SOAP Headers (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/soap-headers.html
    type: official-docs
    accessed: 2026-12-28
  - id: s3
    title: "describeSObjects() (Describe Calls, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-describesobjects.html
    type: official-docs
    accessed: 2026-12-28
  - id: s4
    title: "describeDataCategoryGroups() (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_describedatacategorygroups.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s5
    title: "describeDataCategoryGroupStructures() (SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_describedatacategorygroupstructures.htm
    type: official-docs
    accessed: 2026-12-28
  - id: s6
    title: "Translations (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta.%20%20/api_meta/meta_translations.htm
    type: official-docs
    accessed: 2026-12-28
created: 2026-12-28
---

# LocaleOptions Header

LocaleOptions is one of the 19 SOAP headers in the SOAP API guide, and its index entry describes it simply as the header that sets the language of returned labels.[^s2] A client sets it on a connection before a describe call to ask for labels in a specific locale, so one integration user can fetch the same metadata in several languages.[^s1] It is about labels only; the guide lists no effect on data calls.[^s1]

## Which calls honor it

The header applies to exactly four describe calls:[^s1]

- `describeSObject()` and `describeSObjects()`, which return object and field metadata such as labels, plural labels and picklist values.[^s1][^s3]
- `describeDataCategoryGroups()`, which returns the category groups for KnowledgeArticleVersion or Question, each with a name, label and description.[^s4]
- `describeDataCategoryGroupStructures()`, which returns the category tree of each requested group, with a label on every category.[^s5]

Other describe calls, and data calls such as `query()` or `create()`, are not on its list.[^s1]

## The language field

The header has one field, `language`, a string that must hold a valid user locale code made of language and country, such as `de_DE` or `en_GB`.[^s1] The guide points to the Language field of CategoryNodeLocalization for the set of accepted values.[^s1] The guide's Java sample calls `setLocaleOptions` on the connection and then calls `describeSObject("Account")`.[^s1] Note that the sample's comment speaks of the logged-in user's locale while the code hard-codes `en_US`, so read the code, not the comment.[^s1] The guide doesn't document a default value or what happens with an unsupported code, so test that behavior in a sandbox before relying on it.[^s1]

## Where translated labels come from

The header only chooses which translation to return; someone still has to supply the translations. Labels for custom applications, custom labels, tabs, reports, flows and similar components are translated through the Translation Workbench and stored as the Translations metadata type, one file per locale such as `de.translation`.[^s6] Because the header selects existing translations rather than creating them, check Translation Workbench coverage for each target locale before building a multilingual integration around it.[^s6]

## Limits and gotchas

- The header doesn't lift call limits: `describeSObjects()` still returns at most 100 objects per call, whatever locale you request.[^s3]
- For data categories, call `describeDataCategoryGroups()` first to learn valid group and object pairs, then pass them to `describeDataCategoryGroupStructures()`; set `topCategoriesOnly` to false to get every category the user can see.[^s4][^s5]
- Results are per call, so caching describe output must key on locale as well as object, or one language's labels will leak into another's screens.[^s1][^s3]

## When to use it

Use LocaleOptions when a SOAP-based integration, middleware layer or external portal renders Salesforce field and category labels to people who work in different languages, and you want one integration user to fetch each language on demand.[^s1] For Knowledge-driven help centers, combine it with the two data category describes to build translated category navigation.[^s4][^s5] The header belongs to the SOAP API, so it matters only to SOAP clients; REST-based clients should look at REST options such as the User Interface API instead.[^s1][^s2]

## Connections

- **broader → Salesforce APIs**: it is one of the SOAP API's request headers.[^s2]
- **consumedBy → SOAP API**: only SOAP describe calls read it.[^s1]
- **related → SessionHeader, Sforce-Call-Options Header**: sibling headers in the same family; SessionHeader authenticates the call while LocaleOptions shapes its label language.[^s2]
- **related → Translation Workbench**: the source of the translated labels the header selects.[^s6]
- **related → Data Categories**: two of its four calls describe data category groups and trees.[^s4][^s5]
- **related → Apex Schema Describe Methods**: the in-platform describe route.
- **alternativeTo → User Interface API**: a REST option for non-SOAP clients.

## Sources

[^s1]: Salesforce Developers, "LocaleOptions", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_localeheader.htm (accessed 2026-12-28)
[^s2]: Salesforce Developers, "SOAP Headers", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/soap-headers.html (accessed 2026-12-28)
[^s3]: Salesforce Developers, "describeSObjects()", SOAP API Developer Guide. https://developer.salesforce.com/docs/platform/api/guide/sforce-api-calls-describesobjects.html (accessed 2026-12-28)
[^s4]: Salesforce Developers, "describeDataCategoryGroups()", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_describedatacategorygroups.htm (accessed 2026-12-28)
[^s5]: Salesforce Developers, "describeDataCategoryGroupStructures()", SOAP API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_calls_describedatacategorygroupstructures.htm (accessed 2026-12-28)
[^s6]: Salesforce Developers, "Translations", Metadata API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta.%20%20/api_meta/meta_translations.htm (accessed 2026-12-28)
