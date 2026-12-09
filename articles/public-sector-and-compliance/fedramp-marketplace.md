---
id: kt:fedramp-marketplace
type: ExternalConcept
title: FedRAMP Marketplace
aliases: [marketplace.fedramp.gov, FedRAMP Marketplace listing, FedRAMP Marketplace designations]
domain: public-sector-and-compliance
summary: >-
  GSA's public, searchable database of cloud service offerings that hold or are pursuing a FedRAMP designation,
  together with the agencies using them and recognized assessors; agencies use it to find reusable authorization
  packages, such as Salesforce Government Cloud Plus (FR2003061248).
release: "Winter '27"
status: concept
broader: [kt:fedramp]
related: [kt:government-cloud-plus, kt:fedramp-high, kt:fedramp-20x, kt:third-party-assessment-organization]
relations:
  - {predicate: consumedBy, object: kt:authority-to-operate}
sources:
  - id: s1
    title: "The FedRAMP Marketplace (Agency Authorization Playbook)"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/docs/rev5/playbook/agency/authorization/marketplace/
    type: government
    accessed: 2026-12-09
  - id: s2
    title: "How does a cloud service provider (CSP) get listed on FedRAMP's Marketplace?"
    publisher: FedRAMP (GSA)
    url: https://help.fedramp.gov/hc/en-us/articles/27703689134107-How-does-a-cloud-service-provider-CSP-get-listed-on-FedRAMP-s-Marketplace
    type: government
    accessed: 2026-12-09
  - id: s3
    title: "FedRAMP Marketplace Designations (Brand Guidelines)"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/brand/fedramp-marketplace/marketplace-designations/
    type: government
    accessed: 2026-12-09
  - id: s4
    title: "RFC-0021 Expanding the FedRAMP Marketplace"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/rfcs/0021
    type: government
    accessed: 2026-12-09
  - id: s5
    title: "Salesforce Government Cloud Plus (FR2003061248) Marketplace listing"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/marketplace/products/FR2003061248/
    type: government
    accessed: 2026-12-09
  - id: s6
    title: "FedRAMP - Salesforce Government Cloud Plus (High)"
    publisher: Salesforce
    url: https://compliance.salesforce.com/en/documents/a005A00000t4NpRQAU
    type: official-docs
    accessed: 2026-12-09
  - id: s7
    title: "Department of Justice (agency page 22-021-14)"
    publisher: FedRAMP (GSA)
    url: https://www.fedramp.gov/marketplace/agencies/22-021-14
    type: government
    accessed: 2026-12-09
created: 2026-12-09
---

# FedRAMP Marketplace

The FedRAMP Marketplace is the public catalogue run by the FedRAMP program at GSA. FedRAMP describes it as a searchable, sortable database of cloud service offerings (CSOs) that have achieved a FedRAMP designation.[^s1] Besides the offerings themselves, it shows which agencies use each authorized offering and which third-party assessment organizations (3PAOs) FedRAMP recognizes, so an agency can research a product, its adopters and its assessor in one place.[^s1] Private cloud offerings are not listed.[^s2]

For a Salesforce public-sector project, the Marketplace is usually the first stop: it is where a federal security team confirms that the environment they plan to use is actually certified, at what level, and how many other agencies already rely on it.[^s5]

## Designations

The long-standing Rev5 scheme has three listing designations:[^s1][^s2]

- **FedRAMP Ready**: a 3PAO attests to the offering's readiness and the PMO approves its Readiness Assessment Report.[^s2]
- **FedRAMP In Process**: the provider is actively working toward authorization with an agency (or, historically, the JAB).[^s2]
- **FedRAMP Authorized**: authorization is complete and the security package is available for agency review and reuse.[^s2]

FedRAMP warns that labels such as "FedRAMP Compliant" or "FedRAMP Equivalent" are not designations it certifies.[^s1] Its current brand guidance relabels listings as **FedRAMP Certified (Rev5)**, a point-in-time assessment based mainly on reviewed paperwork, and **FedRAMP Validated (20x)**, for services that continuously validate their security posture.[^s3] Each listing now carries a certification profile of type (Rev5 or 20x), class and path (program or agency certification).[^s3] Classes A through D replace the older names: Class A maps to Ready, B to Low, C to Moderate and D to High, and Class D is limited to agency-sponsored paths.[^s3]

## Using it to reuse a package

An authorized listing signals that the offering is available for government-wide use; an agency still reviews the package and issues its own ATO.[^s1] Each listing shows an authorization count of ATOs and ATUs, including reuse, which is a quick measure of adoption.[^s5] Agency pages work the other way round: the Department of Justice Civil Division page, for example, lists two certified offerings, one of which is Salesforce Government Cloud Plus.[^s7]

Salesforce's compliance site explains the access path for its package. Federal staff complete the FedRAMP Package Access Request Form and email it from a .gov or .mil address; the PMO processes it and notifies Salesforce, which grants access to its Public Sector Document Portal.[^s6] State, local and quasi-governmental agencies and implementation partners instead request access through their Salesforce account executive.[^s6]

## The Salesforce listing

As of this run, listing FR2003061248 shows Salesforce Government Cloud Plus as FedRAMP Certified, Rev5, JAB path, Class D (High), in the ongoing-certification phase, certified since May 27, 2020, with 66 authorizations.[^s5] Salesforce notes that this documentation covers only the environment branded and sold as Government Cloud Plus, not commercial orgs.[^s6] The count changes over time (an earlier article in this graph recorded 67), so quote it with an access date.[^s5]

## Proposed changes

RFC-0021 proposes widening the Marketplace. It would add a Preparation state for providers getting ready for certification or validation, and would require all providers to share general pricing.[^s4] It would also list advisory firms, and make each offering choose either Rev5 certification or 20x validation.[^s4] Under the proposal, a Preparation listing must become Certified or Validated within 12 months or be removed for at least six months.[^s4] Treat these as proposals until FedRAMP confirms their adoption.[^s4]

## Connections

The Marketplace is the public face of `kt:fedramp`, and its class labels carry the `kt:fedramp-high` baseline forward as Class D.[^s3] Its Validated designation exists because of `kt:fedramp-20x`.[^s3] It lists recognized `kt:third-party-assessment-organization` firms, and agencies consume its packages when granting an `kt:authority-to-operate`.[^s1] The best-known Salesforce entry is `kt:government-cloud-plus`.[^s5]

## Sources
[^s1]: FedRAMP (GSA), "The FedRAMP Marketplace". https://www.fedramp.gov/docs/rev5/playbook/agency/authorization/marketplace/ (accessed 2026-12-09)
[^s2]: FedRAMP (GSA), "How does a cloud service provider (CSP) get listed on FedRAMP's Marketplace?". https://help.fedramp.gov/hc/en-us/articles/27703689134107-How-does-a-cloud-service-provider-CSP-get-listed-on-FedRAMP-s-Marketplace (accessed 2026-12-09)
[^s3]: FedRAMP (GSA), "FedRAMP Marketplace Designations". https://www.fedramp.gov/brand/fedramp-marketplace/marketplace-designations/ (accessed 2026-12-09)
[^s4]: FedRAMP (GSA), "RFC-0021 Expanding the FedRAMP Marketplace". https://www.fedramp.gov/rfcs/0021 (accessed 2026-12-09)
[^s5]: FedRAMP (GSA), "Salesforce Government Cloud Plus" listing FR2003061248. https://www.fedramp.gov/marketplace/products/FR2003061248/ (accessed 2026-12-09)
[^s6]: Salesforce, "FedRAMP - Salesforce Government Cloud Plus (High)". https://compliance.salesforce.com/en/documents/a005A00000t4NpRQAU (accessed 2026-12-09)
[^s7]: FedRAMP (GSA), "Department of Justice" agency page. https://www.fedramp.gov/marketplace/agencies/22-021-14 (accessed 2026-12-09)
