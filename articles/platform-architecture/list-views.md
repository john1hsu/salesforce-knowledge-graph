---
id: kt:list-views
type: Feature
title: List Views
aliases: [list view, custom list view, ListView, object home list views, Recently Viewed list]
domain: platform-architecture
summary: >-
  Saved, filtered tables of records on an object's home page that users and admins define with filters, columns and sort order, share with groups or roles, edit inline, chart, and switch to Kanban; deployed as ListView metadata.
release: "Winter '27"
status: current
broader: [kt:lightning-experience]
related: [kt:kanban, kt:bulk-screen-flows-from-list-views, kt:public-groups, kt:salesforce-classic, kt:role-hierarchy]
relations:
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: contrastsWith, object: kt:reports-and-dashboards}
sources:
  - id: s1
    title: "Work with List Views (Lightning Experience for Salesforce Classic Users)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/work-with-list-views
    type: official-learning
    accessed: 2026-12-19
  - id: s2
    title: "Create and Customize List Views (Enhance Salesforce List Views and Charts)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_list
    type: official-learning
    accessed: 2026-12-19
  - id: s3
    title: "Sort List Views by Multiple Columns for Enhanced Insights"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/platform-app-builder-certification-maintenance-winter-26/get-hands-on-and-sort-list-views-by-multiple-columns
    type: official-learning
    accessed: 2026-12-19
  - id: s4
    title: "ListView (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_listview.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s5
    title: "ListView (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_listview.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s6
    title: "Create a Custom List View in Salesforce Classic"
    publisher: Salesforce Help
    url: https://help.salesforce.com/HTViewHelpDoc?id=customviews.htm
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# List Views

A list view is a saved query rendered as a table on an object's home page: it shows the records of one object that
match a set of filters, with the columns and sort order its owner chose. Salesforce Help frames the purpose simply: to
see a specific set of records, such as contacts or documents, you create a custom list view.[^s6] In Lightning
Experience, list views sit on object home pages, all matching rows load on a single scrolling page rather than in
numbered pages, and column text can be wrapped or clipped.[^s1]

## How it works

Users create a view from **List View Controls > New** (or clone an existing one), name it, then add filters and pick
fields while a live preview shows the result.[^s1] Each filter is a field, an operator such as "equals", and a value,
and several filters combine with AND by default.[^s2] Columns are chosen in **Select Fields to Display**, and clicking a
column header sorts by that column, with an arrow showing the direction.[^s2]

Sharing is part of the definition. A view can stay private, be visible to all users, or be shared with chosen groups
or roles, and sharing can be changed later through **List View Controls > Sharing Settings**.[^s2] Creating views
needs the "Create and Customize List Views" permission, while creating, editing or deleting public views needs
"Manage Public List Views".[^s6]

The **Recently Viewed** list is the default landing view on an object home page unless the user pins another view.
It can't be filtered, cloned or used for actions, and its fields are set by the admin; a separate
"Recently Viewed [Object]" view can be filtered.[^s1]

## Working with records in a view

- **Inline edit:** editable cells show a pencil on hover and locked cells show a lock icon.[^s2] Users can edit several cells and save once, or change a field on one selected record and apply it to all selected records.[^s1]
- **Multi-column sort:** sort by up to five columns, each ascending or descending, via the Column Sort button; the setting persists until reset from List View Controls.[^s3] It is generally available in Lightning Experience in all editions except Starter and Pro Suite.[^s3]
- **Charts:** vertical bar, horizontal bar and donut charts summarise a view with sum, count or average, and work on any view you can see except the Recently Viewed landing page.[^s1][^s2]
- **Kanban:** any view except Recently Viewed can switch to Kanban, which groups cards into columns by a chosen field and lets users drag cards to change that field's value; fields and filters carry over from the view.[^s1]

## As metadata

List views deploy through the Metadata API as the `ListView` type, available for custom objects from API 14.0 and for
standard objects such as Account from API 17.0.[^s4] A definition holds a required `filterScope`, a list of `filters`
(field, operation, value), the `columns` to show, optional `booleanFilter` logic such as `(1 AND 2) OR 3`, a `queue`
for queue views, and `sharedTo` for visibility.[^s4] Filter operations include equals, contains, startsWith, includes
and excludes, plus `within` for distance criteria on location fields.[^s4]

Gotchas: views restricted to "Visible only to me" can't be reached through the Metadata API, standard list views for
Task and Event aren't retrieved, and the `*` wildcard isn't supported for this type in package.xml.[^s4] Salesforce
also advises against packaging unedited default list views in managed packages.[^s4] For read access to view
definitions, the `ListView` standard object (API 29.0 and later) supports describe, query, retrieve and search
calls.[^s5]

## When to use it (and when not)

List views fit day-to-day work queues: a filtered, editable list of one object's records that people act on in place,
in bulk or on a Kanban board.[^s1] When users need cross-object grouping, summaries or scheduled distribution,
reports and dashboards are the better tool; a list view chart only summarises the records in its own view.[^s2]

## Connections

List Views are a core part of **Lightning Experience** object home pages, and they also exist in
**Salesforce Classic**, where Help still documents creating custom views.[^s1][^s6] **Kanban** is an alternate display of
the same view, and **Bulk Screen Flows from List Views** use the records selected in a view as flow input.[^s1] View
visibility is granted to **public groups** and to roles in the **role hierarchy**.[^s2][^s6] Views are packaged and deployed through the
**Metadata API**.[^s4] They contrast with **reports and dashboards**, which summarise across records and objects.[^s2]

## Sources

[^s1]: Trailhead, "Work with List Views" (Lightning Experience for Salesforce Classic Users). https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/work-with-list-views (accessed 2026-12-19)
[^s2]: Trailhead, "Create and Customize List Views" (Enhance Salesforce List Views and Charts). https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_list (accessed 2026-12-19)
[^s3]: Trailhead, "Sort List Views by Multiple Columns for Enhanced Insights". https://trailhead.salesforce.com/content/learn/modules/platform-app-builder-certification-maintenance-winter-26/get-hands-on-and-sort-list-views-by-multiple-columns (accessed 2026-12-19)
[^s4]: Salesforce Developers, "ListView" (Metadata API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_listview.htm (accessed 2026-12-19)
[^s5]: Salesforce Developers, "ListView" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_listview.htm (accessed 2026-12-19)
[^s6]: Salesforce Help, "Create a Custom List View in Salesforce Classic". https://help.salesforce.com/HTViewHelpDoc?id=customviews.htm (accessed 2026-12-19)
