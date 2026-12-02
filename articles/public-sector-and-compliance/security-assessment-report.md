---
id: kt:security-assessment-report
type: ExternalConcept
title: Security Assessment Report (SAR)
aliases: [SAR, security assessment report, control assessment report, FedRAMP SAR, assessment report]
domain: public-sector-and-compliance
summary: >-
  The report in which an independent assessor documents the results of testing a system's security controls, its
  findings and residual risks, and its recommendations for correcting deficiencies; in FedRAMP it is written by a 3PAO,
  carries the Risk Exposure Table and test evidence, feeds the POA&M, and is what an authorizing official reviews before
  granting an Authority to Operate to a cloud service.
release: "Winter '27"
status: concept
broader: [kt:nist-risk-management-framework, kt:security-compliance-frameworks]
related: [kt:fedramp, kt:system-security-plan, kt:plan-of-action-and-milestones, kt:oscal]
relations:
  - {predicate: dependsOn, object: kt:nist-sp-800-53}
  - {predicate: enables, object: kt:authority-to-operate}
sources:
  - id: s1
    title: "security assessment report (SAR) - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/security_assessment_report
    type: standards-body
    accessed: 2026-12-02
  - id: s2
    title: "control assessment report - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/control_assessment_report
    type: standards-body
    accessed: 2026-12-02
  - id: s3
    title: "Security Assessment Report (SAR) - FedRAMP Legacy Documentation"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/legacy/playbook/csp/authorization/sar/
    type: government
    accessed: 2026-12-02
  - id: s4
    title: "Agency Authorization SAR Debrief Guidance"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/assets/resources/templates/FedRAMP-Agency-Authorization-SAR-Debrief-Guidance.pdf
    type: government
    accessed: 2026-12-02
  - id: s5
    title: "Assessment Results Model (OSCAL Assessment Layer)"
    publisher: NIST
    url: https://pages.nist.gov/OSCAL/learn/concepts/layer/assessment/assessment-results
    type: standards-body
    accessed: 2026-12-02
created: 2026-12-02
---

# Security Assessment Report (SAR)

A **Security Assessment Report (SAR)** is the document in which an assessor records what it found when it tested a system's security controls. The CNSSI 4009 glossary, drawing on DoD Instruction 8510.01, describes it as a disciplined, structured way to document the assessor's findings and its recommendations for correcting vulnerabilities in those controls.[^s1] NIST's current Risk Management Framework vocabulary uses the broader term **control assessment report**, defined in SP 800-53A Rev. 5 (from SP 800-37 Rev. 2) as documentation of security and privacy control assessment results, including recommendations for correcting deficiencies.[^s2] For Salesforce practitioners in government, the SAR is the independent evidence an agency reads before it authorizes a cloud service offering, alongside the provider's System Security Plan and POA&M.[^s3][^s4]

## The FedRAMP SAR

In FedRAMP, the SAR documents the results of assessing a cloud service offering (CSO) against the FedRAMP baseline controls and summarizes the risks that remain when the assessment ends.[^s3] It is developed by the Third Party Assessment Organization (3PAO), usually through several drafts as the cloud provider fixes or mitigates findings during testing, and the provider should review the final version for quality and completeness before it reaches the authorizing official (AO).[^s3]

The legacy FedRAMP playbook lists the package that travels with the report: a Risk Exposure Table (RET) and a Security Requirements Traceability Matrix (SRTM) workbook, both on FedRAMP templates, plus appendices for vulnerability scan results, documentation review findings, auxiliary documents and the penetration test report, and the evidence gathered during testing.[^s3] Reviewers are told to check that every control the SRTM marks "Other than Satisfied" appears as an open risk in the RET, unless it was corrected during testing, in which case it moves to a separate risks-corrected tab.[^s3] They should also confirm that the executive summary matches the RET, that mitigating factors behind risk adjustments and the rationale for operational requirements are well described (AOs scrutinize both, especially for risks first rated High), and that the 3PAO attested to accuracy and gave an authorization recommendation.[^s3]

## The SAR debrief

FedRAMP recommends a SAR debrief as a best practice for agency authorizations: a roughly 70-minute meeting of the cloud provider, the 3PAO, the agency's AO or representatives and the FedRAMP PMO.[^s4] The 3PAO presents the schedule and methodology for control testing, vulnerability scanning and penetration testing; validates the authorization boundary; summarizes risks from untested external services; and walks through the encryption status of every data flow and store, noting that TLS by itself does not meet the FIPS 140 requirement.[^s4] It then shows the results, risks with mitigating factors, operational requirements and its recommendation; if the recommendation is not favorable, the debrief is postponed until the issues are resolved.[^s4] The provider follows with its remediation plan, any risk adjustments, operational requirements or false positives the 3PAO did not validate (each needing agency approval), and dates for closing remaining High and Moderate risks.[^s4]

## Machine-readable SARs

NIST's OSCAL Assessment Results model was built from the information requirements of a FedRAMP SAR.[^s5] It imports the assessment plan (which in turn imports the SSP), and each result holds the reviewed controls, assessment subjects, assets, attestations, a timestamped log, observations, risks and findings; its risk entries use the same syntax as the OSCAL POA&M model.[^s5] Authors are assessors and continuous assessment tools; consumers include system owners and the AOs adjudicating an authorization.[^s5]

## Gotchas

FedRAMP marks its playbook pages as legacy reference material during the move to its Consolidated Rules for 2026, so check current rules and templates before relying on the details above.[^s3] Terminology also differs by framework: NIST now favors "control assessment report", while DoD and CNSS sources keep "SAR".[^s1][^s2]

## Connections

The SAR is an artifact of the NIST Risk Management Framework (`kt:nist-risk-management-framework`) and of security compliance frameworks generally (`kt:security-compliance-frameworks`).[^s2] It `dependsOn` the SP 800-53 control catalog (`kt:nist-sp-800-53`), whose controls it tests, and `enables` an Authority to Operate (`kt:authority-to-operate`) by giving the AO an independent recommendation.[^s2][^s3] It is a core FedRAMP (`kt:fedramp`) deliverable, assesses the controls described in the System Security Plan (`kt:system-security-plan`), and seeds the POA&M (`kt:plan-of-action-and-milestones`) with open risks.[^s3][^s4] Its OSCAL (`kt:oscal`) form is the Assessment Results model.[^s5]

## Sources

[^s1]: NIST CSRC, "security assessment report (SAR) - Glossary". https://csrc.nist.gov/glossary/term/security_assessment_report (accessed 2026-12-02)
[^s2]: NIST CSRC, "control assessment report - Glossary". https://csrc.nist.gov/glossary/term/control_assessment_report (accessed 2026-12-02)
[^s3]: FedRAMP, "Security Assessment Report (SAR) - FedRAMP Legacy Documentation". https://fedramp.gov/legacy/playbook/csp/authorization/sar/ (accessed 2026-12-02)
[^s4]: FedRAMP, "Agency Authorization SAR Debrief Guidance" (last updated 2022-07-27). https://www.fedramp.gov/assets/resources/templates/FedRAMP-Agency-Authorization-SAR-Debrief-Guidance.pdf (accessed 2026-12-02)
[^s5]: NIST, "Assessment Results Model (OSCAL Assessment Layer)". https://pages.nist.gov/OSCAL/learn/concepts/layer/assessment/assessment-results (accessed 2026-12-02)
