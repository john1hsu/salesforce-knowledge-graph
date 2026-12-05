---
id: kt:mulesoft-government-cloud
type: Product
title: MuleSoft Government Cloud
aliases: [MuleSoft GovCloud, Anypoint Platform Government Cloud, MuleSoft Gov Cloud]
domain: public-sector-and-compliance
summary: >-
  A FedRAMP Moderate-authorized deployment of the MuleSoft Anypoint Platform control plane, hosted in AWS GovCloud
  for US public-sector customers, with a narrower feature set than commercial Anypoint and a separate authorization
  boundary from the newer MuleSoft Government Cloud Plus.
release: "Winter '27"
status: current
broader: [kt:mulesoft-anypoint-platform]
related: [kt:government-cloud, kt:nist-sp-800-53, kt:mule-runtime-engine, kt:cloudhub]
relations:
  - {predicate: implements, object: kt:fedramp}
  - {predicate: dependsOn, object: kt:fips-140-3}
  - {predicate: contrastsWith, object: kt:government-cloud-plus}
  - {predicate: integratesWith, object: kt:anypoint-mq}
sources:
  - id: s1
    title: "Government Cloud Overview"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/gov-cloud/
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Security in MuleSoft Government Cloud"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/gov-cloud/gov-cloud-security
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Secure Configuration for FedRAMP (Rev 5)"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/gov-cloud/gov-cloud-secure-configuration-fedramp
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "MuleSoft Government Cloud (Salesforce Compliance Site)"
    publisher: Salesforce
    url: https://compliance.salesforce.com/services/mulesoft-government-cloud
    type: official-docs
    accessed: 2026-12-05
  - id: s5
    title: "MuleSoft Unveils Government Cloud - FedRAMP Authorized Solution that Brings Together iPaaS and Full Lifecycle API Management"
    publisher: Salesforce Investor Relations
    url: https://investor.salesforce.com/press-releases/press-release-details/2019/MuleSoft-Unveils-Government-Cloud---FedRAMP-Authorized-Solution-that-Brings-Together-iPaaS-and-Full-Lifecycle-API-Management-with-a-Single-Unified-Platform/default.aspx
    type: news
    accessed: 2026-12-05
  - id: s6
    title: "Security and Compliance in MuleSoft Government Cloud Plus"
    publisher: MuleSoft (Salesforce)
    url: https://docs.mulesoft.com/govcloud-plus/gov-cloud-plus-compliance
    type: official-docs
    accessed: 2026-12-05
created: 2026-12-05
---

# MuleSoft Government Cloud

MuleSoft Government Cloud is a separate deployment environment of the Anypoint Platform built for US government agencies and their contractors. MuleSoft documents it as a FedRAMP Moderate certified cloud environment for Anypoint Platform, with its own control plane rather than a region of the commercial one.[^s1] MuleSoft announced it in August 2019, stating that it held a FedRAMP authorization at the moderate impact level and was configured within AWS GovCloud.[^s5] Salesforce's compliance site lists it under FedRAMP ID FR1818161169 as a PaaS offering in a Government Community Cloud deployment model, with the MuleSoft Anypoint Platform as the certified service and Coalfire Systems as the independent assessor.[^s4]

## How it works

Customers get a dedicated Anypoint control plane, documented as hosted in the US GovCloud (West) region, where they manage APIs, deploy applications and monitor them.[^s1] Applications run on the Mule runtime engine; the docs list LTS-channel Mule 4.6.x, 4.9.x and 4.13.x and exclude the Edge channel because it is not FedRAMP approved.[^s1] Anypoint Studio is not part of the environment, so teams build applications offline and deploy them to the government control plane by hand.[^s1] Standalone Mule runtimes installed on premises can still be managed, but they fall outside the FedRAMP boundary, so the customer owns those controls.[^s1]

On the security side, the environment provides FIPS 140-3 cryptography, TLS 1.2 and 1.3 for data in transit, NIST 800-53 based controls and instances hardened to CIS benchmarks.[^s2] Its authorization is at the Moderate impact level, the assessor follows NIST 800-37, and support staff are located in the United States.[^s2] Connectors that have been checked for FIPS use carry a FIPS-verified tag in Exchange, and the docs list the core modules (such as Crypto, OAuth, JSON, XML and Validation) that are FIPS compliant.[^s2]

## Limits and gotchas

The feature set is narrower than commercial Anypoint, so check every capability before you design around it:[^s1]

- Not supported: Anypoint Analytics, Code Builder, API Governance, Omni Gateway, Runtime Fabric and Anypoint Security.[^s1]
- Anypoint MQ is available, but client apps and unencrypted queues are not; only encrypted queues can be used.[^s1]
- Access Management cannot use Microsoft Entra ID as a client provider, and self-signed certificates are not supported.[^s1]
- API Console proxy trusted domains must be added one by one by an Organization Administrator; regex patterns are rejected.[^s2]

For FedRAMP Rev 5, MuleSoft publishes how it meets the ten Recommended Secure Configuration (FRR-RSC) requirements. It notes that two-factor authentication is required for all users. It also notes gaps the customer must cover, such as no single machine-readable export of all security settings and no machine-readable secure baseline.[^s3]

## When to use it (and when not)

Use Government Cloud when an agency needs an integration platform with an existing FedRAMP Moderate authorization and can live with the reduced feature list.[^s1][^s4] For FedRAMP High or DoD Impact Level workloads, look at MuleSoft Government Cloud Plus instead. That is a different platform: it inherits Class D (High) and IL2 authorizations from Salesforce Government Cloud Plus and runs on a dedicated AWS GovCloud (US-East) partition.[^s6][^s1] The two have different authorization boundaries, infrastructure and features, so a design proven in one does not automatically carry over to the other.[^s1]

## Connections

MuleSoft Government Cloud is a deployment of the `kt:mulesoft-anypoint-platform` (its `broader` node) and runs integrations on the `kt:mule-runtime-engine`, including CloudHub-hosted apps (`kt:cloudhub`).[^s1] It `implements` `kt:fedramp` at the Moderate level, and its controls are built on `kt:nist-sp-800-53`.[^s2][^s4] It `dependsOn` `kt:fips-140-3` for validated cryptography.[^s2] It `integratesWith` `kt:anypoint-mq`, limited to encrypted queues.[^s1] It `contrastsWith` `kt:government-cloud-plus`, the FedRAMP High boundary that the newer MuleSoft Government Cloud Plus inherits from.[^s6] It is the integration-layer counterpart of Salesforce's core `kt:government-cloud` offering for public-sector orgs.[^s5]

## Sources
[^s1]: MuleSoft, "Government Cloud Overview". https://docs.mulesoft.com/gov-cloud/ (accessed 2026-12-05)
[^s2]: MuleSoft, "Security in MuleSoft Government Cloud". https://docs.mulesoft.com/gov-cloud/gov-cloud-security (accessed 2026-12-05)
[^s3]: MuleSoft, "Secure Configuration for FedRAMP (Rev 5)". https://docs.mulesoft.com/gov-cloud/gov-cloud-secure-configuration-fedramp (accessed 2026-12-05)
[^s4]: Salesforce, "MuleSoft Government Cloud" (Compliance site). https://compliance.salesforce.com/services/mulesoft-government-cloud (accessed 2026-12-05)
[^s5]: Salesforce Investor Relations, "MuleSoft Unveils Government Cloud - FedRAMP Authorized Solution..." (August 26, 2019). https://investor.salesforce.com/press-releases/press-release-details/2019/MuleSoft-Unveils-Government-Cloud---FedRAMP-Authorized-Solution-that-Brings-Together-iPaaS-and-Full-Lifecycle-API-Management-with-a-Single-Unified-Platform/default.aspx (accessed 2026-12-05)
[^s6]: MuleSoft, "Security and Compliance in MuleSoft Government Cloud Plus". https://docs.mulesoft.com/govcloud-plus/gov-cloud-plus-compliance (accessed 2026-12-05)
