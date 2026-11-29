---
id: kt:oscal
type: ExternalConcept
title: Open Security Controls Assessment Language (OSCAL)
aliases: [OSCAL, NIST OSCAL, Open Secure Control Assessment Language, OSCAL models, machine-readable security packages]
domain: public-sector-and-compliance
summary: >-
  A NIST-led set of standardized XML, JSON and YAML data models for security control catalogs, baselines, system
  security plans, assessments and POA&Ms, letting compliance information move between tools as machine-readable data;
  FedRAMP must use it for machine-readable authorization and continuous monitoring artifacts under OMB M-24-15.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks, kt:nist-risk-management-framework]
related: [kt:nist-sp-800-53, kt:plan-of-action-and-milestones, kt:system-security-plan, kt:fedramp-20x]
relations:
  - {predicate: consumedBy, object: kt:fedramp}
  - {predicate: enables, object: kt:continuous-monitoring}
sources:
  - id: s1
    title: "Open Security Controls Assessment Language | CSRC"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/Projects/open-security-controls-assessment-language
    type: standards-body
    accessed: 2026-11-29
  - id: s2
    title: "Layers and Models"
    publisher: NIST (OSCAL project site)
    url: https://pages.nist.gov/OSCAL/learn/concepts/layer
    type: standards-body
    accessed: 2026-11-29
  - id: s3
    title: "FedRAMP OSCAL Documentation"
    publisher: FedRAMP (GSA)
    url: https://automate.fedramp.gov/documentation
    type: government
    accessed: 2026-11-29
  - id: s4
    title: "Automation and Efficiency - FedRAMP Consolidated Rules for 2026"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/2026/authority/m-24-15/automation/
    type: government
    accessed: 2026-11-29
  - id: s5
    title: "Initial Outcome from RFC-0024 Rev5 Machine-Readable Packages"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/notices/0009/
    type: government
    accessed: 2026-11-29
  - id: s6
    title: "FedRAMP Receives First OSCAL System Security Plan"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/archive/2022-05-19-first-oscal-system-security-plan
    type: government
    accessed: 2026-11-29
created: 2026-11-29
---

# Open Security Controls Assessment Language (OSCAL)

OSCAL is a NIST-led initiative, developed with industry, that defines standard data formats for security and compliance information so that it can be exchanged and processed by tools rather than retyped from documents.[^s1] Its content is expressed in XML, JSON or YAML, and NIST positions it as a way to automate compliance workflows and shorten audit timelines dramatically.[^s1] For teams running Salesforce in regulated public-sector programs, OSCAL matters because it is becoming the format in which control baselines, system security plans and remediation plans are submitted and reused.

## How it works: three layers, seven models

OSCAL is organized as a stack of three layers. Each lower layer supplies information structures that the layers above reference, so an assessment can point back to a plan, and a plan back to the controls it implements.[^s2]

- **Control layer**: the *Catalog* model holds controls with their statements, parameters and assessment objectives; *Profile* selects and tailors controls into a baseline; *Control Mapping* relates two frameworks.[^s2]
- **Implementation layer**: *Component Definition* describes how a component (software, hardware, a service or a policy) satisfies controls; the *System Security Plan* (SSP) documents a whole system.[^s2]
- **Assessment layer**: *Assessment Plan*, *Assessment Results* and *Plan of Action and Milestones* (POA&M) capture how a system is tested, what was found, and how findings are tracked to closure.[^s2]

All seven models are marked as released, and NIST says the assessment layer will be expanded in OSCAL 2.0 to support more automated assessment activity.[^s2] Tools that claim OSCAL support are expected to check that instances are well-formed and valid against the models.[^s2] The project publishes its schemas and content on GitHub and runs monthly adopter workshops.[^s1]

Control mappings use typed relationships such as equivalent-to, subset-of and intersects-with, which is how a crosswalk between, for example, a NIST baseline and another framework can be published once and consumed by many tools.[^s2]

## FedRAMP adoption

FedRAMP accepts SSPs, security assessment plans, security assessment reports and POA&Ms in OSCAL as XML, JSON or YAML, and publishes OSCAL templates with sample content for each of those four deliverables.[^s3] Its developer guidance names XSD 1.1 and JSON Schema draft-07 for validation and recommends, without mandating, NIST's oscal-cli tool.[^s3] FedRAMP received its first OSCAL-formatted SSP from an authorized provider in May 2022, which let it begin applying automated validations to packages.[^s6]

OMB memorandum M-24-15 pushed this further: FedRAMP should receive authorization and continuous monitoring artifacts as machine-readable data, and the rules state that OSCAL must be used until NIST formally designates a successor; PDF and Word files do not count as machine-readable.[^s4] FedRAMP's March 2026 notice on Rev5 machine-readable packages said comprehensive machine-readable data would be required only for Class D (High) services, retired DOCX and XLSX templates, and set anticipated milestones running through 2027, while noting that every FedRAMP 20x package will include machine-readable authorization data.[^s5] The notice also states that FedRAMP will not build OSCAL tooling for providers, leaving that to the market.[^s5]

## Gotchas

- OSCAL is a format, not a framework: it encodes NIST SP 800-53 or any other catalog but adds no controls of its own.[^s2]
- Validation checks structure and completeness: FedRAMP's automated rules give faster initial review and earlier notice of incomplete packages, but they supplement rather than replace the security assessment itself.[^s6]
- FedRAMP dates have shifted between the RFC and the final rules, so check the current Consolidated Rules before planning a submission.[^s5]

## Connections

OSCAL sits under `kt:security-compliance-frameworks` and the `kt:nist-risk-management-framework`, whose artifacts it serializes; NIST distributes the `kt:nist-sp-800-53` catalog in OSCAL form.[^s1][^s2] It is consumed by `kt:fedramp`, which requires machine-readable packages, and it underpins the automation goals of `kt:fedramp-20x`.[^s4][^s5] Its implementation and assessment models correspond directly to the `kt:system-security-plan` and the `kt:plan-of-action-and-milestones`, and because findings can flow between tools as data, it enables more automated `kt:continuous-monitoring`.[^s2][^s3]

## Sources

[^s1]: NIST CSRC, "Open Security Controls Assessment Language". https://csrc.nist.gov/Projects/open-security-controls-assessment-language (accessed 2026-11-29)
[^s2]: NIST, "Layers and Models". https://pages.nist.gov/OSCAL/learn/concepts/layer (accessed 2026-11-29)
[^s3]: FedRAMP, "FedRAMP OSCAL Documentation". https://automate.fedramp.gov/documentation (accessed 2026-11-29)
[^s4]: FedRAMP, "Automation and Efficiency - FedRAMP Consolidated Rules for 2026". https://fedramp.gov/2026/authority/m-24-15/automation/ (accessed 2026-11-29)
[^s5]: FedRAMP, "Initial Outcome from RFC-0024 Rev5 Machine-Readable Packages". https://www.fedramp.gov/notices/0009/ (accessed 2026-11-29)
[^s6]: FedRAMP, "FedRAMP Receives First OSCAL System Security Plan". https://www.fedramp.gov/archive/2022-05-19-first-oscal-system-security-plan (accessed 2026-11-29)
