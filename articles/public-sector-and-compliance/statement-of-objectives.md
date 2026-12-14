---
id: kt:statement-of-objectives
type: ExternalConcept
title: Statement of Objectives
aliases: [SOO, statement of objective]
domain: public-sector-and-compliance
summary: >-
  A short U.S. federal solicitation document, defined in FAR 37.602(c), that states the results an agency needs and
  leaves offerors to propose how to achieve them, usually by writing their own performance work statement. Agencies
  use it to invite competing approaches to Salesforce implementation, modernization and managed-services work.
release: "Winter '27"
status: concept
broader: [kt:federal-acquisition-regulation]
related: [kt:quality-assurance-surveillance-plan, kt:requirements-gathering, kt:public-sector-solutions, kt:non-functional-requirements]
relations:
  - {predicate: alternativeTo, object: kt:performance-work-statement}
  - {predicate: contrastsWith, object: kt:statement-of-work}
sources:
  - id: s1
    title: "FAR 37.602 Performance work statement"
    publisher: U.S. General Services Administration (Acquisition.gov)
    url: https://www.acquisition.gov/far/37.602
    type: government
    accessed: 2026-12-14
  - id: s2
    title: "48 CFR Part 37 Subpart 37.6 — Performance-Based Acquisition"
    publisher: Office of the Federal Register (eCFR)
    url: https://www.ecfr.gov/current/title-48/chapter-1/subchapter-F/part-37/subpart-37.6
    type: government
    accessed: 2026-12-14
  - id: s3
    title: "Respond to a solicitation"
    publisher: U.S. General Services Administration
    url: https://www.gsa.gov/sell-to-government/step-2-compete-for-a-contract/respond-to-a-solicitation
    type: government
    accessed: 2026-12-14
  - id: s4
    title: "14 FAH-2 H-340 The Performance Work Statement (PWS)"
    publisher: U.S. Department of State, Foreign Affairs Handbook
    url: https://fam.state.gov/fam/14FAH02/14FAH020340.html
    type: government
    accessed: 2026-12-14
  - id: s5
    title: "A Practical Guide to Improving Procurement Outcomes with the Right Requirements Document"
    publisher: U.S. Department of Homeland Security
    url: https://dhs.gov/sites/default/files/2025-01/25_0116_cpo_A%20Practical%20Guide%20To%20Improving%20Procurement%20Outcomes%20With%20The%20Right%20Requirements%20%281%29.pdf
    type: government
    accessed: 2026-12-14
created: 2026-12-14
---

# Statement of Objectives

A **statement of objectives (SOO)** is the lightest of the three requirements documents a U.S. federal buyer can put in a solicitation. Instead of describing tasks (a statement of work) or results with measurable standards (a performance work statement), the agency describes the goals it wants met and asks each offeror to propose the approach.[^s5] The FAR lets a performance-based solicitation use either a PWS or an SOO,[^s2] and when an SOO is used, the offeror proposes the PWS that becomes the contract's description of work.[^s1] For a Salesforce partner, an SOO is an invitation to design the solution, the delivery plan and the success measures, and then be held to them.

## What the FAR requires

FAR 37.602(c) sets a short minimum. An SOO must at least state the purpose, the scope or mission, the period and place of performance, background, the performance objectives (the results required), and any operating constraints.[^s1] Offerors use it to develop their PWS, but the SOO itself is not made part of the contract.[^s1] The DHS requirements guide adds that there is no prescribed length; the document should be brief and should avoid detailed instructions on approach.[^s5]

Because offerors write the standards, the FAR also governs evaluation. When offerors propose performance standards in response to an SOO, the agency must evaluate whether those standards meet its needs.[^s2] The government may write the quality assurance surveillance plan itself or require offerors to propose one.[^s2]

## How offerors respond

GSA's vendor guidance says an agency uses an SOO when it is open to a wide range of solutions. The offer must then include a proposed PWS, performance metrics, a measurement plan and a quality assurance plan.[^s3] The State Department's acquisition handbook describes the same flow from the buyer's side. The agency states only outcomes; the contractor lists the tasks it will perform for each outcome. Those tasks are then incorporated into the contract as the PWS.[^s4] The handbook also limits the SOO approach to negotiated acquisitions, where proposals can be compared and discussed, rather than sealed bidding.[^s4]

## When agencies choose it

The DHS guide positions the three documents by how well the government knows the method. An SOW fits when the government has a precise need and the work must mesh with other efforts. A PWS fits services judged on outcomes and standards. An SOO fits when the government wants innovative solutions and flexibility, as with rapid technology change or complex problems.[^s5] The guide still warns that the agency must clearly understand its needs, and should not over-prescribe them.[^s5]

## Practical notes for Salesforce bids

- The proposed PWS is the binding scope, so every assumption about licenses, data migration and integrations must be written into it.[^s1]
- Offer measurable standards, such as case resolution time or availability, that the agency can actually inspect and evaluate.[^s2]
- Expect to submit metrics, a measurement plan and a quality plan alongside the technical approach, not just a solution narrative.[^s3]
- Map each stated objective to proposed tasks; buyers expect tasks listed against each outcome, not a generic platform pitch.[^s4]
- Operating constraints in the SOO, such as hosting or security requirements, bound the design even though the SOO is not part of the contract.[^s1]

## Connections

An SOO sits under `kt:federal-acquisition-regulation`, which defines it in Subpart 37.6.[^s2] It is an **alternative to** a government-written `kt:performance-work-statement`: the solicitation uses one or the other, and under the SOO route the PWS is the offeror's product.[^s1] It **contrasts with** `kt:statement-of-work`, which prescribes tasks and outputs instead of leaving the method open.[^s5] It relates to `kt:quality-assurance-surveillance-plan` because offerors may be asked to propose that plan too.[^s2] Turning broad objectives into a credible PWS is `kt:requirements-gathering` done during the proposal, and the measurable standards often come from `kt:non-functional-requirements`.[^s3] Agencies buying `kt:public-sector-solutions` implementations can use an SOO to compare different delivery approaches.[^s4]

## Sources
[^s1]: U.S. GSA (Acquisition.gov), "FAR 37.602 Performance work statement". https://www.acquisition.gov/far/37.602 (accessed 2026-12-14)
[^s2]: Office of the Federal Register (eCFR), "48 CFR Part 37 Subpart 37.6 — Performance-Based Acquisition". https://www.ecfr.gov/current/title-48/chapter-1/subchapter-F/part-37/subpart-37.6 (accessed 2026-12-14)
[^s3]: U.S. GSA, "Respond to a solicitation". https://www.gsa.gov/sell-to-government/step-2-compete-for-a-contract/respond-to-a-solicitation (accessed 2026-12-14)
[^s4]: U.S. Department of State, "14 FAH-2 H-340 The Performance Work Statement (PWS)". https://fam.state.gov/fam/14FAH02/14FAH020340.html (accessed 2026-12-14)
[^s5]: U.S. Department of Homeland Security, "A Practical Guide to Improving Procurement Outcomes with the Right Requirements Document". https://dhs.gov/sites/default/files/2025-01/25_0116_cpo_A%20Practical%20Guide%20To%20Improving%20Procurement%20Outcomes%20With%20The%20Right%20Requirements%20%281%29.pdf (accessed 2026-12-14)
