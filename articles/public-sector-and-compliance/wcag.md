---
id: kt:wcag
type: ExternalConcept
title: Web Content Accessibility Guidelines (WCAG)
aliases: [WCAG, WCAG 2.2, WCAG 2.1, ISO/IEC 40500]
domain: public-sector-and-compliance
summary: >-
  W3C's technical standard for accessible web content, organized under four principles with testable success
  criteria at levels A, AA and AAA; WCAG 2.2 is the latest version, Salesforce targets WCAG 2.2 AA for its
  products, and customers remain responsible for the accessibility of their own customizations.
release: "Winter '27"
status: concept
broader: [kt:digital-accessibility]
related: [kt:section-508-accessibility, kt:salesforce-lightning-design-system, kt:lightning-web-components, kt:experience-cloud, kt:user-acceptance-testing, kt:non-functional-requirements]
sources:
  - id: s1
    title: "WCAG 2 Overview"
    publisher: W3C Web Accessibility Initiative (WAI)
    url: https://www.w3.org/wai/standards-guidelines/wcag/
    type: standards-body
    accessed: 2026-12-04
  - id: s2
    title: "What's New in WCAG 2.2"
    publisher: W3C Web Accessibility Initiative (WAI)
    url: https://w3.org/WAI/standards-guidelines/wcag/new-in-22/
    type: standards-body
    accessed: 2026-12-04
  - id: s3
    title: "Explainer for W3C Accessibility Guidelines (WCAG) 3.0 (Group Note Draft, 10 September 2026)"
    publisher: W3C Accessibility Guidelines Working Group
    url: https://www.w3.org/TR/2026/DNOTE-wcag-3.0-explainer-20260910/
    type: standards-body
    accessed: 2026-12-04
  - id: s4
    title: "Product Accessibility Status"
    publisher: Salesforce
    url: https://www.salesforce.com/company/legal/508_accessibility
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Base Components Accessibility (Lightning Web Components Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/base-components-accessibility.html
    type: official-docs
    accessed: 2026-12-04
  - id: s6
    title: "Component Accessibility (Lightning Web Components Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/create-components-accessibility.html
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
---

# Web Content Accessibility Guidelines (WCAG)

The Web Content Accessibility Guidelines (WCAG) are the World Wide Web Consortium's standard for making web content usable by people with disabilities. They are written as testable success criteria, each assigned one of three conformance levels: A, AA and AAA.[^s1] Accessibility laws and procurement rules almost always point at WCAG rather than defining their own criteria, so on a Salesforce project it is the yardstick behind requirements such as "the portal must meet WCAG 2.1 AA".[^s1][^s4]

## Structure and versions

WCAG groups its guidelines under four principles: content must be perceivable, operable, understandable and robust.[^s1] Under each guideline sit the success criteria that testers actually check, and each criterion's level (A, AA or AAA) says how demanding it is. Salesforce's own product target, like most requirements seen on Salesforce projects, is stated at Level AA.[^s1][^s4]

There are three published WCAG 2 versions. WCAG 2.0 came out on 11 December 2008 with 12 guidelines; WCAG 2.1 followed on 5 June 2018, adding one guideline and 17 success criteria; and WCAG 2.2 was published on 5 October 2023, adding nine more success criteria for a total of 13 guidelines.[^s1] The versions are designed to be backward compatible: content that conforms to 2.2 also conforms to 2.1 and 2.0, because later versions add criteria rather than changing existing ones. The one exception is 4.1.1 Parsing, which 2.2 treats as obsolete and removes.[^s1][^s2] W3C says 2.2 does not supersede 2.1, but it encourages teams to use the latest version.[^s1] WCAG 2.2 is also an ISO standard, ISO/IEC 40500:2025, and the 2026 edition of the European standard EN 301 549 uses WCAG 2.2.[^s1]

The nine criteria added in 2.2 matter for Salesforce UIs because several target common form and navigation patterns:[^s2]

- Focus Not Obscured (Minimum), AA: when an item gets keyboard focus it must stay at least partially visible, a check that sticky headers and docked panels often fail.[^s2]
- Dragging Movements and Target Size (Minimum), both AA: any dragging action needs a simple pointer alternative, and targets must be at least 24 by 24 CSS pixels or have enough spacing around them.[^s2]
- Consistent Help and Redundant Entry, both A: help appears in the same place across pages, and users are not asked for the same information twice in one session, which matters for long screen flows.[^s2]
- Accessible Authentication (Minimum), AA: logging in must not require people to solve, recall or transcribe something, which bears on login pages and verification codes.[^s2]
- Focus Not Obscured (Enhanced), Focus Appearance and Accessible Authentication (Enhanced) are the remaining three, all at Level AAA.[^s2]

## WCAG 3 is still a draft

W3C's Accessibility Guidelines Working Group is drafting WCAG 3 as a successor, and its September 2026 explainer stresses that WCAG 3 does not deprecate WCAG 2.[^s3] The draft replaces success criteria with plain-language outcome-based guidelines, splits requirements into mandatory core requirements and optional supplemental ones, and allows documented process assertions in reporting tiers above the baseline.[^s3] Because it is still a working draft, practitioners should keep writing requirements and test plans against WCAG 2.x.[^s1][^s3]

## WCAG on the Salesforce platform

Salesforce says it strives for WCAG 2.2 AA conformance in its products, and it documents results in Accessibility Conformance Reports produced on the International edition of the VPAT, which also maps to the Revised 508 Standards and EN 301 549.[^s4] Procurement and public-sector teams ask for these reports during vendor evaluation, and the reports list per-criterion results, including known gaps, for each product and release.[^s4]

For custom development, Lightning base components ship accessible markup from the Salesforce Lightning Design System and follow W3C's ARIA Authoring Practices for keyboard behavior, roles and states; SLDS colors meet or exceed WCAG 2.1 AA contrast requirements.[^s5] The Lightning Web Components guide recommends following WCAG, reaching for a base component first, and otherwise building from an SLDS blueprint while handling accessibility attributes and focus yourself.[^s6] The gotcha is that platform conformance does not carry over automatically: custom components, custom CSS, Experience Cloud themes and images without alternative text can all fail criteria that the standard components pass, so WCAG checks belong in non-functional requirements and in user acceptance testing.[^s5][^s6]

## Connections

WCAG is the measurable core of digital accessibility (`kt:digital-accessibility`), its broader concept.[^s1] Section 508 (`kt:section-508-accessibility`) incorporates WCAG for US federal ICT, and Salesforce's conformance reports cover both.[^s4] Inside an org, conformance is mostly won or lost in the Salesforce Lightning Design System (`kt:salesforce-lightning-design-system`) and Lightning Web Components (`kt:lightning-web-components`), and on public Experience Cloud (`kt:experience-cloud`) sites.[^s5][^s6] Projects capture a target level as a non-functional requirement (`kt:non-functional-requirements`) and verify it during user acceptance testing (`kt:user-acceptance-testing`).[^s1][^s6]

## Sources
[^s1]: W3C Web Accessibility Initiative, "WCAG 2 Overview". https://www.w3.org/wai/standards-guidelines/wcag/ (accessed 2026-12-04)
[^s2]: W3C Web Accessibility Initiative, "What's New in WCAG 2.2". https://w3.org/WAI/standards-guidelines/wcag/new-in-22/ (accessed 2026-12-04)
[^s3]: W3C Accessibility Guidelines Working Group, "Explainer for W3C Accessibility Guidelines (WCAG) 3.0", Group Note Draft, 10 September 2026. https://www.w3.org/TR/2026/DNOTE-wcag-3.0-explainer-20260910/ (accessed 2026-12-04)
[^s4]: Salesforce, "Product Accessibility Status". https://www.salesforce.com/company/legal/508_accessibility (accessed 2026-12-04)
[^s5]: Salesforce Developers, "Base Components Accessibility", Lightning Web Components Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/base-components-accessibility.html (accessed 2026-12-04)
[^s6]: Salesforce Developers, "Component Accessibility", Lightning Web Components Developer Guide. https://developer.salesforce.com/docs/platform/lwc/guide/create-components-accessibility.html (accessed 2026-12-04)
