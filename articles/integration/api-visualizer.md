---
id: kt:api-visualizer
type: Tool
title: API Visualizer
aliases: [Anypoint Visualizer, MuleSoft API Visualizer, Anypoint API Visualizer]
domain: integration
summary: >-
  The MuleSoft Anypoint Platform tool (formerly Anypoint Visualizer) that automatically draws a live graph of
  deployed Mule applications, APIs, proxies and the third-party systems they call, with Architecture,
  Troubleshooting and Policies views built from the last seven days of traffic.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:application-network, kt:api-led-connectivity, kt:anypoint-runtime-manager, kt:anypoint-monitoring, kt:runtime-fabric, kt:cloudhub-2]
relations:
  - {predicate: partOf, object: kt:mulesoft-anypoint-platform}
  - {predicate: dependsOn, object: kt:mule-runtime-engine}
  - {predicate: integratesWith, object: kt:anypoint-monitoring}
sources:
  - id: s1
    title: "API Visualizer Overview"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/visualizer/
    type: official-docs
    accessed: 2026-11-29
  - id: s2
    title: "Set up API Visualizer"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/visualizer/setup
    type: official-docs
    accessed: 2026-11-29
  - id: s3
    title: "Use-Case Specific Visualizations"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/visualizer/visualizer-app-network
    type: official-docs
    accessed: 2026-11-29
  - id: s4
    title: "API Visualizer Architecture Visualization"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/visualizer/architecture-visualization
    type: official-docs
    accessed: 2026-11-29
  - id: s5
    title: "Troubleshooting App Visualization"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/visualizer/troubleshooting-visualization
    type: official-docs
    accessed: 2026-11-29
  - id: s6
    title: "API Visualizer Release Notes - 2022 and Later"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/release-notes/visualizer/anypoint-visualizer-release-notes-2022
    type: official-docs
    accessed: 2026-11-29
created: 2026-11-29
---

# API Visualizer

API Visualizer, formerly called Anypoint Visualizer, is the part of the MuleSoft Anypoint Platform that renders a real-time graph of an organization's APIs, Mule applications and the third-party systems they call.[^s1] It needs no up-front modelling: the graph is discovered from runtime traffic and refreshes itself, and a connection appears only if traffic crossed it in the last seven days.[^s1] Users open it from Runtimes > API Visualizer or from Management Center.[^s1] In practice it is how teams see the **application network** they have built with API-led connectivity, rather than relying on hand-drawn diagrams that drift out of date.[^s1]

## How it works

Data comes from a plugin embedded in Mule applications, APIs and proxies running on CloudHub, on standalone (customer-hosted) Mule runtimes, or on Runtime Fabric; it records inbound and outbound connections.[^s1] Outbound calls are tracked for the Salesforce, HTTP/HTTPS and Database connectors and for Mule 4 Extension connectors, and each deployment type has its own setup procedure.[^s2] The base unit of the graph is a Mule application deployed and running on a supported Mule instance; an app running on several workers shows up as a separate node per worker.[^s3][^s1]

The canvas is laid out top to bottom: consumers that only make outbound calls sit at the top and backends that only receive calls sit at the bottom.[^s3] When the target app, API or proxy enforces a ClientId policy, callers are grouped by client ID; otherwise they are collapsed into an "External Traffic" group node, with a count of the clients it represents.[^s3] Users can zoom, pan and search nodes by service name, and views are filtered by environment, business group and tag.[^s3]

## The three visualizations

- **Architecture** shows topology only, with no metrics. Editors can rename nodes, tag them and assign them to layers, then export the view as a PNG.[^s4]
- **Troubleshooting** overlays average response time, throughput, failure rate, CPU and memory on nodes and edges for a chosen time range, with links to logs and dashboards in Anypoint Monitoring.[^s5]
- **Policies** shows which API Manager policies are applied across the network, which supports compliance reviews before and after go-live.[^s1][^s2]

Selecting a node in the Architecture view highlights its dependency stack, and nodes can be hidden individually or in bulk to focus a diagram for a design discussion.[^s4] Failure rate in the Troubleshooting view is total failures divided by total requests in the selected window, and inbound and outbound figures are weighted averages.[^s5]

## Permissions, limits and gotchas

Viewing the graph requires Runtime Manager's Read Applications permission; the Policies view also needs View Policies or Manage Policies in API Manager; and customizing views needs the Visualizer Editor permission, which can only be granted in the root organization (a custom role can carry it).[^s2]

Points to plan for, as documented for Winter '27:

- Redeploying an application wipes the metadata API Visualizer had collected for it and resets its inbound connection count to zero.[^s2]
- The collection agent can affect runtime performance, so MuleSoft documents ways to manage data collection.[^s2]
- Only connections with traffic in the past seven days are drawn, so batch or seasonal integrations may be missing from the graph.[^s5]
- The "View logs" and "View dashboard" links into Anypoint Monitoring aren't available for apps deployed to CloudHub 2.0.[^s5]
- On Hyperforce control planes, Troubleshooting is available only in the US and EU; Architecture and Policies cover more regions but are only planned for Government.[^s1]

The release notes record availability on Hyperforce (Canada and Japan) from December 2024 and in India Cloud from June 2026.[^s6]

## When to use it (and when not)

API Visualizer suits architecture reviews, checking that layering follows API-led connectivity, confirming policy coverage, pre-production readiness checks and first-line production troubleshooting.[^s1] It doesn't replace Anypoint Monitoring for detailed dashboards, alerts and log search; the Troubleshooting view hands off to Monitoring for that depth.[^s5] Because it only sees Mule traffic, integrations that bypass MuleSoft (for example direct Salesforce-to-system callouts) won't appear.[^s1]

## Connections

API Visualizer is **part of** the **MuleSoft Anypoint Platform** and is the main way to observe an **application network** built through **API-led connectivity**, whose layers its Architecture view can mirror.[^s1][^s4] It **depends on** applications running on the **Mule runtime engine**, deployed through **Anypoint Runtime Manager** to CloudHub, **CloudHub 2.0**, **Runtime Fabric** or standalone servers.[^s1][^s2] It **integrates with** **Anypoint Monitoring**, which supplies the logs and dashboards behind the Troubleshooting view.[^s5]

## Sources

[^s1]: MuleSoft, "API Visualizer Overview". https://docs.mulesoft.com/visualizer/ (accessed 2026-11-29)
[^s2]: MuleSoft, "Set up API Visualizer". https://docs.mulesoft.com/visualizer/setup (accessed 2026-11-29)
[^s3]: MuleSoft, "Use-Case Specific Visualizations". https://docs.mulesoft.com/visualizer/visualizer-app-network (accessed 2026-11-29)
[^s4]: MuleSoft, "API Visualizer Architecture Visualization". https://docs.mulesoft.com/visualizer/architecture-visualization (accessed 2026-11-29)
[^s5]: MuleSoft, "Troubleshooting App Visualization". https://docs.mulesoft.com/visualizer/troubleshooting-visualization (accessed 2026-11-29)
[^s6]: MuleSoft, "API Visualizer Release Notes - 2022 and Later". https://docs.mulesoft.com/release-notes/visualizer/anypoint-visualizer-release-notes-2022 (accessed 2026-11-29)
