---
id: kt:quality-assurance-surveillance-plan
type: ExternalConcept
title: Quality Assurance Surveillance Plan
aliases: [QASP, quality assessment surveillance plan, contract surveillance plan]
domain: public-sector-and-compliance
summary: >-
  The U.S. federal government's plan for checking a service contractor's work: what will be inspected, against which
  standard and acceptable quality level, by what method and how often. On federal Salesforce projects it decides how
  delivery quality is measured and rated.
release: "Winter '27"
status: concept
broader: [kt:federal-acquisition-regulation]
related: [kt:statement-of-objectives, kt:user-acceptance-testing, kt:success-metrics-and-kpis, kt:definition-of-done, kt:apex-testing, kt:code-analyzer]
relations:
  - {predicate: dependsOn, object: kt:performance-work-statement}
sources:
  - id: s1
    title: "FAR Overhaul - Part 46, Quality Assurance"
    publisher: "U.S. General Services Administration (Acquisition.gov)"
    url: https://www.acquisition.gov/far-overhaul/far-part-deviation-guide/far-overhaul-part-46
    type: government
    accessed: 2026-12-15
  - id: s2
    title: "Class Deviation 2026-00001: Revolutionary FAR Overhaul Part 37, Service Contracting"
    publisher: "U.S. Department of the Treasury"
    url: https://www.acquisition.gov/sites/default/files/page_file_uploads/TREASURY_RFO_Deviation_Part-37.pdf
    type: government
    accessed: 2026-12-15
  - id: s3
    title: "AAS Quality Assurance Surveillance Plan (QASP) Template"
    publisher: "U.S. General Services Administration, Assisted Acquisition Services"
    url: https://aas.gsa.gov/assets/pdf_docs/QASP_Template_FINAL_19Sep22.pdf
    type: government
    accessed: 2026-12-15
  - id: s4
    title: "A COR's Guide to the Quality Assurance Surveillance Plan"
    publisher: "ASI Government (hosted by NIH NITAAC)"
    url: https://nitaac.nih.gov/sites/default/files/2020-11/CORsGuideToQASP.pdf
    type: partner
    accessed: 2026-12-15
  - id: s5
    title: "De-risking Guide: Sample Quality Assessment Surveillance Plan (QASP)"
    publisher: "18F, U.S. General Services Administration"
    url: https://guides.18f.gov/derisking/qasp
    type: government
    accessed: 2026-12-15
  - id: s6
    title: "Salesforce Apex Unit Testing Best Practices and Code Coverage Requirements"
    publisher: "Salesforce"
    url: https://help.salesforce.com/s/articleView?id=000385650&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-15
created: 2026-12-15
---

# Quality Assurance Surveillance Plan

A **quality assurance surveillance plan (QASP)** sets out how a U.S. federal agency will monitor a contractor and judge whether the work meets the standards in the performance work statement (PWS).[^s3] It is the government's plan, not the contractor's: the contractor stays responsible for quality through its own quality control program, and the QASP is not meant to duplicate it.[^s3] For a partner delivering Salesforce work to an agency, the QASP shows what the contracting officer's representative (COR) will actually look at.

## What the FAR says

Section 46.401 of the Federal Acquisition Regulation (FAR) says surveillance plans should be prepared together with the statement of work. They should specify all work requiring surveillance and the method of surveillance.[^s1] Section 46.103 makes the activity responsible for technical requirements also responsible for prescribing the QASP on service contracts.[^s1]

The FAR overhaul changed where the topic lives. Treasury's class deviation for Part 37 reports that former section 37.604, on QASPs, was removed as redundant because Part 46 covers the subject.[^s2] The overhaul's Part 46 text keeps the surveillance plan language.[^s1] Older templates and guides that cite 37.604 may therefore point to a section that no longer applies at agencies that have adopted the overhaul text.[^s2]

## What goes in it

The core is a table of performance requirements. GSA's Assisted Acquisition Services template uses these columns:[^s3]

- **Task**, with a citation to the PWS paragraph it comes from.[^s3]
- **Performance standard**, such as a report due by the fifth business day of the month.[^s3]
- **Acceptable quality level (AQL)**, the allowed deviation from the standard, such as no more than one day late.[^s3]
- **Method and frequency** of surveillance, matched to the task, the standard and the AQL.[^s3]
- **Performance rating factor** that the result feeds in the contractor's federal performance assessment report (CPAR).[^s3]

One quick-reference guide for CORs advises tracking only about five to ten items, even on a complex contract.[^s4] GSA warns against making perfection the standard except in the rare case where it is required.[^s3]

## Choosing a surveillance method

- **100 percent inspection** suits infrequent tasks or stringent requirements, such as safety. It usually costs too much elsewhere.[^s4]
- **Random sampling** suits recurring tasks with enough instances to draw a statistically valid sample.[^s4]
- **Periodic inspection** follows a predetermined plan where checking everything is neither required nor practical.[^s4]
- **Customer input** normally supplements another method, for example by corroborating random sampling.[^s4]

## Applying it to Salesforce delivery

18F published a sample QASP for agile software contracts. It checks working software instead of documents, and several rows translate to a Salesforce build:[^s5]

| Area | 18F sample AQL |
|---|---|
| Tested code | At least 90% test coverage[^s5] |
| Code style | Zero linting errors and warnings |
| Accessibility | Zero errors against WCAG 2.1 AA, automated and manual |
| Deployment | Successful build with a single command |
| Security | No medium or high static or dynamic vulnerabilities |
| User research | Artifacts available at the end of every applicable sprint |

Those levels are a sample, not a rule.[^s5] Compare them with the platform's own floor: Salesforce requires at least 75% of Apex to be covered by unit tests before a production deployment, and every trigger needs some coverage.[^s6] An AQL of 75% would therefore add nothing the platform does not already enforce. Salesforce also says the focus should be on covering use cases, not on the percentage, so a good plan pairs the number with a manual review of what the tests assert.[^s6]

## Gotchas

- **Contract status varies.** GSA's template says the QASP is not part of the contract, must not be attached to it, and yields to the contract in a conflict.[^s3] The COR guide notes that some agencies do incorporate it.[^s4]
- **Enforceability follows the contract.** A QASP left outside the contract cannot be enforced directly, so measurable requirements must also appear in a contract document.[^s4]
- **It can change.** Where it stays outside the contract, the GSA template lets the contracting officer revise it unilaterally; once incorporated, changing it takes a bilateral modification.[^s3][^s4]
- **The COR cannot change scope.** CORs inspect and document, but they cannot direct the contractor, make commitments or authorize changes.[^s3][^s4]
- **Missed AQLs have consequences.** Results inform the contractor's performance rating, and can lead to corrective action plans, reduced payment, cure notices or show cause letters.[^s3]

## Connections

A QASP **depends on** `kt:performance-work-statement`, since each surveilled item traces to a PWS paragraph and its standard.[^s3] Under a `kt:statement-of-objectives`, the objectives guide the PWS without joining the contract, so surveillance checks the PWS standards, not the SOO.[^s2] It sits under `kt:federal-acquisition-regulation`, in Part 46.[^s1] It differs from `kt:user-acceptance-testing`, which accepts a particular release, because surveillance recurs through the contract at a set frequency.[^s3] A team can build the AQLs into its `kt:definition-of-done` and check them with `kt:apex-testing` and `kt:code-analyzer` before the government does.[^s5] `kt:success-metrics-and-kpis` covers business outcomes, which belong in a QASP only when the PWS sets a measurable standard for them.[^s3]

## Sources
[^s1]: U.S. General Services Administration (Acquisition.gov), "FAR Overhaul - Part 46, Quality Assurance". https://www.acquisition.gov/far-overhaul/far-part-deviation-guide/far-overhaul-part-46 (accessed 2026-12-15)
[^s2]: U.S. Department of the Treasury, "Class Deviation 2026-00001: Revolutionary FAR Overhaul Part 37, Service Contracting". https://www.acquisition.gov/sites/default/files/page_file_uploads/TREASURY_RFO_Deviation_Part-37.pdf (accessed 2026-12-15)
[^s3]: U.S. General Services Administration, Assisted Acquisition Services, "AAS Quality Assurance Surveillance Plan (QASP) Template". https://aas.gsa.gov/assets/pdf_docs/QASP_Template_FINAL_19Sep22.pdf (accessed 2026-12-15)
[^s4]: ASI Government (hosted by NIH NITAAC), "A COR's Guide to the Quality Assurance Surveillance Plan". https://nitaac.nih.gov/sites/default/files/2020-11/CORsGuideToQASP.pdf (accessed 2026-12-15)
[^s5]: 18F, U.S. General Services Administration, "De-risking Guide: Sample Quality Assessment Surveillance Plan (QASP)". https://guides.18f.gov/derisking/qasp (accessed 2026-12-15)
[^s6]: Salesforce, "Salesforce Apex Unit Testing Best Practices and Code Coverage Requirements". https://help.salesforce.com/s/articleView?id=000385650&language=en_US&type=1 (accessed 2026-12-15)
