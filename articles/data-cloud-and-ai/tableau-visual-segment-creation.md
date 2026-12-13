---
id: kt:tableau-visual-segment-creation
type: Feature
title: Tableau Visual Segment Creation
aliases: [Visual Segment Creation to Data 360, Visual Segment Creation to Data Cloud, Publish Segment to Salesforce, Tableau segments to Data 360]
domain: data-cloud-and-ai
summary: >-
  A Tableau Cloud feature that lets an analyst select marks in a viz built on a live Data 360 connection and publish
  that subset as a Data 360 segment, which marketers then publish to activation targets.
release: "Winter '27"
status: current
broader: [kt:data-cloud-segmentation, kt:tableau]
related: [kt:data-cloud-activation, kt:data-model-objects, kt:external-client-apps, kt:tableau-next]
relations:
  - {predicate: dependsOn, object: kt:data-model-objects}
  - {predicate: dependsOn, object: kt:connected-apps}
  - {predicate: enables, object: kt:data-cloud-activation}
  - {predicate: integratesWith, object: kt:data-cloud}
sources:
  - id: s1
    title: "Visual Segment Creation to Data 360 (Tableau Cloud Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/segments.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Visual Segment Creation to Data 360 (Tableau Desktop and Web Authoring Help)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/pro/desktop/en-us/segments.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Connect Tableau Server to Salesforce Data Cloud"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/server/en-us/config_oauth_sfdc_cdp.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "CdpSegment Class (Apex Reference Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_ConnectAPI_CdpSegment_static_methods.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Data 360 Features Brief Overview (Data 360 Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/data/data-cloud-dev/guide/dc-features-overview.html
    type: official-docs
    accessed: 2026-12-13
created: 2026-12-13
---

# Tableau Visual Segment Creation

**Visual Segment Creation to Data 360** is a Tableau Cloud feature that turns a selection in a viz into a Data 360 segment. An analyst spots an interesting group of customers in a chart, selects those marks, and sends them to Data 360. A marketer then picks up the segment there and publishes it to an activation target such as Data 360 for Marketing.[^s1] It closes the gap between the analytics team, which finds the audience, and the marketing team, which acts on it, without anyone rebuilding the filter logic by hand in the segment canvas.[^s1][^s2]

## How it works

The feature applies to Tableau Cloud only; the Desktop and Web Authoring help page carries the same "Applies to: Tableau Cloud" scope.[^s1][^s2] The flow has five steps:[^s1]

1. In the viz, select the data, right-click, and choose **Publish Segment to Salesforce**.[^s1]
2. In the **Create Segment for Data 360** dialog, enter a required segment name. Filters in the viz appear as the segment's **Rules**, with a live population count.[^s1]
3. Optionally edit the description, which is pre-filled from the rules and capped at 255 characters, then click **Create**.[^s1]
4. Follow the confirmation's **View in Data 360** link.[^s1]
5. In Data 360, the marketing team publishes the segment to activation targets.[^s1]

In Data 360 the segment is named with the entered name plus a creation timestamp. Its name, description and publish schedule can be changed later through **Edit Properties**.[^s1] Under the hood, Data 360 exposes segment create, update, publish, deactivate and delete operations through the Connect API, which is also available in Apex as the `ConnectApi.CdpSegment` class.[^s4] Segments themselves group customers for targeted logic and communications, and can be built on calculated insights.[^s5]

## Prerequisites

- **Tableau**: a Creator license on Tableau Cloud, and the Salesforce Data 360 connector configured on the site.[^s1]
- **Data 360**: Developer, Enterprise, Performance or Unlimited edition, the Standard Data 360 permission set, and marketing permissions for whoever publishes.[^s1]
- **API access**: write access to the Create Segment API and read access to the Data 360 Metadata API, confirmed with the Salesforce admin.[^s1]
- **OAuth scopes**: the connected app needs `cdp_query_api`, `cdp_profile_api`, `cdp_ingest_api` and `cdp_segment_api`.[^s1]

The help page notes that the Segmentation and Activation add-on is no longer required as of September 2025.[^s1] Connector setup follows the general Tableau-to-Data 360 OAuth procedure. Since Spring '26, Salesforce restricts new connected app creation and recommends external client apps instead.[^s3] That general procedure lists the query, profile and ingest scopes but not the segment scope, so add `cdp_segment_api` yourself when you plan to publish segments.[^s1][^s3]

## Limits and gotchas

The data source must be a single live, direct connection to Data 360. Extracts, published data sources, multiple connections and multiple data sources are not supported.[^s1] The data model has strict rules: a Profile DMO must be the left-most table, with one primary key, and the source must be a single logical table. Each table may appear only once. Joins must be linear, use field-only equality expressions, and match existing Data 360 relationships. Unions and custom SQL are out.[^s1]

Many Tableau constructs cannot become segment rules. These include table calculations, calculated fields, bins, clusters, calculated insights, and generated fields such as Measure Names. Top, wildcard and condition filters are also excluded, as are most relative-date forms and date truncation.[^s1] The rule that bites hardest: you can't revise a segment's rules after you publish it. To change the logic, delete the segment in Data 360 and create a new one from Tableau.[^s1] Also, Tableau's population count counts every record in the viz, while a segment counts distinct individuals. Use `COUNTD` in the viz if you want the numbers to match.[^s1]

## When to use it

Use it when an analyst already explores Data 360 data in Tableau and the audience falls out of that analysis. Build directly in Data 360 when the source data needs extracts, unions, custom SQL or calculations, or when you expect to keep editing the rules, since a Tableau-created segment's rules are fixed once published.[^s1]

## Connections

- **Broader:** a Tableau-side entry point into [[kt:data-cloud-segmentation]] and a capability of [[kt:tableau]].[^s1]
- **dependsOn** [[kt:data-model-objects]]: the viz must sit on Data 360 DMOs with a Profile DMO as its root. It also **dependsOn** [[kt:connected-apps]] (or [[kt:external-client-apps]]) for the connector's OAuth scopes.[^s1][^s3]
- **enables** [[kt:data-cloud-activation]]: created segments are published to activation targets by marketers.[^s1]
- **integratesWith** [[kt:data-cloud]]; related to [[kt:tableau-next]], another Tableau surface on Data 360 data.[^s1]

## Sources
[^s1]: Tableau (Salesforce), "Visual Segment Creation to Data 360" (Tableau Cloud Help). https://help.tableau.com/current/online/en-us/segments.htm (accessed 2026-12-13)
[^s2]: Tableau (Salesforce), "Visual Segment Creation to Data 360" (Tableau Desktop and Web Authoring Help). https://help.tableau.com/current/pro/desktop/en-us/segments.htm (accessed 2026-12-13)
[^s3]: Tableau (Salesforce), "Connect Tableau Server to Salesforce Data Cloud". https://help.tableau.com/current/server/en-us/config_oauth_sfdc_cdp.htm (accessed 2026-12-13)
[^s4]: Salesforce, "CdpSegment Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_ConnectAPI_CdpSegment_static_methods.htm (accessed 2026-12-13)
[^s5]: Salesforce, "Data 360 Features Brief Overview", Data 360 Developer Guide. https://developer.salesforce.com/docs/data/data-cloud-dev/guide/dc-features-overview.html (accessed 2026-12-13)
