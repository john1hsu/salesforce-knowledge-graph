---
id: kt:government-procurement
type: ExternalConcept
title: Government Procurement
aliases: [public procurement, public sector procurement, government purchasing, government contracting]
domain: public-sector-and-compliance
summary: >-
  The purchase of goods, services and works by governments and state-owned enterprises under rules meant to keep
  buying open, fair and accountable. It decides how agencies can buy Salesforce licenses and services: through
  which contract vehicle, with how much competition, and under what price terms.
release: "Winter '27"
status: concept
broader: [kt:business-administration]
related: [kt:public-sector-solutions, kt:govramp, kt:section-508-accessibility, kt:licensing-strategy, kt:statement-of-work, kt:life-cycle-cost-estimate]
relations:
  - {predicate: hasPart, object: kt:statement-of-objectives}
  - {predicate: hasPart, object: kt:performance-work-statement}
  - {predicate: contrastsWith, object: kt:contracts}
sources:
  - id: s1
    title: "Public procurement"
    publisher: OECD
    url: https://www.oecd.org/en/topics/public-procurement
    type: government
    accessed: 2026-12-15
  - id: s2
    title: "The plurilateral Agreement on Government Procurement (GPA)"
    publisher: World Trade Organization
    url: https://www.wto.org/english/tratop_e/gproc_e/gp_gpa_e.htm
    type: government
    accessed: 2026-12-15
  - id: s3
    title: "Government procurement - plurilateral agreement - overview"
    publisher: World Trade Organization
    url: https://www.wto.org/english/tratop_e/gproc_e/gpa_overview_e.htm
    type: government
    accessed: 2026-12-15
  - id: s4
    title: "Noncompetitive Federal Contract Awards: Other than Full and Open Competition (R48980)"
    publisher: Congressional Research Service (via EveryCRSReport.com)
    url: https://www.everycrsreport.com/files/2026-06-10_R48980_924823dae3c93fd5ad592bafe1e9d104e414e84b.html
    type: government
    accessed: 2026-12-15
  - id: s5
    title: "GSA, Salesforce Collaboration Cuts Costs for Government"
    publisher: U.S. General Services Administration
    url: https://www.gsa.gov/about-gsa/newsroom/news-releases/gsa-salesforce-reach-agreement-to-cut-costs-for-government-05192025
    type: government
    accessed: 2026-12-15
  - id: s6
    title: "U.S. Army Awards Salesforce $5.6B Contract"
    publisher: Salesforce News
    url: https://www.salesforce.com/news/?p=92000
    type: news
    accessed: 2026-12-15
  - id: s7
    title: "Salesforce Government Procurement Contracts"
    publisher: Carahsoft
    url: https://www.carahsoft.com/salesforce/contracts
    type: partner
    accessed: 2026-12-15
created: 2026-12-15
---

# Government Procurement

**Government procurement**, also called public procurement, is the buying of goods, services and works by governments and state-owned enterprises.[^s1] The World Trade Organization (WTO) puts it at typically 10–15% of a country's GDP.[^s3] Because the money is public, the OECD says governments are expected to buy efficiently and with high standards of integrity.[^s1]

For a Salesforce team, procurement is a delivery constraint as much as a sales step. It settles which contract an agency can order from, whether the work must be competed, and how long prices hold.[^s4][^s5][^s7]

## How it works

### International rules

The WTO **Agreement on Government Procurement (GPA)** opens procurement markets among the members that join it. It is plurilateral, so not every WTO member is bound: it has 22 parties covering 49 WTO members.[^s2] The current version, GPA 2012, took effect on April 6, 2014 for the parties that had ratified it.[^s2] Three ideas anchor the agreement: non-discrimination, transparency, and a ban on offsets.[^s3]

The GPA doesn't cover every purchase. It applies to the entities, goods and services each party lists in its schedules, and only above set values. For many parties the threshold for goods and services bought by central government is 130,000 special drawing rights (SDR). Higher thresholds apply to sub-central bodies.[^s3]

### Competition in U.S. federal buying

The Competition in Contracting Act of 1984 requires executive agencies to seek **full and open competition**, meaning every responsible source may submit a sealed bid or competitive proposal.[^s4] The law allows seven exceptions:[^s4]

- Only one responsible source can meet the need.[^s4]
- The need is unusually urgent and compelling.[^s4]
- The award maintains industrial mobilization, or engineering, research or development capability, or obtains expert services.[^s4]
- An international agreement dictates the source.[^s4]
- A statute authorizes or requires the award.[^s4]
- Competition would compromise national security.[^s4]
- The agency head finds that the public interest requires it.[^s4]

Exceptions are common. In fiscal year 2025 federal agencies obligated about $793 billion on contracts, and almost $278 billion of that, or 35%, was noncompetitive.[^s4]

A vendor that objects to an award can protest to the buying agency, the Government Accountability Office (GAO) or the Court of Federal Claims. A GAO protest triggers an automatic stay; a court protest does not.[^s4]

## How agencies buy Salesforce

Agencies often order through an existing **contract vehicle**, sometimes held by a reseller.[^s7] Three patterns show the range:

- **Reseller-held vehicles.** Carahsoft lists federal options for Salesforce that include the GSA Multiple Award Schedule, NASA SEWP V and ITES-SW2, plus NASPO and individual state contracts for state and local buyers.[^s7]
- **Government-wide pricing.** In May 2025 GSA announced a OneGov agreement that cut Slack Enterprise Grid prices by 90% for federal agencies through November 30, 2025. It based pricing on total government volume instead of separate agency deals.[^s5]
- **Direct agency contracts.** In January 2026 the U.S. Army awarded a Salesforce subsidiary an indefinite delivery, indefinite quantity (IDIQ) contract: a five-year base ordering period, a five-year option, and a $5.6 billion ceiling.[^s6]

## Limits and gotchas

- **A ceiling is not revenue or scope.** Salesforce notes that the Army's $5.6 billion figure is not a guaranteed purchase amount; orders define the actual work.[^s6]
- **Vehicles expire.** Carahsoft shows SEWP V running to January 31, 2027 and its GSA Schedule contract to August 21, 2028, so check dates before planning a renewal or a new phase around one.[^s7]
- **Promotional prices lapse.** The 2025 Slack discount had a fixed end date, so a multi-year cost estimate shouldn't assume that such a rate continues.[^s5]
- **Protests can move the start date.** Because a GAO protest brings an automatic stay, leave slack between the planned award and project kickoff.[^s4]
- **Rules vary by buyer.** The competition rules above bind U.S. executive agencies, while the GPA binds only its parties and the entities they list. State, local and non-U.S. customers need their own check.[^s3][^s4]

## Connections

Government procurement is a specialized branch of `kt:business-administration`: purchasing, with added duties of integrity and openness.[^s1] Its main U.S. rulebook is `kt:federal-acquisition-regulation`, and it **has parts** such as `kt:statement-of-objectives` and `kt:performance-work-statement`, the documents that tell bidders what the agency needs. Those play the role that a `kt:statement-of-work` plays in commercial projects. `kt:govramp` and `kt:section-508-accessibility` supply security and accessibility requirements that public buyers add to purchases. It bears on `kt:licensing-strategy` because the vehicle and its pricing terms shape what an agency pays, including for `kt:public-sector-solutions`.[^s5][^s7] It **contrasts with** `kt:contracts`, the Salesforce object that records an agreement: one is the buying process, the other a CRM record.

## Sources

[^s1]: OECD, "Public procurement". https://www.oecd.org/en/topics/public-procurement (accessed 2026-12-15)
[^s2]: World Trade Organization, "The plurilateral Agreement on Government Procurement (GPA)". https://www.wto.org/english/tratop_e/gproc_e/gp_gpa_e.htm (accessed 2026-12-15)
[^s3]: World Trade Organization, "Government procurement - plurilateral agreement - overview". https://www.wto.org/english/tratop_e/gproc_e/gpa_overview_e.htm (accessed 2026-12-15)
[^s4]: Congressional Research Service, "Noncompetitive Federal Contract Awards: Other than Full and Open Competition" (R48980, June 10, 2026). https://www.everycrsreport.com/files/2026-06-10_R48980_924823dae3c93fd5ad592bafe1e9d104e414e84b.html (accessed 2026-12-15)
[^s5]: U.S. General Services Administration, "GSA, Salesforce Collaboration Cuts Costs for Government" (May 19, 2025). https://www.gsa.gov/about-gsa/newsroom/news-releases/gsa-salesforce-reach-agreement-to-cut-costs-for-government-05192025 (accessed 2026-12-15)
[^s6]: Salesforce News, "U.S. Army Awards Salesforce $5.6B Contract" (January 26, 2026). https://www.salesforce.com/news/?p=92000 (accessed 2026-12-15)
[^s7]: Carahsoft, "Salesforce Government Procurement Contracts". https://www.carahsoft.com/salesforce/contracts (accessed 2026-12-15)
