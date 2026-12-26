---
id: kt:recently-viewed-records
type: Feature
title: Recently Viewed Records
aliases: [RecentlyViewed object, RecentlyViewed, Recent Items, LastViewedDate, LastReferencedDate]
domain: data-model
summary: >-
  The per-user record of what each person has recently opened or touched: the RecentlyViewed object, the
  LastViewedDate and LastReferencedDate system fields, the Recently Viewed landing summary and list view, and the
  REST resources that read it. Data is capped at about 200 records and 200 list views and kept for 90 days.
release: "Winter '27"
status: current
broader: [kt:standard-objects]
related: [kt:mru-header, kt:list-views, kt:standard-fields, kt:rest-api, kt:tooling-api]
relations:
  - {predicate: queriedWith, object: kt:soql}
  - {predicate: consumedBy, object: kt:lightning-experience}
sources:
  - id: s1
    title: "RecentlyViewed (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_recentlyviewed.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s2
    title: "System Fields (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/guide/system-fields.html
    type: official-docs
    accessed: 2026-12-26
  - id: s3
    title: "FOR VIEW and FOR REFERENCE (SOQL and SOSL Reference)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-select-for-view-for-reference.html
    type: official-docs
    accessed: 2026-12-26
  - id: s4
    title: "Recently Viewed Items (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-rest/guide/resources-recent-items.html
    type: official-docs
    accessed: 2026-12-26
  - id: s5
    title: "sObject Relevant Items (REST API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_relevant_items.htm
    type: official-docs
    accessed: 2026-12-26
  - id: s6
    title: "Work with List Views (Lightning Experience for Salesforce Classic Users)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/work-with-list-views
    type: official-learning
    accessed: 2026-12-26
  - id: s7
    title: "RecentlyViewed (Tooling API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-recentlyviewed.html
    type: official-docs
    accessed: 2026-12-26
created: 2026-12-26
---

# Recently Viewed Records

Salesforce keeps a private, per-user trail of the records each person has recently opened or brushed past. That trail drives the Recently Viewed summary on object home pages, recent items in search auto-complete, and the `RecentlyViewed` object that code can query.[^s1][^s3][^s6] For an architect it is a small but real part of the data model: it is user-scoped, truncated and short-lived, so it suits navigation aids and "pick up where you left off" features, not reporting or audit.[^s1]

## The data underneath

Two system fields carry the signal on the records themselves. `LastViewedDate` is when the current user last viewed or modified that record; `LastReferencedDate` is when the user last viewed or modified the record, a related record, or a list view.[^s2] A null value means the current user has never done so. Both are per-user values, so two users querying the same row see different dates.[^s2] One gotcha: on custom objects these fields don't exist until a custom object tab is created for the object.[^s2]

The `RecentlyViewed` object (API 25.0 and later) gathers the current user's recently viewed and referenced records into one mixed list, with list views added from API 29.0.[^s1] It supports `describeSObjects()`, `query()` and `update()`, exposes a `Type` picklist for filtering by object, and returns rows from most to least recent.[^s1] Only objects that carry `LastViewedDate` and `LastReferencedDate` appear; Event, Task, Report, KnowledgeArticle and Article are not supported.[^s1] Opening a detail page counts as a view, while seeing a row inside a list does not.[^s1]

## Viewed versus referenced

A record is referenced whenever a related record is viewed: opening an account references its contacts, owner, leads and opportunities.[^s3] Custom user interfaces such as mobile apps or custom pages don't update these signals automatically. A SOQL query ending in `FOR VIEW` sets `LastViewedDate` and adds a RecentlyViewed entry, and `FOR REFERENCE` does the same for `LastReferencedDate`.[^s3] Salesforce warns to use the clauses only when the user will really see the records, otherwise the recent items list and search auto-complete drift from reality without the user noticing.[^s3]

## Limits and retention

- Data is truncated periodically to 200 records and 200 list views, and kept for 90 days.[^s1]
- The SOQL reference describes the same truncation as 200 records per object, with 90-day retention.[^s3]
- In Experience Cloud, users who belong to several communities can produce duplicate IDs, so loading the results into an Apex map can fail.[^s1]

Treat the list as a cache: nothing guarantees a record seen three months ago is still there, and the dates say nothing about other users.[^s1][^s2]

## Reading it from outside

The REST resource `/services/data/vXX.X/recent` returns the user's recently viewed items, filtered by that user's permissions, with an optional `limit`; without one it returns up to the 200-record maximum.[^s4] It is read-only, and the guide points to `FOR VIEW` or `FOR REFERENCE` for changes.[^s4] The broader `sobjects/relevantItems` resource (API 35.0 and later) blends recent records with the user's global search scope: up to 50 records per object in scope, topped up from MRU objects to a maximum of 2,000 records, and its list can't be modified.[^s5]

Setup has a separate trail. The Tooling API `RecentlyViewed` object (API 33.0 and later) tracks metadata entities the user has opened, such as page layouts, Apex classes, validation rules and email templates, with the same 200-per-object truncation and 90-day retention.[^s7]

## In the user interface

In Lightning Experience, each object's home page opens on a summary of recently viewed records unless the user pins another list view; that summary can't be filtered or cloned, and the admin decides its columns.[^s6] Separately, each object has a filterable Recently Viewed list view, such as Recently Viewed Leads.[^s6]

## When to use it

Use RecentlyViewed or `LastViewedDate` for personal navigation components, quick pickers and "recent" lookups in custom apps.[^s1][^s2] Use `relevantItems` when a client wants a wider, search-scoped set.[^s5] Don't build adoption metrics or access audits on it: the data is per user, truncated and expires.[^s1][^s2] Purpose-built audit features are the better fit.

## Connections

The object sits **broader** under `kt:standard-objects` and is **queried with** `kt:soql`, whose `FOR VIEW` and `FOR REFERENCE` clauses also write to it.[^s1][^s3] It is **consumed by** `kt:lightning-experience`, which shows it on object home pages and in list views (`kt:list-views`).[^s6] It is **related** to `kt:standard-fields` through `LastViewedDate` and `LastReferencedDate`,[^s2] to `kt:rest-api` for the Recently Viewed Items and Relevant Items resources,[^s4][^s5] to `kt:tooling-api`, which keeps a parallel list for Setup metadata,[^s7] and to `kt:mru-header`, the API request option that decides whether an API write adds a record to the user's recent items.

## Sources

[^s1]: Salesforce Developers, "RecentlyViewed", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_recentlyviewed.htm (accessed 2026-12-26)
[^s2]: Salesforce Developers, "System Fields", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/platform/object-reference/guide/system-fields.html (accessed 2026-12-26)
[^s3]: Salesforce Developers, "FOR VIEW and FOR REFERENCE", SOQL and SOSL Reference. https://developer.salesforce.com/docs/platform/salesforce-soql-sosl/guide/sforce-api-calls-soql-select-for-view-for-reference.html (accessed 2026-12-26)
[^s4]: Salesforce Developers, "Recently Viewed Items", REST API Developer Guide. https://developer.salesforce.com/docs/platform/api-rest/guide/resources-recent-items.html (accessed 2026-12-26)
[^s5]: Salesforce Developers, "sObject Relevant Items", REST API Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/resources_relevant_items.htm (accessed 2026-12-26)
[^s6]: Trailhead, "Work with List Views", Lightning Experience for Salesforce Classic Users. https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/work-with-list-views (accessed 2026-12-26)
[^s7]: Salesforce Developers, "RecentlyViewed", Tooling API Developer Guide. https://developer.salesforce.com/docs/platform/api-tooling/references/tooling-objects/tooling-recentlyviewed.html (accessed 2026-12-26)
