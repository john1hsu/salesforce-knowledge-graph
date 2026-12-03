---
id: kt:agentforce-custom-lightning-types
type: Feature
title: Custom Lightning Types
aliases: [Agentforce custom Lightning types, custom Lightning type, LightningTypeBundle, Lightning type bundle]
domain: data-cloud-and-ai
summary: >-
  Metadata bundles (LightningTypeBundle) that give an Apex-based agent action input or output a JSON schema plus
  optional Lightning Web Component editors and renderers, so Agentforce shows a custom form or rich card per channel
  instead of the default action UI.
release: "Winter '27"
status: current
broader: [kt:agent-actions]
related: [kt:lightning-web-components, kt:apex-defined-types, kt:agent-script, kt:agentforce-mobile-sdk, kt:experience-builder]
relations:
  - {predicate: dependsOn, object: kt:invocable-apex-actions}
  - {predicate: dependsOn, object: kt:lightning-web-components}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: consumedBy, object: kt:agentforce-employee-agents}
  - {predicate: integratesWith, object: kt:messaging-for-in-app-and-web}
sources:
  - id: s1
    title: "Core Concepts of Custom Lightning Types (Agentforce Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/lightning-types-custom.html
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Customize the Agent Action UI with Lightning Types (Agentforce Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce/guide/lightning-types.html
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "LightningTypeBundle (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_lightningtypebundle.htm
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Apex-Based Custom Lightning Types (Lightning Types Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-apex.html
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "lightning__AgentforceOutput Target (LWC Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/targets-lightning-agentforce-output.html
    type: official-docs
    accessed: 2026-12-03
  - id: s6
    title: "Use Custom Lightning Types in Agent Script for Rich Agent UI"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2026/05/use-custom-lightning-types-in-agent-script-for-rich-agent-ui
    type: official-blog
    accessed: 2026-12-03
created: 2026-12-03
---

# Custom Lightning Types

A custom Lightning type describes the shape of data that an agent action takes in or hands back, and optionally which
Lightning Web Component should collect or display it. By default Agentforce renders action inputs and outputs with a
generic UI; a custom type replaces that with your own components, and this override applies only to agent actions whose
input or output is an Apex class.[^s2] Each type is built from up to three artifacts: a **schema** that defines structure
and validation, an **editor** that controls the input UI, and a **renderer** that controls the output UI.[^s1]

## How it works

Custom types are stored as the `LightningTypeBundle` metadata type, available from API version 64.0, in a
`lightningTypes/<typeName>/` folder.[^s3][^s1] Every bundle needs a `schema.json`; editors and renderers are optional and
live in per-channel subfolders as `editor.json` and `renderer.json`.[^s1] The channel folders map to surfaces:
`lightningDesktopGenAi` for employee agents in Lightning Experience, `enhancedWebChat` for service agents on Enhanced
Chat v2, `lightningMobileGenAi` for employee and service agents on mobile, and `experienceBuilder` for Experience
Builder sites, where `renderer.json` isn't supported.[^s1][^s3]

For agent actions the schema usually points at Apex rather than listing fields by hand. Its required `lightning:type`
keyword holds a fully qualified `@apexClassType/...` reference, and the type's structure is projected from the class's
`@AuraEnabled` members.[^s4] Supported member types include primitives such as String, Integer, Date and Boolean,
sObjects, lists, maps with string keys, and user-defined Apex classes.[^s4] In `editor.json` and `renderer.json` a `$`
key overrides the whole type while a property name overrides a single field; renderers also accept a `collection`
override for list output.[^s1]

The components themselves are ordinary LWCs exposed to agents through targets. A renderer uses the
`lightning__AgentforceOutput` target with a `sourceType` naming the Lightning type it displays, and an editor uses
`lightning__AgentforceInput`.[^s5][^s4] Values flow into the component as `@api` properties, and if the JavaScript
property type differs from the one in the target configuration, the configuration wins.[^s5]

In an Agent Script agent, the action declares an input as user-supplied and an output as displayable, each with a
`complex_data_type_name` naming the custom type; the subagent instructions must also tell the agent to collect the
input through the UI, or it falls back to plain text.[^s6]

## Limits and gotchas

- Apex classes behind a type must be top-level and `global`, carry `@JsonAccess` for serialization and deserialization, and mark every exposed field `@AuraEnabled`.[^s4]
- Adding `@AuraEnabled` fields is safe, but renaming or deleting the class, removing a field or changing a field's type breaks actions that use it.[^s4]
- Agent actions created before the Apex classes met these rules must be deleted and recreated to pick up the type.[^s4]
- Names must line up exactly: type name, Apex wrapper fields, LWC name and action parameters. A mismatch silently falls back to the default UI.[^s6]
- Org-level types use the `c` namespace prefix even in a namespaced org, while packaged types use the package namespace; bundles ship in first- and second-generation packages.[^s1]
- Deleting a bundle needs a destructive-changes manifest; deploy and retrieve with Metadata API or Salesforce CLI.[^s1][^s3]

The Lightning Types guide warns against nested Apex classes, yet the May 2026 blog sample references an inner class
with `$` syntax; following the guide's top-level rule is the safer choice for packaged or namespaced code.[^s4][^s6]

## When to use it (and when not)

Use a custom type when a structured action needs a guided form (for example a multi-field case submission) or when its
result reads better as a card, table or list than as text.[^s6] If a flow or prompt template backs the action, or the
default rendering is good enough, there is nothing to override, because custom UI applies only to Apex-based
inputs and outputs.[^s2] Plan per channel: a renderer built for Lightning Experience must also be registered for
Enhanced Chat or mobile if the agent is deployed there.[^s1]

## Connections

Custom Lightning types are a refinement of `kt:agent-actions`, and they depend on `kt:invocable-apex-actions` for their
data shape and on `kt:lightning-web-components` for their UI.[^s2][^s4][^s5] The Apex modelling mirrors
`kt:apex-defined-types`, and bundles are deployed through `kt:metadata-api`.[^s4][^s3] They are consumed by
`kt:agentforce-employee-agents` in Lightning Experience, by service agents on Enhanced Chat
(`kt:messaging-for-in-app-and-web`), and by the `kt:agentforce-mobile-sdk` channel; `kt:experience-builder` sites support
editors only.[^s1] `kt:agent-script` wires them to actions declaratively.[^s6]

## Sources

[^s1]: Salesforce Developers, "Core Concepts of Custom Lightning Types". https://developer.salesforce.com/docs/ai/agentforce/guide/lightning-types-custom.html (accessed 2026-12-03)
[^s2]: Salesforce Developers, "Customize the Agent Action UI with Lightning Types". https://developer.salesforce.com/docs/ai/agentforce/guide/lightning-types.html (accessed 2026-12-03)
[^s3]: Salesforce Developers, "LightningTypeBundle" (Metadata API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_lightningtypebundle.htm (accessed 2026-12-03)
[^s4]: Salesforce Developers, "Apex-Based Custom Lightning Types". https://developer.salesforce.com/docs/platform/lightning-types/guide/lightning-types-apex.html (accessed 2026-12-03)
[^s5]: Salesforce Developers, "lightning__AgentforceOutput Target". https://developer.salesforce.com/docs/platform/lwc/guide/targets-lightning-agentforce-output.html (accessed 2026-12-03)
[^s6]: Mohith Shrivastava and Parvinder Singh, "Use Custom Lightning Types in Agent Script for Rich Agent UI", Salesforce Developers Blog, 2026-05-19. https://developer.salesforce.com/blogs/2026/05/use-custom-lightning-types-in-agent-script-for-rich-agent-ui (accessed 2026-12-03)
