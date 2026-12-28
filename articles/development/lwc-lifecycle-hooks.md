---
id: kt:lwc-lifecycle-hooks
type: Concept
title: LWC Lifecycle Hooks
aliases: [Lightning web component lifecycle, connectedCallback, renderedCallback, disconnectedCallback, errorCallback, LWC error boundary]
domain: development
summary: >-
  The callback methods that the Lightning Web Components framework calls at fixed phases of a component
  instance's life: construction, insertion into the DOM, rendering, removal, and errors thrown by descendants.
release: "Winter '27"
status: current
broader: [kt:lightning-web-components]
related: [kt:wire-service, kt:lightning-message-service, kt:lwc-jest-testing, kt:lwc-events-and-communication, kt:lwc-slots-and-composition]
relations:
  - {predicate: dependsOn, object: kt:lightning-web-security}
  - {predicate: contrastsWith, object: kt:aura-components}
sources:
  - id: s1
    title: "Lightning Web Components Developer Guide: Lifecycle Hooks"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-lifecycle-hooks.html
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Lightning Web Components Developer Guide: connectedCallback() and disconnectedCallback()"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-lifecycle-hooks-dom
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "Lightning Web Components Developer Guide: renderedCallback()"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-lifecycle-hooks-rendered.html
    type: official-docs
    accessed: 2026-12-14
  - id: s4
    title: "Lightning Web Components Developer Guide: errorCallback() (Handle Component Errors)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/component-library/documentation/lwc/create_lifecycle_hooks_error.html
    type: official-docs
    accessed: 2026-12-14
  - id: s5
    title: "Runtime Behavior Anti-Patterns in Lightning Web Components"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/11/runtime-behavior-anti-patterns-in-lightning-web-components
    type: official-blog
    accessed: 2026-12-14
  - id: s6
    title: "Lightning Web Components Basics: Create Lightning Web Components"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-basics/create-lightning-web-components
    type: official-learning
    accessed: 2026-12-14
created: 2026-12-14
exam_checked: 2026-12-28
---

# LWC Lifecycle Hooks

A lifecycle hook is a callback method that the Lightning Web Components (LWC) framework invokes at a specific phase of a component instance's life.[^s1] The framework creates components, inserts them into the DOM, renders them and removes them, and it watches property changes along the way; each hook gives the developer a place to run code at one of those moments.[^s1] Trailhead introduces the same set as hooks for when a component is created, added to the DOM, rendered, hits an error, or is removed, all inherited from the `LightningElement` base class.[^s6]

## The hooks

The developer guide lists five hooks: `constructor()`, `connectedCallback()`, `disconnectedCallback()`, `renderedCallback()` and `errorCallback()`, with `render()` documented alongside them.[^s1]

- **constructor()** runs when the instance is created. Public `@api` properties are not yet set by the parent, so read them later; setting the component's own default fields is fine.[^s5]
- **connectedCallback()** fires when the component is inserted into the DOM and flows from parent to child.[^s2]
- **renderedCallback()** runs after the component finishes rendering and flows from child to parent.[^s3]
- **disconnectedCallback()** fires when the component is removed or hidden from the DOM, again parent to child.[^s2]
- **errorCallback(error, stack)** receives a native JavaScript error object and a stack string from any descendant.[^s4]

## How each hook is meant to be used

`connectedCallback()` is the place for setup: initializing state, fetching data, subscribing to a message channel, using navigation, or working with third-party web components.[^s2] It runs with the initial property values, so state derived from a property that may change later belongs in a setter instead.[^s2] Child components do not exist yet at this point, so they cannot be reached from the hook.[^s2] It can also fire more than once, for example when a list is reordered and items are reinserted, so one-time work needs its own guard; `this.isConnected` reports whether the component is currently attached.[^s2]

`disconnectedCallback()` undoes what `connectedCallback()` set up, such as purging caches, removing event listeners or unsubscribing from a message channel.[^s2]

When state changes, the framework marks the component dirty and queues a re-render as a microtask, after which `renderedCallback()` runs.[^s3] Because it fires after every render, work that should happen once, such as loading a third-party library or reading the rendered DOM, is guarded with a boolean field like `hasRendered`.[^s3][^s5] Listeners added in code belong here, though declarative template handlers are preferred.[^s3]

`errorCallback()` turns a component into an error boundary for its whole subtree.[^s4] It catches errors thrown in descendants' lifecycle hooks and in event handlers declared in an HTML template, and the boundary can store the error and switch to a fallback view with `lwc:if` and `lwc:else`.[^s4] A boundary can wrap a whole app or individual components.[^s4]

## Limits and gotchas

- Don't mark hooks `async`: the framework does not await a returned promise. Call a separate async method instead.[^s2]
- Updating a public property, a field, or a wire adapter's config object inside `renderedCallback()` can cause an infinite render loop.[^s3]
- `errorCallback()` is not called for errors from handlers attached in JavaScript rather than in the template.[^s4]
- Querying the DOM in the constructor or `connectedCallback()` returns nothing on first connection; do it in a guarded `renderedCallback()`.[^s5]
- Avoid `setTimeout` to wait for a re-render or for data; use a flag with `renderedCallback()` or `async`/`await`.[^s5]
- Trailhead's beginner example uses `setTimeout` in `connectedCallback()` only to simulate a delay, and it flags the related lint warning; it is not a pattern to copy.[^s6]

## When to use which

Data that depends on `@api` properties is better loaded through `@wire` than read in the constructor.[^s5] Use `connectedCallback()` for setup that does not need the rendered DOM, `renderedCallback()` only for work that does, and `disconnectedCallback()` to release anything the component acquired.[^s2][^s3] Put an `errorCallback()` boundary around regions whose failure should not blank the whole page.[^s4]

## Connections

Lifecycle hooks are part of the **Lightning Web Components** programming model and are inherited from its base class.[^s6] The **wire service** has its own data lifecycle, which the hooks guide cross-references.[^s1] **Lightning Message Service** subscriptions follow the hooks' setup-and-teardown pairing: subscribe on connect, unsubscribe on disconnect.[^s2] Event handling and composition interact with the hooks through template-declared handlers and the parent-to-child and child-to-parent flow order.[^s3][^s4] Performance advice for code that runs in hooks, such as cloning host data before looping, is framed around **Lightning Web Security**.[^s5] Components built this way can be unit-tested with **LWC Jest Testing**, and the model contrasts with the older **Aura Components** framework.

## Sources
[^s1]: Salesforce Developers, "Lightning Web Components Developer Guide: Lifecycle Hooks". https://developer.salesforce.com/docs/platform/lwc/guide/create-lifecycle-hooks.html (accessed 2026-12-14)
[^s2]: Salesforce Developers, "connectedCallback() and disconnectedCallback()". https://developer.salesforce.com/docs/platform/lwc/guide/create-lifecycle-hooks-dom (accessed 2026-12-14)
[^s3]: Salesforce Developers, "renderedCallback()". https://developer.salesforce.com/docs/platform/lwc/guide/create-lifecycle-hooks-rendered.html (accessed 2026-12-14)
[^s4]: Salesforce Developers, "errorCallback() (Handle Component Errors)". https://developer.salesforce.com/docs/component-library/documentation/lwc/create_lifecycle_hooks_error.html (accessed 2026-12-14)
[^s5]: Salesforce Developers Blog, "Runtime Behavior Anti-Patterns in Lightning Web Components". https://developer.salesforce.com/blogs/2026/11/runtime-behavior-anti-patterns-in-lightning-web-components (accessed 2026-12-14)
[^s6]: Trailhead, "Lightning Web Components Basics: Create Lightning Web Components". https://trailhead.salesforce.com/content/learn/modules/lightning-web-components-basics/create-lightning-web-components (accessed 2026-12-14)
