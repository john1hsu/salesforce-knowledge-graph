---
id: kt:actionable-relationship-center
type: Feature
title: Actionable Relationship Center
aliases: [Salesforce ARC, ARC Relationship Graph, ARC Relationship Graph Builder, ARC graph]
domain: clouds-and-products
summary: >-
  A Salesforce Industries feature that draws the records connected to an account or other root record as an interactive
  graph of cards, which users can view, create, edit and delete from a Lightning record page.
release: "Winter '27"
status: current
broader: [kt:salesforce-industries]
related: [kt:account-hierarchy, kt:person-accounts, kt:health-cloud, kt:public-sector-solutions]
relations:
  - {predicate: partOf, object: kt:financial-services-cloud}
  - {predicate: integratesWith, object: kt:automotive-cloud}
  - {predicate: integratesWith, object: kt:flexcards}
  - {predicate: integratesWith, object: kt:experience-cloud}
  - {predicate: dependsOn, object: kt:junction-object}
  - {predicate: dependsOn, object: kt:field-level-security}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
  - {predicate: coveredBy, object: kt:agentforce-financial-services-accredited-professional}
sources:
  - id: s1
    title: "Actionable Relationship Center Considerations and Limitations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=ind.fsc_admin_arc_considerations.htm&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Create a Relationship Graph in Actionable Relationship Center"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=ind.fsc_admin_arc_create_relationship_graph.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "ARC Editions and Permissions"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=ind.arc_editions_security_permissions.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Get Started with Custom ARC Graphs (Custom Actionable Relationship Center Graphs)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/custom-actionable-relationship-center-graphs/get-started-with-custom-arc-graphs
    type: official-learning
    accessed: 2026-12-16
  - id: s5
    title: "Explore and Use the ARC Relationship Graph (Custom Actionable Relationship Center Graphs)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/custom-actionable-relationship-center-graphs/explore-and-use-the-arc-relationship-graph
    type: official-learning
    accessed: 2026-12-16
  - id: s6
    title: "Financial Services Cloud: ARC Relationship Graph not visible on Person Account pages"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005388916&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-16
  - id: s7
    title: "Salesforce Accredited Agentforce Financial Services Professional Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298804&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-16
created: 2026-12-16
---

# Actionable Relationship Center

The **Actionable Relationship Center (ARC)** shows how records relate to each other as cards in an interactive graph, so a user sees one consolidated picture instead of moving between records and tabs.[^s4] A banker, for example, can open a business account and see its contacts, opportunities and related companies, and act on them in place.[^s4][^s5]

There are two versions. The older one is view-only and exists only in Financial Services Cloud. The newer one, offered from Summer '22, is customizable and available across industry clouds.[^s4][^s1] This article covers the newer version unless it says otherwise.

## How it works

An admin designs a graph in the **ARC Relationship Graph Builder**, reached from Setup by searching for Actionable Relationship Center.[^s2] A new graph starts from a template: a default one already in the org, a custom one you made, or one installed from a third party.[^s2]

- **Root node**: the object at the top of the graph. It can be any object, but it must match the object of the record page where the graph appears.[^s4]
- **Child nodes**: groups of records tied to the parent by a one-to-many lookup, a many-to-one lookup, or a many-to-many junction object.[^s2] Trailhead's example reaches contacts through Account Contact Relationship and related companies through Account Account Relationship.[^s4]
- **Node configuration**: Default, Linked or Custom. A custom configuration can also end the branch as a terminal node.[^s2]
- **Filters**: conditions on the node's object, its junction object or its peer object.[^s2]
- **Display and Actions tabs**: the fields shown on each card, and what users can do from it.[^s4]

The admin then adds the **ARC Relationship Graph** component to a record page in Lightning App Builder and picks the graph; until one is picked, the component shows as invalid.[^s5] Two companion components, the **ARC Details Panel** and **ARC Highlights Panel**, show the selected card's details, name and actions.[^s5] One object can have several graphs, assigned to record pages by user profile.[^s4]

## Access and availability

Users need the **Access Actionable Relationship Center** permission, normally granted by a permission set.[^s3] In many industry clouds that set is *ARC Access*; Financial Services Cloud includes it in its Comprehensive and Extension sets, and Health Cloud in Foundation and Starter.[^s3] The help page lists twelve products that offer ARC, with editions that differ by product. They include Financial Services, Health, Insurance, Automotive, Manufacturing, Education and Nonprofit Cloud and Public Sector Solutions.[^s3]

The permission does not widen data access. Cards and fields stay hidden from users who lack at least read visibility to the objects and fields behind them.[^s1]

## Limits and gotchas

- A parent node can have at most 10 child nodes.[^s1]
- A card can show up to 4 fields.[^s2]
- With duplicate records turned on, there is a limit of 5 junction records per record.[^s1] Duplicates can be shown only on many-to-many nodes.[^s2]
- Each object gets one object action. For record and junction actions the documentation disagrees: the considerations page says there is no limit, while the build steps say to select up to four of each.[^s1][^s2] Test this in your org before designing around more than four.
- External objects are not supported.[^s1]
- ARC works only on desktop, and right-to-left languages are not supported.[^s1]
- The graph refreshes after standard record actions but not after custom ones, so users must reload the page.[^s1]
- The Highlights Panel ignores dynamic actions set in Lightning App Builder; set its actions in the page layout.[^s1]
- You can't delete a graph while a record page references it.[^s1]
- Packages leave out any OmniScripts and FlexCards a graph uses, and installation then fails unless those are imported first.[^s1]
- If a graph is missing from person account pages, add the component to the person account page itself. Placing it on the household page has no effect there. Also check object and field access and the active Association Type values on Account-Account Relationship.[^s6]

## When to use it (and when not)

ARC suits industry-cloud users who work across a web of people, businesses and accounts and need to act on related records without leaving the page.[^s4][^s5] It is a poor fit for mobile-first teams or for relationships held in external objects, because neither is supported.[^s1] Cards built with FlexCards are possible, but they need an Omnistudio license.[^s2] Partner or customer portals can use it too: the graph and both panels can be added to Experience Cloud templates.[^s1]

## Connections

ARC's **broader** node is **Salesforce Industries**, because it is shared by many industry clouds, including **Health Cloud**, **Automotive Cloud** and **Public Sector Solutions**.[^s3] It is **part of** **Financial Services Cloud**, where the original view-only version lives.[^s4] It **depends on** **junction objects** for many-to-many nodes and on **field-level security** for what each user sees.[^s2][^s1] It is **configured via** **Lightning App Builder**, and **integrates with** **FlexCards** for custom cards and **Experience Cloud** for external sites.[^s2][^s1] It is related to **Account Hierarchy**, another way to view linked accounts, and to **Person Accounts**, whose pages need their own component setup.[^s6] The **Agentforce Financial Services Accredited Professional** exam guide expects candidates to configure ARC alongside householding and rollups.[^s7]

## Sources
[^s1]: Salesforce Help, "Actionable Relationship Center Considerations and Limitations". https://help.salesforce.com/s/articleView?language=en_US&id=ind.fsc_admin_arc_considerations.htm&type=5 (accessed 2026-12-16)
[^s2]: Salesforce Help, "Create a Relationship Graph in Actionable Relationship Center". https://help.salesforce.com/s/articleView?id=ind.fsc_admin_arc_create_relationship_graph.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s3]: Salesforce Help, "ARC Editions and Permissions". https://help.salesforce.com/s/articleView?id=ind.arc_editions_security_permissions.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s4]: Trailhead, "Get Started with Custom ARC Graphs". https://trailhead.salesforce.com/content/learn/modules/custom-actionable-relationship-center-graphs/get-started-with-custom-arc-graphs (accessed 2026-12-16)
[^s5]: Trailhead, "Explore and Use the ARC Relationship Graph". https://trailhead.salesforce.com/content/learn/modules/custom-actionable-relationship-center-graphs/explore-and-use-the-arc-relationship-graph (accessed 2026-12-16)
[^s6]: Salesforce Help, "Financial Services Cloud: ARC Relationship Graph not visible on Person Account pages" (13 July 2026). https://help.salesforce.com/s/articleView?id=005388916&language=en_US&type=1 (accessed 2026-12-16)
[^s7]: Salesforce Help, "Salesforce Accredited Agentforce Financial Services Professional Exam Guide". https://help.salesforce.com/s/articleView?id=005298804&language=en_US&type=1 (accessed 2026-12-16)
