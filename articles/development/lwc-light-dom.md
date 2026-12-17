---
id: kt:lwc-light-dom
type: Feature
title: LWC Light DOM
aliases: [light DOM, light DOM component, lwc:render-mode, renderMode light, "*.scoped.css", light DOM scoped styles]
domain: development
summary: >-
  An opt-in render mode for Lightning web components that attaches a component's markup directly to its host element
  instead of a shadow tree, trading encapsulation for global styling, third-party tooling access and cross-component ID references.
release: "Winter '27"
status: current
broader: [kt:lightning-web-components]
related: [kt:lwc-slots-and-composition, kt:lwc-events-and-communication, kt:lwc-lifecycle-hooks, kt:lightning-web-runtime, kt:salesforce-lightning-design-system]
relations:
  - {predicate: alternativeTo, object: kt:shadow-dom}
  - {predicate: dependsOn, object: kt:lightning-web-security}
  - {predicate: dependsOn, object: kt:lightning-locker}
  - {predicate: consumedBy, object: kt:experience-builder}
sources:
  - id: s1
    title: "Lightning Web Components Developer Guide: Light DOM"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-light-dom.html
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Demystifying Light DOM and Its Use Cases"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/10/demystifying-light-dom-and-its-use-cases
    type: official-blog
    accessed: 2026-12-17
  - id: s3
    title: "Lightning Web Runtime Guide: Configure Components for Server-Side Rendering (SSR)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwr/guide/lwr-configure-component-ssr.html
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "LWR Sites for Experience Cloud: Pages and Components in LWR Templates"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/exp-cloud-lwr/guide/template-pages.html
    type: official-docs
    accessed: 2026-12-17
created: 2026-12-17
---

# LWC Light DOM

Light DOM is a render mode in which a Lightning web component's markup sits directly on its host element, where ordinary document queries and styles can reach it, rather than inside a shadow tree.[^s1] Shadow DOM stays the default, so light DOM is a per-component opt-in.[^s1][^s2] Salesforce lists it as generally available in Lightning Experience, Experience Cloud, the Salesforce mobile app and LWC open source since Summer '23.[^s2]

## How it works

Two declarations are needed: a static property in the JavaScript class and a matching directive on the root template.[^s1]

```js
export default class MyCmp extends LightningElement {
  static renderMode = "light";
}
```

```html
<template lwc:render-mode="light"> ... </template>
```

Changing `renderMode` after the component is instantiated does nothing.[^s1] The switch alters several habits from shadow DOM:

- **Queries.** `this.template` is null, so use `this.querySelector()`, which may also return elements rendered by other light DOM components. `lwc:ref` with `this.refs` behaves the same in both modes and is the recommended route.[^s1]
- **IDs.** `id` values are not rewritten, so a label in one light DOM component can reference an input in another within the same root.[^s1]
- **Events.** There is no retargeting: `event.target` is the element that fired, and events bubble through light DOM components even with `composed: false`.[^s1]
- **Slots.** LWC emulates slots by flattening content into the host. The `<slot>` element is never rendered, so `slotchange` and `::slotted` don't work, and children with no matching slot are not rendered at all.[^s1]
- **Scoped slots.** Passing data from child to slotted content with `lwc:slot-bind` and `lwc:slot-data` requires the child to be a light DOM component.[^s1]

## Styling

A plain `*.css` file is not scoped in light DOM, so its rules can affect elements outside the component.[^s1] Naming the file `*.scoped.css` limits its selectors to the component's own template.[^s1] Scoped stylesheets support `:host` but not `:host-context()` or `@import`, and they don't reach content injected into `lwc:dom="manual"` regions.[^s1] In Aura-based containers, including Aura-based Experience Builder sites, light DOM components can load only scoped styles.[^s1] The developer blog advises against global styling from light DOM in Lightning Experience and the mobile app, but supports it on Experience Cloud sites.[^s2]

## Limits and gotchas

- **Security.** Lightning Locker and Lightning Web Security do not protect a light DOM component at the top level, where code from other namespaces can read its content; always nest it inside a shadow DOM component.[^s1]
- **Sensitive data.** Light DOM is open to DOM scraping, so don't use it for components that display or handle sensitive data.[^s2]
- **Packaging.** Distributing light DOM components in managed packages is not supported, because component references use the `c` namespace and conflict.[^s1]
- **Base components and Aura.** Base Lightning components always render in shadow DOM. Aura components can't use light DOM, though they can contain an LWC that does.[^s1]
- **Slots in loops.** A slot inside a `for:each` iterator throws a runtime error, and lifecycle hooks on slots never run.[^s1]
- **Slot attribute.** From API version 61.0, LWC strips the `slot` attribute from elements placed in light DOM slots. Avoid `[slot="..."]` selectors, and review Jest snapshots when upgrading.[^s1]

## When to use it (and when not)

Salesforce recommends shadow DOM for authoring components because it hides internals behind the public API.[^s1] Light DOM fits these cases:

- Analytics or other third-party libraries that must traverse the DOM, such as Google Analytics on an Experience Cloud site.[^s2]
- Highly customizable interfaces that outside styles must be able to override, at the cost of consumers depending on your internals.[^s1]
- Deeply nested interfaces such as tables. Use one shadow component at the top with light DOM descendants, which shares styles and avoids a shadow root per row or cell.[^s1][^s2]
- Server-rendered components on Lightning Web Runtime. Native shadow is the default there, but the guide recommends light DOM; synthetic shadow is not supported.[^s3]

If the only goal is to instrument clicks, first consider a listener on the component's host element, which leaves encapsulation intact.[^s1] To convert existing components, Salesforce offers the `lwc-codemod` tool, though query code such as `this.template.querySelector` must change too.[^s1][^s2]

## Connections

Light DOM is a render mode of `kt:lightning-web-components` and the direct alternative to `kt:shadow-dom`.[^s1] It changes the rules in `kt:lwc-slots-and-composition` (emulated and scoped slots), `kt:lwc-events-and-communication` (no retargeting) and `kt:lwc-lifecycle-hooks` (none on slots).[^s1] Its safety depends on a shadow ancestor, which is what lets `kt:lightning-web-security` or `kt:lightning-locker` protect it.[^s1] `kt:lightning-web-runtime` prefers it for server-side rendering.[^s3] In `kt:experience-builder`, the LWR templates and several of their standard components moved to light DOM in Spring '22; sites built earlier must be republished to benefit.[^s4] Styling hooks from `kt:salesforce-lightning-design-system` remain the way to override inherited styles.[^s1]

## Sources

[^s1]: Salesforce Developers, "Lightning Web Components Developer Guide: Light DOM". https://developer.salesforce.com/docs/platform/lwc/guide/create-light-dom.html (accessed 2026-12-17)
[^s2]: Salesforce Developers Blog, "Demystifying Light DOM and Its Use Cases" (October 10, 2023). https://developer.salesforce.com/blogs/2023/10/demystifying-light-dom-and-its-use-cases (accessed 2026-12-17)
[^s3]: Salesforce Developers, "Configure Components for Server-Side Rendering (SSR)". https://developer.salesforce.com/docs/platform/lwr/guide/lwr-configure-component-ssr.html (accessed 2026-12-17)
[^s4]: Salesforce Developers, "Pages and Components in LWR Templates". https://developer.salesforce.com/docs/platform/exp-cloud-lwr/guide/template-pages.html (accessed 2026-12-17)
