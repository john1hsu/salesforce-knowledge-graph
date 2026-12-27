---
id: kt:slack-developer-certification
type: Certification
title: Slack Developer Certification
aliases: [Salesforce Certified Slack Developer, Slack Certified Developer, Slack Developer credential]
domain: architecture-practice
summary: >-
  Salesforce's credential for developers who plan, design and build custom apps on the Slack platform; the exam
  (aligned to Winter '27) weights app lifecycle, workflows on Slack APIs and security at 20% each, has no
  prerequisite, needs 72% to pass, and is kept current with a yearly Trailhead maintenance module.
release: "Winter '27"
status: current
broader: [kt:salesforce-certification-program]
related: [kt:slack-platform, kt:slack-workflow-builder, kt:slack-api-rate-limits, kt:model-context-protocol]
relations:
  - {predicate: contrastsWith, object: kt:platform-developer-certification}
sources:
  - id: s1
    title: "Salesforce Certified Slack Developer Exam Guide"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298987&language=en_US&type=1
    type: official-learning
    accessed: 2026-12-27
  - id: s2
    title: "Certification - Salesforce Certified Slack Developer"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/credentials/slackdeveloper
    type: official-learning
    accessed: 2026-12-27
  - id: s3
    title: "Prepare for Your Salesforce Slack Developer Certification"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/trails/prepare-for-your-salesforce-slack-developer-certification
    type: official-learning
    accessed: 2026-12-27
  - id: s4
    title: "Maintain Your Slack Developer Certification (Winter '27)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/ja/content/learn/modules/slack-developer-certification-maintenance-winter-27/maintain-your-slack-developer-certification
    type: official-learning
    accessed: 2026-12-27
  - id: s5
    title: "Salesforce Certification Lifecycle"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-certification-lifecycle/
    type: official-blog
    accessed: 2026-12-27
created: 2026-12-27
---

# Slack Developer Certification

The **Salesforce Certified Slack Developer** credential validates deep knowledge of the Slack platform and its APIs, and the ability to design and build custom apps that run in Slack.[^s2] The exam guide targets people who plan, design and implement Slack apps, and recommends about six months of hands-on Slack app development, fluency in at least one language such as Node.js, Python or Java, and a solid grasp of event-driven patterns, webhooks and JSON.[^s1] Candidates are also expected to weigh no-code options (such as workflows) against pro-code apps inside Slack.[^s1]

## Skills the guide names

The guide lists concrete technical areas, which map closely onto how an architect designs a Slack integration for a Salesforce customer:[^s1]

- **App configuration:** manifests, app settings, scopes and tokens, and org-level versus workspace-level apps and scopes such as SCIM, Admin and DLP.[^s1]
- **Interaction:** Block Kit interactive blocks, modals and App Home, plus Events API subscriptions and the Socket Mode versus HTTP choice.[^s1]
- **Code and trust:** the Bolt framework and custom functions, HMAC-SHA256 request verification, app migration and hosting.[^s1]
- **AI:** AI agents, the Slack CLI's agent templates, and basic Model Context Protocol (MCP) concepts.[^s1]

## Exam format

As published in the exam guide, checked during Winter '27:[^s1]

| Item | Value |
|---|---|
| Questions | 60 multiple-choice, plus up to five unscored |
| Time | 105 minutes |
| Passing score | 72% |
| Registration fee | US$200 plus applicable taxes |
| Retake fee | US$100 plus applicable taxes |
| Delivery | Proctored, at a testing center or online |
| Reference material | None allowed |
| Prerequisite | None |
| Release alignment | Winter '27[^s1] |

## Exam outline

| Section | Weight | Focus |
|---|---|---|
| Implementing the App Development Lifecycle | 20% | Requirements, process flows, building and testing the app |
| Designing the Interactive Flow of Apps | 17% | Block Kit, multi-step modals, surfaces, shortcuts, App Home |
| Designing Workflows Using Slack APIs | 20% | Workflow architecture, choosing APIs and event delivery |
| Designing the User Experience | 12% | Error and progress states, onboarding, accessibility, mobile vs desktop |
| Designing for Security | 20% | Scopes and token types, compliance needs, AI considerations |
| Designing for Scale | 8% | Enterprise-scale deployment, extensibility, Slack Connect |
| Installing and Distributing Apps | 3% | Installing and distributing across workspaces[^s1] |

Three sections at 20% each make lifecycle, API-based workflow design and security the core; distribution carries only 3%.[^s1] The official preparation trail follows the same structure, with modules on Bolt for JavaScript, app manifests, developer sandboxes, the Events API, rate limits, OAuth installation, scopes and tokens, Enterprise orgs, Slack Connect and Slack Marketplace submission.[^s3]

## Maintenance and lifecycle

Holders must finish the Slack Developer maintenance module on Trailhead once a year; missing the due date makes the credential expire.[^s1] Salesforce publishes maintenance badges across its Spring, Summer and Winter release cycles.[^s5] The Winter '27 module covers bringing AI agents into Slack (streaming text and agent sessions that replace the older assistant threads methods), the Slack MCP server and Real-time Search API, developer sandbox provisioning, Slack Code, the Slack CLI, and custom workflow steps built with the Deno Slack SDK.[^s4] The module notes that a developer sandbox needs a paid plan or a valid payment method.[^s4] The credential page still uses the Salesforce Certified Slack Developer name, and the Salesforce lifecycle post announcing 2027 retirements and renames does not name it.[^s2][^s5]

## Gotchas for architects and hiring managers

- **Slack, not Salesforce code.** The credential tests Slack APIs, Block Kit and Bolt, not Apex or Lightning, so it complements rather than replaces the Platform Developer credential.[^s1][^s2]
- **Moving target.** The Winter '27 maintenance shifts AI work to agent sessions and calls Real-time Search the preferred way to retrieve Slack data, so older study notes can be stale.[^s4]
- **Security weighs heavily.** A fifth of the exam is scopes, token types, compliance and AI risk, which mirrors the review an enterprise Slack app must pass.[^s1]
- **No prerequisite.** Anyone can sit it, so it signals Slack depth but not general Salesforce platform knowledge.[^s1]

## Connections

- **broader → `kt:salesforce-certification-program`**: one of the program's credentials, subject to its yearly maintenance rules.[^s1][^s5]
- **related → `kt:slack-platform`**: the APIs, surfaces and frameworks the exam is built on.[^s2][^s3]
- **related → `kt:slack-workflow-builder`**: no-code workflows and custom steps are part of the workflow section.[^s1][^s3]
- **related → `kt:slack-api-rate-limits`**: rate limits are a module in the preparation trail.[^s3]
- **related → `kt:model-context-protocol`**: basic MCP concepts and the Slack MCP server appear in the guide and the Winter '27 maintenance.[^s1][^s4]
- **contrastsWith → `kt:platform-developer-certification`**: the Salesforce-platform developer credential, covering Apex and Lightning rather than Slack apps.[^s2]

## Sources

[^s1]: Salesforce Help, "Salesforce Certified Slack Developer Exam Guide". https://help.salesforce.com/s/articleView?id=005298987&language=en_US&type=1 (accessed 2026-12-27)
[^s2]: Trailhead, "Certification - Salesforce Certified Slack Developer". https://trailhead.salesforce.com/credentials/slackdeveloper (accessed 2026-12-27)
[^s3]: Trailhead, "Prepare for Your Salesforce Slack Developer Certification". https://trailhead.salesforce.com/content/learn/trails/prepare-for-your-salesforce-slack-developer-certification (accessed 2026-12-27)
[^s4]: Trailhead, "Maintain Your Slack Developer Certification (Winter '27)". https://trailhead.salesforce.com/ja/content/learn/modules/slack-developer-certification-maintenance-winter-27/maintain-your-slack-developer-certification (accessed 2026-12-27)
[^s5]: Salesforce, "Salesforce Certification Lifecycle". https://www.salesforce.com/blog/salesforce-certification-lifecycle/ (accessed 2026-12-27)
