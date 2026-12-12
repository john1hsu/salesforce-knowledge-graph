---
id: kt:risk-management
type: ExternalConcept
title: Risk Management
aliases: [enterprise risk management, information security risk management, ISO 31000, NIST SP 800-39]
domain: public-sector-and-compliance
summary: >-
  The coordinated discipline of identifying, assessing, treating and monitoring the effect of uncertainty on an
  organization's objectives, codified in ISO 31000 and, for information security, in NIST SP 800-39; for a Salesforce
  program it decides which risks to an org and its data are accepted, mitigated or escalated, and how that is evidenced.
release: "Winter '27"
status: concept
broader: [kt:governance-risk-and-compliance, kt:management]
related: [kt:nist-risk-management-framework, kt:nist-cybersecurity-framework, kt:iso-iec-27001, kt:continuous-monitoring, kt:risk-and-assumption-logs]
relations:
  - {predicate: hasPart, object: kt:information-security}
  - {predicate: hasPart, object: kt:plan-of-action-and-milestones}
sources:
  - id: s1
    title: "ISO 31000 — Risk management"
    publisher: International Organization for Standardization
    url: https://www.iso.org/iso-31000-risk-management.html
    type: standards-body
    accessed: 2026-12-12
  - id: s2
    title: "The new ISO 31000 keeps risk management simple"
    publisher: International Organization for Standardization
    url: https://www.iso.org/news/ref2263.html
    type: standards-body
    accessed: 2026-12-12
  - id: s3
    title: "SP 800-39, Managing Information Security Risk: Organization, Mission, and Information System View"
    publisher: NIST
    url: https://csrc.nist.gov/pubs/sp/800/39/final
    type: standards-body
    accessed: 2026-12-12
  - id: s4
    title: "NIST SP 800-39 (PDF)"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-39.pdf
    type: standards-body
    accessed: 2026-12-12
  - id: s5
    title: "Identify Cybersecurity Risks and Business Impacts (Cybersecurity Risk Manager Responsibilities)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cybersecurity-risk-manager-responsibilities/identify-cybersecurity-risks-and-business-impacts
    type: official-learning
    accessed: 2026-12-12
created: 2026-12-12
---

# Risk Management

**Risk management** is the organized practice of finding the uncertainties that could affect an organization's objectives, judging how much they matter, deciding what to do about them and watching whether those decisions keep working. The most widely used general standard, ISO 31000:2018 *Risk management — Guidelines*, defines risk as the "effect of uncertainty on objectives" and offers guidelines rather than requirements.[^s2] ISO describes the standard as covering how risks are identified, analyzed, evaluated, treated, monitored and communicated, and says it fits any organization whatever its size, activity or sector.[^s1]

In the Salesforce world the term usually shows up in two places: in compliance programs (FedRAMP, NIST, ISO 27001) that require a documented risk process for the systems an org belongs to, and in delivery and architecture work, where project risks are logged and owned. Both draw on the same vocabulary of likelihood, impact, tolerance and response.[^s3][^s5]

## ISO 31000: principles, framework, process

ISO 31000 is organized around three parts: **principles** that describe effective risk management, a **framework** for embedding it in governance and decision-making, and a **process** for handling individual risks.[^s1] It is explicitly *not* a certifiable standard; organizations can use it to shape internal or external audit programmes, but nobody is "ISO 31000 certified."[^s1] The current edition was published in February 2018 and replaced the 2009 version; the revision reviewed the principles, put more weight on leadership by top management and on integrating risk management into governance, and stressed that the process is iterative.[^s2] ISO lists the 2018 edition as confirmed in 2023 and flags a successor revision as under development.[^s1]

## NIST SP 800-39: information security risk

For information systems, and especially for US federal systems, the reference is NIST Special Publication 800-39, *Managing Information Security Risk*, published in March 2011.[^s3] It calls for an integrated, organization-wide program for information security risk that complements broader enterprise risk management, and leaves the detailed methods for assessment, response and monitoring to other NIST publications.[^s3] SP 800-39 frames risk management as four linked activities: **frame** risk (set the context for risk-based decisions), **assess** it, **respond** to it once determined, and **monitor** it continuously.[^s4] It applies them across three tiers: the organization, its mission and business processes, and its information systems.[^s4] A central task at the top tier is establishing the organization's tolerance for risk and communicating it, because that threshold decides which residual risk is acceptable.[^s4]

## How risk is assessed in practice

Salesforce's Trailhead module on the cybersecurity risk manager role describes the working routine. The risk manager helps leadership agree on how much risk the organization is comfortable with, then decides how to spend limited time, people and money on security.[^s5] Work starts by identifying information assets, then threats, vulnerabilities and potential impacts, alongside the laws and standards that apply, such as HIPAA.[^s5] The module scores each risk on likelihood and impact, using either a high/medium/low scale or a numeric 1–100 scale, and also rates the strength of existing controls before prioritizing mitigations such as email filtering or phishing-simulation training.[^s5]

## Gotchas for Salesforce teams

Risk management is a decision process, not a control set: frameworks such as NIST SP 800-53 or ISO 27001 supply controls, but choosing which risks to accept or treat remains an owned management decision.[^s3][^s1] Tolerance must be explicit, or teams score risks inconsistently; SP 800-39 places that decision at the organizational tier rather than leaving it to each system owner.[^s4] And because the process is iterative, a register that is written once at go-live and never revisited does not meet either ISO 31000's or NIST's intent.[^s2][^s4]

## Connections

`kt:governance-risk-and-compliance` is broader: risk management is the "R" in GRC, sitting between governance (direction) and compliance (obligations), consistent with ISO's emphasis on integrating risk into governance.[^s2] `kt:management` is the parent discipline. `kt:nist-risk-management-framework` is the NIST system-level process that operationalizes SP 800-39's tiered approach for federal systems, and `kt:nist-cybersecurity-framework` and `kt:iso-iec-27001` are related frameworks that build risk decisions into security programs.[^s3] `kt:continuous-monitoring` corresponds to the monitor step.[^s4] `kt:information-security` is treated as a part of risk management, as its own article states, and `kt:plan-of-action-and-milestones` is the record of how identified weaknesses are being treated. `kt:risk-and-assumption-logs` is the project-delivery counterpart, applying the same likelihood-and-impact thinking to implementation risks.[^s5]

## Sources

[^s1]: International Organization for Standardization, "ISO 31000 — Risk management". https://www.iso.org/iso-31000-risk-management.html (accessed 2026-12-12)
[^s2]: International Organization for Standardization, "The new ISO 31000 keeps risk management simple". https://www.iso.org/news/ref2263.html (accessed 2026-12-12)
[^s3]: NIST, "SP 800-39, Managing Information Security Risk: Organization, Mission, and Information System View". https://csrc.nist.gov/pubs/sp/800/39/final (accessed 2026-12-12)
[^s4]: NIST, "NIST SP 800-39 (PDF)". https://nvlpubs.nist.gov/nistpubs/legacy/sp/nistspecialpublication800-39.pdf (accessed 2026-12-12)
[^s5]: Salesforce Trailhead, "Identify Cybersecurity Risks and Business Impacts". https://trailhead.salesforce.com/content/learn/modules/cybersecurity-risk-manager-responsibilities/identify-cybersecurity-risks-and-business-impacts (accessed 2026-12-12)
