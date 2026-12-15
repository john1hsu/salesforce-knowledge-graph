---
id: kt:lwc-events-and-communication
type: Concept
title: LWC Events and Communication
aliases: [LWC events, Lightning web component events, LWC custom events, CustomEvent in LWC, LWC event propagation, LWC component communication]
domain: development
summary: >-
  How Lightning web components talk to each other: child components dispatch standard DOM and custom
  events up the containment hierarchy, parents pass data down through public properties and methods,
  and unrelated components use Lightning Message Service or a publish-subscribe utility.
release: "Winter '27"
status: current
broader: [kt:lightning-web-components]
related: [kt:lwc-lifecycle-hooks, kt:lwc-slots-and-composition, kt:wire-service, kt:lwc-jest-testing]
relations:
  - {predicate: dependsOn, object: kt:shadow-dom}
  - {predicate: alternativeTo, object: kt:lightning-message-service}
sources:
  - id: s1
    title: "Lightning Web Components Developer Guide: Communicate with Events"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/events.html
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Lightning Web Components Developer Guide: Create and Dispatch Events"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/events-create-dispatch.html
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Lightning Web Components Developer Guide: Configure Event Propagation"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/events-propagation.html
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Lightning Web Components Developer Guide: Handle Events"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/events-handling.html
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Lightning Web Components Developer Guide: Events Best Practices"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/events-best-practices.html
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "How Events Bubble in Lightning Web Components"
    publisher: Salesforce Developers Blog (Gonzalo Cordero)
    url: https://developer.salesforce.com/blogs/2021/08/how-events-bubble-in-lightning-web-components
    type: official-blog
    accessed: 2026-12-15
created: 2026-12-15
---

# LWC Events and Communication

Lightning web components communicate with standard DOM events and custom events. Events travel **up** the containment hierarchy: a child such as a to-do item tells its container that it was selected. Data travels **down** through properties set as HTML attributes on the child or by calling the child's public methods. Components that have no parent-child relationship use Lightning Message Service or a publish-subscribe utility instead.[^s1] The Salesforce Developers Blog sums up the model as props going down and events going up, and notes that any event a component lets bubble becomes part of its public API.[^s6]

## Creating and dispatching events

Every component implements `EventTarget`, and Salesforce strongly recommends the `CustomEvent` interface because it needs no setup and can carry any data in its `detail` property.[^s1] A component builds an event with the `CustomEvent()` constructor and fires it with `this.dispatchEvent()`. The only required argument is the event type string.[^s2]

Naming rules matter because the type becomes a template attribute in the parent:[^s2]

- Use no uppercase letters and no spaces; separate words with underscores.[^s2]
- Don't start the name with `on`, because the handler attribute already adds that prefix (an `onmessage` event would be wired as `ononmessage`).[^s2]

Receivers read the payload from `event.detail`. The interface puts no type limits on `detail`, but Salesforce advises sending primitives: objects travel by reference, so any listener could change them. Copy data into a new object if you must send one.[^s2]

## Handling events

A parent can listen declaratively by putting `on<eventname>={handler}` on the child element in its template. For several or dynamic listeners, the `lwc:on` directive takes an object that maps event types to handlers. A component can also listen imperatively with `this.template.addEventListener()`, or with `this.addEventListener()` for elements outside its template, such as slotted content.[^s4]

The framework removes listeners it added to template-owned elements. Listeners added to `window`, `document` or other outside targets must be removed by the developer, typically in `disconnectedCallback()`.[^s4] Avoid passing `handler.bind(this)` to `addEventListener`: `bind()` returns a new function that `removeEventListener` cannot match, which leaks memory. Store an arrow function instead.[^s4]

## Propagation: bubbles and composed

LWC uses only the bubbling phase; capturing listeners are not supported. Both `bubbles` and `composed` default to `false`.[^s3] The four combinations behave differently:[^s3][^s6]

- **bubbles: false, composed: false** (default, recommended): only listeners on the dispatching component's host element see the event.[^s3]
- **bubbles: true, composed: false**: the event bubbles to the shadow boundary and stops. Useful for events internal to a template, or for a slotted child that dispatches on its host so a grandparent can handle it.[^s3]
- **bubbles: true, composed: true**: the event crosses every shadow boundary up to the document root. The event name then becomes API for every ancestor and can collide, so namespace it if you must use it.[^s3]
- **bubbles: false, composed: true**: LWC components don't use this configuration; the blog calls it an anti-pattern.[^s3][^s6]

Because of Shadow DOM, an event that crosses a boundary is **retargeted**: outside listeners see the host component as `event.target`, not the inner element that fired it.[^s3] Slotted content belongs to the container's shadow tree rather than the child's, which explains event paths that surprise developers.[^s6]

## Best practices and gotchas

Salesforce's guidance favours the least disruptive setup:[^s5]

- Inside one shadow tree, skip `detail` and let the consumer read properties from `event.target`.[^s5]
- Across shadow trees, use `detail`, because `event.target` is retargeted and no longer useful.[^s5]
- Don't put non-primitive `@api` or `@wire` values into `detail`; they are read-only proxied values. Copy them first.[^s5]
- Avoid bubbling and composed events; if you use them, give the event a globally unique type.[^s5]

The blog adds that a component which understands an event should handle it and, if needed, dispatch a new event with clear meaning, rather than letting the original leak across the page.[^s6]

## Connections

- **broader → Lightning Web Components**: events are the framework's built-in mechanism for child-to-parent communication.[^s1]
- **dependsOn → Shadow DOM**: shadow boundaries decide how far an event travels and how its target is retargeted.[^s3][^s6]
- **alternativeTo → Lightning Message Service**: for components not in the same containment hierarchy, Salesforce points to Lightning Message Service instead of DOM events.[^s1]
- **related → LWC Lifecycle Hooks**: `disconnectedCallback()` is where manually added listeners are removed.[^s4]
- **related → LWC Slots and Composition**: slotted children follow different propagation paths, and the bubbles-without-composed pattern exists largely for them.[^s3][^s6]
- **related → Wire Service**: wired data is read-only and must be copied before it goes into `detail`.[^s5] LWC Jest Testing is linked as the place where dispatched events are verified.

## Sources

[^s1]: Salesforce Developers, "Communicate with Events," LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/events.html (accessed 2026-12-15)
[^s2]: Salesforce Developers, "Create and Dispatch Events," LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/events-create-dispatch.html (accessed 2026-12-15)
[^s3]: Salesforce Developers, "Configure Event Propagation," LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/events-propagation.html (accessed 2026-12-15)
[^s4]: Salesforce Developers, "Handle Events," LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/events-handling.html (accessed 2026-12-15)
[^s5]: Salesforce Developers, "Events Best Practices," LWC Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/events-best-practices.html (accessed 2026-12-15)
[^s6]: Gonzalo Cordero, "How Events Bubble in Lightning Web Components," Salesforce Developers Blog, August 24, 2021. https://developer.salesforce.com/blogs/2021/08/how-events-bubble-in-lightning-web-components (accessed 2026-12-15)
