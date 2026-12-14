---
id: kt:einstein-segment-creation
type: Feature
title: Einstein Segment Creation
aliases: [Einstein Segments, Einstein Segments in Data 360, Create a Segment with AI, Co-Create a Segment with Einstein, Einstein segments in Data Cloud]
domain: data-cloud-and-ai
summary: >-
  A generative AI option in Data 360 and Marketing Cloud Next segmentation: a marketer describes an audience in
  natural language, and Einstein drafts a segment description with suggested attributes that the marketer refines,
  counts, saves and then edits and publishes like any other segment.
release: "Winter '27"
status: current
broader: [kt:data-cloud-segmentation, kt:generative-ai]
related: [kt:marketing-cloud-next, kt:data-cloud-activation, kt:tableau-visual-segment-creation, kt:einstein-generative-ai-setup, kt:data-spaces]
relations:
  - {predicate: dependsOn, object: kt:einstein-data-prism}
  - {predicate: dependsOn, object: kt:identity-resolution}
  - {predicate: alternativeTo, object: kt:tableau-visual-segment-creation}
  - {predicate: enables, object: kt:data-cloud-activation}
sources:
  - id: s1
    title: "Create a Segment with AI in Marketing Cloud Next"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.mktg_audiences_segment_cocreate.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-14
  - id: s2
    title: "Create Segments in Data 360"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.c360_a_segments.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-14
  - id: s3
    title: "Learn What's New with Segmentation, Insights, and Data Actions for Winter '25"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-consultant-certification-maintenance-winter-25/explore-whats-new-with-segmentation-insights-and-data-actions-for-winter-25
    type: official-learning
    accessed: 2026-12-14
  - id: s4
    title: "Explore Segmentation in Marketing Cloud Next"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/segment-creation-and-activation-in-marketing-cloud-next/explore-segmentation-in-marketing-cloud-next
    type: official-learning
    accessed: 2026-12-14
  - id: s5
    title: "Step-by-step Guide for Segmentation and Activation"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/Segmentation-Activation.pdf
    type: official-docs
    accessed: 2026-12-14
created: 2026-12-14
---

# Einstein Segment Creation

**Einstein Segment Creation** (also called **Einstein Segments**) is the generative AI way to start a segment in Data 360. Instead of dragging attributes onto the segment canvas, a marketer types a high-level description of the audience. Einstein suggests a segment and its attributes, and the marketer can reword the description to get a new draft or edit the suggested attributes before publishing and activating.[^s2] Marketing Cloud Next exposes the same capability in its audience tools as "Create a Segment with AI," which it defines as building segments "using natural language and Einstein generative AI capabilities."[^s1] Salesforce's own segmentation guide positions it as a faster path to a standard segment, alongside pre-built templates.[^s5]

## How it works

In Marketing Cloud Next the flow is short.[^s1] The marketer chooses **New > Einstein**, selects the default data space and segments on the **Unified Individual** object. Next, they describe the audience in the Einstein Segment Creation chat, choose **Refine Segment**, check the size with **Count Population** and then choose **Create Segment**. Einstein writes a segment description and maps the request to related attributes. For example, a request about physical and mental well-being can map to values of a Primary Hobby attribute.[^s1]

Suggested attributes come in two groups. **Suggested** attributes are the most relevant and are selected by default. **Additional** attributes are offered but left unselected. The marketer can change either selection.[^s1] The saved segment shows up in the segment list view. You edit and publish it the same way as a hand-built segment, and it must be published before marketing content can use it.[^s1]

Grounding comes from **Einstein Data Prism**, which is turned on automatically for Einstein Segment Creation.[^s3] Data Prism adds semantic descriptions to the Data 360 schema. At run time it takes the user's natural-language request and returns the matching tables and fields as focused grounding data, so the large language model produces more accurate results.[^s3] That is why Salesforce tells you to prepare your data first: review the generated object and field descriptions in Metadata Studio, fill in what's missing and remove obsolete objects.[^s1]

## Requirements

For Marketing Cloud Next, the help page lists Enterprise or Unlimited Edition with Marketing Cloud Next Growth or Advanced Edition. An admin must also turn on generative AI for segments, and users need the Marketing Cloud Admin or Marketing Cloud Manager permission set to create segments.[^s1] The Data 360 release material notes that Einstein generative AI features are available in Lightning Experience.[^s3]

## Limits and gotchas

- **Unified Individual only**: the documented flow segments on the Unified Individual object, so identity resolution must already have built unified profiles.[^s1][^s4]
- **Built-in bias controls**: Einstein leaves demographic attributes out of segments, and it skips attributes with fewer than 10 results in the population.[^s1]
- **Prompt quality matters**: Salesforce publishes guidance on writing good prompts and improving results. Vague descriptions produce vague attribute sets.[^s1][^s2]
- **Normal segment costs still apply**: an AI-drafted segment is still a segment. Publishing and refreshing segments consumes Data 360 credits, and a segment isn't evaluated until it has been published at least once.[^s4]

## When to use it

Use Einstein Segment Creation to get a first draft quickly, or when a marketer knows the audience in business terms but not the data model's attribute names. Switch to the visual segment canvas when you need exact control: containers, waterfall logic or carefully tuned filters.[^s2] Use Tableau Visual Segment Creation instead when the audience comes out of an analyst's exploration in a viz.

## Connections

- **Broader:** an entry point into [[kt:data-cloud-segmentation]] and an application of [[kt:generative-ai]].[^s2]
- **dependsOn** [[kt:einstein-data-prism]], the grounding layer that maps requests to schema fields, and [[kt:identity-resolution]], which builds the Unified Individual it segments on.[^s3][^s4]
- **alternativeTo** [[kt:tableau-visual-segment-creation]].
- **enables** [[kt:data-cloud-activation]]: once published, Einstein segments flow to activation targets like any other segment.[^s2]
- **Related:** surfaced in [[kt:marketing-cloud-next]], scoped to a [[kt:data-spaces]] data space, and switched on through generative AI setup ([[kt:einstein-generative-ai-setup]]).[^s1]

## Sources
[^s1]: Salesforce Help, "Create a Segment with AI in Marketing Cloud Next". https://help.salesforce.com/s/articleView?id=sf.mktg_audiences_segment_cocreate.htm&language=en_US&type=5 (accessed 2026-12-14)
[^s2]: Salesforce Help, "Create Segments in Data 360". https://help.salesforce.com/s/articleView?id=sf.c360_a_segments.htm&language=en_US&type=5 (accessed 2026-12-14)
[^s3]: Trailhead, "Learn What's New with Segmentation, Insights, and Data Actions for Winter '25". https://trailhead.salesforce.com/content/learn/modules/data-cloud-consultant-certification-maintenance-winter-25/explore-whats-new-with-segmentation-insights-and-data-actions-for-winter-25 (accessed 2026-12-14)
[^s4]: Trailhead, "Explore Segmentation in Marketing Cloud Next". https://trailhead.salesforce.com/content/learn/modules/segment-creation-and-activation-in-marketing-cloud-next/explore-segmentation-in-marketing-cloud-next (accessed 2026-12-14)
[^s5]: Salesforce, "Step-by-step Guide for Segmentation and Activation". https://www.salesforce.com/en-us/wp-content/uploads/sites/4/Segmentation-Activation.pdf (accessed 2026-12-14)
