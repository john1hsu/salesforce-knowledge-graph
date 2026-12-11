---
id: kt:value-streams
type: ExternalConcept
title: Value Streams
aliases: [value stream, business value stream, value stream model, value stream stages]
domain: architecture-practice
summary: >-
  A business-architecture view of how an organization delivers a result to a triggering stakeholder, modeled as a
  verb-noun named, end-to-end sequence of value-adding stages, each with entrance and exit criteria and a value item;
  cross-mapped to a capability map, it shows which capabilities matter most and where Salesforce investment should go.
release: "Winter '27"
status: concept
broader: [kt:business-architecture]
related: [kt:capability-maps, kt:value-stream-mapping, kt:business-process-mapping, kt:architecture-roadmaps, kt:togaf]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: usedBy, object: kt:business-analyst}
sources:
  - id: s1
    title: "TOGAF Series Guide to Value Streams"
    publisher: The Open Group
    url: https://pubs.opengroup.org/togaf-standard/business-architecture/value-streams.html
    type: standards-body
    accessed: 2026-12-11
  - id: s2
    title: "TOGAF Series Guide to Business Capability Planning"
    publisher: The Open Group
    url: https://pubs.opengroup.org/togaf-standard/business-architecture/business-capability-planning.html
    type: standards-body
    accessed: 2026-12-11
  - id: s3
    title: "Capabilities & Value Streams: Business Architecture's Essential Alliance"
    publisher: BPMInstitute.org
    url: https://www.bpminstitute.org/resources/articles/capabilities-value-streams-business-architectures-essential-alliance
    type: partner
    accessed: 2026-12-11
  - id: s4
    title: "Create Value Stream Maps (Salesforce DevOps with Copado)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-devops-with-copado/map-value-streams
    type: official-learning
    accessed: 2026-12-11
  - id: s5
    title: "Capability Roadmap (Diagram Template Gallery)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/diagrams/template-gallery/capability-roadmap
    type: official-docs
    accessed: 2026-12-11
  - id: s6
    title: "Map Salesforce Capabilities to Your Business Needs"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-industry-blueprints-quick-look/map-salesforce-capabilities-to-business-needs
    type: official-learning
    accessed: 2026-12-11
created: 2026-12-11
---

# Value Streams

In business architecture, a value stream is the end-to-end collection of value-adding activities that produces a result for a customer, stakeholder or end user; each of those activities is modeled as a *stage*.[^s1] It answers the question "how does this organization deliver value, seen from the outside?" and sits beside the capability map, which answers "what must the organization be able to do?". One practitioner framing puts it neatly: value streams show the business in motion, capabilities show it at rest.[^s3] On a Salesforce program, value streams are the bridge between an executive's strategy and the clouds, objects and automations that will eventually support each stage.

## Anatomy of a value stream

The TOGAF guide describes a value stream with four elements: a name, a description, the stakeholder who initiates or triggers it, and the value expressed in that stakeholder's terms.[^s1] The capability-planning guide adds an explicit trigger, the business event that starts the stream, such as a customer visiting an online store.[^s2] Every stream needs a clearly identified triggering stakeholder, and the trigger can be external (a shopper buying a product) or internal (a hiring manager requesting a new employee).[^s1]

Each stage carries its own name of two or three words, a description, participating stakeholders, entrance criteria, exit criteria and a value item.[^s1] Exit criteria of one stage become the entrance criteria of the next, and the stream can halt after any stage if the expected value is not delivered.[^s1] Exit criteria are often almost identical to the stage name.[^s2]

Naming conventions keep the two core views distinct. Value streams and stages use active verb-noun phrases ("Acquire Retail Product", "Process Payment"), while capabilities use noun forms such as "Product Management".[^s1][^s3] A typical recruiting stream runs Define Position, Communicate Position, Assess Responses, Interview Candidates and Onboard Employee.[^s1]

## Cross-mapping to capabilities

The real payoff comes from linking each stage to the capabilities that enable it.[^s1] Practitioners typically map lower-level capabilities to stages, and many capabilities appear in several value streams, so a simple metamodel for these mappings is recommended.[^s3] Because capabilities in turn connect to organization units, information and applications, a stage-to-capability map lets an architect trace a stakeholder outcome down to the systems that support it.[^s3]

Architects then heat-map the cross-map, scoring how well each capability supports the value item of each stage, with red marking a significant gap and yellow marking a needed shift.[^s1] TOGAF's capability-planning guidance advises prioritizing capability enhancements that improve a value stream, ordering gaps by dependency, and grouping them into plateaus.[^s2] Salesforce Architects' capability roadmap template then turns those groups into an implementation order with timeframes, dependencies and the kind of value each capability provides.[^s5]

## What a value stream is not

- **Not a capability.** TOGAF is explicit that value streams are neither capabilities nor parts of them.[^s1]
- **Not a business process.** A stage can map to one or more processes; streams are outside-in, processes are inward and operational.[^s1][^s3]
- **Not a lean value stream map.** The lean flow-and-waste view is a separate idea in TOGAF's appendix.[^s1]
- **Not a decision flow.** A value stream aggregates all paths, has no branching logic, and reads left to right.[^s3]

The lean version is still useful on Salesforce teams: Trailhead's DevOps module defines a value stream as the sequence of processes needed to deliver value and maps the idea-to-release pipeline with lead time, processing time and percent complete and accurate per step.[^s4] That analysis belongs to value stream mapping; the business-architecture value stream stays at the strategic level and carries no timing metrics.[^s1][^s4]

## Using value streams on Salesforce programs

Salesforce industry blueprints follow a similar outside-in logic: they map common business capabilities to customer lifecycle stages so cross-functional stakeholders can agree which capabilities matter most and which platform capabilities are needed.[^s6] Gotchas: keep stages few and stakeholder-centric, avoid naming systems or departments in stages, and don't let the stream decay into a swimlane process diagram.[^s1][^s3]

## Connections

Value streams are one of the two core views of `kt:business-architecture`, and they are only fully useful when cross-mapped to `kt:capability-maps`.[^s1][^s3] They are often confused with `kt:value-stream-mapping`, the lean technique for measuring flow, and with `kt:business-process-mapping`, which documents how work is done inside a stage.[^s1][^s4] Heat-mapped gaps feed `kt:architecture-roadmaps`.[^s2][^s5] The method comes from the `kt:togaf` business-architecture guides.[^s1] Salesforce architects and business analysts are the roles that build and use them.[^s3][^s6]

## Sources

[^s1]: The Open Group, "TOGAF Series Guide to Value Streams". https://pubs.opengroup.org/togaf-standard/business-architecture/value-streams.html (accessed 2026-12-11)
[^s2]: The Open Group, "TOGAF Series Guide to Business Capability Planning". https://pubs.opengroup.org/togaf-standard/business-architecture/business-capability-planning.html (accessed 2026-12-11)
[^s3]: BPMInstitute.org, "Capabilities & Value Streams: Business Architecture's Essential Alliance". https://www.bpminstitute.org/resources/articles/capabilities-value-streams-business-architectures-essential-alliance (accessed 2026-12-11)
[^s4]: Salesforce Trailhead, "Create Value Stream Maps (Salesforce DevOps with Copado)". https://trailhead.salesforce.com/content/learn/modules/salesforce-devops-with-copado/map-value-streams (accessed 2026-12-11)
[^s5]: Salesforce Architects, "Capability Roadmap". https://architect.salesforce.com/diagrams/template-gallery/capability-roadmap (accessed 2026-12-11)
[^s6]: Salesforce Trailhead, "Map Salesforce Capabilities to Your Business Needs". https://trailhead.salesforce.com/content/learn/modules/salesforce-industry-blueprints-quick-look/map-salesforce-capabilities-to-business-needs (accessed 2026-12-11)
