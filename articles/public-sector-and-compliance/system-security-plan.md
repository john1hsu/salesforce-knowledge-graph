---
id: kt:system-security-plan
type: ExternalConcept
title: System Security Plan (SSP)
aliases: [SSP, system security plan, information system security plan, FedRAMP SSP, agency system security plan, NIST SP 800-18 security plan]
domain: public-sector-and-compliance
summary: >-
  The formal document that describes a system's security requirements, its authorization boundary and the controls
  in place or planned to meet those requirements; the centerpiece of a NIST Risk Management Framework or FedRAMP
  authorization package, written by the cloud provider for its offering and by each agency for its own use of a
  cloud service such as Salesforce.
release: "Winter '27"
status: concept
broader: [kt:nist-risk-management-framework, kt:security-compliance-frameworks]
related: [kt:fedramp, kt:plan-of-action-and-milestones, kt:oscal, kt:shared-responsibility-model, kt:security-assessment-report, kt:continuous-monitoring]
relations:
  - {predicate: dependsOn, object: kt:nist-sp-800-53}
  - {predicate: dependsOn, object: kt:fips-199}
  - {predicate: enables, object: kt:authority-to-operate}
sources:
  - id: s1
    title: "system security plan - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/system_security_plan/
    type: standards-body
    accessed: 2026-11-30
  - id: s2
    title: "Guide for Developing Security Plans for Information Technology Systems (SP 800-18 Rev 1)"
    publisher: NIST
    url: https://www.nist.gov/node/562616
    type: standards-body
    accessed: 2026-11-30
  - id: s3
    title: "SP 800-18 Rev. 2, Developing Security, Privacy, and Cybersecurity Supply Chain Risk Management Plans for Systems"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/pubs/sp/800/18/r2/ipd
    type: standards-body
    accessed: 2026-11-30
  - id: s4
    title: "System Security Plan (SSP) - FedRAMP Legacy Documentation"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/legacy/playbook/csp/authorization/ssp/
    type: government
    accessed: 2026-11-30
  - id: s5
    title: "Managing Your SSP - FedRAMP Consolidated Rules for 2026"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/2026/agencies/use/initial/ssp/
    type: government
    accessed: 2026-11-30
  - id: s6
    title: "FedRAMP SSP Contents (SSP template to OSCAL mapping)"
    publisher: FedRAMP (GSA)
    url: https://automate.fedramp.gov/documentation/ssp/4-ssp-template-to-oscal-mapping
    type: government
    accessed: 2026-11-30
created: 2026-11-30
---

# System Security Plan (SSP)

A **System Security Plan (SSP)** is the formal document that gives an overview of an information system's security requirements and describes the controls that are in place, or planned, to meet them.[^s1] NIST uses that definition across FIPS 200, SP 800-30, SP 800-39 and SP 800-137, while the newer SP 800-171 and SP 800-172 revisions expand it to cover the system boundary, the operating environment, how each requirement is met and the system's connections to other systems.[^s1] For Salesforce practitioners in government, the SSP is the document that explains, control by control, how a cloud service and the agency's configuration of it protect federal data.[^s4][^s5]

## Origins and guidance

NIST's long-standing guide is SP 800-18 Rev. 1, published in February 2006, which grounds the plan requirement in OMB Circular A-130 and FISMA.[^s2] It frames the SSP as the record of a structured process for planning cost-effective protection, shaped by input from information owners, the system owner and the senior agency information security officer, and as the place that sets out responsibilities and expected behavior for everyone who uses the system.[^s2] Agencies may vary the format as long as the guide's major sections are covered.[^s2]

SP 800-18 Rev. 2 broadens the scope. Its draft, released in June 2025, groups the security plan, the privacy plan and the cybersecurity supply chain risk management plan as **system plans** that consolidate information about the assets and people inside an authorization boundary, and the final revision was published on June 30, 2026.[^s3] The revision ties plan development to the Risk Management Framework in SP 800-37 Rev. 2, allows one consolidated plan covering all three areas, and discusses automating plans with governance, risk and compliance tools.[^s3]

## What a FedRAMP SSP contains

Under FedRAMP's legacy playbook, the provider's SSP is the security blueprint of its cloud service offering: a reviewer should be able to trace the architecture, data flows, authorization boundary and control implementations, and see where federal data is sent, processed and stored.[^s4] It covers the FIPS 199 categorization, service and deployment models, interconnections, leveraged external services and cryptographic modules, using a FedRAMP template matched to the LI-SaaS, Low, Moderate or High baseline.[^s4] Required appendices include the security controls (Appendix A), rules of behavior, contingency plan, configuration management and incident response plans, the control implementation summary and customer responsibility workbook, the integrated inventory and the POA&M.[^s4]

Each control in Appendix A records the responsible role, parameters, implementation status and control origination, followed by an implementation statement; anything short of "Implemented" is treated as other than satisfied at the independent assessment, and duties that fall on customers go under a separate customer responsibility heading.[^s4] The provider writes the SSP itself and may hire an advisor, but an advisor from a third-party assessment organization cannot also be its independent assessor.[^s4] FedRAMP has marked this playbook as reference-only since June 24, 2026, during the move to its Consolidated Rules for 2026, so check current rules before relying on it.[^s4]

## The agency's SSP

The 2026 rules describe a second, separate SSP: the agency's plan for its own information system.[^s5] An agency should produce one SSP for that system rather than a separate one per cloud service, and where it uses a FedRAMP certified offering the plan explains how the agency uses that service and which of its security capabilities it relies on.[^s5] The plan points to the provider's certification package for evidence instead of copying the provider's implementation.[^s5]

For each control, the agency records whether it implements the control itself, configures a provider capability (referencing the provider's Secure Configuration Guide), relies on a provider capability without configuring it, inherits an agency common control, or has tailored the control out with an approved rationale.[^s5] The SSP must be updated when the agency changes its use case, data, boundary, integrations or configuration, when the provider changes a capability the agency uses, or when an assessment shows a statement is wrong.[^s5] For an agency running a Salesforce org, that makes org configuration such as sharing, authentication and integrations part of the agency's SSP, while platform controls are documented in the provider's package.[^s5]

## Gotchas

An SSP describes controls; it does not prove them. Planned or partial implementations surface as findings at assessment and then become POA&M items, so an optimistic SSP only moves work downstream.[^s4] Content must stay current, and FedRAMP's acceptance criteria call for current dates and timely content.[^s4]

## Connections

The SSP is a core artifact of the NIST Risk Management Framework (`kt:nist-risk-management-framework`) and of security compliance frameworks generally (`kt:security-compliance-frameworks`).[^s1][^s3] It `dependsOn` the SP 800-53 control catalog (`kt:nist-sp-800-53`) whose controls it documents and the FIPS 199 categorization (`kt:fips-199`) that selects the baseline, and it `enables` an Authority to Operate (`kt:authority-to-operate`) by giving the authorizing official the system description to decide on.[^s1][^s4] In FedRAMP (`kt:fedramp`) it sits beside the Security Assessment Report (`kt:security-assessment-report`) and the POA&M (`kt:plan-of-action-and-milestones`), is kept current through continuous monitoring (`kt:continuous-monitoring`), and can be exchanged as OSCAL (`kt:oscal`) data, with FedRAMP mapping template sections such as the system name, FIPS 199 level, service model and responsible roles to OSCAL SSP fields.[^s4][^s6] The split between the provider's SSP and the agency's SSP is the shared responsibility model (`kt:shared-responsibility-model`) written down.[^s5]

## Sources

[^s1]: NIST CSRC, "system security plan - Glossary". https://csrc.nist.gov/glossary/term/system_security_plan/ (accessed 2026-11-30)
[^s2]: NIST, "Guide for Developing Security Plans for Information Technology Systems (SP 800-18 Rev 1)". https://www.nist.gov/node/562616 (accessed 2026-11-30)
[^s3]: NIST CSRC, "SP 800-18 Rev. 2, Developing Security, Privacy, and Cybersecurity Supply Chain Risk Management Plans for Systems". https://csrc.nist.gov/pubs/sp/800/18/r2/ipd (accessed 2026-11-30)
[^s4]: FedRAMP, "System Security Plan (SSP) - FedRAMP Legacy Documentation". https://fedramp.gov/legacy/playbook/csp/authorization/ssp/ (accessed 2026-11-30)
[^s5]: FedRAMP, "Managing Your SSP - FedRAMP Consolidated Rules for 2026". https://fedramp.gov/2026/agencies/use/initial/ssp/ (accessed 2026-11-30)
[^s6]: FedRAMP, "FedRAMP SSP Contents (SSP template to OSCAL mapping)". https://automate.fedramp.gov/documentation/ssp/4-ssp-template-to-oscal-mapping (accessed 2026-11-30)
