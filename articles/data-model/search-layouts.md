---
id: kt:search-layouts
type: Feature
title: Search Layouts
aliases: [search layout, SearchLayouts metadata type, ProfileSearchLayouts, profile search layouts, search results layout, Search Result Layouts]
domain: data-model
summary: >-
  The per-object layout settings that choose which fields appear as columns in search results, lookup dialogs,
  search filters and recent-record lists, plus the list view and mass quick action buttons; stored in the object's
  CustomObject metadata and assignable per profile.
release: "Winter '27"
status: current
broader: [kt:metadata-driven-architecture]
related: [kt:page-layouts, kt:compact-layouts, kt:list-views, kt:sosl, kt:custom-buttons-and-links, kt:custom-objects]
relations:
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: queriedWith, object: kt:tooling-api}
  - {predicate: queriedWith, object: kt:rest-api}
  - {predicate: dependsOn, object: kt:profiles}
  - {predicate: consumedBy, object: kt:quick-actions}
sources:
  - id: s1
    title: "SearchLayouts (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_searchlayouts.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s2
    title: "ProfileSearchLayouts (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_profilesearchlayouts.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "SearchLayout (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_searchlayout.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Search Result Layouts (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api/resources_search_layouts.htm
    type: official-docs
    accessed: 2026-12-30
created: 2026-12-30
---

# Search Layouts

Search layouts are the per-object settings that decide which fields users see when records turn up outside the record page itself: as columns in search results, as filter fields for a search, in lookup dialogs, and in the recent-records list on an object's tab home page.[^s1] The same settings also hold the buttons shown on list views and the actions available for mass quick actions.[^s1] Where a page layout arranges a single record and a compact layout summarises it, a search layout shapes how *many* records are listed side by side, so it decides whether users can tell similar records apart without opening each one.

## How it works

**Part of the object.** In the Metadata API, `SearchLayouts` is not a standalone type: it is reached only through its encompassing `CustomObject`, for both custom and standard objects.[^s1] Search layouts for custom objects are available from API version 14.0, and standard objects (except events and tasks) can have theirs changed from API version 27.0.[^s1]

**What it holds.** Each list in the type is an optional array of field or button names:[^s1]

- `searchResultsAdditionalFields` sets the columns in search results, and `searchResultsCustomButtons` the custom buttons offered there.[^s1]
- `searchFilterFields` lists the fields users can filter a search by for this object.[^s1]
- `lookupDialogsAdditionalFields` sets the columns in the object's lookup dialog, and `lookupPhoneDialogsAdditionalFields` the phone fields shown there for softphone dial-pad use.[^s1]
- `listViewButtons` lists the buttons shown on the object's list views, matching "Buttons Displayed" in Setup.[^s1]
- `massQuickActions` lists the quick actions users can run against several selected records at once.[^s1]

**Profile-specific layouts.** Search results columns can differ by profile. The `ProfileSearchLayouts` type represents one profile's search results layout for an object; the plain search layout acts as the default when no profile-specific one applies.[^s2] Each entry names the profile and the fields to show, and the Name field is always the first column, so it is not listed.[^s2] Profile search layouts for custom objects are available from API version 48.0.[^s2]

**Reading layouts at runtime.** The Tooling API exposes a read-only `SearchLayout` object (introduced in API version 34.0) that supports `describeSObjects()` and `query()`.[^s3] Its `FieldsDisplayed` field mirrors the search results fields and `ButtonsDisplayed` mirrors the list view buttons; `Profile`, `ProfileName` and `ListLayout` were added in API version 48.0 to show which profile and list layout a row belongs to.[^s3] The REST API's Search Result Layouts resource (`/services/data/vXX.X/search/layout/?q=` plus a comma-separated object list) returns, per object, the result columns, the label and how many rows show on the first page, for up to 100 objects in one call.[^s4] Custom search UIs and integrations can call it so their columns follow the admin's configuration instead of hard-coded field lists.[^s4]

## Limits and gotchas

- **Name is fixed.** The record name field is always the first search results column; layouts add fields after it but cannot remove or move it.[^s2][^s3]
- **No wildcard retrieve.** `SearchLayouts` doesn't support the `*` wildcard in `package.xml`, so it travels with the named object it belongs to.[^s1]
- **Deploying profile layouts.** A profile search layout fails to deploy unless the profile exists in the target org; for a custom object, search must be enabled and its tab must exist or ship in the same deployment.[^s2]
- **Events and tasks.** Their search layouts are excluded from the standard-object editing support added in API version 27.0.[^s1]
- **Mass quick actions need the layout.** Mass quick actions apply to custom objects and to standard objects that support quick actions and have a search layout in Lightning Experience, such as cases, leads, accounts, contacts and opportunities.[^s1]
- **Not the same as lookup filters.** The "Lookup Filter Fields" list only controls which fields users can filter enhanced lookup results by; restricting which records a lookup may accept is the separate lookup filters feature.[^s1]

## When to use it

Tune search layouts whenever an object has many records with similar names: adding a distinguishing field to the search results and lookup dialog columns helps users pick the right record, since those are the lists the layout controls.[^s1] Use profile search layouts when different teams need different columns for the same object, and keep the default layout useful for everyone else.[^s2] Read the layouts through the Tooling or REST API, rather than duplicating field lists in code, when building custom search or lookup components.[^s3][^s4]

## Connections

Search layouts are object configuration within the **metadata-driven architecture**, **configured via** the **Metadata API** as part of each `CustomObject`, including **custom objects**.[^s1] They can be **queried with** the **Tooling API** (`SearchLayout`) and the **REST API** (Search Result Layouts).[^s3][^s4] They **depend on** **profiles** for profile-specific results columns.[^s2] They sit beside **page layouts** and **compact layouts**, which shape single records rather than lists; they carry the buttons shown on **list views**, along with **custom buttons and links** in search results; and their actions list is **consumed by** **quick actions** run in bulk.[^s1] They are **related** to **SOSL**, the search language behind text search, because the layout decides the columns shown on the search results page.[^s4]

## Sources

[^s1]: Salesforce Developers, "Metadata API Developer Guide: SearchLayouts". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_searchlayouts.htm (accessed 2026-12-30)
[^s2]: Salesforce Developers, "Metadata API Developer Guide: ProfileSearchLayouts". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_profilesearchlayouts.htm (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Tooling API Developer Guide: SearchLayout". https://developer.salesforce.com/docs/atlas.en-us.api_tooling.meta/api_tooling/tooling_api_objects_searchlayout.htm (accessed 2026-12-30)
[^s4]: Salesforce Developers, "REST API Developer Guide: Search Result Layouts". https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api/resources_search_layouts.htm (accessed 2026-12-30)
