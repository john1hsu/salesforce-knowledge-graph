---
id: kt:penetration-testing
type: ExternalConcept
title: Penetration Testing
aliases: [pen testing, pentest, penetration test, FedRAMP penetration test, security penetration testing]
domain: public-sector-and-compliance
summary: >-
  Security testing in which assessors mimic real-world attacks to find ways around a system's defenses, exploiting
  weaknesses to confirm them; NIST SP 800-115 describes its planning, discovery, attack and reporting phases, FedRAMP
  requires a qualified 3PAO to run it before authorization and at least every 12 months, and Salesforce publishes
  third-party test attestations while letting customers test their own deployments under its Security Assessment Agreement.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks, kt:continuous-monitoring]
related: [kt:security-assessment-plan, kt:third-party-assessment-organization, kt:fedramp, kt:shared-responsibility-model, kt:multitenancy, kt:plan-of-action-and-milestones]
relations:
  - {predicate: enables, object: kt:security-assessment-report}
  - {predicate: dependsOn, object: kt:nist-sp-800-53}
sources:
  - id: s1
    title: "SP 800-115, Technical Guide to Information Security Testing and Assessment"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/pubs/sp/800/115/final
    type: standards-body
    accessed: 2026-12-08
  - id: s2
    title: "Technical Guide to Information Security Testing and Assessment (SP 800-115, PDF)"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/legacy/SP/nistspecialpublication800-115.pdf
    type: standards-body
    accessed: 2026-12-08
  - id: s3
    title: "FedRAMP Penetration Test Guidance (Version 3)"
    publisher: FedRAMP (GSA)
    url: https://fedramp.gov/assets/resources/documents/CSP_Penetration_Test_Guidance.pdf
    type: government
    accessed: 2026-12-08
  - id: s4
    title: "Penetration Test Guidance Updates"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/2022-07-05-penetration-test-guidance
    type: government
    accessed: 2026-12-08
  - id: s5
    title: "External Security Assessments"
    publisher: Salesforce Compliance
    url: https://compliance.salesforce.com/en/external-security-assessments
    type: official-docs
    accessed: 2026-12-08
  - id: s6
    title: "Run Vulnerability Assessment and Penetration Tests (CloudHub 2.0)"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/cloudhub-2/ch2-penetration-testing-policies
    type: official-docs
    accessed: 2026-12-08
created: 2026-12-08
---

# Penetration Testing

**Penetration testing** is security testing in which assessors imitate real attackers to find ways around a system's security features, often launching real attacks against real systems and data.[^s2] NIST's guidance on the subject is SP 800-115, *Technical Guide to Information Security Testing and Assessment*, published in September 2008 to replace SP 800-42; it covers planning and conducting technical tests, analyzing findings and developing mitigation strategies.[^s1][^s2] For Salesforce teams, penetration testing shows up in two places: in the compliance packages behind government authorizations such as FedRAMP, and in the customer's own security program for the parts of a deployment it controls.[^s3][^s6]

## How it works

SP 800-115 lays out a four-stage methodology. **Planning** sets rules, gets management approval and fixes goals, with no testing yet; **discovery** gathers information and identifies potential vulnerabilities; **attack** tries to exploit them to confirm they are real; and **reporting** runs alongside the other phases and ends with mitigation recommendations.[^s2] The guide stresses that a vulnerability scanner only flags the possible existence of a weakness, whereas a penetration test tries to prove it can be exploited, which also weeds out scanner false positives.[^s2] Because live attacks can disrupt production, testing needs careful planning and notification, and the guide's Appendix B supplies a rules of engagement (ROE) template.[^s2]

## Penetration testing in FedRAMP

FedRAMP's Penetration Test Guidance, version 3 dated 30 June 2022, sets the requirements for cloud service providers seeking or holding an authorization.[^s3] FedRAMP said the revision updated guidance for existing and new threats and aligned attack vectors with current practice, after input from 3PAOs and subject-matter experts.[^s4] Its key rules:

- The test must be run by a 3PAO that has shown penetration testing proficiency, led by someone with an industry-recognized credential.[^s3]
- The initial test must happen no more than 6 months before the Security Assessment Report is submitted, and then at least every 12 months unless an authorizing body approves otherwise.[^s3]
- Six attack vectors are mandatory: external to corporate, external to the target system, tenant to CSP management system, tenant-to-tenant, mobile app to target, and client-side apps or agents to target.[^s3]
- The ROE must follow SP 800-115 Appendix B and be approved by the authorizing official (AO) before testing starts.[^s3]
- Results go into the SAR with scope, attack vectors assessed, timeline, tests and results, findings with evidence, and access paths; passwords must be masked.[^s3]

The guidance models threats from the internet, from the provider's corporate network and from insiders, and uses MITRE ATT&CK tactics to frame attacker goals.[^s3] Scope must cover every component, service and access path inside the agreed test boundary.[^s3]

## Testing Salesforce services

Salesforce publishes attestation letters on its compliance portal for penetration tests and security assessments of its services performed by third parties. These describe the tests and their scope but deliberately exclude vulnerability details, and they are listed per service and infrastructure (first-party, Hyperforce, AWS, GCP).[^s5] Customers may test what they own: MuleSoft's CloudHub 2.0 policy lets customers start testing without telling Salesforce beforehand if their own policies require it, but only against their own workers, not other Anypoint Platform services, because such testing can interfere with other tenants.[^s6] Testing must follow Salesforce's Security Assessment Agreement, a company security resource must validate findings first, and reports to the Salesforce Security Team need severity, reproduction steps and full HTTP requests and responses; raw scanner output without a proof of concept is not accepted.[^s6]

## Gotchas

The same MuleSoft page that says no advance notice is needed also asks for a Salesforce-approved assessment confirmation number when reporting, so read the current Security Assessment Agreement before testing.[^s6] Several attestation letters on the compliance portal are more than a year old, so check the date before relying on one in a vendor review.[^s5] SP 800-115 dates from 2008, so its tool examples are dated even though its methodology is still cited by FedRAMP.[^s1][^s3]

## Connections

Penetration testing is a control activity within security compliance frameworks (`kt:security-compliance-frameworks`) and recurs under continuous monitoring (`kt:continuous-monitoring`), where FedRAMP (`kt:fedramp`) requires it at least annually.[^s3] It `dependsOn` NIST SP 800-53 (`kt:nist-sp-800-53`), the control catalog FedRAMP's guidance builds on, and `enables` the Security Assessment Report (`kt:security-assessment-report`), which carries its results.[^s3] It is planned in the Security Assessment Plan (`kt:security-assessment-plan`) and performed by a 3PAO (`kt:third-party-assessment-organization`); open findings typically feed a plan of action and milestones (`kt:plan-of-action-and-milestones`).[^s3] On Salesforce, tenant-isolation risks in a multitenant platform (`kt:multitenancy`) are why customers may test only their own components, in line with the shared responsibility model (`kt:shared-responsibility-model`).[^s6][^s5]

## Sources

[^s1]: NIST CSRC, "SP 800-115, Technical Guide to Information Security Testing and Assessment". https://csrc.nist.gov/pubs/sp/800/115/final (accessed 2026-12-08)
[^s2]: NIST, "Technical Guide to Information Security Testing and Assessment" (SP 800-115, PDF). https://nvlpubs.nist.gov/nistpubs/legacy/SP/nistspecialpublication800-115.pdf (accessed 2026-12-08)
[^s3]: FedRAMP, "FedRAMP Penetration Test Guidance", Version 3. https://fedramp.gov/assets/resources/documents/CSP_Penetration_Test_Guidance.pdf (accessed 2026-12-08)
[^s4]: FedRAMP, "Penetration Test Guidance Updates". https://www.fedramp.gov/2022-07-05-penetration-test-guidance (accessed 2026-12-08)
[^s5]: Salesforce Compliance, "External Security Assessments". https://compliance.salesforce.com/en/external-security-assessments (accessed 2026-12-08)
[^s6]: MuleSoft, "Run Vulnerability Assessment and Penetration Tests" (CloudHub 2.0). https://docs.mulesoft.com/cloudhub-2/ch2-penetration-testing-policies (accessed 2026-12-08)
