---
id: kt:custom-labels
type: Feature
title: Custom Labels
aliases: [custom label, CustomLabel, CustomLabels metadata type, $Label, System.Label, "@salesforce/label"]
domain: development
summary: >-
  Named, translatable text values stored as org metadata that Apex, Lightning web components, Aura components,
  Visualforce, Flow and Lightning App Builder reference by name, so user-facing strings are not hard-coded.
release: "Winter '27"
status: current
broader: [kt:salesforce-platform]
related: [kt:custom-metadata-types, kt:custom-settings, kt:flow-formula-resources, kt:static-resources, kt:second-generation-managed-packages]
relations:
  - {predicate: consumedBy, object: kt:apex}
  - {predicate: consumedBy, object: kt:lightning-web-components}
  - {predicate: consumedBy, object: kt:aura-components}
  - {predicate: consumedBy, object: kt:flow-builder}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:translation-workbench}
sources:
  - id: s1
    title: "Custom Labels"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&amp=&id=sf.cl_about.htm&amp=&type=5
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Metadata API Developer Guide: CustomLabels"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_customlabels.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Apex Reference Guide: Label Class"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_Label.htm
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "Lightning Web Components Developer Guide: Access Labels"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-labels.html
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "Lightning Aura Components Developer Guide: Using Custom Labels"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/labels_value_provider_platform.htm
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---
# Custom Labels

Custom labels are named text values that live in an org's metadata rather than in code. Developers and admins reference a label by its API name from Apex, Visualforce, Lightning components, Flow Builder and Lightning App Builder, and the platform returns the text in the running user's language when a translation exists. They are the standard way to keep error messages, help text, button captions and other user-facing strings out of source code, so the text can be changed or translated without a deployment of the code that uses it.[^s1] Custom labels are available in Developer, Professional, Enterprise, Performance and Unlimited editions, in both Lightning Experience and Salesforce Classic.[^s1]

## How it works

Admins create labels in Setup under **Custom Labels**; creating, editing or deleting one needs the Customize Application permission, while adding or overriding a translation needs Manage Translation (or View Setup and Configuration plus being designated a translator).[^s1] Each label has a short description used in merge fields, a value, a language, a `protected` flag and optional categories that help filter list views.[^s2]

Every consuming technology has its own reference syntax:[^s1][^s4][^s5]

- **Apex**: `System.Label.Label_name`, or the dynamic `System.Label.get(namespace, label)` and `get(namespace, label, language)` overloads.[^s3]
- **Lightning web components**: `import greeting from "@salesforce/label/c.greeting";`, then expose it as a property and bind it in the template.[^s4]
- **Aura components**: `{!$Label.c.labelName}` in markup, or `$A.get("$Label.namespace.labelName")` in JavaScript.[^s5]
- **Visualforce and Flow Builder**: the `$Label` global variable; **Lightning App Builder**: `{!$Label.customLabelName}`.[^s1]

The `c` namespace refers to the org's default namespace; labels from an org with its own namespace or from a managed package are referenced as `namespace.labelName`.[^s4][^s5] In Apex, passing a null namespace to `Label.get` uses the package namespace, and an empty string means the org namespace; `Label.translationExists(namespace, label, language)` reports whether a translation exists for a given language before you request it.[^s3] When a translation exists for the requested language, `get` returns it even if that differs from the user's current language, which is useful for generating content such as emails in a recipient's language.[^s3]

In source form, master values are stored in a `CustomLabels.labels` file and translations sit in a `translations` folder as `localeCode.translation` files.[^s2] In a Salesforce DX project, label files can live in any subdirectory of `force-app/main/default`, using the `CustomLabels` XML root.[^s4]

## Limits and gotchas

- An org can hold up to 5,000 custom labels, and labels installed from managed packages don't count toward that number.[^s1]
- A label value can be up to 1,000 characters; the optional categories string is limited to 255 characters.[^s2][^s3]
- Translations require the Translation Workbench to be enabled; Aura notes that label or locale changes may not appear until the user logs out and back in.[^s5]
- Protected labels in a managed package can't be accessed from a different namespace.[^s3]
- In `package.xml`, the `CustomLabels` type is retrieved only with the `*` wildcard; to retrieve specific labels, list them under the singular `CustomLabel` type.[^s2]
- You can't retrieve the `CustomLabels` type with a namespace, and the Aura markup syntax works only in `.cmp` and `.app` resources.[^s2][^s5]
- When packaging for AppExchange, include the labels your components use and explicitly package the translation languages you want to ship.[^s1]

## When to use it (and when not)

Use custom labels for short, translatable, user-facing text that several components share. They are not a configuration store: values that drive logic, need typed fields or have many attributes per record belong in custom metadata types, and per-user or per-profile settings belong in custom settings. Long rich content, images and libraries belong in static resources rather than labels, given the 1,000-character value limit.[^s2]

## Connections

Custom labels sit on the core platform (`broader: kt:salesforce-platform`) and are consumed by Apex, Lightning web components, Aura components and Flow Builder through the reference syntaxes above.[^s1][^s4] In Flow they are one of the global variables available to formula resources, which is why `kt:flow-formula-resources` points here.[^s1] They are deployed as `CustomLabels`/`CustomLabel` metadata through the Metadata API (`configuredVia`), and their translations depend on the Translation Workbench (`dependsOn kt:translation-workbench`).[^s2][^s5] They are often weighed against custom metadata types, custom settings and static resources for storing non-code assets, and managed and second-generation packages carry them to subscriber orgs, subject to namespace and protection rules.[^s1][^s3]

## Sources

[^s1]: Salesforce Help, "Custom Labels". https://help.salesforce.com/s/articleView?language=en_US&amp=&id=sf.cl_about.htm&amp=&type=5 (accessed 2026-11-29)
[^s2]: Salesforce Developers, "Metadata API Developer Guide: CustomLabels". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_customlabels.htm (accessed 2026-11-29)
[^s3]: Salesforce Developers, "Apex Reference Guide: Label Class". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_Label.htm (accessed 2026-11-29)
[^s4]: Salesforce Developers, "Lightning Web Components Developer Guide: Access Labels". https://developer.salesforce.com/docs/platform/lwc/guide/create-labels.html (accessed 2026-11-29)
[^s5]: Salesforce Developers, "Lightning Aura Components Developer Guide: Using Custom Labels". https://developer.salesforce.com/docs/atlas.en-us.lightning.meta/lightning/labels_value_provider_platform.htm (accessed 2026-11-29)
