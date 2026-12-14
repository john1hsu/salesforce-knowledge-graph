---
id: kt:federal-acquisition-regulation
type: ExternalConcept
title: Federal Acquisition Regulation
aliases: [FAR, FAR System, 48 CFR Chapter 1, Revolutionary FAR Overhaul, RFO]
domain: public-sector-and-compliance
summary: >-
  The primary U.S. regulation governing how executive agencies buy products and services, issued jointly by DoD,
  GSA and NASA as Chapter 1 of Title 48 of the Code of Federal Regulations. It sets the rules, clauses and
  contract documents (commercial buying under Part 12, accessibility under Subpart 39.2, performance work
  statements under 37.602) that shape every federal purchase of Salesforce licenses and services.
release: "Winter '27"
status: concept
broader: [kt:government-procurement]
related: [kt:public-sector-solutions, kt:fedramp, kt:cmmc]
relations:
  - {predicate: hasPart, object: kt:performance-work-statement}
  - {predicate: hasPart, object: kt:statement-of-objectives}
  - {predicate: dependsOn, object: kt:section-508-accessibility}
sources:
  - id: s1
    title: "FAR Subpart 1.1 - Purpose, Authority, Issuance"
    publisher: U.S. General Services Administration (Acquisition.gov)
    url: https://www.acquisition.gov/far/subpart-1.1
    type: government
    accessed: 2026-12-14
  - id: s2
    title: "FAR Part 1 - Federal Acquisition Regulations System"
    publisher: U.S. General Services Administration (Acquisition.gov)
    url: https://www.acquisition.gov/far/part-1
    type: government
    accessed: 2026-12-14
  - id: s3
    title: "FAR Part 12 - Acquisition of Commercial Products and Commercial Services"
    publisher: U.S. General Services Administration (Acquisition.gov)
    url: https://acquisition.gov/far/part-12
    type: government
    accessed: 2026-12-14
  - id: s4
    title: "Revolutionary FAR Overhaul"
    publisher: U.S. General Services Administration (Acquisition.gov)
    url: https://www.acquisition.gov/index.php/far-overhaul
    type: government
    accessed: 2026-12-14
  - id: s5
    title: "OMB Advances Revolutionary FAR Overhaul with Formal Publication of Regulatory Changes"
    publisher: The White House
    url: https://www.whitehouse.gov/release/2026/06/omb-advances-revolutionary-far-overhaul-with-formal-publication-of-regulatory-changes
    type: government
    accessed: 2026-12-14
  - id: s6
    title: "FAR 37.602 Performance Work Statement"
    publisher: U.S. General Services Administration (Acquisition.gov)
    url: https://www.acquisition.gov/far/37.602
    type: government
    accessed: 2026-12-14
created: 2026-12-14
---

# Federal Acquisition Regulation

The **Federal Acquisition Regulation (FAR)** is the rulebook for how U.S. executive agencies acquire goods and services. FAR 1.101 sets up the FAR System to codify and publish uniform acquisition policies and procedures for all executive agencies; the FAR is the primary document, and agency regulations implement or supplement it.[^s1] The Secretary of Defense, the Administrator of General Services and the NASA Administrator prescribe it jointly under their own statutory authorities, and it is developed under 41 U.S.C. chapter 13, which creates the acquisition councils.[^s1] It applies to all acquisitions as Part 2 defines them unless something is expressly excluded.[^s1]

For Salesforce practitioners, the FAR matters because every federal purchase of licenses, implementation services or managed services runs through it. It decides which documents a buyer issues, which clauses land in the contract, and which policies, such as accessibility, the delivered solution must meet.[^s3][^s6]

## How it is organized

The FAR is published in the daily Federal Register, compiled in the Code of Federal Regulations, and kept as a separate edition on Acquisition.gov. It is Chapter 1 of Title 48 of the CFR, and the later chapters hold agency acquisition regulations.[^s1] The text is divided into subchapters, parts, subparts, sections and subsections. In a citation such as 9.106-4(d), the digits before the decimal give the part, the digits after it give the subpart and section, and the number after the dash is the subsection.[^s1][^s2]

Part 1 explains how the system is maintained. Subpart 1.3 lets agency heads issue supplements that implement or add to the FAR without repeating or contradicting it, and those supplements must also be published in the Federal Register and codified in Title 48.[^s2] Subpart 1.4 covers deviations. An individual deviation affects one contract action and a class deviation affects more than one, and both are allowed unless law, executive order or regulation forbids them.[^s2] The guiding principles in 1.102 aim at delivering the best-value product or service on time while keeping the public's trust. They also name customer satisfaction, low administrative cost, integrity and fairness, and meeting public policy goals.[^s1]

## Parts that shape a Salesforce buy

- **Part 12, commercial buying.** Agencies must do market research and acquire commercial products and services when those meet their needs (12.101).[^s3]
- **12.212, commercial software.** Commercial software is acquired under the licenses customarily offered to the public, as far as they fit federal law and the government's needs.[^s3]
- **Accessibility.** Part 12 requirements documents must name the ICT accessibility standards at 36 CFR 1194.1, citing Subpart 39.2.[^s3]
- **37.602, performance work statements.** Agencies describe services by required results rather than by method or labor hours, with measurable performance standards.[^s6]
- **Statements of objectives.** A government statement of objectives can ask offerors to propose the PWS; the SOO itself does not become part of the contract.[^s6]

## The Revolutionary FAR Overhaul

Acquisition.gov calls the **Revolutionary FAR Overhaul (RFO)** the first comprehensive overhaul of the FAR. OFPP and the FAR Council lead it under the executive order "Restoring Common Sense to Federal Procurement."[^s4] Its goals are to bring the FAR back to its statutory basis, rewrite it in plain language, drop most rules that no statute requires, and move non-regulatory guidance into buying guides.[^s4] Agencies first applied the changes through temporary class deviations. On June 25, 2026, OMB announced the first of three sets of proposed rules, covering 17 FAR parts.[^s5] That package adds a sunset process that reviews rules at least every four years, and the FAR Council plans two more packages.[^s5] The RFO version of Part 12 is restructured: commercial software moves from 12.212 to 12.107, and a new subpart covers micro-purchases.[^s3][^s4] Until the formal rules are final, practitioners should check both the FAR text in effect and their agency's deviations.[^s2][^s4]

## Connections

The FAR sits under `kt:government-procurement` as the core regulation for U.S. federal buying. It **has parts** `kt:performance-work-statement` and `kt:statement-of-objectives`, the outcome-based requirement documents defined in FAR 37.602.[^s6] It **depends on** `kt:section-508-accessibility` because requirements documents must name the ICT accessibility standards at 36 CFR 1194.1, the Section 508 standards.[^s3] It relates to `kt:public-sector-solutions`, Salesforce's government offering, which agencies buy as a commercial product under Part 12.[^s3] It also relates to `kt:fedramp` and `kt:cmmc`, cloud and contractor security programs that agencies apply alongside FAR contract terms, with DoD adding its own supplement under the Subpart 1.3 authority.[^s2]

## Sources

[^s1]: U.S. General Services Administration (Acquisition.gov), "FAR Subpart 1.1 - Purpose, Authority, Issuance". https://www.acquisition.gov/far/subpart-1.1 (accessed 2026-12-14)
[^s2]: U.S. General Services Administration (Acquisition.gov), "FAR Part 1 - Federal Acquisition Regulations System". https://www.acquisition.gov/far/part-1 (accessed 2026-12-14)
[^s3]: U.S. General Services Administration (Acquisition.gov), "FAR Part 12 - Acquisition of Commercial Products and Commercial Services". https://acquisition.gov/far/part-12 (accessed 2026-12-14)
[^s4]: U.S. General Services Administration (Acquisition.gov), "Revolutionary FAR Overhaul". https://www.acquisition.gov/index.php/far-overhaul (accessed 2026-12-14)
[^s5]: The White House, "OMB Advances Revolutionary FAR Overhaul with Formal Publication of Regulatory Changes". https://www.whitehouse.gov/release/2026/06/omb-advances-revolutionary-far-overhaul-with-formal-publication-of-regulatory-changes (accessed 2026-12-14)
[^s6]: U.S. General Services Administration (Acquisition.gov), "FAR 37.602 Performance Work Statement". https://www.acquisition.gov/far/37.602 (accessed 2026-12-14)
