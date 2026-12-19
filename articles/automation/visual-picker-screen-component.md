---
id: kt:visual-picker-screen-component
type: Feature
title: Visual Picker Screen Component
aliases: [Visual Picker, flow Visual Picker, Visual Picker Screen Input Component, icon tiles in screen flows]
domain: automation
summary: >-
  A standard screen flow input component, added in Summer '25, that shows a set of Choice resources as
  clickable tiles with SLDS icons instead of a dropdown or radio list. It works only with plain Choice
  resources, not record or picklist choice sets.
release: "Winter '27"
status: current
broader: [kt:screen-flow]
related: [kt:flow-choice-resources, kt:reactive-screen-components, kt:flow-screen-component-visibility, kt:lightning-record-picker]
relations:
  - {predicate: dependsOn, object: kt:flow-choice-resources}
  - {predicate: dependsOn, object: kt:salesforce-lightning-design-system}
  - {predicate: alternativeTo, object: kt:radio-buttons-screen-component}
sources:
  - id: s1
    title: "Accelerate Automation With Summer '25 Flow Features | Be Release Ready"
    publisher: Salesforce Admins Blog (Aleksandra Radovanovic)
    url: https://admin.salesforce.com/blog/2025/accelerate-automation-with-summer-25-flow-features-be-release-ready
    type: official-blog
    accessed: 2026-12-19
  - id: s2
    title: "Jen's Top Summer '25 Features for Admins"
    publisher: Salesforce Admins Blog (Jennifer W. Lee)
    url: https://admin.salesforce.com/blog/2025/jens-top-summer-25-features-for-admins
    type: official-blog
    accessed: 2026-12-19
  - id: s3
    title: "Give Users a Choice (Screen Flows module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen-flows/give-users-a-choice
    type: official-learning
    accessed: 2026-12-19
  - id: s4
    title: "Summer '25 Release: Visual Picker Component for Screen Flows"
    publisher: Salesforce Ben (Tim Combridge)
    url: https://www.salesforceben.com/summer-25-release-visual-picker-component-for-screen-flows/
    type: community
    accessed: 2026-12-19
  - id: s5
    title: "10 New Salesforce Flow Features in Summer '25"
    publisher: Salesforce Ben (Tim Combridge)
    url: https://www.salesforceben.com/10-new-salesforce-flow-features-in-summer-25/
    type: community
    accessed: 2026-12-19
  - id: s6
    title: "#SalesforceSummer25 – Display Flow Choices Visually with the New Visual Picker Component"
    publisher: asagarwal.com
    url: https://www.asagarwal.com/?p=32999
    type: community
    accessed: 2026-12-19
created: 2026-12-19
---

The **Visual Picker** is a standard screen flow component that presents options as tiles with icons rather than as a dropdown, radio list or checkbox list. The Salesforce Admins blog describes it as icon-based selection that lays options out in a tile grid using Salesforce Lightning Design System (SLDS) icons.[^s1] It arrived in the Summer '25 release, together with icon support for Choice resources.[^s1][^s2][^s5]

## How it works

The component does not hold its own option list. Like the other choice components, it draws its options from **Choice resources**, and each choice can now carry an icon and display settings.[^s1] The icon is set on the choice resource itself, in a new "Customize User Interface" section, so the same icon follows that choice wherever the flow uses it.[^s5] Icons come from the SLDS Utility, Doctype and Standard libraries, and are picked when you create or edit a text-based choice.[^s2] Salesforce Ben notes that custom icons were not available at launch; only standard SLDS icons can be used.[^s4]

To build one, an admin creates the Choice resources (adding icons), drags Visual Picker onto a screen, sets its properties and then adds the choices.[^s6] Its properties largely match the Radio Buttons component, with one extra: a **Visual Picker Size** of small, medium or large, which controls how big the tiles are.[^s4][^s5] One community walkthrough also shows an option to let users select more than one tile; the official posts read for this article do not cover selection mode, so check it in your org before designing around it.[^s6]

## Supported choice types and limits

The main gotcha is the data source. Flow offers four choice resource types: Choice (values typed one by one), Record Choice Set, Picklist Choice Set and Collection Choice Set.[^s3] The Admins blog says the Visual Picker does not yet support Record Choice Sets or Picklist Choice Sets, and that icon support applies only to standard Choice resources.[^s1] Salesforce Ben likewise reports that only standard Choice records work, not record or collection choice sets.[^s4] In practice the Visual Picker suits a short, fixed list of options typed into the flow, not a dynamic list of records or a long picklist.

Icons on choices are not limited to this component. The same Summer '25 change added icons to the Choice Lookup component.[^s1][^s2]

## When to use it vs. alternatives

The classic choice components are Picklist and Radio Buttons for a single answer, and Multi-Select Picklist and Checkbox Group for several answers; each shows the same choices in a different way.[^s3] The Visual Picker is mainly a presentation upgrade on these. Salesforce Ben calls its value aesthetic: it does what radio buttons do, with larger buttons and icons.[^s4] The Admins blog suggests it for guided selling, surveys and onboarding, where pictures speed up a decision, such as thumbs up or down for yes or no, or one icon per product category.[^s1] Because tiles take more room than a list, Salesforce Ben advises against using the component everywhere.[^s4]

Pick a different component when the options are records or picklist values. A Record Choice Set behind a Picklist or Radio Buttons component handles a filtered record list, and Trailhead notes such sets return only the first 200 records, so filter large objects.[^s3] For searching one record among many, a record picker is the better fit.

## Connections

Visual Picker is a component of **Screen Flow** and **depends on Flow Choice Resources** for its options, limited to the plain Choice type.[^s1][^s3] Its icons **depend on the Salesforce Lightning Design System** icon libraries.[^s2] It is an **alternative to the Radio Buttons screen component**, sharing most of its properties.[^s4] Like other screen components it can be combined with **component visibility** rules and **reactive screens**, and for record lists the **Lightning Record Picker** or record choice sets serve better.[^s3][^s4]

## Sources
[^s1]: Salesforce Admins Blog, Aleksandra Radovanovic, "Accelerate Automation With Summer '25 Flow Features | Be Release Ready". https://admin.salesforce.com/blog/2025/accelerate-automation-with-summer-25-flow-features-be-release-ready (accessed 2026-12-19)
[^s2]: Salesforce Admins Blog, Jennifer W. Lee, "Jen's Top Summer '25 Features for Admins". https://admin.salesforce.com/blog/2025/jens-top-summer-25-features-for-admins (accessed 2026-12-19)
[^s3]: Trailhead, "Give Users a Choice" (Screen Flows module). https://trailhead.salesforce.com/content/learn/modules/screen-flows/give-users-a-choice (accessed 2026-12-19)
[^s4]: Salesforce Ben, Tim Combridge, "Summer '25 Release: Visual Picker Component for Screen Flows". https://www.salesforceben.com/summer-25-release-visual-picker-component-for-screen-flows/ (accessed 2026-12-19)
[^s5]: Salesforce Ben, Tim Combridge, "10 New Salesforce Flow Features in Summer '25". https://www.salesforceben.com/10-new-salesforce-flow-features-in-summer-25/ (accessed 2026-12-19)
[^s6]: asagarwal.com, "#SalesforceSummer25 – Display Flow Choices Visually with the New Visual Picker Component". https://www.asagarwal.com/?p=32999 (accessed 2026-12-19)
