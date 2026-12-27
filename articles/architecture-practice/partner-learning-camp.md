---
id: kt:partner-learning-camp
type: Product
title: Partner Learning Camp
aliases: [PLC, Salesforce Partner Learning Camp, Trailhead for Partners]
domain: architecture-practice
summary: >-
  Salesforce's private, partner-only learning platform, reached from the Learn tab of the Salesforce Partner
  Community, that hosts on-demand courses, sales and technical enablement and event registration for consulting and
  ISV partner staff, and long served as the home of Accredited Professional exam preparation.
release: "Winter '27"
status: current
broader: [kt:salesforce-ecosystem]
related: [kt:trailhead, kt:salesforce-certification-program, kt:agentforce-financial-services-accredited-professional, kt:public-sector-solutions-consultant-certification, kt:trailblazer-community]
relations:
  - {predicate: dependsOn, object: kt:salesforce-partner-community}
  - {predicate: partOf, object: kt:salesforce-partner-program}
  - {predicate: contrastsWith, object: kt:trailhead}
  - {predicate: enables, object: kt:salesforce-certification-program}
sources:
  - id: s1
    title: "Guide to Navigating Salesforce Partner Community (Salesforce Partner Community module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_tour
    type: official-learning
    accessed: 2026-12-27
  - id: s2
    title: "Level up as a Salesforce Partner"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/level-up-salesforce-partner/
    type: official-blog
    accessed: 2026-12-27
  - id: s3
    title: "Accredited Professional Certifications"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/credentials/accreditedprofessionaloverview
    type: official-learning
    accessed: 2026-12-27
  - id: s4
    title: "Trailhead for Partners: Walking Deck (April 2020)"
    publisher: Salesforce Partner Community
    url: https://partners.salesforce.com/s/TrailheadforPartnersPCWalkingDeck.pdf
    type: official-learning
    accessed: 2026-12-27
  - id: s5
    title: "Salesforce Accredited Professionals Credentials Move to WebAssessor Platform"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforce-accredited-professionals-credentials-move-to-webassessor-platform/
    type: news
    accessed: 2026-12-27
  - id: s6
    title: "Join & Enhance Your Salesforce Partner Experience (Salesforce Partner Community module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_connect
    type: official-learning
    accessed: 2026-12-27
created: 2026-12-27
---

# Partner Learning Camp

**Partner Learning Camp (PLC)** is Salesforce's learning platform for the employees of its consulting and ISV
partners. Trailhead's Partner Community module describes it as the destination for everything related to partner
learning, and Salesforce's partner blog calls it the primary learning destination for partners.[^s1][^s2] Unlike
Trailhead, which anyone can use, PLC sits behind the gated Salesforce Partner Community.[^s4][^s6]

## How it works

PLC is reached from inside the Partner Community: from the community's landing page, a partner user opens the
**Learn** tab and chooses **Start Learning**.[^s1] Getting there therefore depends on Partner Community access,
which Trailhead describes as a portal built and maintained for Salesforce partners, mostly gated, and joined
through partners.salesforce.com with a Trailblazer profile and a login tied to the partner's company.[^s6] A 2020
Salesforce partner deck put the rule plainly: anyone with Partner Community access also has PLC, at no charge,
and the curriculum is meant for partners of every size and type, both consulting and ISV.[^s4]

The content is enablement rather than public self-study. Salesforce's partner blog lists on-demand courses,
webinars and a multi-session Sales Kickstart programme hosted in PLC, and says technical training reaches partners
through Trailhead, Trailhead Academy, Salesforce credentials and PLC together.[^s2] The 2020 deck positioned PLC as
complementing Trailhead with material made exclusively for partners.[^s4]

## Role in Accredited Professional credentials

Trailhead presents **Accredited Professional (AP)** credentials as a way to build product expertise for Salesforce
partners, and its catalogue lists eight current AP exams with codes, for example AP-208 for Financial Services
Cloud and AP-213 for Manufacturing Cloud.[^s3] AP exams were historically taken through PLC. Salesforce moved
them into its main certification programme, available on Webassessor from October 16, 2024, after retiring a set
of AP exams on October 7, 2024.[^s5] Those retired accreditations stayed valid for two years, to October 7, 2026,
and the training material for them remained in PLC.[^s5] Since the move, AP credentials follow the same
maintenance process as Salesforce certifications.[^s5] PLC itself continued as a course library; Salesforce Ben
reported more than 1,500 on-demand courses at the time of the move.[^s5]

## Limits and gotchas

- **Not public.** PLC is private to partners, so PLC achievements do not appear on a public Trailhead profile, although public Trailhead achievements do show inside PLC.[^s4]
- **Access is managed by the partner firm.** Users join through the Partner Community, where some areas, such as the Trailblazer Scorecard, need a permission that a firm admin assigns.[^s1][^s6]
- **Not the exam venue for APs any more.** Plan AP exams through the certification programme; use PLC for preparation and enablement.[^s3][^s5]
- **Figures date quickly.** Course counts and programme names in partner material change often, so check current pages before quoting them.[^s4][^s5]

## When to use it (and when not)

For a partner architect or delivery lead, PLC is the place for partner-only product enablement, sales readiness
and AP preparation, alongside the public modules and trails on Trailhead.[^s2][^s4] For skills that customers and
individuals also need, or for badges that should show publicly, Trailhead is the better home.[^s4] For formal,
proctored credentials, the Salesforce certification programme now handles registration and maintenance, including
for APs.[^s3][^s5]

## Connections

PLC is **part of** the Salesforce partner programme (`kt:salesforce-partner-program`) and **depends on** the
Salesforce Partner Community (`kt:salesforce-partner-community`), the gated portal through whose Learn tab it is
opened.[^s1][^s6] It **contrasts with** and complements Trailhead (`kt:trailhead`): one is public, the other
partner-only.[^s4] It **enables** the Salesforce certification programme (`kt:salesforce-certification-program`)
by preparing partners for Accredited Professional exams, such as the Agentforce Financial Services AP
(`kt:agentforce-financial-services-accredited-professional`) and the former Public Sector Solutions AP, now a full
certification (`kt:public-sector-solutions-consultant-certification`).[^s3][^s5] It sits in the wider Salesforce
ecosystem (`kt:salesforce-ecosystem`) next to the open Trailblazer Community (`kt:trailblazer-community`).[^s2]

## Sources
[^s1]: Trailhead, "Guide to Navigating Salesforce Partner Community". https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_tour (accessed 2026-12-27)
[^s2]: Salesforce, "Level up as a Salesforce Partner". https://www.salesforce.com/blog/level-up-salesforce-partner/ (accessed 2026-12-27)
[^s3]: Trailhead, "Accredited Professional Certifications". https://trailhead.salesforce.com/credentials/accreditedprofessionaloverview (accessed 2026-12-27)
[^s4]: Salesforce Partner Community, "Trailhead for Partners: Walking Deck" (April 2020). https://partners.salesforce.com/s/TrailheadforPartnersPCWalkingDeck.pdf (accessed 2026-12-27)
[^s5]: Salesforce Ben, "Salesforce Accredited Professionals Credentials Move to WebAssessor Platform". https://www.salesforceben.com/salesforce-accredited-professionals-credentials-move-to-webassessor-platform/ (accessed 2026-12-27)
[^s6]: Trailhead, "Join & Enhance Your Salesforce Partner Experience". https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_connect (accessed 2026-12-27)
