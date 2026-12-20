---
id: kt:threat-modeling
type: ExternalConcept
title: Threat Modeling
aliases: [threat model, threat modelling, STRIDE threat modeling, secure design review]
domain: architecture-practice
summary: >-
  A structured, design-time practice for finding what can go wrong in a system: describe it with a data-flow
  diagram and trust boundaries, enumerate threats (often with STRIDE), and decide and track mitigations. Salesforce
  teaches it on Trailhead and asks AppExchange partners to build it into the design phase of their lifecycle.
release: "Winter '27"
status: concept
broader: [kt:information-security, kt:risk-management]
related: [kt:secure-coding, kt:appexchange-security-review, kt:prompt-injection, kt:harvest-now-decrypt-later, kt:salesforce-diagrams, kt:principle-of-least-privilege]
relations:
  - {predicate: usedBy, object: kt:salesforce-architect}
  - {predicate: mitigates, object: kt:data-breach-risk}
sources:
  - id: s1
    title: "Learn Threat Modeling Fundamentals (Threat Modeling for Developers)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/threat-modeling-fundamentals/learn-threat-modeling-fundamentals
    type: official-learning
    accessed: 2026-12-20
  - id: s2
    title: "Create a Threat Model (Threat Modeling for Developers)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/threat-modeling-fundamentals/create-a-threat-model
    type: official-learning
    accessed: 2026-12-20
  - id: s3
    title: "Spot the Threats (Threat Modeling for Developers)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/ja/content/learn/modules/threat-modeling-fundamentals/spot-the-threats
    type: official-learning
    accessed: 2026-12-20
  - id: s4
    title: "Developing Securely for AppExchange"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/06/developing-securely-for-appexchange
    type: official-blog
    accessed: 2026-12-20
  - id: s5
    title: "Threat Modeling Cheat Sheet"
    publisher: OWASP Cheat Sheet Series
    url: https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html
    type: community
    accessed: 2026-12-20
  - id: s6
    title: "Secure By Design (SDL practice: perform secure design review and threat modeling)"
    publisher: Microsoft Security Engineering
    url: https://www.microsoft.com/en-us/securityengineering/sdl/practices/secure-by-design
    type: partner
    accessed: 2026-12-20
created: 2026-12-20
---

# Threat Modeling

Threat modeling is a structured way of analysing a system to assess its risk, find the threats to it and decide how to mitigate them.[^s1] Here a "system" means the connected parts that make up a solution, such as code, databases, services and networks, and the things worth protecting are its assets: customer data, authentication tokens, configuration secrets.[^s1] OWASP describes it as a repeatable process that is best done early, during design, when a finding costs least to fix.[^s5] The practice is not Salesforce-specific, but Salesforce teaches it on Trailhead and tells AppExchange partners that threat modeling belongs in the design phase of their development lifecycle.[^s1][^s4]

## The process

Trailhead frames threat modeling as five steps: agree on security objectives, describe the architecture with a data-flow diagram, identify threats, identify mitigations, and implement, test and validate the protections.[^s1] OWASP compresses the same idea into four questions: what are we working on, what can go wrong, what will we do about it, and did we do a good enough job.[^s5] Microsoft's Security Development Lifecycle adds two habits that matter on real projects: log each threat in the team's work tracker with a test task for its mitigation, and communicate the finished model to stakeholders.[^s6]

Security objectives come from the assets, the goals an attacker would have, and the assumptions the design makes about infrastructure, trust boundaries, identity and permissions, data classification and automation.[^s2] The team should include architects, developers, product managers, system owners, security engineers and people used to thinking about misuse.[^s1]

## Data-flow diagrams and trust boundaries

The model is usually drawn as a data-flow diagram built from entities, processes, data stores, one-way data flows and trust boundaries; a data store connects only to processes.[^s2] Microsoft advises labelling each arrow with the data type and transfer protocol.[^s6] Trust boundaries are where most issues appear, because they mark where assumptions about who or what is trusted change.[^s2] Trailhead's low-trust examples include the internet, third-party LLM APIs and external MCP servers, which maps directly onto Salesforce designs that call out to external services or expose org data to agents.[^s2]

## Finding threats with STRIDE

STRIDE is the most common checklist. It names six threat classes: Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service and Elevation of Privilege, applied to each diagram element and interaction point.[^s3] OWASP pairs each class with the property it violates, from authentication (spoofing) to authorization (elevation of privilege).[^s5] Other techniques suit other questions: attack trees, misuse and abuse cases, LINDDUN for privacy, and PASTA, OCTAVE or VAST for broader risk work.[^s5] Microsoft warns that STRIDE does not replace thinking like an attacker.[^s6]

For AI agents, Trailhead adds abuse, misuse, negligence and agent-bypass stories, and advises modelling each agent at the highest privilege level at which it can operate, including attempts to bypass human-in-the-loop controls.[^s2][^s3]

## Responding to threats

OWASP lists four responses to an identified threat: mitigate it, eliminate it (for example by removing a feature), transfer it to another party, or accept it.[^s5] Microsoft recommends layered defences, least privilege and an assume-breach mindset when choosing mitigations.[^s6]

## Applying it on Salesforce

- The AppExchange guidance asks partners to engage the security team from design through release.[^s4]
- It describes a light exercise: study the architecture diagram, think like an attacker, and map only the areas of concern.[^s4]
- Ongoing checks then include Code Analyzer, Checkmarx, web scanners such as ZAP or Burp, and manual testing.[^s4]
- It recommends a shared library of secure patterns for sharing, CRUD/FLS checks and injection avoidance.[^s4]

## Connections

Threat modeling sits **broader** under information security and risk management, as the design-time step that turns risk thinking into concrete threats and controls.[^s5][^s6] It is **related** to secure coding and the AppExchange security review, which implement and then test the mitigations a model identifies,[^s4] and to Salesforce diagrams, since the data-flow diagram is its main input.[^s2] Prompt injection and harvest-now-decrypt-later are examples of threats a current model should cover, the first at agent trust boundaries[^s2][^s3] and the second for long-lived encrypted data. Least privilege is a recurring mitigation for elevation-of-privilege findings.[^s6] The practice is **used by** the Salesforce architect and **mitigates** data breach risk by catching design flaws before they ship.[^s1][^s5]

## Sources

[^s1]: Trailhead, "Learn Threat Modeling Fundamentals", Threat Modeling for Developers. https://trailhead.salesforce.com/content/learn/modules/threat-modeling-fundamentals/learn-threat-modeling-fundamentals (accessed 2026-12-20)
[^s2]: Trailhead, "Create a Threat Model", Threat Modeling for Developers. https://trailhead.salesforce.com/content/learn/modules/threat-modeling-fundamentals/create-a-threat-model (accessed 2026-12-20)
[^s3]: Trailhead, "Spot the Threats", Threat Modeling for Developers. https://trailhead.salesforce.com/ja/content/learn/modules/threat-modeling-fundamentals/spot-the-threats (accessed 2026-12-20)
[^s4]: Richard Redditt, "Developing Securely for AppExchange", Salesforce Developers Blog, 18 June 2024. https://developer.salesforce.com/blogs/2024/06/developing-securely-for-appexchange (accessed 2026-12-20)
[^s5]: OWASP, "Threat Modeling Cheat Sheet", OWASP Cheat Sheet Series. https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html (accessed 2026-12-20)
[^s6]: Microsoft, "Secure By Design", Security Development Lifecycle practices. https://www.microsoft.com/en-us/securityengineering/sdl/practices/secure-by-design (accessed 2026-12-20)
