---
id: kt:flow-variables
type: Feature
title: Flow Variables
aliases: [flow variable, flow variable resource, record variable, collection variable, flow input variable, flow output variable]
domain: automation
summary: >-
  A Flow Builder resource that holds a changeable value (text, number, date, Boolean, record or another type)
  for one flow interview, optionally exposed as an input or output so subflows, pages, buttons and APIs can
  pass data in and out.
release: "Winter '27"
status: current
broader: [kt:flow-builder]
related: [kt:flow-assignment-element, kt:flow-global-variables, kt:get-records-element, kt:subflows, kt:flow-choice-resources]
relations:
  - {predicate: contrastsWith, object: kt:flow-formula-resources}
  - {predicate: consumedBy, object: kt:record-triggered-flow}
  - {predicate: consumedBy, object: kt:screen-flow}
sources:
  - id: s1
    title: "Understanding and Creating Flow Variables"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-basics/learn-about-flow-variables
    type: official-learning
    accessed: 2026-12-01
  - id: s2
    title: "Make the Most of Global Variables and Values"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/global-variables-values
    type: official-learning
    accessed: 2026-12-01
  - id: s3
    title: "Combine Variables and Data Elements"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/combine-variables-data-elements
    type: official-learning
    accessed: 2026-12-01
  - id: s4
    title: "Run a Flow Within a Flow"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-build-logic/run-flow-within-flow
    type: official-learning
    accessed: 2026-12-01
  - id: s5
    title: "How and When to Make Variables Available for Input or Output in Flow"
    publisher: Salesforce Time
    url: https://salesforcetime.com/2024/11/26/how-and-when-to-make-variables-available-for-input-or-output-in-flow/
    type: community
    accessed: 2026-12-01
  - id: s6
    title: "Salesforce Flow Resources Explained: Variables, Constants, Formulas, and More"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforce-flow-resources-explained-variables-constants-formulas-and-more/
    type: partner
    accessed: 2026-12-01
created: 2026-12-01
---

# Flow Variables

A flow variable is a Flow Builder resource that acts as a named container for one piece of information while a flow runs; unlike a constant or formula, the flow can change its value as it executes.[^s1] You create one from the Toolbox with New Resource and Resource Type Variable, giving it an API name, an optional description and a data type, and leaving the remaining settings at their defaults unless the flow actually needs them.[^s1] Variables are the working memory of every flow type, from screen flows to record-triggered automation.

## How it works

The data type decides what a variable can hold and what the flow can do with it. Trailhead's core list is Text, Number, Currency, Boolean, Date, Date/Time and Record, and Salesforce Ben's overview adds Time, Picklist and Multi-Select Picklist.[^s1][^s6] A few type rules trip people up. Store a Salesforce ID in a Text variable rather than fetching a whole record when the ID is all you need.[^s1] Number and Currency values must not contain currency symbols.[^s1] A Boolean should be set with the `True` or `False` global constants, because Flow Builder treats the typed words "true" and "false" as text.[^s1] Dates belong in Date or Date/Time variables, since only those can be shifted with date arithmetic.[^s1]

A **record variable** holds all the field values of one Salesforce record together, each field keeping its own data type, so the flow can read or update fields individually before saving.[^s1] Ticking **Allow multiple values (collection)** turns a variable into a collection; a collection holds values of one type only, and a record collection holds records of a single object.[^s6] Trailhead's advice is to use multi-value variables only when passing values into something that expects several, and not to cram unrelated values into one variable, because extra variables do not hurt performance.[^s1]

Every flow interview starts each variable at its default value, or blank if no default is set, and values never carry over between users or between runs of the same flow.[^s1] Elements can also create variables of their own. Get Records, by default, stores all fields of the matched record (or all matched records) in an automatically created record variable labelled along the lines of "Contact from Get_Latest_Contact".[^s3] Such element-created variables are visible throughout the flow, even if the element sits at the end, but stay empty until that element runs.[^s3]

## Input and output availability

Under **Availability Outside the Flow**, a variable can be marked available for input, available for output, both, or neither; variables with neither setting are private to the flow.[^s4] An input variable lets a caller set its value when the flow starts, and an output variable lets the caller read its value afterwards.[^s4][^s5] This is how a parent flow passes data to a subflow: a child cannot see the parent's triggering record, so the parent passes the record's Id into an input variable, and the child returns results through output variables.[^s4] If the referenced flow exposes no input variables, the Subflow element hides its Set Input Values section.[^s4] Lightning and Experience pages, buttons and the REST API pass inputs the same way, and a screen flow launched from a record action expects an input variable named `recordId`.[^s5]

## Global variables

Alongside the variables you create, every flow can read **global variables** that you neither create nor change: the running user, the running flow interview (current date, current date/time, interview start time and fault message), the running org's company information, custom labels and, in record-triggered flows, the triggering record.[^s2] Use them instead of hard-coding, for example reading the running user's role or profile by developer name rather than by ID, since Salesforce IDs can change.[^s2] Custom metadata is not a global variable and must be fetched with Get Records.[^s2]

## Limits and gotchas

The fetched sources state no numeric cap on the number of variables; the practical constraints are type matching and data volume. A global variable field used as a default must match the target's data type.[^s2] Storing all fields of an object with a few hundred custom fields can slow a flow, and retrieving all records of an object risks execution limits, so choose fields and filter tightly.[^s3] Marking every variable for input and output is a common anti-pattern: inputs let outsiders set values the flow may trust, and outputs are readable through developer tools, so expose only what callers need.[^s5]

## Connections

Variables are a core resource of **Flow Builder**, whose values the flow can change as it runs, for example with the **Assignment element**, and which **Get Records** and the other data elements can populate.[^s1][^s3] Input and output variables are the interface of **subflows** and of **screen flows** launched from pages and actions, while **record-triggered flows** add the triggering record as a global variable.[^s4][^s5][^s2] They contrast with **flow formula resources**, which are read-only and recalculated on each reference, and sit beside **choice resources** in the Toolbox.[^s1][^s6]

## Sources
[^s1]: Trailhead, "Understanding and Creating Flow Variables". https://trailhead.salesforce.com/content/learn/modules/flow-basics/learn-about-flow-variables (accessed 2026-12-01)
[^s2]: Trailhead, "Make the Most of Global Variables and Values". https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/global-variables-values (accessed 2026-12-01)
[^s3]: Trailhead, "Combine Variables and Data Elements". https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/combine-variables-data-elements (accessed 2026-12-01)
[^s4]: Trailhead, "Run a Flow Within a Flow". https://trailhead.salesforce.com/content/learn/modules/flow-build-logic/run-flow-within-flow (accessed 2026-12-01)
[^s5]: Salesforce Time, "How and When to Make Variables Available for Input or Output in Flow". https://salesforcetime.com/2024/11/26/how-and-when-to-make-variables-available-for-input-or-output-in-flow/ (accessed 2026-12-01)
[^s6]: Salesforce Ben, "Salesforce Flow Resources Explained: Variables, Constants, Formulas, and More". https://www.salesforceben.com/salesforce-flow-resources-explained-variables-constants-formulas-and-more/ (accessed 2026-12-01)
