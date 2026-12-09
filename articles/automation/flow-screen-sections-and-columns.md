---
id: kt:flow-screen-sections-and-columns
type: Feature
title: Flow Screen Sections and Columns
aliases: [Section screen component, Flow Section component, multicolumn flow screens, collapsible screen flow sections]
domain: automation
summary: >-
  The Section screen component in Flow Builder, which splits a screen flow screen into one to four side-by-side
  columns sized on a 12-unit grid, can carry a header (and so collapse at runtime), and acts as a container that
  takes a single visibility rule for everything inside it.
release: "Winter '27"
status: current
broader: [kt:screen-flow]
related: [kt:repeater-screen-component, kt:screen-actions, kt:custom-flow-screen-components, kt:dynamic-forms, kt:digital-accessibility]
relations:
  - {predicate: configuredVia, object: kt:flow-builder}
  - {predicate: alternativeTo, object: kt:lightning-app-builder}
  - {predicate: dependsOn, object: kt:metadata-api}
sources:
  - id: s1
    title: "Improve Screens: Buttons, Layouts, and Data Quality"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen-flows/improve-the-look-and-feel-of-your-screens
    type: official-learning
    accessed: 2026-12-09
  - id: s2
    title: "Learn MOAR in Summer '21 with Salesforce Flow"
    publisher: Salesforce Admins Blog (Sam Reynard)
    url: https://admin.salesforce.com/blog/2021/learn-moar-in-summer-21-with-salesforce-flow
    type: official-blog
    accessed: 2026-12-09
  - id: s3
    title: "Improve Screen Flow Usability and Accessibility for All Users"
    publisher: Trailhead (Spanish locale)
    url: https://trailhead.salesforce.com/es/content/learn/modules/accessible-salesforce-customizations/enhance-screen-flow-structure-and-usability
    type: official-learning
    accessed: 2026-12-09
  - id: s4
    title: "Flow (Metadata Types)"
    publisher: Salesforce Developers (Metadata API Developer Guide)
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-flow.html
    type: official-docs
    accessed: 2026-12-09
  - id: s5
    title: "Collapsible Sections in Screen Flow"
    publisher: Automation Champion (Rakesh Gupta)
    url: https://automationchampion.com/2022/04/24/configure-collapsible-sections-in-screen-flow/
    type: community
    accessed: 2026-12-09
created: 2026-12-09
---

# Flow Screen Sections and Columns

The **Section** component is the layout tool for screen flows. Dropped onto a Screen element in Flow Builder, it divides that part of the screen into columns so that input and display components can sit side by side instead of in one long vertical stack. Trailhead sums up the admin's job as choosing the number of columns and the relative width of each one.[^s1] Any other screen component can be dragged into a column, which makes the section a container as much as a layout grid.[^s2]

## History

Multicolumn flow screens became generally available in **Summer '21**, announced on the Salesforce Admins blog as the Section component.[^s2] The underlying metadata (a section field and its column fields) is available from API version 51.0.[^s4] A later release added collapsible sections: Automation Champion's 2022 walkthrough, built on a flow running at API version 55, shows a section with a header collapsing at runtime without code.[^s5]

## How it works

- **Columns.** Each section holds between one and four columns, added with **+Add Column** in the section's properties panel.[^s2][^s1]
- **Widths.** Each column's width is set in twelfths, for example "9 of 12" or "6 of 12 (Half Width)"; Trailhead's three-column example uses 3, 3 and 6 of 12.[^s1] The Metadata API describes screen-component width as a share of a 12-column grid.[^s4]
- **Header.** Checking **Include Header** and entering a label gives the section a visible title, which groups related fields into a logical block.[^s3] In metadata, the section's header choice is stored as values such as `SectionWithHeader` and `SectionWithoutHeader`.[^s4]
- **Collapsing.** A section with a header can be collapsed and expanded by the running user, which keeps long screens manageable.[^s5]
- **Visibility.** Instead of repeating the same conditional-visibility rule on every component, the Admins blog recommends putting one rule on the section that contains them.[^s2]

In the flow's XML, a section is a screen field of type `RegionContainer` and each column is a nested screen field of type `Region`, with the column's own components nested inside it.[^s4]

## Gotchas and design tips

The Admins blog suggests leaving a thin, empty column on each side as a margin to narrow a form visually, a trick that only works because widths are relative.[^s2] Because widths are relative units of twelve rather than fixed sizes, the same section stretches or shrinks with the container the flow runs in, so it is worth previewing the screen where users will actually see it.[^s1] And because a visibility rule on a section governs every component inside it, keep components with different display conditions in different sections.[^s2]

Accessibility guidance in Trailhead's screen flow usability unit is to use real field labels rather than display text placed above an input, because screen readers don't treat that text as the field's label. Section headers should group fields into a meaningful structure, not just decorate them.[^s3]

## When to use it

Use sections when a screen has many inputs or groups of related fields, since side-by-side columns and labelled groups shorten the screen and give it a logical structure.[^s1][^s3] For a plain record page with no guided process, **Dynamic Forms** in Lightning App Builder offers its own sections and columns without building a flow. For entering a variable number of records on one screen, the **Repeater** component fits better than many identical sections.

## Connections

The Section component is part of **Screen Flow** and is configured in **Flow Builder**.[^s1] Its stored form is the Flow type of the **Metadata API**, so sections deploy with the flow definition.[^s4] It sits alongside the **Repeater**, **screen actions** and **custom flow screen components** on the same screens, and it is the flow-side counterpart of the sections and columns that **Dynamic Forms** offers on Lightning record pages. Its header and labelling choices tie it to **digital accessibility** practice.[^s3]

## Sources
[^s1]: Trailhead, "Improve Screens: Buttons, Layouts, and Data Quality". https://trailhead.salesforce.com/content/learn/modules/screen-flows/improve-the-look-and-feel-of-your-screens (accessed 2026-12-09)
[^s2]: Salesforce Admins Blog, Sam Reynard, "Learn MOAR in Summer '21 with Salesforce Flow". https://admin.salesforce.com/blog/2021/learn-moar-in-summer-21-with-salesforce-flow (accessed 2026-12-09)
[^s3]: Trailhead, "Improve Screen Flow Usability and Accessibility for All Users". https://trailhead.salesforce.com/es/content/learn/modules/accessible-salesforce-customizations/enhance-screen-flow-structure-and-usability (accessed 2026-12-09)
[^s4]: Salesforce Developers, Metadata API Developer Guide, "Flow". https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-flow.html (accessed 2026-12-09)
[^s5]: Automation Champion, Rakesh Gupta, "Collapsible Sections in Screen Flow". https://automationchampion.com/2022/04/24/configure-collapsible-sections-in-screen-flow/ (accessed 2026-12-09)
