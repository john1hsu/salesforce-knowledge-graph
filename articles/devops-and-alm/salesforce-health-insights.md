---
id: kt:salesforce-health-insights
type: Tool
title: Salesforce Health Insights
aliases: [Health Insights, Health Insights app]
domain: devops-and-alm
summary: >-
  A Salesforce-native app, launched with Winter '27 for Signature Success Plan customers, that scans an org's
  configuration and runtime telemetry against Salesforce standards and returns ranked, AI-assisted recommendations on
  product adoption and implementation health (such as security and process automation).
release: "Winter '27"
status: current
broader: [kt:org-health-assessment, kt:application-lifecycle-management]
related: [kt:security-health-check, kt:multi-factor-authentication, kt:dkim-keys, kt:technical-debt-in-salesforce, kt:signature-success-plan, kt:app-launcher]
relations:
  - {predicate: contrastsWith, object: kt:salesforce-optimizer}
  - {predicate: alternativeTo, object: kt:org-check}
  - {predicate: dependsOn, object: kt:well-architected-framework}
  - {predicate: integratesWith, object: kt:salesforce-hosted-mcp-servers}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: configuredVia, object: kt:permission-sets}
sources:
  - id: s1
    title: "Salesforce Health Insights: Know What to Fix First"
    publisher: Salesforce
    url: https://salesforce.com/blog/salesforce-health-insights
    type: official-blog
    accessed: 2026-12-20
  - id: s2
    title: "Get to Know Salesforce Health Insights (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-health-insights/get-to-know-salesforce-health-insights
    type: official-learning
    accessed: 2026-12-20
  - id: s3
    title: "Turn Recommendations into Action with Health Insights (Trailhead)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/salesforce-health-insights/turn-recommendations-into-action
    type: official-learning
    accessed: 2026-12-20
  - id: s4
    title: "How Metadata and Runtime Telemetry Reveal Which Enterprise System Problems to Fix First"
    publisher: Salesforce Engineering
    url: https://engineering.salesforce.com/?p=9038
    type: official-blog
    accessed: 2026-12-20
created: 2026-12-20
---

# Salesforce Health Insights

Salesforce Health Insights is an app that runs inside a Salesforce org, scans how the org is built and used, compares it against benchmarks, and returns a prioritized list of next best actions.[^s1] It is opened from the App Launcher, with no separate install, VPN or metadata upload, and it can also be reached through a headless interface such as the Salesforce MCP.[^s2] Salesforce made it available with the Winter '27 release to Signature Success Plan customers on Core products, at no extra cost.[^s1]

## How it works

Findings are grouped into two pillars. **Product Adoption** looks at license use over the last 30 days, product outcomes and feature usage, and gives step-by-step guidance for turning on unused features. **Implementation Health** ranks issues by severity across Security and Process Automation, using the org's own configuration.[^s1] The checks are measured against Salesforce standards; missing multi-factor authentication is one example of a security finding.[^s2]

Under the hood, Salesforce Engineering describes combining configuration metadata with runtime telemetry such as request volume, application and database CPU, and peak-hour traffic, so that a flaw on a heavily used component ranks above the same flaw on an idle one.[^s4] The team reports roughly 400 signals across security, process automation, agentic readiness, customization and the data model, evaluated with deterministic rules so that equal conditions give equal results.[^s4] Recommendations are ordered by how critical they are and how much effort a fix takes, and they draw on Salesforce Well-Architected principles.[^s1]

Each scan produces a recommendation with a severity, the affected item and a recommended baseline.[^s3] Teams can track a finding with a target date and status, or mark it as accepted risk, mitigated by another control, or not applicable; those decisions are logged in the org so the finding does not come back on every scan.[^s2] A resolved finding drops off after the next scan.[^s3]

## Example findings

Trailhead walks through two cases:[^s3]

- In Sales Cloud, an outcome flagged because its features were inactive led to the action "Activate Opportunity Teams", with an Agentforce agent guiding setup.[^s3]
- A security card listed mandated controls needing action, including MFA for direct logins and SSO sessions and DKIM for outbound email.[^s3]

## Limits and gotchas (Winter '27)

- **Access.** Signature Success Plan orgs get full access; Trailhead says other Success Plans and products do not have it yet.[^s2]
- **Pillars by cloud.** Sales and Service Cloud customers get both pillars, other Core clouds get Implementation Health only, and so does Government Cloud for now.[^s2]
- **Who can see it.** System administrators have access by default; architects or business owners need it granted through permission sets.[^s2]
- **Scan frequency.** Scans are started by a user and can run once every 7 days; results are cached between runs, and Trailhead states the scans have no impact on production performance.[^s3]
- **Agentic features.** Salesforce says agentic operations use no tokens or Flex Credits, but the $0 Salesforce Foundations SKU is needed for the agentic experience.[^s2]

## When to use it (and when not)

Use it as the standing, repeatable input to an org health review or technical-debt backlog: it turns a review that can take weeks by hand into near real-time results.[^s1] It does not replace expert judgment on trade-offs, and findings that depend on systems outside Salesforce are exactly the ones the disposition options exist for.[^s4] Orgs without Signature Success need other scanners for now.[^s2]

## Connections

Health Insights is a tool within the broader **org health assessment** practice and the **application lifecycle management** loop, feeding fixes back into delivery.[^s1] It **contrasts with** the retired **Salesforce Optimizer** and is an **alternative to** the free **Org Check**: all three scan configuration, but Health Insights adds runtime telemetry, effort-based ranking and tracked dispositions.[^s4][^s2] It **depends on** the **Well-Architected Framework** for its standards[^s1] and overlaps with **Security Health Check** on security baselines such as **multi-factor authentication** and **DKIM keys**.[^s3] It **integrates with** **Agentforce** for guided fixes[^s3] and with Salesforce's **MCP servers** for headless access,[^s2] is granted through **permission sets**, opened from the **App Launcher**, and depends on a **Signature Success Plan**.[^s2] Its ranked backlog is a direct input to managing **technical debt**.[^s4]

## Sources

[^s1]: Salesforce, "Salesforce Health Insights: Know What to Fix First" (2026-11-02). https://salesforce.com/blog/salesforce-health-insights (accessed 2026-12-20)
[^s2]: Trailhead, "Get to Know Salesforce Health Insights". https://trailhead.salesforce.com/content/learn/modules/salesforce-health-insights/get-to-know-salesforce-health-insights (accessed 2026-12-20)
[^s3]: Trailhead, "Turn Recommendations into Action with Health Insights". https://trailhead.salesforce.com/content/learn/modules/salesforce-health-insights/turn-recommendations-into-action (accessed 2026-12-20)
[^s4]: Salesforce Engineering, "How Metadata and Runtime Telemetry Reveal Which Enterprise System Problems to Fix First" (2026-09-08). https://engineering.salesforce.com/?p=9038 (accessed 2026-12-20)
