---
id: kt:lightning-record-picker
type: Feature
title: Lightning Record Picker
aliases: [lightning-record-picker, Record Picker component, record picker screen component, LWC record picker]
domain: automation
summary: >-
  A Lightning base component (lightning-record-picker) that renders a searchable lookup-style input for finding and
  selecting one Salesforce record of a given object, using the GraphQL wire adapter, with configurable filter,
  matching and display fields; it is commonly wrapped as a custom screen component to give screen flows a
  filterable record lookup.
release: "Winter '27"
status: current
broader: [kt:lightning-web-components, kt:custom-flow-screen-components]
related: [kt:screen-flow, kt:data-table-screen-component, kt:lookup-filters, kt:briefcase-builder]
relations:
  - {predicate: dependsOn, object: kt:graphql-api}
  - {predicate: dependsOn, object: kt:user-interface-api}
  - {predicate: dependsOn, object: kt:lightning-data-service}
  - {predicate: queriedWith, object: kt:soql}
sources:
  - id: s1
    title: "Record Picker (lightning-record-picker)"
    publisher: Salesforce Developers (Lightning Component Reference)
    url: https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-record-picker.html
    type: official-docs
    accessed: 2026-12-07
  - id: s2
    title: "Introducing the Lightning Record Picker Component"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/10/introducing-the-lightning-record-picker-component
    type: official-blog
    accessed: 2026-12-07
  - id: s3
    title: "Get Hands-on with Lightning-Record-Picker"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/javascript-developer-i-certification-maintenance-summer-24/get-hands-on-with-lightning-record-picker
    type: official-learning
    accessed: 2026-12-07
  - id: s4
    title: "Salesforce Fact #844 | Screen flow datatable and lightning record picker reactivity combo"
    publisher: Salesforce Facts (Abhishek Saha)
    url: https://sfactsabhishek.blogspot.com/2024/05/salesforce-fact-844-screen-flow.html
    type: community
    accessed: 2026-12-07
  - id: s5
    title: "Enhanced Flow Record Picker for Salesforce Screen Flow"
    publisher: Force Trails (Rahul Gawale)
    url: https://www.forcetrails.com/2024/07/enhanced-record-picker-lookup-for-salesforce-flow.html
    type: community
    accessed: 2026-12-07
created: 2026-12-07
---

# Lightning Record Picker

**Lightning Record Picker** (`lightning-record-picker`) is a Lightning base component that gives users a search box for finding and selecting a single Salesforce record. It searches, displays and selects records through the GraphQL wire adapter and follows the SLDS autocomplete combobox (lookup) blueprint; the component reference lists it for Lightning Experience, Experience Builder sites and the Salesforce mobile app.[^s1] Salesforce shipped it as a beta in Winter '24 and announced general availability for Spring '24; Trailhead now describes it as generally available in Lightning Experience in all editions.[^s2][^s3]

The sources cited here document no standard Flow Builder element built on it; screen flows get it by wrapping the base component in a custom flow screen component, which is how practitioners build filterable lookups in flows.[^s4][^s5]

## How it works

The developer sets `object-api-name`, a required `label`, and optionally `placeholder`, `value` (the ID of a preselected record), `required`, `disabled`, `field-level-help` and `variant="label-hidden"`. When the user selects or clears a record, the `change` event fires with a `recordId` (null when cleared); a `ready` event signals rendering, and `error` reports Lightning Data Service failures with codes `ERR_RP001` to `ERR_RP009`.[^s1] Methods such as `clearSelection()`, `checkValidity()`, `reportValidity()` and `setCustomValidity()` support custom validation.[^s1]

Three configuration objects shape behaviour:[^s1]

- **filter**: a `criteria` array of `fieldPath`/`operator`/`value` entries plus optional `filterLogic` (AND, OR, NOT with parentheses).[^s1]
- **matching-info**: which fields the search term is matched against (name field by default, plus at most one additional Text or Formula (Text) field), and a `startsWith` or `contains` mode.[^s1]
- **display-info**: the primary field shown for each suggestion and at most one additional field; cross-object paths are allowed.[^s1]

Filter operators include `eq`, `ne`, `lt`, `gt`, `lte`, `gte`, `in`, `nin`, `like`, `includes` and `excludes`, with support varying by field type; `like` follows SOQL wildcard rules with `%` and `_`.[^s1] The default match mode is `contains`, and the reference suggests `startsWith` for better performance on large datasets.[^s1]

## Limits and gotchas

- Only objects supported by UI API that have at least one name field can be searched; encrypted fields can't be searched or matched.[^s1]
- Because it runs on GraphQL, it inherits the GraphQL API's known limitations, and errors such as an invalid filter or missing label block the component.[^s1]
- At GA the component could retrieve up to 100 records, up from 50 during the beta.[^s3]
- Matching is SOQL-style exact text with wildcards, unlike the lookup behind `lightning-input-field`, which uses SOSL-like fuzzy matching.[^s2]
- The `lightning-input-field` lookup honours admin lookup filters; with the picker, restrictions go in its own `filter` object.[^s2][^s1]

The GraphQL foundation also makes the component usable offline when records are primed through Briefcase Builder.[^s2][^s3]

## When to use it (and when not)

Use the record picker when a custom UI needs a lookup that isn't tied to an existing relationship field, or needs control over which fields are matched and displayed. A lookup field rendered through `lightning-input-field` looks similar but is bound to the field's relationship, supports fewer objects, and gives no control over matched or displayed fields.[^s2] In screen flows, a record picker wrapped as a custom component can react to other screen inputs: one example passes the Account chosen in a data table into the picker's filter so it lists only that account's contacts.[^s4] Community wrappers expose `filter`, search fields and display fields as Flow Builder properties so admins can configure them without code.[^s5]

## Connections

The record picker is a **Lightning Web Components** base component and is typically surfaced to admins as a **custom flow screen component** inside a **screen flow**.[^s1][^s5] It **depends on** the **GraphQL API** wire adapter, **User Interface API** object metadata, and **Lightning Data Service** for record loading and errors.[^s1] Its filter syntax mirrors **SOQL** operators, it differs from relationship **lookup filters**, and it pairs naturally with the **Data Table screen component** for master-detail style screens.[^s1][^s2][^s4] Offline support relies on **Briefcase Builder**.[^s2]

## Sources
[^s1]: Salesforce Developers, "Record Picker (lightning-record-picker)", Lightning Component Reference. https://developer.salesforce.com/docs/platform/lightning-component-reference/guide/lightning-record-picker.html (accessed 2026-12-07)
[^s2]: Salesforce Developers Blog, "Introducing the Lightning Record Picker Component" (2023-10-31). https://developer.salesforce.com/blogs/2023/10/introducing-the-lightning-record-picker-component (accessed 2026-12-07)
[^s3]: Trailhead, "Get Hands-on with Lightning-Record-Picker". https://trailhead.salesforce.com/content/learn/modules/javascript-developer-i-certification-maintenance-summer-24/get-hands-on-with-lightning-record-picker (accessed 2026-12-07)
[^s4]: Abhishek Saha, "Salesforce Fact #844 | Screen flow datatable and lightning record picker reactivity combo" (2024-05-24). https://sfactsabhishek.blogspot.com/2024/05/salesforce-fact-844-screen-flow.html (accessed 2026-12-07)
[^s5]: Rahul Gawale, "Enhanced Flow Record Picker for Salesforce Screen Flow" (2024-07-10). https://www.forcetrails.com/2024/07/enhanced-record-picker-lookup-for-salesforce-flow.html (accessed 2026-12-07)
