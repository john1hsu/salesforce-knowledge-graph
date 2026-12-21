---
id: kt:tableau-prep
type: Tool
title: Tableau Prep
aliases: [Tableau Prep Builder, Prep Builder, Tableau Prep web authoring, Prep flows]
domain: data-cloud-and-ai
summary: >-
  Tableau's visual data-preparation tool: Prep Builder (desktop or browser) records cleaning, shaping and combining
  steps as a reusable flow, and Prep Conductor, part of the Data Management add-on, runs published flows on a schedule.
release: "Winter '27"
status: current
broader: [kt:tableau]
related: [kt:tableau-agent, kt:data-quality, kt:tableau-pulse, kt:tableau-next]
relations:
  - {predicate: partOf, object: kt:tableau}
  - {predicate: integratesWith, object: kt:crm-analytics}
  - {predicate: integratesWith, object: kt:einstein-discovery}
  - {predicate: hasPart, object: kt:tableau-prep-conductor}
sources:
  - id: s1
    title: "About Tableau Prep"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/prep/en-us/prep_about.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "Build and Organise your Flow"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/prep/en-gb/prep_build_flow.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Clean and Shape Data"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/prep/en-gb/prep_clean.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "Tableau Prep Conductor (Tableau Cloud)"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/online/en-us/prep_conductor_online_intro.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "Keep Flow Data Fresh"
    publisher: Tableau (Salesforce)
    url: https://help.tableau.com/current/prep/en-us/prep_conductor_overview.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s6
    title: "Discover Tableau Prep (Tableau Prep: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/tableau-prep-quick-look/discover-tableau-prep
    type: official-learning
    accessed: 2026-12-21
created: 2026-12-21
---

# Tableau Prep

Tableau Prep is the data-preparation part of the Tableau portfolio. It lets analysts and business users clean, shape and combine data visually before they analyse it in Tableau.[^s6] It has two parts: **Prep Builder**, where people build flows, and **Prep Conductor**, which schedules, monitors and manages those flows across the organisation.[^s6] Prep Builder is the desktop application; since version 2020.4, Creators can also create and edit flows in the browser on Tableau Server and Tableau Cloud.[^s1]

## How it works

Work in Prep is organised as a **flow**. Each operation becomes a step in a flow chart, every change is tracked so it can be edited later, and running the flow applies the operations to the whole data set.[^s1] The workspace has a Connections pane, a Flow pane, a Profile pane and a data grid.[^s1] To keep the interface fast, Prep stores frequently used data in a `.hyper` file, which can be a sample when the source is large.[^s1]

You start a flow by dragging tables from the Connections pane, then add steps from the flow menu: Clean, New Rows, Aggregate, Pivot, Join, Union, Script, Prediction and Output, plus Paste and Insert Flow for reuse.[^s2] Script steps run Python or R logic, and Prediction steps bulk-score rows with Einstein Discovery-powered models.[^s2] Connected steps can be grouped to tidy a large flow, but a step can belong to only one group and groups can't be nested.[^s2]

Clean steps offer filters, value grouping, date conversion, splits, renames, calculated fields, data-type changes and one-click text fixes such as trimming spaces or changing case.[^s3] Group Values can merge near-duplicate values with fuzzy matching by pronunciation, common characters or spelling, using a sample to preview the result.[^s3] Creators can also publish data roles that check field values against a standard list.[^s3]

A flow ends in an Output step that writes a `.hyper`, `.csv` or `.xlsx` file, a published data source, a database table or CRM Analytics.[^s1]

## Keeping data fresh

Flows can be run by hand in Prep Builder or on the web, run through the REST API, or run on a schedule by Prep Conductor.[^s5] Since version 2021.3, a linked-task schedule can run up to 20 flows one after another.[^s5] On Tableau Cloud, Prep Conductor is part of the **Data Management** add-on and must be enabled before flows can be scheduled. Data Management also adds run history, failure alerts, admin views and email notifications to flow owners.[^s4] It is not needed to publish flows, edit them on the web or run them manually.[^s4][^s5]

## Limits and gotchas

- Flows built in Prep Builder must be published, have output steps and be error-free before they can be scheduled.[^s4]
- Script steps aren't currently supported in Tableau Cloud, and web flows can't save Output steps to a file.[^s2]
- Direct connections to files and file-share outputs work only from Prep Builder and must be reachable by the server.[^s5]
- Edits made in Tableau Desktop, such as renamed fields or changed types, aren't written back to the Prep flow.[^s1]

## When to use it (and when not)

Use Prep when the same messy sources need the same cleanup every time and the result feeds Tableau dashboards: the flow documents each step and can run on a schedule.[^s1][^s5] Prep uses the same connectors, calculation language and governance as other Tableau products, so it fits teams already on Tableau.[^s6] Because Tableau Desktop edits don't flow back into Prep, keep shared cleanup logic in the flow rather than in individual workbooks.[^s1]

## Connections

Tableau Prep is **part of Tableau** and shares its connectors and governance.[^s6] Its fuzzy grouping, quick-clean options and data roles support **data quality** work.[^s3] The **Tableau Agent** node covers the AI assistant that Tableau builds into Prep and its other tools. Prep **integrates with CRM Analytics** as an output target and with **Einstein Discovery** through the Prediction step.[^s1][^s2] **Tableau Prep Conductor** is the scheduling component, licensed through Data Management.[^s4] Cleaned outputs often become the published data sources behind **Tableau Pulse** metrics and other Tableau analytics.[^s1]

## Sources

[^s1]: Tableau (Salesforce), "About Tableau Prep". https://help.tableau.com/current/prep/en-us/prep_about.htm (accessed 2026-12-21)
[^s2]: Tableau (Salesforce), "Build and Organise your Flow". https://help.tableau.com/current/prep/en-gb/prep_build_flow.htm (accessed 2026-12-21)
[^s3]: Tableau (Salesforce), "Clean and Shape Data". https://help.tableau.com/current/prep/en-gb/prep_clean.htm (accessed 2026-12-21)
[^s4]: Tableau (Salesforce), "Tableau Prep Conductor" (Tableau Cloud help). https://help.tableau.com/current/online/en-us/prep_conductor_online_intro.htm (accessed 2026-12-21)
[^s5]: Tableau (Salesforce), "Keep Flow Data Fresh". https://help.tableau.com/current/prep/en-us/prep_conductor_overview.htm (accessed 2026-12-21)
[^s6]: Trailhead, "Discover Tableau Prep" (Tableau Prep: Quick Look). https://trailhead.salesforce.com/content/learn/modules/tableau-prep-quick-look/discover-tableau-prep (accessed 2026-12-21)
