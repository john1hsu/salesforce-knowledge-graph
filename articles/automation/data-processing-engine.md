---
id: kt:data-processing-engine
type: Feature
title: Data Processing Engine
aliases: [DPE, Salesforce Data Processing Engine, DPE definition, Data Processing Engine definition builder]
domain: automation
summary: >-
  A Salesforce core service for declarative, high-volume batch data transformation: a definition of nodes reads
  from Salesforce objects, Data 360 objects or CRM Analytics datasets, joins, filters, aggregates and computes, then
  writes results back, running on CRM Analytics or Data 360 and powering industry-cloud processes.
release: "Winter '27"
status: current
broader: [kt:process-automation, kt:salesforce-industries]
related: [kt:business-rules-engine, kt:batch-apex, kt:schedule-triggered-flow, kt:financial-services-cloud, kt:batch-management]
relations:
  - {predicate: dependsOn, object: kt:crm-analytics}
  - {predicate: integratesWith, object: kt:data-cloud}
  - {predicate: consumedBy, object: kt:loyalty-management}
  - {predicate: alternativeTo, object: kt:batch-apex}
sources:
  - id: s1
    title: "Get to Know Data Processing Engine (Data Processing Engine Basics module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/pt-BR/content/learn/modules/data-processing-engine-basics/get-to-know-data-processing-engine
    type: official-learning
    accessed: 2026-12-10
  - id: s2
    title: "Perform Data Transformation with Nodes (Data Processing Engine Basics module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-processing-engine-basics/perform-data-transformation-with-nodes
    type: official-learning
    accessed: 2026-12-10
  - id: s3
    title: "Get Started with Data Processing Engine (Build Definitions and Nodes with Data Processing Engine project)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/build-definitions-and-nodes-with-data-processing-engine/get-started-with-data-processing-engine
    type: official-learning
    accessed: 2026-12-10
  - id: s4
    title: "Transform and Write Back Data (Build Definitions and Nodes with Data Processing Engine project)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/build-definitions-and-nodes-with-data-processing-engine/transform-and-write-back-data
    type: official-learning
    accessed: 2026-12-10
  - id: s5
    title: "Data Processing Engine, Batch Management, and Monitor Workflow Services (Loyalty Management Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/batch.htm
    type: official-docs
    accessed: 2026-12-10
  - id: s6
    title: "Determine Your Customization Strategy (Data Processing Engine Essentials in Advanced Account Forecasting)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-processing-engine-essentials-in-advanced-account-forecasting/determine-your-customization-strategy
    type: official-learning
    accessed: 2026-12-10
created: 2026-12-10
---

# Data Processing Engine

Data Processing Engine (DPE) is a Salesforce core service that orchestrates transformations of large volumes of customer data.[^s1][^s3] An admin builds a **definition** in a visual definition builder: a chain of nodes that reads source data, reshapes it, and writes the results back to the org as new or updated records.[^s2][^s5] Salesforce pairs it with Batch Management as the two tools that automate high-volume business processes, and both are monitored in the same place.[^s5] DPE is mostly met inside industry clouds, where Salesforce ships ready-made definitions that customers clone and adjust.[^s1][^s6]

## How it works

A definition reads from Salesforce core objects, Data 360 objects or CRM Analytics datasets, and it can write back to any of those three targets.[^s1] The work itself does not run on the core transaction engine: Trailhead names CRM Analytics and Data 360 as DPE's two run-time platforms.[^s1][^s3] A run has three phases. First comes a data sync, for which a batch job record is created automatically. Then the transformation runs, and finally the results are written back.[^s1]

The first node is always a Data Source node.[^s2] The other node types are:[^s2]

- **Join** (inner, left outer, right outer or outer) and **Append**, which merges nodes with a matching structure.[^s2]
- **Filter**, on a fixed value or an input variable, and **Slice**, which drops fields from the working dataset but not from the source.[^s2]
- **Group and Aggregate** (sum, average, count) and **Formula**, which stores its result in a new field.[^s2]
- **Hierarchy**, which outputs a record's hierarchy path rather than the values at each level, and **Forecast**, which projects future values from history.[^s2]
- **Writeback Object** (insert, update or upsert to a target object) and **Composite Writeback**, which saves several Writeback Object nodes in one transaction, such as an account with its contacts.[^s2]

Input variables make a definition reusable. They can be used in Data Source, Filter and Formula nodes, typed as text, number, expression, file identifier, date, date and time, or a JSON filter, and their values can be set or changed at run time.[^s2][^s1] Trailhead's Advanced Account Forecasting example uses a number variable to keep only orders above a chosen amount.[^s6]

## Building and running a definition

Admins open the builder from Setup by searching for Data Processing Engine, then add nodes, save and activate the definition.[^s4][^s3] Trailhead's hands-on project joins Order and Order Product data, groups by product to count orders and sum quantity and revenue, joins the totals back to Product, and inserts the rows into a custom aggregate object.[^s4] An active definition can run from the builder, from a flow, or from Apex. Scheduling a flow that calls it gives recurring runs.[^s3][^s1] Developers can also define, start and review runs through objects, APIs, platform events and invocable actions. Each run's progress and results appear in **Monitor Workflow Services**, task by task.[^s5][^s1]

## Limits and gotchas

- Access runs through an integration user. The Analytics Cloud Integration User profile needs Read on every object and field a Data Source node uses, and the writeback user needs Create on the target objects and fields.[^s6]
- Written-back data counts against org data storage, so Salesforce advises not writing back measures nobody needs.[^s6]
- Practicing needs a special DPE-enabled Developer Edition org; a standard Trailhead Playground won't do.[^s3]
- Availability depends on the industry product that includes DPE. The developer guide lists it for Lightning Experience and links the editions separately.[^s5]

## When to use it (and when not)

DPE fits set-based work over many records, such as rollups, aggregates, scores and forecasts that are recalculated on a schedule. Financial Services Cloud adopted it because Rollup by Lookup could only handle 2,000 records per batch, and DPE now supports multi-level rollups and segmentation there.[^s1] Loyalty Management uses it for points, tier processing, expiring points and balance reconciliation. Rebate Management uses it for rebate aggregation, and Manufacturing Cloud for forecasting and inventory calculation.[^s1] Advanced Account Forecasting derives batch-calculated forecast measures from a DPE definition.[^s6] For record-by-record logic with complex branching, callouts or row-level error handling, batch Apex or a schedule-triggered flow is usually the better tool. Batch Management is the sibling feature for pushing very large record sets through scheduled flows.[^s5]

## Connections

DPE sits under **process automation** and the **Salesforce Industries** portfolio, whose clouds ship most of its templates.[^s1] It **depends on CRM Analytics** as a run-time engine and **integrates with Data 360**, which can be both a source and a target.[^s1] **Loyalty Management** and **Financial Services Cloud** consume DPE definitions for points and rollups.[^s1] It is a declarative **alternative to batch Apex** for set-based transformations. It is started from **flows**, often a scheduled one, and is related to **Business Rules Engine**, Industries' rule-based decisioning service. **Batch Management** shares its monitoring console.[^s3][^s5]

## Sources

[^s1]: Trailhead, "Get to Know Data Processing Engine". https://trailhead.salesforce.com/pt-BR/content/learn/modules/data-processing-engine-basics/get-to-know-data-processing-engine (accessed 2026-12-10)
[^s2]: Trailhead, "Perform Data Transformation with Nodes". https://trailhead.salesforce.com/content/learn/modules/data-processing-engine-basics/perform-data-transformation-with-nodes (accessed 2026-12-10)
[^s3]: Trailhead, "Get Started with Data Processing Engine". https://trailhead.salesforce.com/content/learn/projects/build-definitions-and-nodes-with-data-processing-engine/get-started-with-data-processing-engine (accessed 2026-12-10)
[^s4]: Trailhead, "Transform and Write Back Data". https://trailhead.salesforce.com/content/learn/projects/build-definitions-and-nodes-with-data-processing-engine/transform-and-write-back-data (accessed 2026-12-10)
[^s5]: Salesforce Developers, "Data Processing Engine, Batch Management, and Monitor Workflow Services". https://developer.salesforce.com/docs/atlas.en-us.loyalty.meta/loyalty/batch.htm (accessed 2026-12-10)
[^s6]: Trailhead, "Determine Your Customization Strategy". https://trailhead.salesforce.com/content/learn/modules/data-processing-engine-essentials-in-advanced-account-forecasting/determine-your-customization-strategy (accessed 2026-12-10)
