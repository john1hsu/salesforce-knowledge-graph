---
id: kt:related-lists
type: Feature
title: Related Lists
aliases: [related list, Dynamic Related Lists, Dynamic Related List – Single, Related List – Single, Related tab, related list filters, mass quick actions on related lists]
domain: data-model
summary: >-
  The lists of child or associated records shown on a Salesforce record page, defined on the parent's page layout or,
  with Dynamic Related Lists, configured directly in Lightning App Builder with their own columns, sort, filters and
  actions.
release: "Winter '27"
status: current
broader: [kt:page-layouts]
related: [kt:dynamic-forms, kt:compact-layouts, kt:list-views, kt:lookup-vs-master-detail, kt:junction-object, kt:lightning-experience]
relations:
  - {predicate: configuredVia, object: kt:page-layouts}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
  - {predicate: dependsOn, object: kt:lookup-vs-master-detail}
  - {predicate: consumedBy, object: kt:quick-actions}
sources:
  - id: s1
    title: "Upgrade to Dynamic Related Lists: Get Started with Dynamic Related Lists"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/upgrade-to-dynamic-related-lists/get-started-with-dynamic-related-lists
    type: official-learning
    accessed: 2026-12-30
  - id: s2
    title: "Upgrade to Dynamic Related Lists: Customize Dynamic Related Lists"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/upgrade-to-dynamic-related-lists/customize-dynamic-related-lists
    type: official-learning
    accessed: 2026-12-30
  - id: s3
    title: "Set Up a Mass Quick Action for Related Lists"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.mass_quick_actions_related_lists.htm&type=5
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Lightning Experience Customization: Customize Record Page Components and Fields"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_page_layouts
    type: official-learning
    accessed: 2026-12-30
  - id: s5
    title: "Learn MOAR in Summer '22 with Dynamic Related Lists"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2022/learn-moar-in-summer-22-with-dynamic-related-lists
    type: official-blog
    accessed: 2026-12-30
created: 2026-12-30
---

# Related Lists

A related list is a list of other records associated with the record a user is viewing, such as the opportunities, cases or files on an account. In Lightning Experience they normally sit on the record page's **Related** tab.[^s4] Each list follows a relationship in the data model: a lookup or master-detail field on the child object makes the child's records appear as a list on the parent. A brand-new custom object starts with no related lists at all; an admin has to add them.[^s4]

Salesforce offers two ways to define a related list. The classic way is the parent object's **page layout**. The newer way is the **Dynamic Related List – Single** component in Lightning App Builder.[^s1]

## How it works

**Page-layout related lists.** On a Lightning record page, App Builder controls the components, regions and record detail fields. The page layout editor still controls the buttons, links, actions and related lists the page shows.[^s4] Admins drag related lists from the layout palette into the Related Lists section, for example to add the Files list so reps can attach files to a record.[^s4] The Related Lists and Related List – Single components then render what the layout defines. Before Dynamic Related Lists, those components only let an admin change the list type. Changing which lists appear, their columns, sort order or actions meant going back to the page layout editor.[^s1]

**Dynamic Related Lists.** Introduced for Lightning App Builder in Summer '22, the Dynamic Related List – Single component is configured entirely in App Builder. Admins can add, remove, reorder and sort columns there.[^s5] Its properties include:[^s1][^s2]

- **Parent Record**: this record, or a parent such as the account's parent account, so the list can come from one level up.[^s2]
- **Related List** and **Related List Type**: the child relationship, shown as a List (default) or as Tiles, which show fewer fields.[^s2]
- **Number of Records to Display**, **Related List Fields**, **Sort Field** and **Sort Order**: the visible columns and their order.[^s2]
- **Related List Filters**: each filter has a field, an operator and a value, for example opportunities not in Closed Won or Closed Lost.[^s2]
- **Related List Label** and **Actions**: a descriptive title, plus buttons that appear only when **Show list view action bar** is checked.[^s2]

Because each instance has its own filters, the same component can be placed several times on one page against the same object. For example, one list can show high-value prospecting opportunities and another can show the rest.[^s5]

**Upgrading.** Selecting an existing Related List – Single component and clicking **Upgrade Now** converts it to the dynamic component and carries over its fields and actions.[^s1][^s5] When an admin instead picks a list from the dropdown, the fields come from the page layout if that list is on the layout, but the actions don't. If the list isn't on the layout, the fields appear in Salesforce's default order.[^s1]

**Mass quick actions.** A related list can host Create a Record or Update a Record quick actions that work on many related records at once without leaving the page.[^s3] The quick action is created on the related (child) object, not the parent. It is then added with Add Action on a Dynamic Related List – Single component, or in the related list's Buttons section on the page layout.[^s3] Setting this up requires the Customize Application permission.[^s3] If the actions don't show, turn on Show list view action bar and set the Related List Type to Enhanced List.[^s3]

## Limits and gotchas

- Dynamic related lists are supported only on desktop, and only for custom objects and record home objects enabled for Lightning Web Components.[^s1]
- Custom filters exist only on the dynamic component. A related list added from the page layout editor can't be filtered.[^s2]
- Users can't remove admin-defined filters, though they can add quick filters on the View All page.[^s2]
- Activating a page as the org default for a form factor applies it to everyone on that form factor, so test before activating.[^s2]
- Mass quick actions support only Create a Record and Update a Record types, and they won't appear until the action bar is shown.[^s3]

## When to use it (and when not)

Use Dynamic Related Lists when users need a focused, filtered view, such as only open cases or only active contracts. They also suit several slices of the same child object on one page, or column choices that differ by Lightning page instead of by page layout.[^s2][^s5] Keep page-layout related lists when the page must also work in the mobile app, because the dynamic component is desktop-only.[^s1] They are also the fallback for objects that don't support the dynamic component.[^s1] For record-level field visibility the analogous tool is Dynamic Forms. Together they move most record page design from the page layout into App Builder.[^s1][^s4]

## Connections

Related lists are part of **page layouts** (`kt:page-layouts`), which remain their classic configuration point, and they can also be **configured via** **Lightning App Builder** (`kt:lightning-app-builder`) through the dynamic component.[^s1][^s4] They **depend on** the relationships described in `kt:lookup-vs-master-detail`, and many-to-many designs surface through **junction objects** (`kt:junction-object`).[^s4] **Quick actions** (`kt:quick-actions`) use related lists as a launch surface for mass create and update.[^s3] Neighbouring UI features include **Dynamic Forms**, **compact layouts**, which feed the highlights panel, **list views**, which share the list view action bar, and **Lightning Experience**, where these components run.[^s1][^s2]

## Sources

[^s1]: Trailhead, "Upgrade to Dynamic Related Lists: Get Started with Dynamic Related Lists". https://trailhead.salesforce.com/content/learn/projects/upgrade-to-dynamic-related-lists/get-started-with-dynamic-related-lists (accessed 2026-12-30)
[^s2]: Trailhead, "Upgrade to Dynamic Related Lists: Customize Dynamic Related Lists". https://trailhead.salesforce.com/content/learn/projects/upgrade-to-dynamic-related-lists/customize-dynamic-related-lists (accessed 2026-12-30)
[^s3]: Salesforce Help, "Set Up a Mass Quick Action for Related Lists". https://help.salesforce.com/s/articleView?language=en_US&id=platform.mass_quick_actions_related_lists.htm&type=5 (accessed 2026-12-30)
[^s4]: Trailhead, "Lightning Experience Customization: Customize Record Page Components and Fields". https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_page_layouts (accessed 2026-12-30)
[^s5]: Salesforce Admins Blog, "Learn MOAR in Summer '22 with Dynamic Related Lists" (Nate Hossner, May 19, 2022). https://admin.salesforce.com/blog/2022/learn-moar-in-summer-22-with-dynamic-related-lists (accessed 2026-12-30)
