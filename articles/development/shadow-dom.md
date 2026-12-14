---
id: kt:shadow-dom
type: ExternalConcept
title: Shadow DOM
aliases: [shadow root, shadow tree, synthetic shadow, native shadow DOM, mixed shadow mode, shadowSupportMode]
domain: development
summary: >-
  The web-standard mechanism that attaches a hidden, encapsulated DOM tree to an element; Lightning web components
  render into shadow trees, using a synthetic polyfill in Lightning Experience and Experience Cloud and native shadow elsewhere.
release: "Winter '27"
status: current
broader: [kt:lightning-web-components]
related: [kt:lwc-lifecycle-hooks, kt:lwc-slots-and-composition, kt:lwc-events-and-communication, kt:ui-test-automation-model, kt:salesforce-lightning-design-system]
relations:
  - {predicate: dependsOn, object: kt:lightning-web-security}
  - {predicate: contrastsWith, object: kt:lightning-locker}
  - {predicate: alternativeTo, object: kt:lwc-light-dom}
sources:
  - id: s1
    title: "Lightning Web Components Developer Guide: Shadow DOM"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-dom.html
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Lightning Web Components Developer Guide: Synthetic Shadow"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-dom-synthetic.html
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "Lightning Web Components Developer Guide: Build Components in Mixed Shadow Mode (Beta)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-mixed-shadow.html
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "Lightning Web Components Developer Guide: Light DOM"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-light-dom.html
    type: official-docs
    accessed: 2026-12-14
  - id: s5
    title: "Get Your LWC Components Ready for Native Shadow DOM in Spring '24"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/01/get-your-lwc-components-ready-native-shadow-dom.html
    type: official-blog
    accessed: 2026-12-14
  - id: s6
    title: "Shadow DOM (W3C Working Group Note)"
    publisher: W3C
    url: https://www.w3.org/TR/shadow-dom/
    type: standards-body
    accessed: 2026-12-14
created: 2026-12-14
---

# Shadow DOM

Shadow DOM is a browser standard that lets an element (the *shadow host*) carry its own hidden DOM tree, called the *shadow tree*, whose top node is the *shadow root*.[^s1] Markup and styles inside the tree are encapsulated: page-level CSS does not reach in, the component's styles do not leak out, and document-level queries do not find its elements.[^s1] The standalone W3C Shadow DOM document is a 2018 Working Group Note; its content is being folded into the DOM, HTML and CSS Scoping specifications.[^s6] Every Lightning web component renders into a shadow tree by default, so understanding the shadow boundary is essential for writing, styling and testing LWC.[^s1][^s4]

## How it works in LWC

A component reaches its own shadow tree through `this.template`, for example `this.template.querySelector()`; `document.querySelector()` cannot see inside it.[^s1] Elements passed in through slots belong to the parent's tree rather than the child's, so the child reaches them with `this.querySelector()` instead.[^s1] Styles a parent defines do not cascade into a child's shadow tree.[^s1] Events that are not composed are retargeted as they cross the boundary, so a listener outside the component sees the host element as the event's target.[^s1]

LWC renders shadow DOM in two ways. In Lightning Experience and Experience Cloud it uses a **synthetic shadow** polyfill (the `@lwc/synthetic-shadow` package), which imitates encapsulation by stamping generated scope attributes on elements.[^s1][^s2] Outside those containers, such as Lightning Out, LWC uses the browser's **native shadow** DOM.[^s1] LWC open source can import the polyfill and LWR offers it as a configuration option.[^s2] Salesforce says every browser that Lightning Experience supports now has native shadow, so the polyfill exists for backwards compatibility and Salesforce has committed to migrating off it.[^s2]

## Mixed shadow mode and migration

**Mixed shadow mode**, still labeled beta, lets a component opt into native shadow where synthetic would otherwise apply, by declaring `static shadowSupportMode = "native"`.[^s3] The setting is inherited downward: a synthetic component may contain native children, but a native component cannot contain synthetic ones, so migration starts at leaf components.[^s3][^s5] Code can check `this.template.synthetic`, which is `true` under the polyfill.[^s3] Base Lightning components are not supported in mixed mode.[^s3] Some capabilities exist only in native shadow, including server-side rendering, `::part`, form-associated custom elements and imperative slots, and Salesforce reports native components running up to 50% faster in some scenarios.[^s3]

## Limits and gotchas

- Global CSS leaks into synthetic-shadow components but not native ones; selectors that span components break, and SLDS styling hooks are the supported route.[^s5]
- `aria-labelledby` and `for` cannot reference IDs in a separate native shadow root; use `aria-label` or light DOM instead.[^s5]
- XPath selectors in WebDriver tests ignore synthetic shadow but respect native shadow, so Salesforce recommends UTAM or kagekiri for UI tests.[^s3]
- The polyfill patches `MutationObserver`; disconnect observers to avoid memory leaks.[^s1]
- Generated scope attributes can change between releases, so never write code or tests against them.[^s2]
- Lightning Web Security leaves DOM APIs unblocked but sets shadow roots to `closed` mode.[^s1]

## When to use it (and when not)

Shadow DOM is the recommended default for authoring components.[^s4] **Light DOM** (`static renderMode = "light"`) suits components that must be styled or instrumented from outside, or that host third-party libraries.[^s4] Light DOM exposes internals to DOM scraping and cannot ship in managed packages, so keep sensitive data and packaged components in shadow DOM.[^s4]

## Connections

Shadow DOM is the rendering model of `kt:lightning-web-components` and shapes `kt:lwc-lifecycle-hooks`, `kt:lwc-slots-and-composition` and `kt:lwc-events-and-communication`, because slot ownership and event retargeting follow the shadow boundary.[^s1] `kt:lightning-web-security` and `kt:lightning-locker` take different approaches to cross-tree DOM access.[^s1] `kt:lwc-light-dom` is the opt-out alternative.[^s4] The boundary is why `kt:ui-test-automation-model` exists, and global styling across it relies on `kt:salesforce-lightning-design-system` styling hooks.[^s3][^s5]

## Sources

[^s1]: Salesforce Developers, "Lightning Web Components Developer Guide: Shadow DOM". https://developer.salesforce.com/docs/platform/lwc/guide/create-dom.html (accessed 2026-12-14)
[^s2]: Salesforce Developers, "Lightning Web Components Developer Guide: Synthetic Shadow". https://developer.salesforce.com/docs/platform/lwc/guide/create-dom-synthetic.html (accessed 2026-12-14)
[^s3]: Salesforce Developers, "Build Components in Mixed Shadow Mode (Beta)". https://developer.salesforce.com/docs/platform/lwc/guide/create-mixed-shadow.html (accessed 2026-12-14)
[^s4]: Salesforce Developers, "Lightning Web Components Developer Guide: Light DOM". https://developer.salesforce.com/docs/platform/lwc/guide/create-light-dom.html (accessed 2026-12-14)
[^s5]: Salesforce Developers Blog, "Get Your LWC Components Ready for Native Shadow DOM in Spring '24". https://developer.salesforce.com/blogs/2024/01/get-your-lwc-components-ready-native-shadow-dom.html (accessed 2026-12-14)
[^s6]: W3C, "Shadow DOM" (Working Group Note, 2018). https://www.w3.org/TR/shadow-dom/ (accessed 2026-12-14)
