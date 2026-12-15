---
id: kt:flow-screen-input-validation
type: Feature
title: Flow Screen Input Validation
aliases: [validate input section, screen flow validation, screen component validation, flow input validation formula, FlowInputValidationRule]
domain: automation
summary: >-
  The Validate Input setting on screen flow components: a Boolean formula that must be true before the user can leave
  the screen, paired with a custom error message shown below the component when it is false.
release: "Winter '27"
status: current
broader: [kt:screen-flow]
related: [kt:reactive-screen-components, kt:repeater-screen-component, kt:file-upload-screen-component, kt:flow-custom-error-element]
relations:
  - {predicate: dependsOn, object: kt:flow-formula-resources}
  - {predicate: contrastsWith, object: kt:validation-rules}
  - {predicate: integratesWith, object: kt:custom-flow-screen-components}
sources:
  - id: s1
    title: "Improve Data Quality by Validating User Input"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=flow_ref_elements_screen_validate.htm&type=0
    type: official-docs
    accessed: 2026-12-15
  - id: s2
    title: "Improve Screens: Buttons, Layouts, and Data Quality"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen-flows/improve-the-look-and-feel-of-your-screens
    type: official-learning
    accessed: 2026-12-15
  - id: s3
    title: "Jen's Top Spring '24 Release Features"
    publisher: Salesforce Admins Blog (Jennifer W. Lee)
    url: https://admin.salesforce.com/blog/2024/jens-top-spring-24-release-features
    type: official-blog
    accessed: 2026-12-15
  - id: s4
    title: "Validation Methods for Screen Components"
    publisher: Salesforce Developers (LWC Developer Guide)
    url: https://developer.salesforce.com/docs/platform/lwc/guide/use-flow-validate-external-internal-methods.html
    type: official-docs
    accessed: 2026-12-15
  - id: s5
    title: "Number Screen Input Component"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.flow_ref_elements_screencmp_number.htm&type=5
    type: official-docs
    accessed: 2026-12-15
  - id: s6
    title: "Improve Clarity in Error Messages and Hyperlinks"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/accessible-salesforce-customizations/improve-clarity-in-error-messages-and-hyperlinks
    type: official-learning
    accessed: 2026-12-15
created: 2026-12-15
---

# Flow Screen Input Validation

**Flow screen input validation** checks what a user enters in a screen flow before the flow moves on. The builder adds a formula and an error message in a component's **Validate Input** section. If the formula is false, the message appears below the component and the user can't proceed.[^s1][^s2]

## How it works

The logic is the **reverse of an object validation rule**. A validation rule's formula describes bad data and fires when true. A screen formula describes good data, and the error fires when it is false.[^s2][^s3] Trailhead's example requires a useful problem description with `LEN({!ScreenDescription}) >= 20`.[^s2]

Three layers of checking can apply to one component:

- **Built-in checks**: some components test the format themselves. Currency and Number accept only numbers, and Email checks the address format.[^s1]
- **Required**: a required component left blank shows the standard error, even when a custom message is set.[^s1][^s5]
- **Custom formula**: a Boolean expression with its own message, for rules specific to the process.[^s1]

How a formula refers to a component depends on its outputs. A component with one output is referenced by name, as in `{!Cancellation_Reason}`. One with several outputs needs the specific output, as in `{!Contact_Email.value}`.[^s1] Help's examples include a ZIP code pattern built with `REGEX`, and `NOT({!fileUpload.contentDocIds} = "[]")` to insist on at least one uploaded file.[^s1]

## When validation runs

By default, validation runs when the user clicks a navigation button to leave the screen. If the formula references components on the same screen, errors can appear as soon as bad data is entered.[^s1] This immediate mode has side effects: Help warns that some validation behavior doesn't work as expected until the formula has become true and then false again.[^s1]

## Custom components

Until Spring '24, formula validation wasn't possible on custom components or on several standard ones, including Name, Address, Data Table, Lookup, Phone and File Upload. That release opened Validate Input to all screen components.[^s3]

A Lightning web component can now face two kinds of error: internal ones it finds itself, and external ones from the admin's formula. Three methods handle them:[^s4]

- `validate()` runs when the user changes screen or finishes the flow, and returns whether the value is valid plus any internal error message.[^s4]
- `setCustomValidity()` receives the external error. The component should store it, not show it yet. An empty string means the error is resolved.[^s4]
- `reportValidity()` tells the component to display its errors. Salesforce recommends rendering both kinds here.[^s4]

Salesforce also advises against showing errors on first load, before the user has touched the component.[^s4]

## Limits and gotchas

- **Blank optional fields are skipped.** For types such as Text, Number, Date and Picklist, the formula isn't checked when an optional field is empty. Mark the field as required if blank is wrong.[^s1]
- **REGEX and same-screen references don't mix.** Some functions, including `REGEX`, aren't supported when the formula references a resource on the same screen element.[^s1]
- **Backslashes must be doubled** in regular expressions, so `\d` is written `\\d`.[^s1]
- **Collections can't be validated** if they hold records or Apex-defined types.[^s1]
- **Is Blank and Is Null operators** aren't supported in input validation formulas.[^s1]
- **Self-references need a saved component.** After adding a component, click away from its configuration pane before making its formula refer to itself.[^s1]
- **Write messages that help.** Trailhead contrasts a bare "Error." with text that says what went wrong and how to fix it.[^s6]

## When to use it (and when not)

Use screen validation to catch a mistake on the screen where it was made, before the user can proceed.[^s2] It guards only that flow's screen, because the rule belongs to a component in the flow.[^s1] A rule that must hold however a record is saved belongs in an object validation rule as well. For a single condition on one component, the formula is enough; if a reusable component has its own rules, put them in `validate()`.[^s4]

## Connections

This is a feature of components in a **screen flow**.[^s1] It **depends on flow formula resources** for its Boolean test, and **contrasts with validation rules**, whose logic is inverted.[^s1][^s2] **Custom flow screen components** take part through the three methods above.[^s4] Referencing same-screen values connects it to **reactive screen components**: a reactive update can trigger `setCustomValidity()`, while `validate()` waits for navigation.[^s4] **File Upload** gained formula validation in Spring '24; the **Repeater**, then in beta, didn't yet support validation for the components inside it.[^s3] The **Custom Error element** is the neighbouring tool for blocking a save in record-triggered flows, where there is no screen.

## Sources

[^s1]: Salesforce Help, "Improve Data Quality by Validating User Input". https://help.salesforce.com/s/articleView?language=en_US&id=flow_ref_elements_screen_validate.htm&type=0 (accessed 2026-12-15)
[^s2]: Trailhead, "Improve Screens: Buttons, Layouts, and Data Quality". https://trailhead.salesforce.com/content/learn/modules/screen-flows/improve-the-look-and-feel-of-your-screens (accessed 2026-12-15)
[^s3]: Salesforce Admins Blog (Jennifer W. Lee), "Jen's Top Spring '24 Release Features". https://admin.salesforce.com/blog/2024/jens-top-spring-24-release-features (accessed 2026-12-15)
[^s4]: Salesforce Developers (LWC Developer Guide), "Validation Methods for Screen Components". https://developer.salesforce.com/docs/platform/lwc/guide/use-flow-validate-external-internal-methods.html (accessed 2026-12-15)
[^s5]: Salesforce Help, "Number Screen Input Component". https://help.salesforce.com/s/articleView?language=en_US&id=platform.flow_ref_elements_screencmp_number.htm&type=5 (accessed 2026-12-15)
[^s6]: Trailhead, "Improve Clarity in Error Messages and Hyperlinks". https://trailhead.salesforce.com/content/learn/modules/accessible-salesforce-customizations/improve-clarity-in-error-messages-and-hyperlinks (accessed 2026-12-15)
