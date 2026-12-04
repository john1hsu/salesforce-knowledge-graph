---
id: kt:digital-accessibility
type: ExternalConcept
title: Digital Accessibility
aliases: [web accessibility, a11y, accessible design, ICT accessibility]
domain: public-sector-and-compliance
summary: >-
  The practice of designing and building websites, apps and other digital tools so that people with disabilities
  can perceive, understand, navigate and interact with them; it is measured against W3C's WCAG and is a legal
  requirement for many public-sector and commercial Salesforce implementations.
release: "Winter '27"
status: concept
broader: [kt:governance-risk-and-compliance]
related: [kt:section-508-accessibility, kt:european-accessibility-act, kt:salesforce-lightning-design-system, kt:lightning-web-components, kt:experience-cloud]
relations:
  - {predicate: dependsOn, object: kt:wcag}
  - {predicate: hasPart, object: kt:section-508-accessibility}
sources:
  - id: s1
    title: "Introduction to Web Accessibility"
    publisher: W3C Web Accessibility Initiative (WAI)
    url: https://www.w3.org/WAI/fundamentals/accessibility-intro/?a=WVGE6EWG
    type: standards-body
    accessed: 2026-12-04
  - id: s2
    title: "Accessibility Basics: Learn About Accessibility"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/accessibility-basics/learn-about-accessibility
    type: official-learning
    accessed: 2026-12-04
  - id: s3
    title: "Accessible Salesforce Customizations: Explore Digital Accessibility Business Value and Technical Basics"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/accessible-salesforce-customizations/explore-digital-accessibility-business-value-and-technical-basics
    type: official-learning
    accessed: 2026-12-04
  - id: s4
    title: "Fact Sheet: New Rule on the Accessibility of Web Content and Mobile Apps Provided by State and Local Governments"
    publisher: U.S. Department of Justice (ADA.gov)
    url: https://www.ada.gov/resources/2024-03-08-web-rule/
    type: government
    accessed: 2026-12-04
  - id: s5
    title: "Extension of Compliance Dates for Nondiscrimination on the Basis of Disability; Accessibility of Web Information and Services of State and Local Government Entities (Interim Final Rule)"
    publisher: U.S. Department of Justice, Federal Register Vol. 91 No. 75
    url: https://www.govinfo.gov/content/pkg/FR-2026-04-20/html/2026-07663.htm
    type: government
    accessed: 2026-12-04
  - id: s6
    title: "The EAA comes into effect in June 2025. Are you ready?"
    publisher: AccessibleEU (European Commission, DG Justice and Consumers)
    url: https://accessible-eu-centre.ec.europa.eu/content-corner/news/eaa-comes-effect-june-2025-are-you-ready-2025-01-31_en
    type: government
    accessed: 2026-12-04
created: 2026-12-04
---

# Digital Accessibility

Digital accessibility means websites, tools and technologies are designed and coded so that people with disabilities can use them: perceive, understand, navigate and interact with them, and contribute content of their own.[^s1] W3C's Web Accessibility Initiative groups the disabilities involved as auditory, cognitive, neurological, physical, speech and visual, and points out that the same design choices also help older users, people with temporary injuries, people in situational limits such as bright sunlight or a quiet office, and people on small screens or slow connections.[^s1] Trailhead frames the goal as an equivalent experience for every user, achieved by writing code that assistive technology can read and navigate.[^s3]

For a Salesforce practitioner this is not a niche concern. Trailhead cites US government data that more than 70 million US adults report a disability, over a quarter of the adult population, so an inaccessible org or portal excludes a large share of customers and employees.[^s3]

## Principles and standards

The working standard is W3C's Web Content Accessibility Guidelines (WCAG). Its success criteria are organized under four principles, usually abbreviated POUR: content must be perceivable, operable, understandable and robust enough to work across user agents including assistive technology.[^s2] WAI notes that WCAG 2.2 is also published as the international standard ISO/IEC 40500, and that companion specifications such as ARIA cover rich web applications.[^s1]

Concrete WCAG 2.2 checks that Trailhead highlights for Salesforce customizers include:

- Every function reachable by keyboard alone (Tab and arrow keys to move, Enter or Space to act), with focus never trapped.[^s3]
- A visible focus indicator with enough contrast, and semantic headings 1 to 6 used in order without skipping levels.[^s3]
- Contrast of at least 4.5:1 for normal text and 3:1 for large text and meaningful graphics such as icons and input borders.[^s3]
- Alt text that conveys an image's purpose, and an empty alt attribute for purely decorative images.[^s3]

## The legal landscape

Accessibility is a legal requirement in many jurisdictions, which is why it appears in public-sector requirements and procurement documents.[^s1] Trailhead summarizes the main US milestones (the Rehabilitation Act's Sections 504 and 508 and the Americans with Disabilities Act) and international laws in the EU, Japan and Brazil.[^s2] Three rules matter most in current Salesforce deals:

- **US federal**: Section 508 governs ICT that federal agencies build or buy (see `kt:section-508-accessibility`).[^s2]
- **US state and local government**: the Department of Justice's 2024 ADA Title II rule makes WCAG 2.1 Level AA the technical standard for state and local government web content and mobile apps, with exceptions such as archived content and some preexisting documents.[^s4] An interim final rule effective April 20, 2026 pushed compliance back one year: April 26, 2027 for entities serving 50,000 or more people, and April 26, 2028 for smaller entities and special districts.[^s5][^s4]
- **European Union**: the European Accessibility Act has applied since 28 June 2025 and covers products and services such as computers, smartphones, ticketing machines, websites and mobile apps, with penalties for non-compliance.[^s6]

## How it plays out on Salesforce

Salesforce treats accessibility as a product commitment: a dedicated accessibility team in its user-experience organization and an Office of Accessibility consult on products, and its practice follows WCAG.[^s2] Trailhead is explicit, though, that the platform only supplies the foundation; customizations built without accessibility in mind can reintroduce barriers, so admins and developers own the result for their own pages, components and sites.[^s3]

The practical gotcha is testing. WAI warns that automated checkers help but cannot by themselves decide whether a site conforms, so knowledgeable human review is needed, and problems cost less when caught early in the build.[^s1] Trailhead's toolkit for customizers is the browser DevTools accessibility pane, which shows the name and role a screen reader will announce, plus a contrast checker.[^s3] Plan keyboard-only and screen-reader passes into user acceptance testing rather than leaving them to a late audit.[^s1]

## Connections

Digital accessibility is a compliance obligation, so it sits under governance, risk and compliance (`kt:governance-risk-and-compliance`), and it `dependsOn` WCAG (`kt:wcag`), which supplies the measurable criteria.[^s1] Section 508 (`kt:section-508-accessibility`) is its US federal procurement form and the European Accessibility Act (`kt:european-accessibility-act`) its EU counterpart.[^s6] Inside an org, the work lands on the Salesforce Lightning Design System (`kt:salesforce-lightning-design-system`) and Lightning Web Components (`kt:lightning-web-components`) that developers build with, and on public-facing Experience Cloud (`kt:experience-cloud`) sites, where state and local government rules apply most directly.[^s4][^s3]

## Sources
[^s1]: W3C Web Accessibility Initiative, "Introduction to Web Accessibility". https://www.w3.org/WAI/fundamentals/accessibility-intro/?a=WVGE6EWG (accessed 2026-12-04)
[^s2]: Salesforce Trailhead, "Accessibility Basics: Learn About Accessibility". https://trailhead.salesforce.com/content/learn/modules/accessibility-basics/learn-about-accessibility (accessed 2026-12-04)
[^s3]: Salesforce Trailhead, "Accessible Salesforce Customizations: Explore Digital Accessibility Business Value and Technical Basics". https://trailhead.salesforce.com/content/learn/modules/accessible-salesforce-customizations/explore-digital-accessibility-business-value-and-technical-basics (accessed 2026-12-04)
[^s4]: U.S. Department of Justice, "Fact Sheet: New Rule on the Accessibility of Web Content and Mobile Apps Provided by State and Local Governments". https://www.ada.gov/resources/2024-03-08-web-rule/ (accessed 2026-12-04)
[^s5]: U.S. Department of Justice, "Extension of Compliance Dates ... Accessibility of Web Information and Services of State and Local Government Entities", Federal Register 91(75), April 20, 2026. https://www.govinfo.gov/content/pkg/FR-2026-04-20/html/2026-07663.htm (accessed 2026-12-04)
[^s6]: AccessibleEU (European Commission), "The EAA comes into effect in June 2025. Are you ready?". https://accessible-eu-centre.ec.europa.eu/content-corner/news/eaa-comes-effect-june-2025-are-you-ready-2025-01-31_en (accessed 2026-12-04)
