---
id: kt:field-level-help
type: Feature
title: Field-Level Help
aliases: [field help text, help text, inline help text, inlineHelpText, field-level help text]
domain: data-model
summary: >-
  Optional per-field help text an admin writes for a standard or custom field, shown to users in a popover when they
  hover over or focus the info icon beside the field; stored in metadata as the CustomField inlineHelpText value.
release: "Winter '27"
status: current
broader: [kt:custom-fields]
related: [kt:standard-fields, kt:field-level-security, kt:data-dictionary, kt:data-governance, kt:picklist-fields, kt:lightning-web-components]
relations:
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: queriedWith, object: kt:apex-schema-describe-methods}
  - {predicate: consumedBy, object: kt:visualforce}
sources:
  - id: s1
    title: "CustomField (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-customfield.html
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Helptext (Lightning Component Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-helptext.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "DescribeFieldResult Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_fields_describe.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Work with Standard and Custom Fields (Customize a Salesforce Object project)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/standard-custom-fields
    type: official-learning
    accessed: 2026-12-02
  - id: s5
    title: "The Importance of Salesforce Help Text"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2014/importance-salesforce-help-text
    type: official-blog
    accessed: 2026-12-02
  - id: s6
    title: "How to Document Inside Your Salesforce Instance"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/how-to-document-inside-your-salesforce-instance/
    type: official-blog
    accessed: 2026-12-02
  - id: s7
    title: "Visualforce: Displaying help text on input areas"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2012/02/visualforce-displaying-help-text-on-input-areas
    type: official-blog
    accessed: 2026-12-02
created: 2026-12-02
---

# Field-Level Help

Field-level help is the short, admin-written explanation attached to an individual field. In Lightning Experience it appears as an "i" info icon next to the field label (a "?" in Salesforce Classic), and the text pops up when a user mouses over it.[^s6] It is the cheapest piece of in-app documentation an org has: it sits exactly where users enter data, so it can tell them what a field means and what to put in it without sending them to a separate guide.[^s5]

## How it works

Admins set the text in the **Help Text** box when creating or editing a field in Object Manager (Fields & Relationships). Trailhead's object-customization project, for example, adds help text to the standard Account Rating field explaining that it reflects the likelihood of a sale in the next six months.[^s4] The same field also has a separate **Description**, which users never see; the Trailhead project fills in both on a new field.[^s4] A common split: help text tells end users what the field is for, while the description records how it works and which teams rely on it, for admins.[^s6]

In metadata, the text is the optional `inlineHelpText` string on the CustomField type, described simply as the content of field-level help.[^s1] Standard fields are supported by that type only when they are customizable, meaning fields to which you can add help text or turn on history or feed tracking; system fields such as CreatedById are not.[^s1] Because help text lives in field metadata, it moves between orgs with the field through the Metadata API.[^s1]

Code can read the text too. In Apex, `Schema.DescribeFieldResult.getInlineHelpText()` returns the field-level help content as a String.[^s3] Visualforce pages can reference it through the `$ObjectType` global, for example `$ObjectType.Account.Fields.CustomerPriority__c.inlineHelpText`, to reuse admin-maintained help instead of hard-coding it.[^s7] In Lightning, the `lightning-helptext` base component renders an icon with a popover and is documented as useful for showing field-level help; it works in Lightning Experience, Experience Builder sites and the Salesforce mobile app.[^s2]

## Limits and gotchas

- **Length.** The component reference states a 510-character limit when it displays field-level help on a record.[^s2] A 2019 Salesforce blog quoted 255 characters, so treat older guidance with care.[^s6]
- **Plain text only.** `lightning-helptext` does not support HTML markup, so formatting and links in help text won't render as rich content.[^s2]
- **Discoverability and accessibility.** The popover shows on hover or keyboard focus (tap on iOS); Salesforce advises putting truly important information in visible text rather than only in a tooltip.[^s2]
- **Scope.** Help text can be updated for all fields, including standard fields and fields inside managed packages.[^s6]

## When to use it (and when not)

Use help text for any field whose meaning, format or allowed values aren't obvious from the label. Salesforce's admin guidance suggests explaining why the field matters, listing what each picklist value means, and auditing fields for missing help on a regular schedule.[^s5] Keep it short: the component guidance calls for a small amount of text for readability.[^s2] For longer process guidance, inline instructions on the page or a fuller description in the field's Description and an org data dictionary serve better.[^s6][^s7]

## Connections

Field-level help is a property of [[custom-fields]] and customizable [[standard-fields]], defined in the CustomField metadata that the [[metadata-api]] deploys.[^s1] It is read at runtime through [[apex-schema-describe-methods]] and surfaced in [[visualforce]] and [[lightning-web-components]] UIs.[^s3][^s7][^s2] It sits alongside [[field-level-security]] on the same field-setup screens: security decides who sees or edits the field, help text explains it.[^s4] Together with field descriptions it is the in-org layer of a [[data-dictionary]] and of [[data-governance]] practice, and it is especially useful on [[picklist-fields]], where each value's meaning should be spelled out.[^s6][^s5]

## Sources
[^s1]: Salesforce Developers, "CustomField (Metadata API Developer Guide)". https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-customfield.html (accessed 2026-12-02)
[^s2]: Salesforce Developers, "Helptext (Lightning Component Reference)". https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-helptext.html (accessed 2026-12-02)
[^s3]: Salesforce Developers, "DescribeFieldResult Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_methods_system_fields_describe.htm (accessed 2026-12-02)
[^s4]: Trailhead, "Work with Standard and Custom Fields". https://trailhead.salesforce.com/content/learn/projects/customize-a-salesforce-object/standard-custom-fields (accessed 2026-12-02)
[^s5]: Salesforce Admins Blog, "The Importance of Salesforce Help Text" (2014). https://admin.salesforce.com/blog/2014/importance-salesforce-help-text (accessed 2026-12-02)
[^s6]: Salesforce, "How to Document Inside Your Salesforce Instance" (2019). https://www.salesforce.com/blog/how-to-document-inside-your-salesforce-instance/ (accessed 2026-12-02)
[^s7]: Salesforce Developers Blog, "Visualforce: Displaying help text on input areas" (2012). https://developer.salesforce.com/blogs/2012/02/visualforce-displaying-help-text-on-input-areas (accessed 2026-12-02)
