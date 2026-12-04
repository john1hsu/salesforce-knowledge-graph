---
id: kt:european-accessibility-act
type: ExternalConcept
title: European Accessibility Act
aliases: [EAA, Directive (EU) 2019/882, EU Accessibility Act, European Accessibility Act 2025]
domain: public-sector-and-compliance
summary: >-
  Directive (EU) 2019/882, the EU law that sets common accessibility requirements for listed consumer products and
  services, including e-commerce, consumer banking, electronic communications, e-books and passenger transport
  websites and apps; it applies from 28 June 2025, exempts microenterprises providing services, and reaches any
  Salesforce customer that delivers those services to consumers in the EU through Experience Cloud, Commerce Cloud,
  marketing email or agent channels.
release: "Winter '27"
status: concept
broader: [kt:digital-accessibility, kt:governance-risk-and-compliance]
related: [kt:wcag, kt:experience-cloud, kt:commerce-cloud, kt:marketing-cloud-engagement, kt:nis2-directive]
relations:
  - {predicate: contrastsWith, object: kt:section-508-accessibility}
  - {predicate: dependsOn, object: kt:en-301-549}
sources:
  - id: s1
    title: "Accessibility of goods and services"
    publisher: Council of the European Union
    url: https://www.consilium.europa.eu/en/policies/accessibility-goods-services/
    type: government
    accessed: 2026-12-04
  - id: s2
    title: "Directive (EU) 2019/882, Chapter I: General provisions (Articles 1–3)"
    publisher: legislation.gov.uk (The National Archives)
    url: https://www.legislation.gov.uk/eudr/2019/882/chapter/I/data.htm
    type: government
    accessed: 2026-12-04
  - id: s3
    title: "Directive (EU) 2019/882, Chapter II: Accessibility requirements and free movement (Articles 4–6)"
    publisher: legislation.gov.uk (The National Archives)
    url: https://www.legislation.gov.uk/eudr/2019/882/chapter/II/data.htm
    type: government
    accessed: 2026-12-04
  - id: s4
    title: "European accessibility act (EAA)"
    publisher: European Commission
    url: https://commission.europa.eu/strategy-and-policy/policies/justice-and-fundamental-rights/disability/european-accessibility-act-eaa_en?prefLang=en
    type: government
    accessed: 2026-12-04
  - id: s5
    title: "EN 301 549 V3: the harmonized European Standard for ICT Accessibility"
    publisher: ETSI
    url: https://www.etsi.org/human-factors-accessibility/en-301-549-v3-the-harmonized-european-standard-for-ict-accessibility
    type: standards-body
    accessed: 2026-12-04
  - id: s6
    title: "Product Accessibility Status"
    publisher: Salesforce
    url: https://salesforce.com/company/legal/508_accessibility/
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
---

# European Accessibility Act

The European Accessibility Act (EAA) is Directive (EU) 2019/882 on the accessibility requirements for products and services. Its aim is to improve the EU internal market by replacing divergent national accessibility rules with one common set of requirements for a defined list of consumer products and services.[^s4] The Council adopted it on 9 April 2019, it entered into force in June 2019, and it has applied since 28 June 2025.[^s1] Member States had to transpose it into national law by June 2022, so in practice obligations come from national acts that implement it.[^s4]

For Salesforce practitioners the EAA matters because several of the covered services, especially e-commerce, consumer banking and transport booking, are routinely built on Salesforce. That includes storefronts, customer portals, self-service sites, transactional email and chat or agent channels.[^s2]

## Scope

The directive splits its scope into products and services. Covered products are those placed on the market after 28 June 2025:[^s2]

- consumer general-purpose computers and their operating systems;[^s2]
- self-service terminals such as payment terminals, ATMs, ticketing and check-in machines and some interactive information kiosks;[^s2]
- consumer terminal equipment used for electronic communications or audiovisual media services, and e-readers.[^s2]

Covered services are those provided to consumers after 28 June 2025:[^s2]

- electronic communications services and services giving access to audiovisual media;[^s2]
- elements of air, bus, rail and waterborne passenger transport: websites, mobile apps, e-tickets, travel information and self-service terminals;[^s2]
- consumer banking services, e-books with their dedicated software, and e-commerce services.[^s2]

Answering emergency communications to the single European number 112 is also covered.[^s2] Some website and app content is carved out, for example pre-recorded time-based media and office files published before 28 June 2025, content in archives, and certain third-party content.[^s2] Only consumers count: a consumer is a natural person acting outside their trade or profession, so purely B2B services are outside the services scope.[^s2]

## Obligations and exemptions

Member States must ensure that economic operators place on the market only products, and provide only services, that meet the accessibility requirements in the directive's Annex I. Different sections of that annex apply to products, self-service terminals and services.[^s3] Microenterprises that provide services are exempt from the services requirements. A microenterprise employs fewer than 10 persons and has an annual turnover or balance-sheet total of no more than EUR 2 million.[^s3][^s2] Member States must give microenterprises guidelines and tools.[^s3] The directive is a single-market measure, so a Member State may not block a compliant product or service on accessibility grounds.[^s3]

The directive sets the accessibility outcomes; conformity is normally shown through harmonised European standards. The main standard for ICT is EN 301 549, *Accessibility requirements for ICT products and services*, developed jointly by CEN, CENELEC and ETSI.[^s5] Version 3.2.1 (2021) is harmonised under the public-sector Web Accessibility Directive (EU) 2016/2102. ETSI says it plans to revise the standard under Commission Mandate 587 so that it also supports the EAA.[^s5] Until an EAA-harmonised version exists, the current EN 301 549 is the closest available benchmark.

## Salesforce implications

Salesforce states that it designs its products to WCAG, the Revised Section 508 Standards and EN 301 549, and it aims for WCAG 2.2 AA conformance.[^s6] It publishes Accessibility Conformance Reports based on the international edition of the VPAT, and it notes that a posted report is not contractual unless a contract says so.[^s6] Those reports cover the standard product. Under the EAA, the obligation sits with the economic operator providing the covered service, which is usually the Salesforce customer.[^s3] Custom Lightning Web Components, Experience Cloud themes, storefront templates, email templates and bot conversation designs therefore have to be tested by the implementer. Salesforce also says that accessibility features in Salesforce Classic are no longer maintained, which is another reason to build consumer-facing work on Lightning.[^s6]

## Connections

The EAA is the EU legal form of digital accessibility (`kt:digital-accessibility`) and a governance, risk and compliance obligation (`kt:governance-risk-and-compliance`).[^s4] It `dependsOn` EN 301 549 (`kt:en-301-549`) as its technical benchmark,[^s5] and Salesforce maps its own conformance work to WCAG (`kt:wcag`) alongside EN 301 549.[^s6] It `contrastsWith` Section 508 (`kt:section-508-accessibility`): Section 508 governs US federal ICT, whereas the EAA regulates private-sector consumer products and services. Salesforce reports conformance with both in the same reports.[^s6][^s2] The Salesforce surfaces most often in scope are Experience Cloud sites (`kt:experience-cloud`), Commerce Cloud storefronts (`kt:commerce-cloud`) and Marketing Cloud Engagement email (`kt:marketing-cloud-engagement`), because e-commerce, banking and transport services reach consumers through them.[^s2] Like the NIS2 Directive (`kt:nis2-directive`), it is an EU directive that each Member State transposes, so national variations need checking.[^s4]

## Sources

[^s1]: Council of the European Union, "Accessibility of goods and services". https://www.consilium.europa.eu/en/policies/accessibility-goods-services/ (accessed 2026-12-04)
[^s2]: legislation.gov.uk, "Directive (EU) 2019/882, Chapter I: General provisions". https://www.legislation.gov.uk/eudr/2019/882/chapter/I/data.htm (accessed 2026-12-04)
[^s3]: legislation.gov.uk, "Directive (EU) 2019/882, Chapter II: Accessibility requirements and free movement". https://www.legislation.gov.uk/eudr/2019/882/chapter/II/data.htm (accessed 2026-12-04)
[^s4]: European Commission, "European accessibility act (EAA)". https://commission.europa.eu/strategy-and-policy/policies/justice-and-fundamental-rights/disability/european-accessibility-act-eaa_en?prefLang=en (accessed 2026-12-04)
[^s5]: ETSI, "EN 301 549 V3: the harmonized European Standard for ICT Accessibility". https://www.etsi.org/human-factors-accessibility/en-301-549-v3-the-harmonized-european-standard-for-ict-accessibility (accessed 2026-12-04)
[^s6]: Salesforce, "Product Accessibility Status". https://salesforce.com/company/legal/508_accessibility/ (accessed 2026-12-04)
