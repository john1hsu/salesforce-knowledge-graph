---
id: kt:lwc-slots-and-composition
type: Concept
title: LWC Slots and Composition
aliases: [LWC slots, LWC composition, Lightning web component slots, named slots in LWC, scoped slots, slotchange event, lwc:slot-bind, lwc:slot-data]
domain: development
summary: >-
  How Lightning web components are built from smaller ones: an owner template nests child components and
  sets their public properties, while slots act as placeholders that let a parent pass markup into a
  child's body.
release: "Winter '27"
status: current
broader: [kt:lightning-web-components]
related: [kt:lwc-events-and-communication, kt:lwc-lifecycle-hooks, kt:aura-components]
relations:
  - {predicate: dependsOn, object: kt:shadow-dom}
sources:
  - id: s1
    title: "Lightning Web Components Developer Guide: Pass Markup into Slots"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-components-slots.html
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Lightning Web Components Developer Guide: Light DOM"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-light-dom.html
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Lightning Web Components Developer Guide: Compose Components"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-components-compose.html
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Lightning Web Components Developer Guide: Set Properties on Child Components"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-components-data-binding.html
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Lightning Web Components Developer Guide: Compose Components Using Slots Vs Data"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-components-best-composition.html
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Component Composition Best Practices"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-for-aura-developers/compose-components
    type: official-learning
    accessed: 2026-12-15
created: 2026-12-15
---

# LWC Slots and Composition

Composition means building a complex Lightning web component by nesting simpler ones in its template, which makes code more reusable and easier to maintain.[^s3] A parent customizes a child in two ways: it passes **data** through public properties, or it passes **markup** through slots. A `<slot>` is a placeholder in the child's template that the parent fills.[^s1][^s4]

## Owners, containers and children

Salesforce separates two roles that are easy to confuse:[^s3]

- The **owner** is the component whose template contains the markup. It can set public properties on the components it composes, call their methods and listen for their events.[^s3]
- A **container** holds other components but itself sits inside the owner's template. It can read their public properties but not change them, can call their methods, and may hear only some of the events that bubble up.[^s3]

For example, if `c-todo-app` places `c-todo-item` elements inside a `c-todo-wrapper`, the app is the owner and the wrapper is only a container.[^s3]

In markup, a child's camelCase name becomes kebab-case after its namespace, as in `<c-lwc-component></c-lwc-component>`. The closing tag is required.[^s6]

## Passing data down

The owner sets an `@api` property through an HTML attribute, so `item-name="Milk"` sets `itemName` on the child.[^s4] Binding is one way: a change in the owner flows to the child, never back. To request a change, the child sends an event, and the component that owns the data updates it.[^s6]

Objects and arrays passed to a child are read-only. To change nested values, the child makes a shallow copy and edits that, which leaves the parent's data untouched.[^s4]

## Passing markup with slots

A component can have zero or more slots:[^s1]

- An **unnamed (default) slot** receives body markup that has no slot name. If a template has several unnamed slots, the markup goes into all of them.[^s1]
- A **named slot**, such as `<slot name="footer">`, receives elements marked `slot="footer"`. The `slot` attribute can be dynamic, but the slot's own `name` must be a static string.[^s1]
- **Fallback content** placed between the slot tags renders when the parent passes nothing.[^s1]

To render a slot conditionally, wrap it in `lwc:if`, `lwc:elseif` or `lwc:else`. The legacy `if:true` and `if:false` directives produce a duplicate-slot warning.[^s1]

## Who owns slotted content

The `<slot>` element belongs to the child's shadow tree, but the elements passed into it belong to the parent's template. A shadow DOM child therefore finds slotted elements with `this.querySelector()`, not `this.template.querySelector()`. Don't query by `id`, since IDs can be transformed at render time.[^s1]

The `slotchange` event fires when a direct child of the slot is added or removed. Changes deeper inside a slotted element don't trigger it.[^s1] A handler can call `event.target.assignedElements()` to see what is now in the slot.[^s5]

## Light DOM and scoped slots

Light DOM components only emulate slots. The `<slot>` element isn't rendered, and neither `slotchange` nor the `::slotted` selector is supported.[^s2] From LWC API version 61.0, the `slot` attribute is also removed from content placed in a light DOM slot, so a selector such as `[slot="foo"]` stops matching. Salesforce suggests `lwc:ref` instead.[^s2]

Light DOM does add **scoped slots**, which let a child hand data back to the markup in its slot. The child binds the data with `lwc:slot-bind` and the parent reads it in a `<template lwc:slot-data="item">` block. The main rules are:[^s2]

- The child must use light DOM; the parent can use either light or shadow DOM.[^s2]
- Each scoped slot can bind to only one data source; a second one is a compiler error.[^s2]
- Parent and child must use the same kind of slot, or the content doesn't render. The console error appears only in debug mode.[^s2]

## When to use slots and when to use data

Slots suit layouts where the consumer should supply the markup. The cost is that the parent must manage the lifecycle of whatever is slotted. Salesforce recommends `slotchange` for this, and no longer recommends having children register themselves through custom events.[^s5]

For complex cases, Salesforce recommends the data-driven approach: the parent loops over an array with `for:each` and passes each item's data to a child. `lightning-datatable` is its example.[^s5]

One migration limit matters here: a Lightning web component can't contain an Aura component,[^s6] so Aura content can't be passed into a slot either.[^s1]

## Connections

- **broader → Lightning Web Components**: composition is how the framework assembles interfaces from small parts.[^s3]
- **dependsOn → Shadow DOM**: the shadow boundary decides who owns slotted elements and how they are queried.[^s1]
- **related → Aura Components**: slots take the place of Aura facets, which are attributes of type `Aura.Component[]`, and one-way binding takes the place of Aura's two-way binding.[^s6]
- **related → LWC Events and Communication**: properties carry data down, and events carry requests back up.[^s6]
- **related → LWC Lifecycle Hooks**: the older registration pattern runs in `connectedCallback()` and cleans up in `disconnectedCallback()`.[^s5]

## Sources

[^s1]: Salesforce Developers, "Pass Markup into Slots", LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/create-components-slots.html (accessed 2026-12-15)
[^s2]: Salesforce Developers, "Light DOM", LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/create-light-dom.html (accessed 2026-12-15)
[^s3]: Salesforce Developers, "Compose Components", LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/create-components-compose.html (accessed 2026-12-15)
[^s4]: Salesforce Developers, "Set Properties on Child Components", LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/create-components-data-binding.html (accessed 2026-12-15)
[^s5]: Salesforce Developers, "Compose Components Using Slots Vs Data", LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/create-components-best-composition.html (accessed 2026-12-15)
[^s6]: Salesforce Trailhead, "Component Composition Best Practices". https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-for-aura-developers/compose-components (accessed 2026-12-15)
