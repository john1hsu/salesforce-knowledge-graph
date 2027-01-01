---
id: kt:reactive-screen-components
type: Feature
title: Reactive Screen Components
aliases: [screen flow reactivity, reactive components, reactive screens, reactive formulas in screen flows, reactive screen flows]
domain: automation
summary: >-
  The screen flow behaviour in which a change to one component immediately updates other components, formulas and
  display text on the same screen, without moving to the next screen; set up by referencing a source component's
  output in another component's input.
release: "Winter '27"
status: current
exam_checked: 2027-01-01
broader: [kt:screen-flow]
related: [kt:data-table-screen-component, kt:flow-choice-resources, kt:repeater-screen-component, kt:action-button-screen-component, kt:screen-actions, kt:flow-versioning]
relations:
  - {predicate: dependsOn, object: kt:flow-formula-resources}
  - {predicate: integratesWith, object: kt:custom-flow-screen-components}
sources:
  - id: s1
    title: "Considerations for Reactivity in Screen Flows"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.flow_build_reactive_set.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Make Your Screen Elements Dynamic with Reactivity"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.flow_build_make_reactive.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s3
    title: "Reactive Screen Flow Formula Operators"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.flow_build_reactive_screen_flow_formula_operators.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s4
    title: "Create a Reactive Screen"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/quick-start-build-reactive-screen-flows/create-a-reactive-screen
    type: official-learning
    accessed: 2026-12-15
  - id: s5
    title: "Flow Reactive Screen Components (GA) | Learn MOAR Winter '24"
    publisher: Salesforce Admins Blog (Adam White)
    url: https://admin.salesforce.com/blog/2023/flow-reactive-screen-components-ga-learn-moar-winter-24
    type: official-blog
    accessed: 2026-12-15
  - id: s6
    title: "Best Practices for Reactivity in Screen Flows"
    publisher: Salesforce Developers (LWC Developer Guide)
    url: https://developer.salesforce.com/docs/platform/lwc/guide/use-best-practices-reactivity.html
    type: official-docs
    accessed: 2026-12-15
  - id: s7
    title: "Flow Enhancements | Summer '24 Be Release Ready"
    publisher: Salesforce Admins Blog (Adam White)
    url: https://admin.salesforce.com/blog/2024/flow-enhancements-summer-24-be-release-ready
    type: official-blog
    accessed: 2026-12-15
  - id: s8
    title: "Reactive Screen Flow Components"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.flow_build_reactive_screen_flow_components.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# Reactive Screen Components

**Reactive screen components** respond to each other while the user is still on the screen. Typing a price can reveal a warning, and picking a row in a table can fill in a name, with no click on Next.[^s4][^s2]

## History

Reactive formulas arrived in Summer '23. Reactive components had their own beta, switched on per flow version, and became generally available in Winter '24, when reactive Display Text was still in beta.[^s5] Summer '24 extended the idea: collection choice sets regenerate their options when the source collection changes, and the Read Only and Disabled settings on many input components can be driven by other components.[^s7]

## How it works

Each reactive relationship has a **source** component, whose value changes, and a **reacting** component, whose input refers to that value. The builder places both in the same Screen element and references the source's output in the other's input. In the Help example, a Name component's First Name is set to the first selected row of a Data Table.[^s2] Relationships can be chained, so a table selection can drive a name, which then drives a text field.[^s6]

A **formula resource** can sit between the two. Trailhead's exercise shows the main patterns:[^s4]

- **Default values**: a formula sets a case's priority from keywords in the subject, and another works out a due date from the priority and a slider.[^s4]
- **Disabled or Read Only**: a confirmation checkbox locks the subject and description. Read Only fields stay reachable with the Tab key; Disabled ones do not.[^s4]
- **Conditional visibility**: an approval warning appears only when values on the same screen meet its conditions.[^s4]

Custom Lightning web components take part if they follow the contract. They fire a `FlowAttributeChangeEvent` from `lightning/flowSupport` when an output changes, and use `@api` getters and setters to respond when the flow changes an input.[^s6]

## Limits and gotchas

- **API version**: the main Help page and the GA announcement require flow API version 59.0 or later, while the separate considerations page still says 57.0. Treat 59.0 as the safe minimum.[^s2][^s5][^s1]
- **Data types must match** when one component's output is mapped to another's input.[^s1]
- **Labels, help text and manually assigned outputs don't react.** Reference the component's output directly instead of a variable you stored it in.[^s1][^s8]
- **Global variables**: Help says `$Flow` is reactive, but Custom Labels, Custom Settings, `$Organization` and `$Profile` are not. The Winter '24 admin blog said formulas could reference labels, custom settings and `$Profile`, so test before relying on them.[^s1][^s5]
- **Custom validation**: reactive changes don't trigger the validation rules of custom components.[^s1]
- **Formula functions**: only a listed subset of operators and functions is reactive, including IF, CASE, TEXT, CONTAINS, ADDMONTHS and TODAY.[^s3]
- **Cross-object references** inside a formula, such as a selected contact's account name, are not reactive.[^s3]
- **Formula length**: reactive formulas stop at 3,900 characters. Salesforce adds characters on save, so one just under the limit can still lose reactivity.[^s3]
- **Nulls**: a formula that references a null field isn't calculated until the user supplies a value. Wrap the reference in `BLANKVALUE`.[^s3]
- **Time zones**: mapping a DateTime value to a Time input converts it to GMT, and it stays converted on later screens.[^s1]
- **Unsupported pieces**: Help lists Display Image, File Upload, Aura components and record choice sets as non-reactive. Dependent Picklists can pass changes out but don't respond to others.[^s8]

## When to use it (and when not)

Use component reactivity when everything the screen needs is already loaded or can be calculated: defaults, totals, warnings, and locked or revealed fields.[^s4] It doesn't query the database by itself. When the screen needs fresh records or server-side logic, use an Action Button, which can fetch a selected account's contacts on the same screen.[^s7] Screen actions, covered in their own article, do the same without a click. Put validation that must always hold somewhere other than a custom component's reactive input, because a reactive update skips that check.[^s1]

## Connections

This is a behaviour of **screen flows**, not a component of its own.[^s2] It **depends on flow formula resources** for calculated reactions, within the supported function list.[^s3] The **Data Table** is the source component in Help's example, and **choice resources** gained reactive options through collection choice sets.[^s2][^s7] The **Repeater** has its own reactivity restrictions.[^s8] **Action Buttons** add server-side data to the same screen;[^s7] **screen actions** are the automatic counterpart. **Custom flow screen components** join in by firing attribute-change events.[^s6] The beta was enabled per flow version, and the API version minimum still applies, so **flow versioning** matters when upgrading older flows.[^s5]

## Sources

[^s1]: Salesforce Help, "Considerations for Reactivity in Screen Flows". https://help.salesforce.com/s/articleView?id=sf.flow_build_reactive_set.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s2]: Salesforce Help, "Make Your Screen Elements Dynamic with Reactivity". https://help.salesforce.com/s/articleView?id=sf.flow_build_make_reactive.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s3]: Salesforce Help, "Reactive Screen Flow Formula Operators". https://help.salesforce.com/s/articleView?id=sf.flow_build_reactive_screen_flow_formula_operators.htm&language=en_US&type=5 (accessed 2026-12-15)
[^s4]: Trailhead, "Create a Reactive Screen". https://trailhead.salesforce.com/content/learn/projects/quick-start-build-reactive-screen-flows/create-a-reactive-screen (accessed 2026-12-15)
[^s5]: Salesforce Admins Blog, Adam White, "Flow Reactive Screen Components (GA) | Learn MOAR Winter '24". https://admin.salesforce.com/blog/2023/flow-reactive-screen-components-ga-learn-moar-winter-24 (accessed 2026-12-15)
[^s6]: Salesforce Developers, "Best Practices for Reactivity in Screen Flows". https://developer.salesforce.com/docs/platform/lwc/guide/use-best-practices-reactivity.html (accessed 2026-12-15)
[^s7]: Salesforce Admins Blog, Adam White, "Flow Enhancements | Summer '24 Be Release Ready". https://admin.salesforce.com/blog/2024/flow-enhancements-summer-24-be-release-ready (accessed 2026-12-15)
[^s8]: Salesforce Help, "Reactive Screen Flow Components". https://help.salesforce.com/s/articleView?id=sf.flow_build_reactive_screen_flow_components.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-15)
