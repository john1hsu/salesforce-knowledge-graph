---
id: kt:plan-of-action-and-milestones
type: ExternalConcept
title: Plan of Action and Milestones (POA&M)
aliases: [POA&M, POAM, plan of action and milestones, NIST SP 800-53 CA-5, corrective action plan for security weaknesses]
domain: public-sector-and-compliance
summary: >-
  The federal risk-management document that lists each unresolved security weakness in a system together with the
  tasks, resources, milestones and scheduled completion dates for fixing it; required by NIST SP 800-53 control CA-5,
  central to FedRAMP authorization and continuous monitoring, and kept separately by agencies for the actions they
  own when they use a cloud service such as Salesforce.
release: "Winter '27"
status: concept
broader: [kt:nist-risk-management-framework, kt:security-compliance-frameworks]
related: [kt:fedramp, kt:continuous-monitoring, kt:fisma, kt:oscal]
relations:
  - {predicate: dependsOn, object: kt:nist-sp-800-53}
  - {predicate: enables, object: kt:authority-to-operate}
sources:
  - id: s1
    title: "plan of action and milestones - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/plan_of_action_and_milestones
    type: standards-body
    accessed: 2026-11-28
  - id: s2
    title: "Plans of Action & Milestones (legacy playbook)"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/legacy/playbook/csp/authorization/poam/
    type: government
    accessed: 2026-11-28
  - id: s3
    title: "Managing POA&Ms - FedRAMP Consolidated Rules for 2026"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/2026/agencies/use/ongoing/poams/
    type: government
    accessed: 2026-11-28
  - id: s4
    title: "CMS Plan of Action and Milestones (POA&M) Handbook"
    publisher: Centers for Medicare & Medicaid Services
    url: https://security.cms.gov/learn/cms-plan-action-and-milestones-poam-handbook
    type: government
    accessed: 2026-11-28
  - id: s5
    title: "OSCAL Plan of Action and Milestones Model v1.2.0 JSON Format Index"
    publisher: NIST
    url: https://pages.nist.gov/OSCAL-Reference/models/v1.2.0/plan-of-action-and-milestones/json-index/
    type: standards-body
    accessed: 2026-11-28
created: 2026-11-28
---

# Plan of Action and Milestones (POA&M)

A **Plan of Action and Milestones (POA&M)** is the document a system owner uses to track every security weakness that has been found but not yet fixed. NIST defines it, in SP 800-53 Rev. 5 and SP 800-53A Rev. 5, as a document identifying the tasks to be accomplished, the resources each needs, the milestones for meeting them and the scheduled completion dates; the CNSSI 4009 glossary traces the same wording to OMB Memorandum 02-01.[^s1] In practice it is the bridge between an assessment and an authorization decision: assessors report findings, and the POA&M records who will fix each one, how, and by when. For Salesforce practitioners in government, POA&Ms show up twice, once in the cloud provider's own authorization package and again in the agency's records for the parts of the org the agency controls.[^s2][^s3]

## What goes in a POA&M

Each entry describes one weakness, its source, a point of contact, the milestones for correcting it and a scheduled completion date, plus status and comment fields that explain any slipped dates.[^s4] The CMS handbook, a representative agency implementation, treats "weakness" as the same thing as an SP 800-53 finding or vulnerability, requires a root-cause analysis before an entry is made, and asks that milestones be specific, measurable, assignable, realistic and time-bound.[^s4] Every remediation must also name its funding: current resources, reallocated funds or staff, or a request for new funding.[^s4] Weaknesses come from many places, including audits, annual security assessments, penetration tests and vulnerability scans.[^s4]

POA&Ms can also be exchanged as data. NIST's OSCAL project defines a machine-readable POA&M model whose top level holds metadata, observations, risks, findings, the POA&M items themselves, local definitions and back matter.[^s5]

## POA&Ms in FedRAMP

Under the legacy FedRAMP playbook, control CA-5 requires a cloud provider to maintain its POA&M in the FedRAMP template and to submit it with the initial authorization package; the authorizing official may insist that some open risks be fixed before authorizing.[^s2] The initial POA&M must contain an item for every risk in the Security Assessment Report's risk exposure table, with open items on an Open tab and remediated items on a Closed tab for the assessor to validate at the next annual assessment.[^s2] The playbook sets remediation windows from discovery: 30 days for critical and high, 90 days for moderate and 180 days for low.[^s2]

The template also records special cases. A **risk adjustment** lowers a scanner's rating because of compensating controls; a **false positive** is closed once validated; and an **operational requirement** marks a finding that cannot be remediated, which FedRAMP will not approve for a high vulnerability.[^s2] A **vendor dependency** waits on an upstream fix: it needs no approval but stays open, requires a vendor check-in at least monthly, and a high-risk one must be mitigated to moderate within 30 days.[^s2] FedRAMP labels this playbook reference material during its move to the Consolidated Rules for 2026, so confirm current rules before relying on these numbers.[^s2]

## The agency's own POA&M

The 2026 rules draw a clear line. Providers detect, report and remediate vulnerabilities in their offering, and their vulnerability lists are not automatically agency POA&Ms; agencies should not ask providers to convert them.[^s3] An agency creates its own entry only when it has an action to take, fund or accept, such as changing its configuration of the service, improving a control it manages, tracking a compensating control, or accepting continued use while a provider-reported vulnerability affects its risk.[^s3] For an agency running a Salesforce org, the POA&M therefore covers the agency-managed configuration and controls, while platform vulnerability remediation stays with the provider.[^s3]

## Gotchas

A POA&M is a plan to resolve risk, not a way to avoid it: when a fix is impossible, agencies such as CMS route the weakness through a formal risk-acceptance decision by the authorizing official instead.[^s4] Timeframes vary by program; CMS, for example, gives critical weaknesses 15 days and low ones 365, so always use the governing program's numbers.[^s4][^s2]

## Connections

The POA&M is an artifact of the NIST Risk Management Framework (`kt:nist-risk-management-framework`) and of security compliance frameworks generally (`kt:security-compliance-frameworks`).[^s1] It `dependsOn` the SP 800-53 catalog (`kt:nist-sp-800-53`), where control CA-5 requires it, and `enables` an Authority to Operate (`kt:authority-to-operate`) by documenting how residual risk will be closed.[^s1][^s2] It is a core FedRAMP (`kt:fedramp`) deliverable, is updated throughout continuous monitoring (`kt:continuous-monitoring`), supports FISMA (`kt:fisma`) reporting by agencies, and can be exchanged in OSCAL (`kt:oscal`) format.[^s2][^s3][^s4][^s5]

## Sources

[^s1]: NIST CSRC, "plan of action and milestones - Glossary". https://csrc.nist.gov/glossary/term/plan_of_action_and_milestones (accessed 2026-11-28)
[^s2]: FedRAMP, "Plans of Action & Milestones (legacy playbook)". https://fedramp.gov/legacy/playbook/csp/authorization/poam/ (accessed 2026-11-28)
[^s3]: FedRAMP, "Managing POA&Ms - FedRAMP Consolidated Rules for 2026". https://fedramp.gov/2026/agencies/use/ongoing/poams/ (accessed 2026-11-28)
[^s4]: CMS, "CMS Plan of Action and Milestones (POA&M) Handbook". https://security.cms.gov/learn/cms-plan-action-and-milestones-poam-handbook (accessed 2026-11-28)
[^s5]: NIST, "OSCAL Plan of Action and Milestones Model v1.2.0 JSON Format Index". https://pages.nist.gov/OSCAL-Reference/models/v1.2.0/plan-of-action-and-milestones/json-index/ (accessed 2026-11-28)
