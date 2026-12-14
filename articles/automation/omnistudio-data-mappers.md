---
id: kt:omnistudio-data-mappers
type: Feature
title: Omnistudio Data Mappers
aliases: [Data Mapper, Data Mappers, DataRaptor, DataRaptors, Omnistudio DataRaptors, Data Mapper Extract, Data Mapper Turbo Extract, Data Mapper Transform, Data Mapper Load]
domain: automation
summary: >-
  Declarative Omnistudio mapping tools that read Salesforce data (Extract and Turbo Extract), reshape JSON or
  XML without touching the database (Transform), and create or update records (Load) for Omniscripts,
  FlexCards, Integration Procedures and Apex.
release: "Winter '27"
status: current
broader: [kt:omnistudio]
related: [kt:omnistudio-integration-procedures, kt:transform-element, kt:flow-data-elements, kt:platform-cache]
relations:
  - {predicate: consumedBy, object: kt:omnistudio-integration-procedures}
  - {predicate: consumedBy, object: kt:omniscripts}
  - {predicate: consumedBy, object: kt:flexcards}
  - {predicate: dependsOn, object: kt:field-level-security}
sources:
  - id: s1
    title: "Data Mapper (Public Sector Solutions Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.psc_api.meta/psc_api/omnistudio_data_mapper_apis.htm
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Explore Data Mapper Types (Omnistudio Data Mapper Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-data-mapper-fundamentals/explore-data-mapper-types
    type: official-learning
    accessed: 2026-12-14
  - id: s3
    title: "Solve Data Handling Challenges with Data Mappers (Omnistudio Data Mapper Fundamentals)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-data-mapper-fundamentals/solve-data-handling-challenges-with-data-mappers
    type: official-learning
    accessed: 2026-12-14
  - id: s4
    title: "Explore Data Mapper Features (Omnistudio Data Mappers in Omnistudio for Managed Packages)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/omnistudio-dataraptors/explore-dataraptor-features
    type: official-learning
    accessed: 2026-12-14
created: 2026-12-14
---

# Omnistudio Data Mappers

An Omnistudio Data Mapper is a declarative mapping tool for reading, transforming and writing Salesforce data. Data Mappers usually feed data to Omniscripts, Integration Procedures, FlexCards and Apex classes, and write the resulting updates back to Salesforce.[^s1] Trailhead frames them as a way to handle data without complex code, and a single Data Mapper can be reused across Omnistudio projects.[^s3] The tool was previously called DataRaptor; the managed-package Trailhead module still uses DataRaptor in its URL and page metadata while its body says Data Mapper.[^s4]

## The four types

Salesforce defines four Data Mapper types, and the choice decides what the mapper can touch and whether formulas work:[^s1][^s2]

- **Turbo Extract** reads one Salesforce object type plus fields from related objects, and does not support formulas.[^s1][^s2]
- **Extract** reads from several Salesforce objects and maps the results to JSON or XML output, with formulas supported.[^s1][^s2]
- **Transform** reshapes data in memory without reading from or writing to Salesforce, with formulas supported.[^s1][^s2]
- **Load** creates and updates Salesforce records from JSON or XML input, with formulas supported.[^s1][^s2]

Turbo Extract has a single configuration tab for filters and fields, and Trailhead says it performs better than a more complex Extract for simple single-object reads. It cannot apply custom JSON, default values or complex transformations, and it cannot return a list of child records; that needs a full Extract.[^s2] An Extract can filter, apply formulas, default values, translations and key-value substitutions, shape the output structure, cache frequently used data and enforce field-level security.[^s2]

A Transform takes its input from other Data Mappers or Integration Procedures. It renames fields by mapping input paths to output paths, swaps values (for example Y to True), applies formulas and converts between JSON, XML and custom formats. A common use is preparing data for PDFs, DocuSign or document templates.[^s2][^s3] A Load writes to one or more objects, can apply formulas and substitutions before writing, and uses upsert keys to decide whether to update or create a record.[^s2]

## How it works in the designer

In the managed-package designer, an Extract has Extract, Formulas, Output, Options and Preview tabs: choose objects and filters, define formulas, map extract-step JSON to output JSON, set options, then run a preview with key-value input parameters.[^s4] Formula output maps to output JSON in Extract and Transform, or to a Salesforce field in Load.[^s4] The formula library includes numeric, aggregate (SUM, AVG, MAX, MIN), logical, string and date functions such as DATEDIFF and AGE.[^s4] The Options tab controls whether user field-access permissions are checked and which Platform Cache to use, Session Cache for user data or Org Cache for other data, with a time-to-live in minutes.[^s4]

## Limits and gotchas

- Previewing a Load is not a dry run: Trailhead warns that the changes are saved permanently to Salesforce.[^s2]
- Turbo Extract trades features for speed, so a later need for formulas or child lists means rebuilding it as an Extract.[^s2]
- Callers differ by type: Extract and Turbo Extract can be called from Omniscripts, Integration Procedures, FlexCards, Apex and REST APIs, while Transform is called from Integration Procedures, Omniscripts or Apex.[^s2]
- Standard-runtime and managed-package designers differ, so check which Omnistudio model the org uses before following a guide.[^s3][^s4]

The pages opened for this article state no numeric limits for Data Mappers; the transaction is governed by the caller, such as an Integration Procedure.[^s1][^s2]

## When to use it (and when not)

Use a Data Mapper when an Omnistudio component needs to read or write Salesforce data declaratively. A typical pattern is an Omniscript that calls an Extract to load JSON and a Load to save the user's answers.[^s3] Pick Turbo Extract for simple single-object reads, Extract for multi-object or formula-driven reads, and Transform when no database access is needed.[^s2] Outside Omnistudio, see the Flow data elements and Flow Transform element nodes for the Flow-based counterparts.

## Connections

Data Mappers are part of Omnistudio. They are consumed by Integration Procedures, which bundle them into server-side steps, and by Omniscripts and FlexCards, which use them for form and card data.[^s3] Extracts depend on field-level security when the permission check is on, and can use Platform Cache.[^s2][^s4] The related Flow data elements and Transform element are linked as the Flow-side counterparts for comparison.

## Sources

[^s1]: Salesforce, "Data Mapper" (Public Sector Solutions Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.psc_api.meta/psc_api/omnistudio_data_mapper_apis.htm (accessed 2026-12-14)
[^s2]: Trailhead, "Explore Data Mapper Types". https://trailhead.salesforce.com/content/learn/modules/omnistudio-data-mapper-fundamentals/explore-data-mapper-types (accessed 2026-12-14)
[^s3]: Trailhead, "Solve Data Handling Challenges with Data Mappers". https://trailhead.salesforce.com/content/learn/modules/omnistudio-data-mapper-fundamentals/solve-data-handling-challenges-with-data-mappers (accessed 2026-12-14)
[^s4]: Trailhead, "Explore Data Mapper Features". https://trailhead.salesforce.com/content/learn/modules/omnistudio-dataraptors/explore-dataraptor-features (accessed 2026-12-14)
