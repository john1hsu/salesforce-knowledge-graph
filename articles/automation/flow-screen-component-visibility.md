---
id: kt:flow-screen-component-visibility
type: Feature
title: Flow Screen Component Visibility
aliases: [conditional visibility in screen flows, flow conditional visibility, Set Component Visibility, conditionally show screen components]
domain: automation
summary: >-
  The Set Component Visibility setting on screen flow components, which shows or hides a component based on conditions
  and clears the value of a component that is hidden.
release: "Winter '27"
status: current
broader: [kt:screen-flow]
related: [kt:flow-screen-sections-and-columns, kt:flow-screen-input-validation, kt:flow-data-elements, kt:lightning-app-builder]
relations:
  - {predicate: dependsOn, object: kt:reactive-screen-components}
  - {predicate: integratesWith, object: kt:custom-flow-screen-components}
  - {predicate: contrastsWith, object: kt:flow-decision-element}
sources:
  - id: s1
    title: "Conditionally Show Screen Components"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=flow_ref_elements_screen_conditional_visibility.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Flow Conditional Visibility Considerations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.flow_considerations_design_conditional_visibility.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Improve Screens: Buttons, Layouts, and Data Quality"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen-flows/improve-the-look-and-feel-of-your-screens
    type: official-learning
    accessed: 2026-12-16
  - id: s4
    title: "Section Screen Output Component"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.flow_ref_elements_screencmp_section.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "Runtime Considerations for Flow Screen Components"
    publisher: Salesforce Developers (LWC Developer Guide)
    url: https://developer.salesforce.com/docs/platform/lwc/guide/use-flow-runtime-considerations.html
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Create a Reactive Screen"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/quick-start-build-reactive-screen-flows/create-a-reactive-screen
    type: official-learning
    accessed: 2026-12-16
created: 2026-12-16
---

# Flow Screen Component Visibility

**Flow screen component visibility**, also called conditional visibility, controls when a component appears on a flow screen, based on conditions the builder sets.[^s1] One screen can then serve several situations: a callback-times question, for instance, appears only for the case reasons that need a call.[^s3]

## How it works

Each screen component has a **Set Component Visibility** section. The builder defines one or more conditions there and, if there are several, the logic that joins them.[^s1] The choices are:

- **Always**: the component has no conditions and is always displayed.[^s4]
- **All conditions are met (AND)** or **any condition is met (OR)**: each needs at least one condition.[^s4]
- **Custom conditional logic**: the builder writes the logic that combines the conditions.[^s4]

A condition has a resource, an operator and a value. The resource can be nearly anything in the flow, including another component on the same screen, so a component can show or hide as the user fills in the form.[^s3] Trailhead's reactive-screen project does this with a slider, using Greater Than or Equal and Less Than conditions on the slider's value.[^s6]

A value may hold a comma-separated list, and Flow treats each item as a valid match.[^s3] If one value itself contains a comma, wrap the whole value in double quotes.[^s2]

## What happens to hidden components

Hiding a component changes its data as well as its appearance:

- **Its value becomes null.** A hidden component's value is cleared.[^s2] For custom Lightning web components, all output attributes are set to null when the user navigates away from the screen.[^s5]
- **Required is ignored while hidden.** A required component is enforced only once it is visible.[^s2]
- **Default text may not return.** If the component reappears after the user revisits the screen or hits a validation error, its default text isn't shown.[^s2]
- **Dependent Picklists are an exception.** A picklist hidden inside that component keeps its value unless the whole component is hidden.[^s2]

The null rule can erase data. If an Update Records element maps a field to a component that was hidden, the field is set to blank. Help's workaround is a formula that falls back to the original field value when the component is blank.[^s2]

## Limits and gotchas

- **Unsupported operators.** Was Visited and Was Set don't work in visibility conditions. Is Null works on Checkbox and Toggle components only in flows on API version 64.0 or later.[^s2]
- **Null equals empty string.** Conditions evaluate a null the same way as the `$GlobalConstant.EmptyString` value.[^s2]
- **Unsupported resources.** Apex-defined types, whole record variables, outputs of Apex-defined invocable actions and results from a subflow can't be used, although individual attributes and fields can.[^s2]
- **Manual variable assignment blocks same-screen use.** An input component set to manually assign variables can't drive visibility on its own screen.[^s2]
- **Formulas and text templates use initial values.** Help says that in conditions they don't update as the user types.[^s2]
- **Three-level traversal.** A condition can cross up to three object fields, as in `Contact.Account.Owner`. Related-field conditions work only if the lookup already has a value when the user enters the screen.[^s2]
- **No merge fields inside text.** A merge field can be the whole value, but not part of a longer string.[^s2]
- **Focus.** Components rendered after the screen first loads can't receive focus, so test screens with keyboard users in mind.[^s2]
- **Circular logic.** Components whose conditions depend on each other can cause slow screens, unexpected behavior or a runtime error.[^s2]

## When to use it (and when not)

Use visibility rules for small variations within one screen. When several components share the same rule, put them in a Section and set the rule there once. Help also advises keeping the number and complexity of conditions low.[^s2] Don't base a section's rule on a component inside that section, because the whole section is then hidden.[^s2]

Other tools fit better in some cases:

- **The user should see a value but not edit it.** Keep the component visible and bind its Disabled attribute to a Boolean resource.[^s2]
- **Only the default value changes.** Use a reactive formula or a screen action rather than one hidden component per value.[^s2]
- **The paths differ a lot.** Route to separate screens with a Decision.

## Connections

This is a feature of the **screen flow**.[^s1] It **depends on reactive screen components** when a condition reads another component on the same screen.[^s6] **Flow screen sections** let one rule govern many components.[^s4] **Custom flow screen components** must cope with null outputs, and must fire a change event so that conditions can respond to them.[^s5] **Flow screen input validation** is the sibling setting that tests what a user entered, and a validation error can affect defaults on components that reappear.[^s2] The **Decision element** branches between elements instead of within a screen, and **Lightning App Builder** has its own visibility rules for components on Lightning pages. **Create, Update and Delete Records elements** are where cleared values can overwrite stored data.[^s2]

## Sources

[^s1]: Salesforce Help, "Conditionally Show Screen Components". https://help.salesforce.com/s/articleView?id=flow_ref_elements_screen_conditional_visibility.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s2]: Salesforce Help, "Flow Conditional Visibility Considerations". https://help.salesforce.com/s/articleView?id=platform.flow_considerations_design_conditional_visibility.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s3]: Trailhead, "Improve Screens: Buttons, Layouts, and Data Quality". https://trailhead.salesforce.com/content/learn/modules/screen-flows/improve-the-look-and-feel-of-your-screens (accessed 2026-12-16)
[^s4]: Salesforce Help, "Section Screen Output Component". https://help.salesforce.com/s/articleView?id=sf.flow_ref_elements_screencmp_section.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s5]: Salesforce Developers (LWC Developer Guide), "Runtime Considerations for Flow Screen Components". https://developer.salesforce.com/docs/platform/lwc/guide/use-flow-runtime-considerations.html (accessed 2026-12-16)
[^s6]: Trailhead, "Create a Reactive Screen". https://trailhead.salesforce.com/content/learn/projects/quick-start-build-reactive-screen-flows/create-a-reactive-screen (accessed 2026-12-16)
