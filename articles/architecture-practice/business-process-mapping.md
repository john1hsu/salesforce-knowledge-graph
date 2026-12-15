---
id: kt:business-process-mapping
type: Concept
title: Business Process Mapping
aliases: [process mapping, business process map, process map, UPN, Universal Process Notation, hierarchical process mapping]
domain: architecture-practice
summary: >-
  The business-analysis practice of documenting who does what, when, why and how in a business process as a
  drill-down hierarchy of diagrams; on Salesforce programs it is usually drawn in Universal Process Notation (UPN)
  to scope work, elicit requirements and agree a governed future-state process before anything is configured.
release: "Winter '27"
status: concept
broader: [kt:requirements-gathering]
related: [kt:capability-maps, kt:current-state-assessment, kt:raci-matrix, kt:salesforce-diagrams, kt:user-stories, kt:stakeholder-mapping, kt:business-analyst-certification]
relations:
  - {predicate: usedBy, object: kt:business-analyst}
  - {predicate: alternativeTo, object: kt:value-stream-mapping}
  - {predicate: contrastsWith, object: kt:business-processes}
  - {predicate: enables, object: kt:process-automation}
sources:
  - id: s1
    title: "Understand Universal Process Notation (Business Process Mapping)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/business-process-mapping/understand-universal-process-notation
    type: official-learning
    accessed: 2026-12-07
  - id: s2
    title: "Speak the Process Mapping Language (Process Mapping for Business Analysts)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/process-mapping-for-business-analysts/speak-the-process-mapping-language
    type: official-learning
    accessed: 2026-12-07
  - id: s3
    title: "Study Up on Business Process Mapping (Cert Prep: Salesforce Business Analyst)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/study-up-on-business-process-mapping
    type: official-learning
    accessed: 2026-12-07
  - id: s4
    title: "About the Business Process Model and Notation Specification Version 2.0.2"
    publisher: Object Management Group (OMG)
    url: https://www.omg.org/spec/BPMN/2.0.2/About-BPMN
    type: standards-body
    accessed: 2026-12-07
created: 2026-12-07
---

# Business Process Mapping

**Business process mapping** is the practice of drawing a business process so that everyone involved sees the same picture of it: which activities happen, who performs them, what triggers each hand-off and what information supports each step. Salesforce's Trailhead material presents the resulting map as the shared baseline that a team aligns on and then improves from.[^s1] On Salesforce projects it is a core business-analyst technique: it defines the scope of a complex process, breaks it into manageable steps, surfaces requirements and resources, and produces an agreed future-state view that is then governed to control scope.[^s3]

## Notations

Many documentation styles exist, including flowcharts, flow diagrams, UML diagrams, value stream maps, SIPOC charts and BPMN.[^s1][^s2] **BPMN** (Business Process Model and Notation) is the Object Management Group standard; its current formal version, 2.0.2, was published in January 2014, following versions 1.0 to 1.2 released between 2007 and 2009.[^s4] OMG positions BPMN as a flowchart-like notation that is independent of any implementation environment yet precise enough to translate diagrams into software process components.[^s4]

Trailhead instead teaches **Universal Process Notation (UPN)**, arguing that BPMN's very large manual makes it heavy for business stakeholders.[^s1] UPN is not proprietary, needs no specialized software, and is described as proven over about 20 years in organizations ranging from regulated industries to startups and nonprofits.[^s2] Compared with a typical swim-lane flowchart, a UPN map uses fewer symbols, reads left to right and is less ambiguous; it aims to show at a glance who needs to do what, when, why and how.[^s1]

## Building blocks of a UPN map

A UPN activity diagram uses six elements:[^s1]

- **Activity box**: one step, labelled with a verb phrase.[^s1]
- **Resource**: the "who" for the step, tagged with RACI roles (responsible, accountable, consulted, informed); some teams add S for supporting.[^s1]
- **Line with text**: the hand-off between steps, labelled with what triggers or passes along it.[^s1]
- **Attachment**: documents, metadata or metrics that give context to a step.[^s1]
- **Decision**: several labelled lines leaving one activity box, one per outcome.[^s1]
- **Drill down**: a link from an activity box to a lower-level diagram that details it.[^s1]

## Principles and hierarchy

UPN maps follow five principles: keep each diagram to no more than 8–10 activity boxes, drill down from an activity box to a lower level, attach supporting information to activity boxes, control viewing and editing through access rights, and keep version control and change history at the diagram level.[^s2] The result is a hierarchy with no limit on depth, so an executive can read the top level while process owners and admins work in the detailed levels beneath.[^s1][^s2] Lower levels tend to change more often through grassroots improvement, while major redesign is driven from the top down.[^s2]

Related diagrams sit around the map. A **capability model** lists high-level process areas and is used to choose what to map; a **SIPOC** (suppliers, inputs, process, outputs, customers) identifies key points and scope before detailed mapping; a **detailed process map** documents every step and decision point; and a **value stream map** measures flow and waste from request to customer.[^s2]

## Practice on Salesforce programs

The Salesforce Business Analyst exam has a dedicated Business Process Mapping section worth 12% of the exam, whose key topics are functional ownership, version control, capability maps, scope, process maps and stakeholders.[^s3] In practice the analyst first maps the current state with stakeholders, then agrees a future-state map from which requirements and user stories are drawn, and then places that future state under governance so changes to scope go through an agreed process.[^s3] Because each activity box names its resource and carries attached documents, metadata and metrics, the map also gives context for metrics and management decisions and supports regulatory and compliance needs.[^s1]

Gotchas: maps that cram too many boxes onto one screen stop being readable, so push detail into drill-downs;[^s2] and functional ownership plus diagram-level version control are what keep the map trustworthy as it evolves.[^s2][^s3]

## Connections

Business process mapping is part of **requirements gathering** and is a primary tool of the **business analyst**.[^s3] It starts from **capability maps**, which set the scope of what to map, and feeds a **current-state assessment** with an as-is picture.[^s2][^s3] The RACI tags on each resource tie it to the **RACI matrix**, and identifying stakeholders per level links it to **stakeholder mapping**.[^s1][^s3] Future-state maps are the source for **user stories** and for choosing candidates for **process automation**, and can be drawn alongside the architecture views in **Salesforce diagrams**.[^s1][^s3] It is an alternative to **value stream mapping** when step-level detail matters more than end-to-end flow metrics.[^s2] It should not be confused with **business processes**, the Salesforce feature that restricts lifecycle picklist values per record type.

## Sources

[^s1]: Salesforce Trailhead, "Understand Universal Process Notation" (Business Process Mapping). https://trailhead.salesforce.com/content/learn/modules/business-process-mapping/understand-universal-process-notation (accessed 2026-12-07)
[^s2]: Salesforce Trailhead, "Speak the Process Mapping Language" (Process Mapping for Business Analysts). https://trailhead.salesforce.com/content/learn/modules/process-mapping-for-business-analysts/speak-the-process-mapping-language (accessed 2026-12-07)
[^s3]: Salesforce Trailhead, "Study Up on Business Process Mapping" (Cert Prep: Salesforce Business Analyst). https://trailhead.salesforce.com/content/learn/modules/salesforce-business-analyst-certification-prep/study-up-on-business-process-mapping (accessed 2026-12-07)
[^s4]: Object Management Group, "About the Business Process Model and Notation Specification Version 2.0.2". https://www.omg.org/spec/BPMN/2.0.2/About-BPMN (accessed 2026-12-07)
