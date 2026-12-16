---
id: kt:omniscripts
type: Feature
title: Omniscripts
aliases: [Omniscript, OmniScript, OmniScripts, Omnistudio Omniscript, Omniscript Designer, Vlocity OmniScript, OmniProcess]
domain: development
summary: >-
  Declarative, multi-step guided interactions in Omnistudio that collect and display data across pages, branch on
  user input, and call Data Mappers, Integration Procedures and external services to read and save it.
release: "Winter '27"
status: current
broader: [kt:omnistudio]
related: [kt:experience-cloud, kt:custom-labels, kt:salesforce-lightning-design-system]
relations:
  - {predicate: dependsOn, object: kt:lightning-web-components}
  - {predicate: integratesWith, object: kt:flexcards}
  - {predicate: integratesWith, object: kt:omnistudio-data-mappers}
  - {predicate: integratesWith, object: kt:omnistudio-integration-procedures}
  - {predicate: integratesWith, object: kt:business-rules-engine}
  - {predicate: alternativeTo, object: kt:screen-flow}
  - {predicate: alternativeTo, object: kt:dynamic-forms}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: coveredBy, object: kt:omnistudio-developer-certification}
  - {predicate: coveredBy, object: kt:omnistudio-consultant-certification}
sources:
  - id: s1
    title: "Explore Omniscript Group and Input Elements (Omniscript Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-omniscript-fundamentals/explore-omniscript-group-and-input-elements
    type: official-learning
    accessed: 2026-12-16
  - id: s2
    title: "Simplify Complex Processes with Omniscript (Omniscript Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-omniscript-fundamentals/simplify-complex-processes-with-omniscript
    type: official-learning
    accessed: 2026-12-16
  - id: s3
    title: "Use Action, Function, and Display Elements (Omniscript Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-omniscript-fundamentals/use-action-function-and-display-elements
    type: official-learning
    accessed: 2026-12-16
  - id: s4
    title: "Pair Omniscript with Other Omnistudio Components (Omniscript Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-omniscript-fundamentals/pair-omniscript-with-other-omnistudio-components
    type: official-learning
    accessed: 2026-12-16
  - id: s5
    title: "Omniscript Best Practices"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.os_omniscript_best_practices_8368.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Embed an Omniscript in Another Omniscript"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.os_embed_an_omniscript_in_another_omniscript_20581.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s7
    title: "Conditionally Display Omniscript Elements"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.os_conditionally_display_elements_using_the_conditional_view_property_19389.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s8
    title: "Save and Resume an Omniscript"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.os_save_and_resume_an_omniscript_9465.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s9
    title: "OmniScript Save for Later: Considerations and Limitations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005314262&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-16
  - id: s10
    title: "Building Forms (Platform Decision Guides)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/decision-guides/build-forms
    type: official-docs
    accessed: 2026-12-16
  - id: s11
    title: "Migrate From Managed Package Runtime to the Omnistudio Standard Runtime"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/08/migrate-from-managed-package-runtime-to-the-omnistudio-standard-runtime
    type: official-blog
    accessed: 2026-12-16
  - id: s12
    title: "Omnistudio Settings"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.os_omnistudio_settings.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s13
    title: "Omnistudio Releases"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000394906&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-16
  - id: s14
    title: "Salesforce Certified Omnistudio Developer Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298971&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-16
  - id: s15
    title: "Salesforce Certified Omnistudio Consultant Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298970&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-16
created: 2026-12-16
---

# Omniscripts

An Omniscript is a guided process, such as an application form or a service request, that walks a customer, partner or employee through a series of pages. Admins build it once in a declarative designer and reuse it across channels.[^s2] It provides the interface and the process logic, and hands complex data changes and external systems to other Omnistudio components.[^s4]

## How it works

A script is a tree of elements, each built on extendable Lightning web components.[^s1] There are five categories:

- **Group.** A Step is a page. Blocks group and repeat fields, Edit Blocks manage lists of records, and Type Ahead Blocks search while the user types.[^s1]
- **Input.** Typed fields check their own format. Lookup queries Salesforce through a Data Mapper, and Custom LWC embeds your own component.[^s1]
- **Action.** These call Data Mappers, Integration Procedures, HTTP endpoints, decision matrices or expression sets. They run from a button in a Step, or before, between or after Steps.[^s3]
- **Function.** Formula and Aggregate calculate values, and Messaging shows the user messages tied to a validation expression.[^s3]
- **Display.** Text Blocks hold rich text and images, and Line Breaks control the layout of the page.[^s3]

Answers collect in a single data JSON, which the designer's debug pane shows beside an action debugger. Preview can load a real record through a Context ID.[^s2]

**Conditional View** does the branching. It can show an element, make it read-only or make it required, although blocks support only the show option. Hiding an element sets its value to null in the data JSON.[^s7]

Users can launch a script from a page action button, a Flexcard action, a direct URL, or a component placed on a Lightning page or Experience Cloud site.[^s4]

## Runtimes

The standard runtime stores scripts in `OmniProcess` and `OmniProcessElement`, replacing the managed package's `OmniScript__c` and `Element__c`. It works only with the standard data model.[^s11] Salesforce's internal tests put Omniscripts at up to twice as fast on it.[^s11] Since Summer '25, enabling the Omnistudio license bundled with Industries licenses gives the standard designer and runtime by default.[^s12] Salesforce's release page lists Winter '27 version 264.6, dated September 30, 2026, as the current major release.[^s13]

## Limits and gotchas

- **Size.** Salesforce Help says to keep one script to at most 750 elements, and nested blocks to at most 10 levels.[^s5]
- **Reserved key.** Never assign `ContextId` inside a script, because it takes the record ID from the URL.[^s5]
- **One level of reuse.** A reusable Omniscript cannot contain another one, and no element name may match a name in the parent.[^s6]
- **Ripple effect.** Activating or deactivating an embedded script updates every activated parent that uses it.[^s6]
- **Saved sessions.** Deactivating or activating a script starts a new instance. To carry answers forward, turn on merging of saved data and keep the Save Object Id the same.[^s8]
- **Resume duplicates.** With that merge on, an action that fills an Edit Block can add its rows again on resume. Guard it with a flag.[^s5]
- **Save for Later gaps.** On the standard data model, guest users cannot save. Scripts embedded in other scripts or in custom LWCs are not supported either.[^s9]
- **Accessibility.** Edit Blocks in table mode do not work with screen readers, so avoid them where accessibility is required.[^s5]
- **Slow PDFs.** PDFs over 250 KB generate slowly, and those over 1 MB can take minutes and sometimes time out.[^s5]

## When to use it (and when not)

Salesforce's forms guide points most multi-page wizards without strict design needs to Screen Flow. It reserves Omniscript or LWC for sophisticated interfaces, and suggests Omnistudio when Industries customers need pixel-perfect branding or complex hierarchical data.[^s10] Dynamic Forms suits a single record's layout.[^s10]

Cost and delivery also matter. The guide lists an Industries package as a license requirement for Omnistudio and none for Screen Flow, and says Omniscripts cannot be packaged.[^s10] On the other hand, Omniscript offers jump navigation between steps, which the guide marks as unavailable in Screen Flow.[^s10]

When several actions run between steps, move them into one Integration Procedure to cut server round trips.[^s5] Avoid single-page scripts, especially as children; merge them into the parent.[^s3]

## Connections

Omniscripts are the guided-process part of Omnistudio (`broader`). Data Mappers prefill and save their data, Integration Procedures bundle server work, and Flexcards can launch a script or sit inside a Step.[^s4] Decision matrix and expression set actions connect to Business Rules Engine.[^s3] Custom labels supply translations.[^s2] The Metadata API can deploy `OmniProcess` records once Omnistudio Metadata support is on.[^s12] Screen Flow and Dynamic Forms are the main alternatives.[^s10]

Both Omnistudio exams have an Omniscripts section: 20% of the Developer exam[^s14] and 17% of the Consultant exam.[^s15]

## Sources

[^s1]: Trailhead, "Explore Omniscript Group and Input Elements (Omniscript Fundamentals)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-omniscript-fundamentals/explore-omniscript-group-and-input-elements (accessed 2026-12-16)
[^s2]: Trailhead, "Simplify Complex Processes with Omniscript (Omniscript Fundamentals)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-omniscript-fundamentals/simplify-complex-processes-with-omniscript (accessed 2026-12-16)
[^s3]: Trailhead, "Use Action, Function, and Display Elements (Omniscript Fundamentals)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-omniscript-fundamentals/use-action-function-and-display-elements (accessed 2026-12-16)
[^s4]: Trailhead, "Pair Omniscript with Other Omnistudio Components (Omniscript Fundamentals)". https://trailhead.salesforce.com/content/learn/modules/omnistudio-omniscript-fundamentals/pair-omniscript-with-other-omnistudio-components (accessed 2026-12-16)
[^s5]: Salesforce Help, "Omniscript Best Practices". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.os_omniscript_best_practices_8368.htm&type=5 (accessed 2026-12-16)
[^s6]: Salesforce Help, "Embed an Omniscript in Another Omniscript". https://help.salesforce.com/s/articleView?id=sf.os_embed_an_omniscript_in_another_omniscript_20581.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s7]: Salesforce Help, "Conditionally Display Omniscript Elements". https://help.salesforce.com/s/articleView?id=xcloud.os_conditionally_display_elements_using_the_conditional_view_property_19389.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s8]: Salesforce Help, "Save and Resume an Omniscript". https://help.salesforce.com/s/articleView?id=sf.os_save_and_resume_an_omniscript_9465.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s9]: Salesforce Help, "OmniScript Save for Later: Considerations and Limitations". https://help.salesforce.com/s/articleView?id=005314262&language=en_US&type=1 (accessed 2026-12-16)
[^s10]: Salesforce Architects, "Building Forms (Platform Decision Guides)". https://architect.salesforce.com/decision-guides/build-forms (accessed 2026-12-16)
[^s11]: Salesforce Developers Blog, "Migrate From Managed Package Runtime to the Omnistudio Standard Runtime". https://developer.salesforce.com/blogs/2026/08/migrate-from-managed-package-runtime-to-the-omnistudio-standard-runtime (accessed 2026-12-16)
[^s12]: Salesforce Help, "Omnistudio Settings". https://help.salesforce.com/s/articleView?id=sf.os_omnistudio_settings.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s13]: Salesforce Help, "Omnistudio Releases". https://help.salesforce.com/s/articleView?id=000394906&language=en_US&type=1 (accessed 2026-12-16)
[^s14]: Salesforce Help, "Salesforce Certified Omnistudio Developer Exam Guide". https://help.salesforce.com/s/articleView?id=005298971&language=en_US&type=1 (accessed 2026-12-16)
[^s15]: Salesforce Help, "Salesforce Certified Omnistudio Consultant Exam Guide". https://help.salesforce.com/s/articleView?id=005298970&language=en_US&type=1 (accessed 2026-12-16)
