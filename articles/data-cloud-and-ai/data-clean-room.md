---
id: kt:data-clean-room
type: ExternalConcept
title: Data Clean Room
aliases: [data clean rooms, clean room (data collaboration), privacy-safe data collaboration environment]
domain: data-cloud-and-ai
summary: >-
  A vendor-neutral data collaboration environment in which two or more organizations analyze their combined data
  under rules that limit which records go in, which queries run and what comes out; Salesforce implements the
  pattern as Data 360 Clean Rooms, and AWS Clean Rooms is another implementation it integrates with.
release: "Winter '27"
status: concept
broader: [kt:privacy-enhancing-technologies, kt:data-governance]
related: [kt:data-360-clean-rooms, kt:aws-clean-rooms, kt:differential-privacy, kt:identity-resolution, kt:ccpa-and-cpra]
relations:
  - {predicate: contrastsWith, object: kt:zero-copy-data-sharing}
sources:
  - id: s1
    title: "Data Clean Rooms: Separating Fact from Fiction"
    publisher: Federal Trade Commission, Office of Technology
    url: https://ftc.gov/policy/advocacy-research/tech-at-ftc/2024/11/data-clean-rooms-separating-fact-fiction
    type: government
    accessed: 2026-12-28
  - id: s2
    title: "Data Clean Rooms: A Taxonomy & Technical Primer (Discussion Draft)"
    publisher: Future of Privacy Forum
    url: https://fpf.org/wp-content/uploads/2024/09/FPF-Data-Clean-Rooms-Discussion-Sept-2024.pdf
    type: community
    accessed: 2026-12-28
  - id: s3
    title: "Understanding Clean Rooms: Security, Roles, and Use Cases (Get Started with Data 360 Clean Rooms)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-360-clean-rooms-quick-look/get-started-with-data-360-clean-rooms
    type: official-learning
    accessed: 2026-12-28
  - id: s4
    title: "The New Era of Data Collaboration: Introducing Salesforce Data 360 Clean Rooms"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/introducing-data360-clean-rooms/?bc=OTH
    type: official-blog
    accessed: 2026-12-28
created: 2026-12-28
---

# Data Clean Room

A data clean room (DCR) is a general pattern for data collaboration, not one product. The US Federal Trade Commission describes DCRs as cloud data processing services that let companies exchange and analyze data under rules that limit how it may be used; what separates a clean room from a plain data transfer is those constraints on the analysis and on what can be exported.[^s1] The Future of Privacy Forum (FPF) argues the common definition, software that lets two companies match data without direct access to each other's records, is too narrow. It proposes a broader one: an environment where two or more parties analyze their collective data and choose what they reveal to one another.[^s2]

## How it works

FPF treats a clean room as a composite system assembled from several privacy-enhancing technologies (PETs) and contracts, and sorts deployments into four models: contracts only, contracts plus input and output filters, identity matching protected by PETs (the most common commercial model), and custom designs built on secure multi-party computation or fully homomorphic encryption.[^s2] Controls can sit at three points. Input filters limit what data enters and when; query filters block queries over quasi-identifiers or cap how many queries run; output filters return only aggregates, or protect results with differential privacy or k-anonymity.[^s2] Matching itself can use deterministic, probabilistic or hybrid identifiers, or shared attributes when no common identifier exists, and the PETs FPF surveys include private set intersection, secure multi-party computation, homomorphic encryption, confidential computing and differential privacy.[^s2]

On Salesforce the same ideas appear as concrete product settings. Data 360 Clean Rooms has two parties, a provider and a consumer, and a JSON collaboration template that acts as the single source of truth for the encrypted match keys, the preapproved SQL queries, who contributes data, who runs queries and who sees results.[^s3] Personal data must be encrypted before it enters, results come back as summaries subject to a minimum group size, individual records go only to their owner, and every query is logged to an audit data model object.[^s3]

## Limits and gotchas

- A clean room is not private by default. The FTC warns that most DCR services are not privacy preserving out of the box and often let both parties see all the data unless each constraint is configured.[^s1]
- A clean room adds attack surface. The FTC notes it is one more place data can leak or be breached, and that it can make tracking people or selling data easier.[^s1]
- Legal duties remain. Using a DCR does not shield a company from liability under the FTC Act, so consent, purpose limits and contracts still apply.[^s1]
- Technology does not replace contracts. FPF stresses that PETs do not remove the need for diligent contractual analysis, and calls contract-only clean rooms high risk because nothing technically verifies the rules.[^s2]

## When to use it (and when not)

The commonest use is advertising and marketing: campaign measurement, return on ad spend and audience definition. FPF also lists health research, academic research, government planning and internal compliance.[^s2] Salesforce's own examples are a snack brand matching ad views to a grocer's point-of-sale data, banks pooling signals to find fraud rings, and an airline and hotel group comparing guest segments.[^s4] Trailhead adds an insurer measuring audience overlap with security companies before picking a discount partner.[^s3] Choose a clean room when the question needs two parties' customer-level data but neither may see the other's records. When one party may simply query the other's data, a governed share is simpler; when only one organization's data is involved, ordinary access controls suffice.[^s1][^s2]

## Connections

`kt:data-360-clean-rooms` is Salesforce's implementation of this pattern, built on Data 360's zero copy approach so partner data is analyzed where it lives, and it integrates natively with `kt:aws-clean-rooms`, another implementation, through a Bring Your Own Clean Room option.[^s4] The concept sits under `kt:privacy-enhancing-technologies`, because clean rooms combine PETs such as `kt:differential-privacy`, and under `kt:data-governance`, because their rules decide who may use which data for what.[^s2] Matching on encrypted keys links it to `kt:identity-resolution`, which produces the unified profiles a Data 360 org brings to the room.[^s3] Privacy law such as `kt:ccpa-and-cpra` still governs the data inside, as the FTC's liability warning implies.[^s1] It contrasts with `kt:zero-copy-data-sharing`: both avoid copying data, but a clean room also restricts which joint queries run and what results leave.[^s3][^s4]

## Sources
[^s1]: Federal Trade Commission, Office of Technology, "Data Clean Rooms: Separating Fact from Fiction" (13 November 2024). https://ftc.gov/policy/advocacy-research/tech-at-ftc/2024/11/data-clean-rooms-separating-fact-fiction (accessed 2026-12-28)
[^s2]: Future of Privacy Forum, Aaron Massey, "Data Clean Rooms: A Taxonomy & Technical Primer – Discussion Draft" (September 2024). https://fpf.org/wp-content/uploads/2024/09/FPF-Data-Clean-Rooms-Discussion-Sept-2024.pdf (accessed 2026-12-28)
[^s3]: Trailhead, "Get Started with Data 360 Clean Rooms" (Data 360 Clean Rooms: Quick Look). https://trailhead.salesforce.com/content/learn/modules/data-360-clean-rooms-quick-look/get-started-with-data-360-clean-rooms (accessed 2026-12-28)
[^s4]: Salesforce, "The New Era of Data Collaboration: Introducing Salesforce Data 360 Clean Rooms" (9 February 2026). https://www.salesforce.com/blog/introducing-data360-clean-rooms/?bc=OTH (accessed 2026-12-28)
