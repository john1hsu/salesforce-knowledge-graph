---
id: kt:change-control-board
type: Concept
title: Change Control Board
aliases: [CCB, configuration control board, change advisory board, CAB, change board]
domain: architecture-practice
summary: >-
  The small, chartered group with authority to review, approve, defer or reject proposed changes to a system's
  baseline. In a Salesforce program it is the gate that weighs each org change's risk and security impact before
  release, separates who builds a change from who approves it, and records every decision.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance, kt:it-governance]
related: [kt:release-management, kt:design-authority, kt:system-security-plan, kt:continuous-monitoring]
relations:
  - {predicate: contrastsWith, object: kt:steering-committee}
  - {predicate: dependsOn, object: kt:security-impact-analysis}
sources:
  - id: s1
    title: "Discover the Change Management Lifecycle (Change Management in Agentforce IT Service)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/change-management-in-agentforce-it-service/discover-the-change-request-management-lifecycle
    type: official-learning
    accessed: 2026-12-09
  - id: s2
    title: "Explore the Release Process (Release Management in Agentforce IT Service)"
    publisher: Trailhead (Salesforce)
    url: https://trailhead.salesforce.com/content/learn/modules/release-management-in-agentforce-it-service/explore-the-release-process
    type: official-learning
    accessed: 2026-12-09
  - id: s3
    title: "configuration control board (Glossary)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/configuration_control_board
    type: standards-body
    accessed: 2026-12-09
  - id: s4
    title: "SP 800-128: Guide for Security-Focused Configuration Management of Information Systems"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-128.pdf
    type: standards-body
    accessed: 2026-12-09
  - id: s5
    title: "SWE-082 - Authorizing Changes (NASA Software Engineering Handbook)"
    publisher: NASA
    url: https://swehb.nasa.gov/display/SWEHBVB/SWE-082+-+Authorizing+Changes
    type: government
    accessed: 2026-12-09
created: 2026-12-09
---

# Change Control Board

A **change control board (CCB)** is a group of qualified people responsible for regulating and approving changes to an information system's hardware, software, firmware and documentation across its development and operational life.[^s3] NIST notes the same body may be called a configuration control board, and IT service management practice calls the equivalent gate a change advisory board (CAB).[^s3][^s1] In a Salesforce program the "system" is the org: its metadata, configuration, integrations and packages. The CCB is an operating practice, not a platform feature, although Salesforce's own IT service product models its workflow.

## What it decides

NASA's software engineering guidance treats the CCB as one form of *change authority* whose documented duties include reviewing and dispositioning change requests and keeping evidence of its authorizations.[^s5] Each request is typically approved for implementation, deferred or rejected, with the basis for the decision documented and communicated, and with escalation to a higher authority when a lower board cannot agree.[^s5] A screener can filter requests before the board spends time on them.[^s5] In NIST's security-focused process, approval follows an analysis of the change's security impact, and the board may require additional controls as a condition of approval.[^s4]

## Membership and separation of duties

NIST SP 800-128 sizes the board to the system: a low-impact system may need as few as two members, while high-impact or complex systems call for at least three, including the system owner or system security officer.[^s4] Its central rule is separation of duties: administrators and developers should not be able to both propose and approve their own changes, and a vendor does not get a vote on approval.[^s4] NASA adds that small projects may run with a single change authority, and that software assurance and safety staff should be included so their impact is weighed.[^s5] Deliberations are recorded in an archivable artifact such as CCB minutes.[^s4]

## Change types and emergency changes

Salesforce's Trailhead module on change management in Agentforce IT Service describes three change types: preapproved low-risk *standard* changes, *normal* changes that need formal assessment and approval, and *emergency* changes for urgent fixes that bypass the normal lifecycle.[^s1] Higher-risk normal and emergency changes require stakeholder approval before work begins, and obtaining CAB authorization appears as a task in a change's action plan.[^s1] NIST's guidance for unscheduled changes is that the CCB reviews them as soon as practical after they are made, and that procedures must also cover unauthorized changes discovered later.[^s4]

## How it runs in a Salesforce context

Agentforce IT Service's lifecycle runs from creation and classification through an automated risk assessment, approvals, scheduling with conflict checks, implementation and closure; the risk questionnaire produces a low, medium or high score.[^s1] Release management in the same product groups changes into releases, checks the IT Service Calendar for conflicts and moratoriums, and lets the release manager add approval workflows for high-risk deployments.[^s2] Trailhead also notes that change manager and release manager may be separate roles or one person.[^s2] A practical Salesforce CCB therefore pre-approves routine admin changes as standard, reviews normal changes such as sharing-model, integration or data-model edits against their risk score, and holds an expedited path for production hotfixes with after-the-fact review.

## Connections

The CCB sits under `kt:salesforce-governance` and the wider `kt:it-governance` discipline as the body that controls change to the baseline.[^s3] It feeds `kt:release-management`, which schedules and deploys what the board approves.[^s2] It **depends on** `kt:security-impact-analysis`, which NIST says is performed before the CCB approves a change.[^s4] Approved changes update the baseline and the `kt:system-security-plan`, and high-risk changes may trigger reauthorization, linking it to `kt:continuous-monitoring` in regulated orgs.[^s4] It **contrasts with** the `kt:steering-committee`, which sets priorities and funding, and is related to the `kt:design-authority`, which reviews design quality rather than authorizing individual changes to the baseline.

## Sources

[^s1]: Salesforce Trailhead, "Discover the Change Management Lifecycle". https://trailhead.salesforce.com/content/learn/modules/change-management-in-agentforce-it-service/discover-the-change-request-management-lifecycle (accessed 2026-12-09)
[^s2]: Salesforce Trailhead, "Explore the Release Process". https://trailhead.salesforce.com/content/learn/modules/release-management-in-agentforce-it-service/explore-the-release-process (accessed 2026-12-09)
[^s3]: NIST CSRC Glossary, "configuration control board". https://csrc.nist.gov/glossary/term/configuration_control_board (accessed 2026-12-09)
[^s4]: NIST, SP 800-128, "Guide for Security-Focused Configuration Management of Information Systems". https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-128.pdf (accessed 2026-12-09)
[^s5]: NASA Software Engineering Handbook, "SWE-082 - Authorizing Changes". https://swehb.nasa.gov/display/SWEHBVB/SWE-082+-+Authorizing+Changes (accessed 2026-12-09)
