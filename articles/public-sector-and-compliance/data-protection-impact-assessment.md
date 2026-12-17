---
id: kt:data-protection-impact-assessment
type: ExternalConcept
title: Data Protection Impact Assessment (DPIA)
aliases: [DPIA, GDPR Article 35 assessment, Article 35 DPIA]
domain: public-sector-and-compliance
summary: >-
  The documented risk analysis that GDPR Article 35 requires a controller to complete before processing personal data
  in ways likely to put people's rights and freedoms at high risk; for a Salesforce org the customer owns it, and
  Salesforce, as processor, supplies supporting information.
release: "Winter '27"
status: concept
broader: [kt:general-data-protection-regulation, kt:risk-management]
related: [kt:data-classification, kt:gdpr-international-transfers, kt:shared-responsibility-model, kt:agentforce, kt:einstein-trust-layer]
relations:
  - {predicate: contrastsWith, object: kt:privacy-impact-assessment}
sources:
  - id: s1
    title: "Regulation (EU) 2016/679 (GDPR), Articles 35 and 36"
    publisher: legislation.gov.uk (The National Archives)
    url: https://legislation.gov.uk/eur/2016/679/chapter/IV/section/3/adopted?view=plain
    type: government
    accessed: 2026-12-17
  - id: s2
    title: "When do we need to do a DPIA?"
    publisher: UK Information Commissioner's Office
    url: https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/when-do-we-need-to-do-a-dpia
    type: government
    accessed: 2026-12-17
  - id: s3
    title: "How do we do a DPIA?"
    publisher: UK Information Commissioner's Office
    url: https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/how-do-we-do-a-dpia
    type: government
    accessed: 2026-12-17
  - id: s4
    title: "Template [2026] for Data Protection Impact Assessment: Explainer (version 1.0)"
    publisher: European Data Protection Board
    url: https://www.edpb.europa.eu/system/files/2026-04/edpb_dpia_template_explainer_2026_v1_en.pdf
    type: government
    accessed: 2026-12-17
  - id: s5
    title: "Data Protection Impact Assessments & Salesforce Services (updated June 2025)"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/legal/Privacy/dpia-and-salesforce-services.pdf
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "Data Processing Addendum (revision April 2026)"
    publisher: Salesforce
    url: https://www.salesforce.com/wp-content/uploads/sites/4/documents/legal/Agreements/data-processing-addendum.pdf
    type: official-docs
    accessed: 2026-12-17
  - id: s7
    title: "Agentforce Privacy FAQ (June 2025)"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/legal/Privacy/agentforce-privacy-FAQ.pdf
    type: official-docs
    accessed: 2026-12-17
  - id: s8
    title: "Implement a GDPR Compliance Program"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/european-union-privacy-law-basics/implement-a-gdpr-compliance-program
    type: official-learning
    accessed: 2026-12-17
created: 2026-12-17
---

# Data Protection Impact Assessment (DPIA)

A **Data Protection Impact Assessment (DPIA)** is the risk analysis a controller must complete *before* it starts processing that is likely to result in a high risk to people's rights and freedoms. Article 35 of the GDPR sets the duty, and one assessment may cover several similar operations with similar risks.[^s1] On Salesforce, the customer is the controller for the data in its org, so deciding whether a DPIA is needed, and completing it, falls to the customer.[^s5]

## When one is required

Article 35(3) names three cases that always qualify, as examples rather than a complete list:[^s1]

- Systematic, extensive evaluation of people by automated processing, including profiling, that leads to decisions with legal or similarly significant effects.[^s1]
- Large-scale processing of special category data or data about criminal convictions and offences.[^s1]
- Large-scale, systematic monitoring of a publicly accessible area.[^s1]

Supervisory authorities must also publish lists of processing that needs a DPIA, and may publish lists of processing that doesn't.[^s1] For everything else, the UK regulator (ICO) relays nine indicators from EU guidelines, among them scoring, sensitive data, large scale, combining datasets, vulnerable people and innovative technology. Two together usually point to a DPIA, though this isn't a strict rule and one can be enough.[^s2]

Several common Salesforce projects can touch these indicators: lead scoring, merging customer data from many sources, or putting an AI agent in front of the public. That is a prompt to screen the project, not proof that a DPIA is due. If you decide against one, the ICO advises recording why.[^s2]

## What it must contain

The GDPR sets four minimum elements:[^s1]

1. A systematic description of the processing and its purposes.[^s1]
2. An assessment of necessity and proportionality.[^s1]
3. An assessment of the risks to individuals.[^s1]
4. The measures planned to address those risks.[^s1]

The controller must seek the advice of its data protection officer, if it has one, and where appropriate the views of the people affected.[^s1] The ICO turns this into seven steps, from identifying the need to signing off and recording outcomes, and suggests involving security staff and processors.[^s3]

In March 2026 the European Data Protection Board adopted version 1.0 of a DPIA template for public consultation. Its explainer says controllers may still use the methodology of their choice; the template records the minimum that should be documented.[^s4]

If high risk would remain after mitigation, the controller must consult the supervisory authority before starting. Where the authority thinks the processing would break the GDPR, it has up to eight weeks to give written advice, extendable by six.[^s1]

## Completing one for a Salesforce org

Salesforce publishes a question-and-answer document to help customers fill in their own DPIAs. It isn't legal advice and sets no threshold for when a DPIA is needed.[^s5] Useful inputs include:

- **Data location and recipients:** the Infrastructure and Sub-processors documentation lists both, and customers can subscribe to notices of new sub-processors.[^s5]
- **Security measures:** Salesforce describes its controls in the Security, Privacy and Architecture documentation, while the customer configures roles, permissions and other settings.[^s5]
- **Retention:** the customer decides how long to keep data; Salesforce doesn't delete it during the contract term unless instructed.[^s5]
- **Contractual help:** section 6.4 of the Data Processing Addendum promises reasonable cooperation on request, where the customer lacks the information and Salesforce has it.[^s6]

For Agentforce, the privacy FAQ says the need for a DPIA depends on the use case, and that customers decide how much autonomy an agent has.[^s7] It also says third-party model providers don't retain customer data or train on it, and that customer data is stored in the underlying services, not in Agentforce itself.[^s7]

## Gotchas

- **Vendor papers aren't a DPIA.** Trailhead warns that compliance is a partnership and customers can't rely on Salesforce alone.[^s8]
- **Inventory first.** Trailhead places the data inventory and register of processing activities ahead of the DPIAs, which then cover each high-risk activity.[^s8]
- **It isn't one-off.** The controller must review the processing against the DPIA at least when the risk changes.[^s1] A new agent, data source or integration is a sensible moment to check.
- **Check the dates.** Salesforce's DPIA document and Agentforce FAQ date from June 2025, so confirm AI details against current documentation.[^s5][^s7]
- **UK guidance is moving.** The ICO pages are under review because of the Data (Use and Access) Act.[^s2][^s3]

## Connections

The DPIA is a duty within the `kt:general-data-protection-regulation` and a specialised form of `kt:risk-management`, focused on harm to individuals.[^s1] It **contrasts with** the `kt:privacy-impact-assessment`: Salesforce's DPIA guidance is written for controllers under data protection law, whereas that node covers the US federal exercise.[^s5] `kt:data-classification` helps identify the special category data that can trigger a DPIA.[^s1] `kt:gdpr-international-transfers` supplies the transfer safeguards the ICO expects a DPIA to consider.[^s3] The `kt:shared-responsibility-model` explains the split between Salesforce's controls and the customer's configuration.[^s5] For `kt:agentforce` projects, the `kt:einstein-trust-layer` provides several mitigations to record, such as audit trails and toxicity scoring.[^s5]

## Sources

[^s1]: legislation.gov.uk (The National Archives), "Regulation (EU) 2016/679 (GDPR), Articles 35 and 36". https://legislation.gov.uk/eur/2016/679/chapter/IV/section/3/adopted?view=plain (accessed 2026-12-17)
[^s2]: UK Information Commissioner's Office, "When do we need to do a DPIA?". https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/when-do-we-need-to-do-a-dpia (accessed 2026-12-17)
[^s3]: UK Information Commissioner's Office, "How do we do a DPIA?". https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/data-protection-impact-assessments-dpias/how-do-we-do-a-dpia (accessed 2026-12-17)
[^s4]: European Data Protection Board, "Template [2026] for Data Protection Impact Assessment: Explainer (version 1.0)". https://www.edpb.europa.eu/system/files/2026-04/edpb_dpia_template_explainer_2026_v1_en.pdf (accessed 2026-12-17)
[^s5]: Salesforce, "Data Protection Impact Assessments & Salesforce Services (updated June 2025)". https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/legal/Privacy/dpia-and-salesforce-services.pdf (accessed 2026-12-17)
[^s6]: Salesforce, "Data Processing Addendum (revision April 2026)". https://www.salesforce.com/wp-content/uploads/sites/4/documents/legal/Agreements/data-processing-addendum.pdf (accessed 2026-12-17)
[^s7]: Salesforce, "Agentforce Privacy FAQ (June 2025)". https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/legal/Privacy/agentforce-privacy-FAQ.pdf (accessed 2026-12-17)
[^s8]: Trailhead, "Implement a GDPR Compliance Program". https://trailhead.salesforce.com/content/learn/modules/european-union-privacy-law-basics/implement-a-gdpr-compliance-program (accessed 2026-12-17)
