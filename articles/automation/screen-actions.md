---
id: kt:screen-actions
type: Feature
title: Screen Actions
aliases: [Flow Screen Actions, Reactive Screen Actions, automatically triggered screen actions, screen action]
domain: automation
summary: >-
  A screen flow capability, configured in a Screen element's properties rather than placed as a component, that runs
  an active autolaunched flow automatically when the screen loads or a referenced input changes, and exposes that
  flow's outputs to components on the same screen without a button click or a new screen.
release: "Winter '27"
status: current
broader: [kt:screen-flow]
related: [kt:data-table-screen-component, kt:flow-choice-resources, kt:custom-flow-screen-components, kt:get-records-element, kt:experience-cloud]
relations:
  - {predicate: dependsOn, object: kt:autolaunched-flow}
  - {predicate: dependsOn, object: kt:flow-run-context}
  - {predicate: alternativeTo, object: kt:action-button-screen-component}
  - {predicate: alternativeTo, object: kt:subflows}
sources:
  - id: s1
    title: "Data Safety When Running Screen and Autolaunched Flows in System Context"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.flow_distribute_context_data_safety_system_context.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-11-30
  - id: s2
    title: "How to Dynamically Populate Contact Details Based on Selected Contact in a Salesforce Screen Flow"
    publisher: Salesforce Help (Knowledge Article 004137501)
    url: https://help.salesforce.com/s/articleView?id=004137501&language=en_US&type=1
    type: official-docs
    accessed: 2026-11-30
  - id: s3
    title: "Security Considerations for Flow Design"
    publisher: Salesforce Developers (Secure Coding Guide)
    url: https://developer.salesforce.com/docs/platform/secure-coding/guide/secure-coding-considerations-flow-design.html
    type: official-docs
    accessed: 2026-11-30
  - id: s4
    title: "Unlock New Automation Possibilities With Spring '25 Flow Features"
    publisher: Salesforce Admins Blog (David Fromstein)
    url: https://admin.salesforce.com/blog/2025/unlock-new-automation-possibilities-with-spring-25-flow-features-be-release-ready
    type: official-blog
    accessed: 2026-11-30
  - id: s5
    title: "Accelerate Automation With Summer '25 Flow Features"
    publisher: Salesforce Admins Blog (Aleksandra Radovanovic)
    url: https://admin.salesforce.com/blog/2025/accelerate-automation-with-summer-25-flow-features-be-release-ready
    type: official-blog
    accessed: 2026-11-30
  - id: s6
    title: "Salesforce Summer '25 Release: Enhance Your Screen Flows With Screen Actions"
    publisher: Salesforce Ben (Andreea Doroftei)
    url: https://www.salesforceben.com/salesforce-summer-25-release-enhance-your-screen-flows-with-screen-actions/
    type: community
    accessed: 2026-11-30
created: 2026-11-30
---
# Screen Actions

**Screen Actions** let a screen flow call an **autolaunched flow** from inside a single screen and use its results right away, with no button for the user to press. The autolaunched flow does the querying, calculating, callout or subflow work, and its outputs feed other components on the same screen, so a lookup selection can immediately populate a data table or default field values.[^s4][^s5] Unlike the Action Button, a screen action is not a component on the canvas: it is set up in the Screen element's properties.[^s6]

Salesforce introduced automatically triggered screen actions in Spring '25, as a beta of the "Trigger Screen Actions Automatically" option, and made reactive screen actions generally available in Summer '25, when it also added run conditions.[^s2][^s4][^s5] In the current release they remain the standard way to make a screen react to server-side data.[^s1][^s2]

## How it works

The builder first creates an autolaunched flow (no trigger) whose input variables are available for input and whose result variables are available for output. In Salesforce's own example the flow takes a contact Id as text, runs Get Records on Contact for a few fields, and returns a single record output.[^s2] The flow must exist and be active before the screen can select it.[^s6]

On the screen, the builder adds the flow as a screen action, maps its inputs to screen values such as the selected choice of a lookup, and then references the action's outputs, for example as default values of text and email components.[^s2] Beyond the flow's own outputs, the action exposes its success status and any error messages, which can drive component visibility or later logic; single record or text outputs work in visibility rules, but record collection outputs do not.[^s6]

**Run settings** decide when the action fires. By default it reruns whenever a mapped input changes and when the screen first loads, but not when the user returns with Previous; the alternative is to run only on first load. Summer '25 added conditional execution, so an action can run only when, say, a picklist holds a particular value, or be suppressed on revisit.[^s5][^s6] A screen can hold several screen actions, and they run independently of each other.[^s6]

## Limits and gotchas

- An action's output is usable only on the screen where it is configured; to reuse the result later in the flow, call the same autolaunched flow again through a Subflow element.[^s1]
- Returning large datasets slows screen loading, so filter queries and cap the number of records the action returns.[^s6]
- Salesforce recommends keeping screen-action flows to finding or calculating data; creates, updates and deletes belong in the screen flow itself or in a flow it calls as a subflow.[^s1]
- The default reruns the action whenever a mapped input changes; use run conditions to limit expensive queries or callouts to the cases that need them.[^s5][^s6]

## Security considerations

The autolaunched flow behind a screen action can run in a different context from the screen flow that hosts it, so its run context must be checked separately.[^s1] Salesforce's secure coding guidance says screen flows should run in user mode, that any variable available for input must be validated like user input, and that flows invoked from the UI default to user mode while others may default to system mode without sharing.[^s3] A system-context action flow on an Experience Cloud site can expose records through predictable inputs or unneeded outputs, so Salesforce advises selecting only required fields in Get Records and removing unused input and output variables.[^s1]

## When to use it (and when not)

Use a screen action when the screen should respond on its own: dependent picklists driven by records, running totals as line items are picked, duplicate checks as an email is typed, or a related list that refreshes when a lookup changes.[^s5][^s6] Use an **Action Button** when the user should decide when the work runs, and a **Subflow** when the logic runs between screens or needs to create or change data.[^s1][^s4]

## Connections

Screen Actions are a capability of **screen flows** that **depend on autolaunched flows** for their logic and on **flow run context** for whose permissions apply.[^s1][^s2] They are an **alternative to the Action Button component**, which runs the same kind of flow on a click, and to **subflows**, which run server-side between screens.[^s1][^s4] Their outputs commonly feed **data tables** and **choice resources**, their underlying flows usually rely on the **Get Records** element, and their data-exposure risks matter most on **Experience Cloud** sites with external users.[^s1][^s2][^s5]

## Sources

[^s1]: Salesforce Help, "Data Safety When Running Screen and Autolaunched Flows in System Context". https://help.salesforce.com/s/articleView?id=sf.flow_distribute_context_data_safety_system_context.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-11-30)
[^s2]: Salesforce Help, Knowledge Article 004137501, "How to Dynamically Populate Contact Details Based on Selected Contact in a Salesforce Screen Flow". https://help.salesforce.com/s/articleView?id=004137501&language=en_US&type=1 (accessed 2026-11-30)
[^s3]: Salesforce Developers, "Security Considerations for Flow Design". https://developer.salesforce.com/docs/platform/secure-coding/guide/secure-coding-considerations-flow-design.html (accessed 2026-11-30)
[^s4]: Salesforce Admins Blog (David Fromstein), "Unlock New Automation Possibilities With Spring '25 Flow Features". https://admin.salesforce.com/blog/2025/unlock-new-automation-possibilities-with-spring-25-flow-features-be-release-ready (accessed 2026-11-30)
[^s5]: Salesforce Admins Blog (Aleksandra Radovanovic), "Accelerate Automation With Summer '25 Flow Features". https://admin.salesforce.com/blog/2025/accelerate-automation-with-summer-25-flow-features-be-release-ready (accessed 2026-11-30)
[^s6]: Salesforce Ben (Andreea Doroftei), "Salesforce Summer '25 Release: Enhance Your Screen Flows With Screen Actions". https://www.salesforceben.com/salesforce-summer-25-release-enhance-your-screen-flows-with-screen-actions/ (accessed 2026-11-30)
