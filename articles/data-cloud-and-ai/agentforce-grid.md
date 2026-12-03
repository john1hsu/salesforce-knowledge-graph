---
id: kt:agentforce-grid
type: Tool
title: Agentforce Grid
aliases: [Agentforce Grids, Salesforce Agentforce Grid, AI-native spreadsheet in Salesforce, Manage Agentforce Grids]
domain: data-cloud-and-ai
summary: >-
  A spreadsheet-style workspace inside Salesforce where each row is a CRM or Data 360 record and each column
  is a step (a query, a prompt template, an LLM instruction, an agent or an action), so AI workflows can be
  designed on one row and then run in bulk across many records.
release: "Winter '27"
status: current
broader: [kt:agentforce, kt:generative-ai]
related: [kt:prompt-builder, kt:agentforce-testing-center, kt:data-cloud, kt:soql, kt:digital-wallet]
relations:
  - {predicate: dependsOn, object: kt:einstein-trust-layer}
  - {predicate: dependsOn, object: kt:field-level-security}
  - {predicate: integratesWith, object: kt:prompt-builder}
  - {predicate: integratesWith, object: kt:data-cloud}
  - {predicate: queriedWith, object: kt:soql}
sources:
  - id: s1
    title: "Discover Agentforce Grid (Agentforce Grid module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/agentforce-grid/discover-agentforce-grid
    type: official-learning
    accessed: 2026-12-03
  - id: s2
    title: "Explore Data with Agentforce Grid (Agentforce Grid module, Japanese edition)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/ja/content/learn/modules/agentforce-grid/explore-data-with-agentforce-grid
    type: official-learning
    accessed: 2026-12-03
  - id: s3
    title: "How Salesforce Admins Can Streamline AI Workflows With Agentforce Grid"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2025/salesforce-admins-streamline-ai-workflows-with-agentforce-grid
    type: official-blog
    accessed: 2026-12-03
  - id: s4
    title: "Agentforce Grid: Automating the work between data and action"
    publisher: Salesforce
    url: https://www.salesforce.com/agentforce/grid/
    type: news
    accessed: 2026-12-03
  - id: s5
    title: "Trying to Scale Beyond 'One-Off' AI Tasks? You're Probably Using the Wrong Interface"
    publisher: Salesforce Blog
    url: https://www.salesforce.com/blog/agentforce-grid/
    type: news
    accessed: 2026-12-03
created: 2026-12-03
---

# Agentforce Grid

Agentforce Grid is a spreadsheet-like workspace built into Salesforce that combines org data, prompt templates, LLM calls, agents, formulas, evaluations and invocable actions in one view.[^s1] Instead of running AI one record at a time from a record page or a chat window, a user loads records as rows, adds columns that each perform one step, and runs the whole sheet so that every row is processed independently.[^s3] Salesforce positions it for chaining multi-step AI workflows and running them in batch on CRM data, with each step building on the output of the previous column.[^s5]

Salesforce announced Grid to admins in November 2025 and said it would enter Beta in December 2025.[^s3] By late 2026 Salesforce described it as available to Agentforce customers, with no charge to enable it and Flex Credits consumed per execution.[^s4]

## How it works

A user opens Agentforce Grid from the App Launcher, creates a grid from scratch, and starts on a default worksheet.[^s2] Columns are added from a type picker grouped into families. The Trailhead walkthrough builds a typical chain:[^s2]

- A **Salesforce** data column queries an object (here Account) and returns records as rows, with optional filters and a result cap.[^s2]
- A **Prompt Template** column runs an existing template once per row, with template inputs mapped to other columns using `@` references.[^s2]
- A **Use AI** column sends free-form LLM instructions to a chosen model, again referencing earlier columns.[^s2]
- A **Record Update** column writes a column's value back to a field on the source record.[^s2]

Records can be pulled by picking an object and its fields, or by writing a raw SOQL query to reach lookups and related lists, and Data 360 data is available alongside CRM objects.[^s5] The product page adds that any Salesforce object or Data 360 data model object can be a source, and that columns can also call agents, invocable actions, APIs and external systems.[^s4] Existing prompt templates, agents and flows are reused rather than rebuilt.[^s5]

The intended pattern is to design and validate the chain on a single row, then scale it to many records on demand.[^s1] Users can start or stop runs and rerun individual rows or steps, and clicking a cell exposes the full response.[^s4] Session traces show the raw model response along with safety scores, which makes the sheet auditable.[^s3]

## Security, access and cost

Access requires the **Manage Agentforce Grids** system permission, and Agentforce must be turned on in the org.[^s1] Grid is not visible in the App Launcher until that permission is assigned.[^s4] Grid enforces object-level and field-level security for the running user, so a user cannot read or update an object or field in a grid that they could not access elsewhere.[^s1] AI operations run through the Einstein Trust Layer, so the org's AI governance settings apply automatically.[^s4]

Enabling Grid costs nothing; usage draws down Flex Credits on a per-execution model.[^s4] Because every row in every AI column is a separate execution, a wide grid over many records multiplies consumption, so it is worth prototyping on a few rows before running a full sheet.[^s4]

## Limits and gotchas

- Up to 1000 rows per worksheet can run in parallel, according to the product page.[^s4]
- Grid is text-only for now; Salesforce lists multimodal inputs as a roadmap item.[^s4]
- Output from a prompt template can arrive as structured JSON with HTML content, so extra columns may be needed to extract fields or convert formats before writing back.[^s2]
- If AI columns error, the Trailhead fix is to reconnect agents to Salesforce services in Einstein Setup and rerun the column.[^s2]

## When to use it (and when not)

Grid fits repetitive AI work over sets of records: lead enrichment and scoring, quality review of service interactions, mining cases for themes, bulk-updating stale opportunities, and drafting one-to-one outreach.[^s1][^s5] Admins can also use it to compare a new model against real data before launch, and to run multi-turn tests and mine transcripts in batch.[^s1] For formal agent regression testing, though, Salesforce points to Agentforce Testing Center rather than Grid.[^s5] For event-driven automation that must fire on every record change, a record-triggered flow or agent action is the better tool; Grid is an on-demand, user-driven batch workspace.[^s3][^s5]

## Connections

Grid sits under **Agentforce** and the wider generative AI stack, and it reuses **Prompt Builder** templates as column steps.[^s5] It reads CRM records through object and **SOQL** queries and **Data 360** data alongside them.[^s5] It is subject to **field-level security** and object permissions for the running user,[^s1] and its AI calls pass through the **Einstein Trust Layer**.[^s4] Its per-execution Flex Credit usage is what the **Digital Wallet** tracks, and **Agentforce Testing Center** remains the formal testing counterpart to Grid's exploratory side-by-side comparisons.[^s4][^s5]

## Sources
[^s1]: Trailhead, "Discover Agentforce Grid". https://trailhead.salesforce.com/content/learn/modules/agentforce-grid/discover-agentforce-grid (accessed 2026-12-03)
[^s2]: Trailhead, "Explore Data with Agentforce Grid" (Japanese edition). https://trailhead.salesforce.com/ja/content/learn/modules/agentforce-grid/explore-data-with-agentforce-grid (accessed 2026-12-03)
[^s3]: Salesforce Admins Blog, "How Salesforce Admins Can Streamline AI Workflows With Agentforce Grid". https://admin.salesforce.com/blog/2025/salesforce-admins-streamline-ai-workflows-with-agentforce-grid (accessed 2026-12-03)
[^s4]: Salesforce, "Agentforce Grid: Automating the work between data and action". https://www.salesforce.com/agentforce/grid/ (accessed 2026-12-03)
[^s5]: Salesforce Blog, "Trying to Scale Beyond 'One-Off' AI Tasks? You're Probably Using the Wrong Interface". https://www.salesforce.com/blog/agentforce-grid/ (accessed 2026-12-03)
