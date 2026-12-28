---
id: kt:salesforce-ecosystem
type: Concept
title: Salesforce Ecosystem
aliases: [Salesforce Economy, Salesforce partner ecosystem, Trailblazer ecosystem]
domain: clouds-and-products
summary: >-
  The network of Salesforce, its customers and its partners (consulting firms, ISVs and other
  service providers), plus the professionals, marketplace and learning community that surround the
  Salesforce Platform.
release: "Winter '27"
status: concept
broader: [kt:salesforce-platform]
related: [kt:salesforce-ecosystem-roles, kt:trailblazer-community, kt:salesforce-certification-program]
relations:
  - {predicate: hasPart, object: kt:salesforce-inc}
  - {predicate: hasPart, object: kt:agentexchange}
  - {predicate: hasPart, object: kt:trailhead}
  - {predicate: coveredBy, object: kt:platform-foundations-certification}
sources:
  - id: s1
    title: "Discover the Salesforce Ecosystem (The Salesforce Ecosystem: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/the-salesforce-ecosystem-quick-look/discover-the-salesforce-ecosystem
    type: official-learning
    accessed: 2026-12-08
  - id: s2
    title: "Learn About the Salesforce Ecosystem (Cert Prep: Salesforce Certified Platform Foundations)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cert-prep-salesforce-certified-associate/learn-about-the-salesforce-ecosystem
    type: official-learning
    accessed: 2026-12-08
  - id: s3
    title: "Learn About the Partner Program"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/sf_partner_community/units/sf_partner_community_learn
    type: official-learning
    accessed: 2026-12-08
  - id: s4
    title: "What Is a Salesforce Partner?"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/what-is-a-salesforce-partner/
    type: official-blog
    accessed: 2026-12-08
  - id: s5
    title: "New Study Finds Salesforce Economy Will Create 9.3 Million Jobs and $1.6 Trillion in New Business Revenues by 2026"
    publisher: Salesforce Investor Relations
    url: https://investor.salesforce.com/news/news-details/2021/New-Study-Finds-Salesforce-Economy-Will-Create-9.3-Million-Jobs-and-1.6-Trillion-in-New-Business-Revenues-by-2026/default.aspx
    type: news
    accessed: 2026-12-08
  - id: s6
    title: "Salesforce Winter '27 Release"
    publisher: Salesforce
    url: https://www.salesforce.com/releases/
    type: official-docs
    accessed: 2026-12-08
created: 2026-12-08
exam_checked: 2026-12-28
---

# Salesforce Ecosystem

The **Salesforce ecosystem** is the shorthand Salesforce uses for the three groups that create value around its products: Salesforce itself, its customers, and its partners, the certified experts who implement and extend the platform across products and industries.[^s1] Around that core sit the people who build careers on the platform, the Trailblazer Community where they help one another, the Trailhead learning platform and the AgentExchange (formerly AppExchange) marketplace.[^s1][^s2] Trailhead treats the ecosystem as foundational knowledge: its prep unit for the Platform Foundations credential says the ecosystem section makes up 32% of that exam.[^s2]

## Who is in it

- **Customers**: Trailhead puts the customer base at over 150,000 companies and says more than 85% of them work with partners.[^s1]
- **Consulting partners** (system integrators): Salesforce's partner overview says they lead 70% of customer implementations.[^s4]
- **ISV partners**: independent software vendors that build and sell apps and agents through AgentExchange; the partner program is split between AgentExchange (ISV) partners and consulting partners.[^s3]
- **Other partner types**: technology partners, cloud resellers, digital agencies and outsourcing service providers also take part, per Salesforce's description of partner categories.[^s4]
- **Professionals**: administrators, developers, business analysts, consultants and architects are the career paths Trailhead highlights for people entering the ecosystem.[^s1]

The marketplace is a large part of how the ecosystem reaches customers. Salesforce reported in 2025 that 91% of its customers use at least one marketplace app, and that the marketplace listed over 9,000 prebuilt applications.[^s4] When AppExchange was described in IDC's 2021 study, it had been running since 2006 with over 6,700 partner listings.[^s5]

## The "Salesforce Economy" figures

Salesforce commissions IDC to size the ecosystem's economic footprint, which IDC calls the Salesforce Economy: the impact of Salesforce and its partner ecosystem on the wider economy.[^s5] IDC's September 2021 study projected that the ecosystem would create 9.3 million jobs and $1.6 trillion in new business revenues worldwide by 2026, and that partners would earn $6.19 for every dollar Salesforce made by then.[^s5] Those numbers were forecasts, not measurements, and IDC's method counts firms in the ecosystem even when they are not formal partners.[^s5] Later material uses newer studies with different horizons: the Trailhead partner unit cites an IDC estimate of a net gain of 11.6 million jobs by 2028 from AI-powered cloud solutions, and says partners earn more than four dollars for every dollar Salesforce earns.[^s3] When quoting ecosystem statistics, name the study and its year, because the figures change from one study to the next.

## Community and learning

The ecosystem's social layer is the **Trailblazer Community**, which now runs in Slack alongside regional and interest-based Community Groups and an archive of the older forums.[^s1][^s3] In 2021 Salesforce counted more than 1,300 active regional and interest-based groups and said Trailhead had reached nearly 3.5 million people.[^s5] Trailhead, the free learning platform, and the certification program are the main ways people prove their skills to employers and partners. Admin and Developer credentials need a maintenance exam once a year to stay current with releases.[^s6]

## Why it matters to practitioners

For a customer, the ecosystem decides build-versus-buy and staffing choices: most implementations involve a consulting partner, and a marketplace app may already solve a requirement.[^s1][^s4] For an individual, it defines the career ladder and the credentials that employers screen for.[^s1][^s2] The release rhythm also shapes ecosystem work: Salesforce ships three releases a year, typically Spring in February, Summer in June and Winter in October, so partners and admins plan regular release-readiness work.[^s6]

## Connections

- **broader → `kt:salesforce-platform`**: the ecosystem forms around the Salesforce Platform and the products built on it.[^s1]
- **hasPart → `kt:salesforce-inc`**: the vendor is one of the three core groups, alongside customers and partners.[^s1]
- **hasPart → `kt:agentexchange`**: the marketplace through which ISV partners reach customers.[^s3][^s4]
- **hasPart → `kt:trailhead`**: the learning platform that trains the ecosystem's workforce.[^s1]
- **related → `kt:salesforce-ecosystem-roles`**: the admin, developer, analyst, consultant and architect careers inside the ecosystem.[^s1]
- **related → `kt:trailblazer-community`** and **`kt:salesforce-certification-program`**: the peer community and the credential system that hold the ecosystem's professional side together.[^s2][^s6]

## Sources
[^s1]: Trailhead, "Discover the Salesforce Ecosystem". https://trailhead.salesforce.com/content/learn/modules/the-salesforce-ecosystem-quick-look/discover-the-salesforce-ecosystem (accessed 2026-12-08)
[^s2]: Trailhead, "Learn About the Salesforce Ecosystem". https://trailhead.salesforce.com/content/learn/modules/cert-prep-salesforce-certified-associate/learn-about-the-salesforce-ecosystem (accessed 2026-12-08)
[^s3]: Trailhead, "Learn About the Partner Program". https://trailhead.salesforce.com/modules/sf_partner_community/units/sf_partner_community_learn (accessed 2026-12-08)
[^s4]: Salesforce, "What Is a Salesforce Partner?". https://www.salesforce.com/blog/what-is-a-salesforce-partner/ (accessed 2026-12-08)
[^s5]: Salesforce Investor Relations, "New Study Finds Salesforce Economy Will Create 9.3 Million Jobs and $1.6 Trillion in New Business Revenues by 2026". https://investor.salesforce.com/news/news-details/2021/New-Study-Finds-Salesforce-Economy-Will-Create-9.3-Million-Jobs-and-1.6-Trillion-in-New-Business-Revenues-by-2026/default.aspx (accessed 2026-12-08)
[^s6]: Salesforce, "Salesforce Winter '27 Release". https://www.salesforce.com/releases/ (accessed 2026-12-08)
