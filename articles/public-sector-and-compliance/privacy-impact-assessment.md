---
id: kt:privacy-impact-assessment
type: ExternalConcept
title: Privacy Impact Assessment (PIA)
aliases: [PIA, privacy impact assessment, E-Government Act Section 208 PIA, federal PIA]
domain: public-sector-and-compliance
summary: >-
  An analysis, and the published document recording it, of how a system handles identifiable information: whether
  that handling conforms to privacy law and policy, what risks it creates, and which protections mitigate them; US
  federal agencies must complete one under Section 208 of the E-Government Act of 2002 before building or buying IT
  that handles personal data about the public, including Salesforce-based systems.
release: "Winter '27"
status: concept
broader: [kt:nist-risk-management-framework, kt:security-compliance-frameworks]
related: [kt:fisma, kt:system-security-plan, kt:government-cloud-plus, kt:gdpr-international-transfers, kt:data-classification]
relations:
  - {predicate: dependsOn, object: kt:e-government-act}
  - {predicate: contrastsWith, object: kt:data-protection-impact-assessment}
sources:
  - id: s1
    title: "privacy impact assessment (PIA) - Glossary"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/privacy_impact_assessment
    type: standards-body
    accessed: 2026-12-07
  - id: s2
    title: "M-03-22, OMB Guidance for Implementing the Privacy Provisions of the E-Government Act of 2002"
    publisher: Office of Management and Budget (archived)
    url: https://georgewbush-whitehouse.archives.gov/omb/memoranda/m03-22.html
    type: government
    accessed: 2026-12-07
  - id: s3
    title: "E-Government Act of 2002"
    publisher: U.S. Department of Justice, Office of Privacy and Civil Liberties
    url: https://www.justice.gov/opcl/e-government-act-2002
    type: government
    accessed: 2026-12-07
  - id: s4
    title: "Privacy Impact Assessments"
    publisher: U.S. National Archives and Records Administration
    url: https://www.archives.gov/privacy/privacy-impact-assessments
    type: government
    accessed: 2026-12-07
  - id: s5
    title: "Salesforce Platform (Cloud Environment) v.2 Privacy Impact Assessment"
    publisher: Consumer Financial Protection Bureau
    url: https://files.consumerfinance.gov/f/documents/cfpb_salesforce-platform-cloud-environment_pia_2025-08.pdf
    type: government
    accessed: 2026-12-07
  - id: s6
    title: "Data Protection Impact Assessments & Salesforce Services"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/legal/Privacy/dpia-and-salesforce-services.pdf
    type: official-docs
    accessed: 2026-12-07
created: 2026-12-07
---

# Privacy Impact Assessment (PIA)

A **Privacy Impact Assessment (PIA)** is an analysis of how a system handles information that identifies people. NIST's glossary, following OMB Circular A-130, gives it three jobs: confirm that the handling conforms to legal, regulatory and policy privacy requirements; determine the risks and effects of handling identifiable information in an electronic system; and evaluate the protections that mitigate those risks.[^s1] The same glossary notes that a PIA is both the analysis and the formal document that records its process and outcome.[^s1] For Salesforce practitioners in government, the PIA is the privacy counterpart of the security authorization package: an agency standing up a Salesforce org that holds data about the public usually has to publish one.[^s5]

## Legal basis and triggers

The requirement comes from Section 208 of the E-Government Act of 2002, which tells federal agencies to conduct PIAs when they develop or procure IT that collects, maintains or disseminates identifiable information, or make substantial changes to such IT, and to make the PIAs public.[^s3] OMB memorandum M-03-22 (September 2003) implements the section. It requires a PIA before developing or procuring such IT for information about members of the public, and before starting a new electronic collection of identifiable information from ten or more persons, excluding federal agencies and employees.[^s2] Existing PIAs must be updated when a change creates new privacy risk, for example converting paper records to electronic form, merging databases, adding public authentication, pulling in commercial data, or significant changes to how the system is managed or what technology it uses.[^s2] OMB also lists cases needing no PIA. Examples include systems that collect nothing identifiable about the public, sites whose only contact is feedback, and minor changes that add no new risk.[^s2]

## What a PIA contains

M-03-22 requires a PIA to state what information is collected and why, how it will be used, with whom it is shared, what chances people have to decline or consent, how it is secured, and whether a Privacy Act system of records is created. It must also record the choices the agency made as a result of the analysis.[^s2] Depth should match the sensitivity of the data and the size and complexity of the system: major systems get extensive analysis, routine ones may use a checklist.[^s2] A reviewing official approves it, typically the CIO or a designee who did not procure the system or write the PIA. It is published unless that would raise security or classification concerns, and it should not itself contain identifiable information.[^s2] Agencies maintain PIAs over the system's life; NARA, for instance, reviews its PIAs every year and updates them when a system or its data changes.[^s4]

## PIAs for Salesforce orgs

The Consumer Financial Protection Bureau's 2025 PIA for its Salesforce Platform shows the pattern. It describes Salesforce as an external platform-as-a-service CRM hosting several consumer, stakeholder and internal workflow applications in Salesforce Government Cloud, with Salesforce Own for backup and archiving.[^s5] The analysis is organized by the Fair Information Practice Principles, with sections on the information collected, limits on collection and retention, uses, notice, external sharing, and accountability and security. Each section ends with a risk and its mitigation.[^s5] Mitigations include role-based access, SAML single sign-on, multi-factor authentication for external users, audit-log reviews, encryption, and an authorization to operate under the NIST Risk Management Framework.[^s5] The platform PIA does not analyze each use case; each Salesforce application gets its own PIA alongside its system of records notice and records schedule.[^s5] That split is a useful template for any multi-app government org.

## Gotchas

M-03-22 is archived as historical, so check current OMB policy, especially Circular A-130, before relying on its details.[^s1][^s2] A PIA is the agency's document: Salesforce supplies material but does not write it. Salesforce's own guidance for the GDPR equivalent says the customer, as controller, stays responsible for data subject rights, security configuration and appropriate use. Salesforce acts as processor on the customer's documented instructions.[^s6]

## Connections

The PIA sits within the NIST Risk Management Framework (`kt:nist-risk-management-framework`), whose control publications reuse the A-130 definition, and among security and privacy compliance frameworks generally (`kt:security-compliance-frameworks`).[^s1] It `dependsOn` the E-Government Act (`kt:e-government-act`), whose Section 208 mandates it.[^s3] It travels with FISMA (`kt:fisma`) authorization work and the System Security Plan (`kt:system-security-plan`): the CFPB PIA cites a completed authorization to operate as one of its controls.[^s5] Agencies often run these systems on Government Cloud Plus (`kt:government-cloud-plus`), whose FedRAMP High authorization the CFPB PIA cites among its risk mitigations.[^s5] It `contrastsWith` the GDPR Data Protection Impact Assessment (`kt:data-protection-impact-assessment`), for which Salesforce publishes customer guidance, and relates to GDPR transfer analysis (`kt:gdpr-international-transfers`).[^s6] Data classification (`kt:data-classification`) feeds the "what is collected" section, because the PIA must name the categories of personal data a system holds.[^s2][^s5]

## Sources

[^s1]: NIST CSRC, "privacy impact assessment (PIA) - Glossary". https://csrc.nist.gov/glossary/term/privacy_impact_assessment (accessed 2026-12-07)
[^s2]: OMB, "M-03-22, OMB Guidance for Implementing the Privacy Provisions of the E-Government Act of 2002" (2003-09-26, archived). https://georgewbush-whitehouse.archives.gov/omb/memoranda/m03-22.html (accessed 2026-12-07)
[^s3]: U.S. DOJ Office of Privacy and Civil Liberties, "E-Government Act of 2002". https://www.justice.gov/opcl/e-government-act-2002 (accessed 2026-12-07)
[^s4]: NARA, "Privacy Impact Assessments". https://www.archives.gov/privacy/privacy-impact-assessments (accessed 2026-12-07)
[^s5]: CFPB, "Salesforce Platform (Cloud Environment) v.2 Privacy Impact Assessment" (2025-08-04). https://files.consumerfinance.gov/f/documents/cfpb_salesforce-platform-cloud-environment_pia_2025-08.pdf (accessed 2026-12-07)
[^s6]: Salesforce, "Data Protection Impact Assessments & Salesforce Services" (updated June 2025). https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/legal/Privacy/dpia-and-salesforce-services.pdf (accessed 2026-12-07)
