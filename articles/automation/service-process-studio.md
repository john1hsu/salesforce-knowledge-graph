---
id: kt:service-process-studio
type: Feature
title: Service Process Studio
aliases: [service process definition, service process definitions, SPS]
domain: automation
summary: >-
  An Industries framework, set up in Setup, for defining repeatable service requests (such as a checkbook order or a
  fee reversal) as service process definitions that bundle data attributes, an intake form, an optional preprocessor,
  integrations and a fulfillment flow, and that create an extended Case when a rep or customer starts them.
release: "Winter '27"
status: current
broader: [kt:process-automation, kt:salesforce-industries]
related: [kt:service-cloud, kt:omnistudio, kt:screen-flow, kt:experience-cloud, kt:public-sector-solutions]
relations:
  - {predicate: requiresLicense, object: kt:financial-services-cloud}
  - {predicate: dependsOn, object: kt:omnistudio}
  - {predicate: integratesWith, object: kt:flow-orchestrator}
  - {predicate: queriedWith, object: kt:connect-api}
  - {predicate: configuredVia, object: kt:action-launcher}
sources:
  - id: s1
    title: "Essential Guide to Service Process Studio for Banking (Service Process Studio Foundations)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/service-process-studio-foundations/meet-service-process-studio
    type: official-learning
    accessed: 2026-12-14
  - id: s2
    title: "Create a Service Process Definition with Data Attributes"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/service-process-studio-foundations/create-and-activate-a-service-process-definition
    type: official-learning
    accessed: 2026-12-14
  - id: s3
    title: "Launch and Deploy Your Service Process Effectively"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/service-process-studio-foundations/launch-the-service-process-definition-and-complete-the-request
    type: official-learning
    accessed: 2026-12-14
  - id: s4
    title: "Service Process Studio (Public Sector Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.psc_api.meta/psc_api/service_process_studio.htm
    type: official-docs
    accessed: 2026-12-14
  - id: s5
    title: "Service Process (Connect REST resources, Public Sector Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.psc_api.meta/psc_api/service_process_resource.htm
    type: official-docs
    accessed: 2026-12-14
created: 2026-12-14
---

# Service Process Studio

**Service Process Studio** is a framework in Salesforce's industry clouds for turning common customer service requests into guided, repeatable processes. Trailhead presents it as a way for service reps to deliver consistent service through smart intake forms and real-time integration with core banking functions and data.[^s1] It is taught as part of Financial Services Cloud, which Trailhead notes is now named Agentforce Financial Services, and it ships with prebuilt processes for retail banking, wealth management, insurance and commercial banking, such as an Order Checkbook process.[^s1] Its developer reference also appears in the Public Sector developer guide, which describes extending the Case object for requests such as a fee reversal or an address update.[^s4]

## How it works

Each request type is a **service process definition**, created in Setup under Service Process Studio, either from scratch or from a template. A new definition gets a process name and an API name that Salesforce generates from it.[^s2] A definition has these sections:[^s2]

- **Data attributes**: the information the customer supplies for the request.[^s2]
- **Request form**: an OmniScript or a screen flow that collects the attributes during intake.[^s2]
- **Preprocessor**: an optional Apex class that runs before the case is created, for example to reject a duplicate active request.[^s2]
- **Integration definition**: the external endpoints, such as a core banking system, that the process calls.[^s2]
- **Fulfillment flow**: an optional flow or flow orchestration that carries out the work after intake.[^s2]

Data attributes come in two kinds. **Base attributes** map to fields on Case and on its child and grandchild objects, and they honor encryption and field-level security. **Extended attributes** are stored as name-value pairs in a separate service catalog request attribute-value object and appear on the case through the Case Details component.[^s2]

When a process runs, it creates a case through the Connect API and then fulfills the request through integration definitions, a fulfillment flow or an orchestration.[^s1] For code-based use, the developer guide lists metadata types for the definition's parts, ConnectApi Apex classes, invocable actions for flows, and Connect REST resources.[^s4] The resources can create a service process, retrieve its layout data, and retrieve or update an existing service process.[^s5] The guide also describes Connect API use cases that work without OmniStudio.[^s4]

## Deploying a process to users

Activating a definition is only half the job. Admins expose it through **Action Launcher**: they create a deployment, pick the object (such as Account), choose the OmniScript, and add the Action Launcher component to that record page.[^s3] The component can instead show a service catalog, which works with product catalog management and a qualification rules procedure.[^s3] Adding the Case Details component to the Case page shows the request's attribute sections to whoever works the case.[^s3] When a rep runs the process, a case and a reference number are created and orchestration sends the request to the connected system. Customers can start the same processes themselves through the Financial Services Client Portal, an Experience Cloud template.[^s3]

## Limits and gotchas

- Service Process Studio is not available in a standard Trailhead Playground, so hands-on practice needs a properly licensed org.[^s2]
- Users need permissions for Service Process Studio and for every object the process touches, such as Case.[^s3]
- Extended attributes avoid custom fields, but they live in a separate name-value object, so they are harder to report on than base attributes on Case.[^s2]
- No numeric limits for definitions or attributes were confirmed in the sources opened for this release.[^s2][^s4]

## When to use it (and when not)

Use it when an industry org has many request types that share a pattern: collect structured data, create a case, call a back-office system and track fulfillment.[^s1] It packages intake, validation, integration and fulfillment in one place instead of separate case record types, screen flows and Apex. For a one-off internal process with no customer-facing request, a plain record-triggered flow or a screen flow is simpler.[^s2]

## Connections

Its **broader** nodes are `kt:process-automation` and `kt:salesforce-industries`, the industry-cloud family that offers it.[^s1][^s4] It **requires** a `kt:financial-services-cloud` license in the Trailhead material, and its developer reference also appears in the guide for `kt:public-sector-solutions`.[^s1][^s4] It **depends on** `kt:omnistudio` for OmniScript intake forms, while `kt:screen-flow` is the alternative intake form.[^s2] It **integrates with** `kt:flow-orchestrator` for fulfillment, is **queried with** the `kt:connect-api`, and is **configured via** `kt:action-launcher`.[^s1][^s3][^s5] It builds on `kt:service-cloud` cases and reaches customers through `kt:experience-cloud`.[^s3]

## Sources
[^s1]: Trailhead, "Essential Guide to Service Process Studio for Banking". https://trailhead.salesforce.com/content/learn/modules/service-process-studio-foundations/meet-service-process-studio (accessed 2026-12-14)
[^s2]: Trailhead, "Create a Service Process Definition with Data Attributes". https://trailhead.salesforce.com/content/learn/modules/service-process-studio-foundations/create-and-activate-a-service-process-definition (accessed 2026-12-14)
[^s3]: Trailhead, "Launch and Deploy Your Service Process Effectively". https://trailhead.salesforce.com/content/learn/modules/service-process-studio-foundations/launch-the-service-process-definition-and-complete-the-request (accessed 2026-12-14)
[^s4]: Salesforce Developers, "Service Process Studio", Public Sector Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.psc_api.meta/psc_api/service_process_studio.htm (accessed 2026-12-14)
[^s5]: Salesforce Developers, "Service Process" resources, Public Sector Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.264.0.psc_api.meta/psc_api/service_process_resource.htm (accessed 2026-12-14)
