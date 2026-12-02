---
id: kt:flow-stages
type: Feature
title: Flow Stages
aliases: [flow stage resource, stage resource, $Flow.CurrentStage, $Flow.ActiveStages, flow progress stages]
domain: automation
summary: >-
  Flow Builder resources that name the major phases of a flow; the $Flow.ActiveStages and $Flow.CurrentStage
  global variables expose them at runtime so screens or a wrapping component can show users their progress.
release: "Winter '27"
status: current
broader: [kt:screen-flow, kt:flow-builder]
related: [kt:flow-assignment-element, kt:custom-flow-screen-components, kt:flow-variables, kt:path, kt:flow-orchestrator, kt:paused-flow-interviews]
relations:
  - {predicate: dependsOn, object: kt:flow-assignment-element}
  - {predicate: consumedBy, object: kt:aura-components}
  - {predicate: integratesWith, object: kt:lightning-app-builder}
sources:
  - id: s1
    title: "Display Flow Stages with a Progress Indicator on the Flow Screen (Lightning Aura Components Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/aura-platform/guide/components-config-for-flow-screens-stages.html
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Display Flow Stages by Wrapping a Progress Indicator (Lightning Aura Components Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/platform/aura-platform/guide/components-using-flow-stages-wrapper.html
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "FlowStageRelation (Salesforce Field Reference Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.226.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_FlowStageRelation.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Your Guide to Visualizing Progress on Salesforce Screen Flows"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/your-guide-to-visualizing-progress-on-salesforce-screen-flows/
    type: community
    accessed: 2026-12-02
created: 2026-12-02
---

# Flow Stages

A **stage** is a Flow Builder resource that names one major phase of a flow, such as "Contact details", "Eligibility" or "Review". Stages carry no logic of their own: they are labels that the running flow interview tracks, so that a screen component or a component wrapping the flow can draw a progress indicator showing where the user is and what is left.[^s1] They are created in the Toolbox (Manager tab) with **New Resource → Stage**, alongside variables, formulas and choices.[^s1]

## How it works

Each stage has a label shown to users, an API name, an optional description, and an **Order** number that must be unique among the flow's stages. Leaving gaps between order values (1, 5, 10) makes it easier to insert stages later.[^s4] A stage can be marked **Active by default**; such stages are placed in the `$Flow.ActiveStages` global variable as soon as an interview starts.[^s1] The active stages are sorted in ascending order of their Order value.[^s4]

Two global variables drive the feature at runtime:

- `$Flow.ActiveStages` holds the stages currently in play for this interview, initially the ones marked active by default.[^s1]
- `$Flow.CurrentStage` holds the stage the user is in now; the flow moves it forward itself, usually with an Assignment.[^s1]

Nothing advances automatically. Salesforce's example places an Assignment element between screens that sets the current stage to the next stage's name, and stages that are not active by default are added to or removed from the active list at runtime with Assignment elements, so a flow can show an "Approval" stage only when a decision path needs one.[^s1][^s4]

## Displaying progress

There are three ways to surface stages to users:

- **Built-in progress indicator.** Since Spring '25, screen flows can switch on a progress indicator in the flow version properties, in Simple (top), Path (top) or Simple (footer) styles.[^s4]
- **Component on each screen.** A custom Aura component implementing `lightning:availableForFlowScreens` exposes `stages` and `currentStage` attributes, bound in each screen to `{!$Flow.ActiveStages}` and `{!$Flow.CurrentStage}`, and renders a `lightning:progressIndicator` of type path.[^s1]
- **Wrapper component.** A Lightning page component embeds `lightning:flow`, starts the flow by name and listens to its `onstatuschange` event, which fires each time a new screen loads and passes `currentStage` and `activeStages` (each stage with a name and label) to a progress indicator drawn outside the flow.[^s2]

## Persistence when paused

When an interview is paused, Salesforce writes one `FlowStageRelation` record per stage held in `$Flow.CurrentStage` or `$Flow.ActiveStages`, linked to the interview by `ParentId` and storing `StageLabel`, `StageOrder` and `StageType`. The object is available in API version 43.0 and later, so resumed interviews pick up their stage state.[^s3]

## Limits and gotchas

- Stages are informational: the indicator is a visualizer, not navigation, so users cannot click a stage to jump back to it.[^s4]
- The wrapper pattern only works for flows that have active stages; with none, the status event carries no stage data and nothing renders.[^s2]
- Forgetting an Assignment between screens leaves `$Flow.CurrentStage` stuck, so the indicator never moves; keep stage updates next to the screens they describe.[^s1]
- Order values must be unique, and they, not the canvas layout, decide display order.[^s4]

## When to use it (and when not)

Use stages in multi-screen screen flows where users benefit from seeing how far they have come, such as intake wizards and guided onboarding, and where the number of phases may vary by path.[^s4] They add little to a one- or two-screen flow, and because the progress display is optional and decoupled from the flow logic, teams can start with the built-in indicator and move to a custom component only if they need a different look.[^s4][^s1]

## Connections

Flow Stages sit under **Screen Flow** and **Flow Builder**, because they are a Flow Builder resource used to show progress through screens.[^s1] They depend on the **Assignment element**, which is the only way the current and active stages change.[^s1] They are consumed by **Aura components** that render progress indicators, either on each screen (a form of **custom flow screen component**) or as a wrapper added through **Lightning App Builder**.[^s1][^s2] The stage state of **paused flow interviews** is stored in FlowStageRelation records.[^s3] Their path-style indicator resembles the record **Path** component; they are a screen-flow resource and a different subject from **Flow Orchestrator**, its multi-user orchestration node.[^s1][^s4]

## Sources

[^s1]: Salesforce, "Display Flow Stages with a Progress Indicator on the Flow Screen", Lightning Aura Components Developer Guide. https://developer.salesforce.com/docs/platform/aura-platform/guide/components-config-for-flow-screens-stages.html (accessed 2026-12-02)
[^s2]: Salesforce, "Display Flow Stages by Wrapping a Progress Indicator", Lightning Aura Components Developer Guide. https://developer.salesforce.com/docs/platform/aura-platform/guide/components-using-flow-stages-wrapper.html (accessed 2026-12-02)
[^s3]: Salesforce, "FlowStageRelation", Salesforce Field Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.226.0.sfFieldRef.meta/sfFieldRef/salesforce_field_reference_FlowStageRelation.htm (accessed 2026-12-02)
[^s4]: Salesforce Ben, "Your Guide to Visualizing Progress on Salesforce Screen Flows". https://www.salesforceben.com/your-guide-to-visualizing-progress-on-salesforce-screen-flows/ (accessed 2026-12-02)
