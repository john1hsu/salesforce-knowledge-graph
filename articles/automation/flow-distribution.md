---
id: kt:flow-distribution
type: Concept
title: Flow Distribution
aliases: [distribute a flow, flow distribution methods, launching flows, screen flow distribution, flow URL, flow launch points]
domain: automation
summary: >-
  The set of ways an active flow is exposed to the people who run it: the Flow component on Lightning and
  Experience Builder pages, flow actions, the utility bar, custom buttons and links that call a flow URL,
  and custom Lightning web components that embed lightning-flow.
release: "Winter '27"
status: current
broader: [kt:screen-flow, kt:flow-builder]
related: [kt:quick-actions, kt:lightning-app-builder, kt:experience-builder, kt:dynamic-actions, kt:autolaunched-flow]
relations:
  - {predicate: integratesWith, object: kt:lightning-web-components}
  - {predicate: integratesWith, object: kt:lightning-out}
  - {predicate: dependsOn, object: kt:flow-variables}
sources:
  - id: s1
    title: "Screen Flow Distribution: Get Started with Flow Distribution"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen_flow_distribution/screen_flow_distribution_intro
    type: official-learning
    accessed: 2026-12-02
  - id: s2
    title: "Screen Flow Distribution: Add a Flow as an Action on a Record"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen_flow_distribution/screen_flow_distribution_action
    type: official-learning
    accessed: 2026-12-02
  - id: s3
    title: "Screen Flow Distribution: Display a Flow on Every Page in Your Salesforce Org"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen_flow_distribution/screen_flow_distribution_everypage
    type: official-learning
    accessed: 2026-12-02
  - id: s4
    title: "Screen Flow Distribution: Display a Flow on a Page Outside Your Salesforce Org"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/content/learn/modules/screen_flow_distribution/screen_flow_distribution_external
    type: official-learning
    accessed: 2026-12-02
  - id: s5
    title: "Create and Start a Flow in a Custom Lightning Web Component"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/use-flow-embed-create-start.html
    type: official-docs
    accessed: 2026-12-02
  - id: s6
    title: "Run an Autolaunched Flow from a Custom Button"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/autolaunched-scheduled-flows/run-autolaunched-flow-from-custom-button
    type: official-learning
    accessed: 2026-12-02
created: 2026-12-02
---

# Flow Distribution

Flow distribution is the step after building a flow: choosing where and how users launch it. Activating a flow in Setup is not enough, because users cannot reach it until it is placed somewhere they work.[^s1] Trailhead lists the places a screen flow can go as Lightning pages, flow actions, the utility bar, Experience Builder pages, custom Lightning components, Visualforce pages, web tabs, and custom buttons and links, and notes that the options widen further for autolaunched flows, bots, Apex actions and the API.[^s1] Some of these methods exist only in Lightning Experience, and several depend on users holding the **Run Flows** permission through a profile or permission set.[^s1]

## Distribution methods

**Lightning record and app pages.** The Flow component in Lightning App Builder shows a screen flow inline on a page. Its catch is that the flow starts its first element every time the page loads.[^s2] That suits a flow whose first element is a screen, but not one that creates a record before showing anything.

**Flow actions.** A flow action is a custom action (Action Type: Flow) created on an object and added to the Salesforce Mobile and Lightning Experience Actions section of the page layout, after which it appears in the record's action menu and the mobile action bar.[^s2] The user decides when to run it, which makes it the better choice for flows that do work before their first screen or are used too rarely to deserve page space.[^s2] Flow actions are not supported in Salesforce Classic, and the modal shows the action's label, not the flow's, so Trailhead recommends keeping the two in step.[^s2]

**Utility bar.** Adding a Flow utility item to a Lightning app (App Manager, Utility Items) makes one flow available on every page of that app without editing each object's layout.[^s3] The bar belongs to a single app and is desktop only. A minimized flow keeps running as the user navigates. Input variables can be set on the item, but the utility bar has no notion of the current record, so its ID cannot be passed in.[^s3]

**Experience Builder pages.** For users without a Salesforce license, such as customers filling in surveys, registration or quote forms, the Flow component is dragged onto an Experience Cloud site page and the site is published.[^s4] The component deliberately does not render the flow in Builder's design or preview mode, so a flow that writes data before its first screen cannot run by accident.[^s4] To show a flow on a site outside Salesforce, developers can instead embed the flow component with Lightning Out.[^s4]

**Custom buttons, links and the flow URL.** A flow can be started from a URL of the form `/flow/<Flow_API_Name>`, with input variables passed as query parameters such as `caseId={!Case.Id}` and `retURL` appended last to send the user back to a record when the flow ends.[^s6] Trailhead uses this pattern to run an autolaunched flow from a detail-page button placed through Dynamic Actions.[^s6] The button's Check Syntax validates merge fields only, not the flow name or variable names, so typos surface at run time; test in a sandbox.[^s6]

**Custom Lightning web components.** Developers embed `lightning-flow` with a required `flow-api-name`, which must reference an active flow, plus optional input variables and an `onstatuschange` handler.[^s5] The status event reports values such as STARTED, PAUSED, FINISHED, FINISHED_SCREEN and ERROR along with output variables, so the host component can react when the flow ends instead of the default behaviour of reloading the first screen.[^s5] If the flow uses custom LWC or Aura screen components, `lightning-flow` cannot be used on Experience Cloud sites built on Lightning Web Runtime.[^s5]

## Choosing a method

Use a Lightning page component when the flow should always be visible on the record; a flow action when the user should trigger it deliberately; the utility bar for a cross-object tool that does not need record context; Experience Builder or Lightning Out for external users; and a URL button when a classic-style button or an autolaunched flow must be launched with parameters.[^s1][^s2][^s3][^s4][^s6] Embed with `lightning-flow` only when the surrounding UI or the post-finish behaviour needs code.[^s5]

## Connections

Flow distribution sits **under Screen Flow** and **Flow Builder**: it is how built flows reach users, and most methods apply to screen flows, while URL buttons also start **autolaunched flows**.[^s1][^s6] It relies on **Lightning App Builder** pages, **quick actions** and **Dynamic Actions** inside the org, and on **Experience Builder** and **Lightning Out** outside it.[^s2][^s4][^s6] Developers integrate it with **Lightning Web Components** through `lightning-flow`.[^s5] Every method that hands context to a flow does so through input **flow variables**, which is why the utility bar's lack of record context matters.[^s3][^s6]

## Sources

[^s1]: Trailhead, "Screen Flow Distribution: Get Started with Flow Distribution". https://trailhead.salesforce.com/content/learn/modules/screen_flow_distribution/screen_flow_distribution_intro (accessed 2026-12-02)
[^s2]: Trailhead, "Screen Flow Distribution: Add a Flow as an Action on a Record". https://trailhead.salesforce.com/content/learn/modules/screen_flow_distribution/screen_flow_distribution_action (accessed 2026-12-02)
[^s3]: Trailhead, "Screen Flow Distribution: Display a Flow on Every Page in Your Salesforce Org". https://trailhead.salesforce.com/content/learn/modules/screen_flow_distribution/screen_flow_distribution_everypage (accessed 2026-12-02)
[^s4]: Trailhead, "Screen Flow Distribution: Display a Flow on a Page Outside Your Salesforce Org". https://trailhead.salesforce.com/en/content/learn/modules/screen_flow_distribution/screen_flow_distribution_external (accessed 2026-12-02)
[^s5]: Salesforce Developers, "Create and Start a Flow in a Custom Lightning Web Component". https://developer.salesforce.com/docs/platform/lwc/guide/use-flow-embed-create-start.html (accessed 2026-12-02)
[^s6]: Trailhead, "Run an Autolaunched Flow from a Custom Button". https://trailhead.salesforce.com/content/learn/modules/autolaunched-scheduled-flows/run-autolaunched-flow-from-custom-button (accessed 2026-12-02)
