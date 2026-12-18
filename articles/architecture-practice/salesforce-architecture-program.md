---
id: kt:salesforce-architecture-program
type: Concept
title: Salesforce Architecture Program
aliases: [Salesforce Architects program, Architect Relations program, Salesforce Architect Evangelism]
domain: architecture-practice
summary: >-
  Salesforce's umbrella program for the architects in its ecosystem, relaunched in October 2025: it publishes official
  architecture guidance through the Architecture Center, runs an architect evangelism team, newsletter, blog and
  community engagement, and points architects to Trailhead career paths and architect certifications.
release: "Winter '27"
status: current
broader: [kt:salesforce-ecosystem]
related: [kt:trailblazer-community, kt:salesforce-certification-program, kt:certified-technical-architect, kt:agentforce-architecture-patterns, kt:trailhead]
relations:
  - {predicate: hasPart, object: kt:salesforce-architecture-center}
  - {predicate: hasPart, object: kt:well-architected-framework}
  - {predicate: hasPart, object: kt:architect-decision-guides}
  - {predicate: usedBy, object: kt:salesforce-architect}
sources:
  - id: s1
    title: "Relaunching the Salesforce Architecture Program"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/relaunching-salesforce-architecture-program/
    type: official-blog
    accessed: 2026-12-18
  - id: s2
    title: "Designing the Next Chapter of the Salesforce Architecture Program"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/designing-the-next-chapter-of-the-salesforce-architecture-program/
    type: official-blog
    accessed: 2026-12-18
  - id: s3
    title: "Connect | Salesforce Architects"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/connect
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "Architecting the Future, One Community Event at a Time"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/architecting-the-future-one-community-event-at-a-time/
    type: official-blog
    accessed: 2026-12-18
  - id: s5
    title: "Salesforce Architects (Architecture Center home)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/
    type: official-docs
    accessed: 2026-12-18
created: 2026-12-18
---

# Salesforce Architecture Program

The Salesforce Architecture Program is the company's umbrella effort to support the architects who design solutions on its platform. Salesforce officially relaunched it in October 2025, framing its purpose as helping architects design for scale, build trusted solutions and handle the complexity of what Salesforce calls the Agentic Enterprise.[^s1] Where the `kt:salesforce-architecture-center` is a website, the program is the wider organization and set of activities behind it: the people who write and maintain the guidance, the channels that distribute it, and the feedback loops and events that connect Salesforce with practicing architects.[^s1][^s3]

## History and people

The October 2025 relaunch post was written by Christophe Coenraets, SVP of Trailblazer Relations. It named Chief Architect Emin Gerba and engineering and marketing leaders as sponsors, and introduced a new architecture evangelism team led by Miriam McCabe.[^s1] A follow-up post by McCabe in November 2025 acknowledged that the program had paused before returning, and said the team would favor practical, applicable content that balances new capabilities such as Agentforce and Data 360 with foundational practice.[^s2] McCabe is herself a Certified Technical Architect, and the post says the ecosystem includes thousands of architects.[^s2]

## What the program delivers

**Official guidance.** The relaunch rebuilt architect.salesforce.com as the program's central hub for the Well-Architected Framework, diagrams and decision guides. It also added fundamentals on Data 360 architecture, integration patterns, enterprise agentic architecture and the Agent Development Lifecycle, and new or updated decision guides such as asynchronous processing, event-driven architecture and data integration.[^s1] As of December 2026 the Center's home page still features agentic topics such as the IT architecture of the Agentic Enterprise and agentic patterns with Agentforce.[^s5]

**Channels.** The program publishes an Architecture Blog and the Salesforce Architect Digest, a monthly newsletter that readers subscribe to through LinkedIn.[^s3][^s5] It also runs a "Think Like an Architect" livestream series on its home page.[^s5] A Community Author Program lets practitioners submit posts to the blog during announced submission windows.[^s3]

**Community and events.** Architects are directed to a Trailblazer Community group for architects and to local community groups.[^s3] The evangelism team's first official outing was at Architect Dreamin' Americas and Cactusforce in early 2026, where it trialed workshop formats, ran a live mock Certified Technical Architect presentation, and visited local architect groups in Madrid and Utrecht.[^s4] At Dreamforce 2025 the program hosted an "Architect Vista" area with a dedicated theater for architect sessions.[^s1]

**Feedback loop.** The program runs a feedback survey that stays open all year and is updated regularly.[^s3] Salesforce says community input shapes the Well-Architected Framework, the refreshed decision guide format and the topics chosen for "Think Like an Architect." One recurring request was for less "it depends" and more prescriptive guidance.[^s4]

**Career and credentials.** The Center links to the Trailhead module "Salesforce Architect: Quick Look," a career path for building an architect career on Salesforce, and an overview of Salesforce architect certifications.[^s5]

## How to use it, and gotchas

For a practitioner, the program is less a single product than a set of entry points: the Center for authoritative guidance, the Digest and blog to track changes, and community groups and events for peer review and practice.[^s3][^s5] Two cautions apply. First, the program's content evolves quickly. The relaunch post described one set of refreshed Well-Architected themes, while the Center today presents the framework under five pillars, so dated posts can describe an older structure.[^s1][^s5] Second, the program provides guidance and community, not a credential; certification is run through the separate certification program, which the Center only links to.[^s5]

## Connections

The program is a part of the broader `kt:salesforce-ecosystem` and **has part** the `kt:salesforce-architecture-center`, which hosts the `kt:well-architected-framework` and `kt:architect-decision-guides`.[^s1] It is **used by** the `kt:salesforce-architect` role.[^s2] Its community work runs through the `kt:trailblazer-community` and its learning links point to `kt:trailhead`.[^s3][^s5] It relates to the `kt:salesforce-certification-program` and the `kt:certified-technical-architect` credential, which its events help candidates rehearse for.[^s4][^s5] Its agentic fundamentals connect to `kt:agentforce-architecture-patterns`.[^s1]

## Sources

[^s1]: Salesforce, "Relaunching the Salesforce Architecture Program" (Christophe Coenraets, 2025-10-12). https://www.salesforce.com/blog/relaunching-salesforce-architecture-program/ (accessed 2026-12-18)
[^s2]: Salesforce, "Designing the Next Chapter of the Salesforce Architecture Program" (Miriam McCabe, 2025-11-05). https://www.salesforce.com/blog/designing-the-next-chapter-of-the-salesforce-architecture-program/ (accessed 2026-12-18)
[^s3]: Salesforce Architects, "Connect | Salesforce Architects". https://architect.salesforce.com/connect (accessed 2026-12-18)
[^s4]: Salesforce, "Architecting the Future, One Community Event at a Time" (Miriam McCabe et al., 2026-03-18). https://www.salesforce.com/blog/architecting-the-future-one-community-event-at-a-time/ (accessed 2026-12-18)
[^s5]: Salesforce Architects, "Salesforce Architects (Architecture Center home)". https://architect.salesforce.com/ (accessed 2026-12-18)
