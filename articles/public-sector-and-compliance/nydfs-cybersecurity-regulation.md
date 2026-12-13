---
id: kt:nydfs-cybersecurity-regulation
type: ExternalConcept
title: NYDFS Cybersecurity Regulation (23 NYCRR Part 500)
aliases: [23 NYCRR 500, 23 NYCRR Part 500, NYDFS Part 500, NY DFS Cybersecurity Requirements for Financial Services Companies, NYDFS Cybersecurity Regulation]
domain: public-sector-and-compliance
summary: >-
  New York Department of Financial Services regulation, effective March 1, 2017 and amended in 2023, that requires
  banks, insurers and other DFS-licensed entities to run a cybersecurity program, report incidents within 72 hours,
  certify compliance each April 15 and, since November 1, 2025, use MFA for anyone accessing their information systems.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:financial-services-cloud, kt:governance-risk-and-compliance, kt:shared-responsibility-model, kt:penetration-testing]
relations:
  - {predicate: dependsOn, object: kt:multi-factor-authentication}
  - {predicate: contrastsWith, object: kt:gramm-leach-bliley-act}
  - {predicate: contrastsWith, object: kt:dora}
sources:
  - id: s1
    title: "Second Amendment to 23 NYCRR 500 — Cybersecurity Requirements for Financial Services Companies (unofficial text)"
    publisher: New York State Department of Financial Services
    url: https://www.dfs.ny.gov/cybersecurity/23-NYCRR-Part-500
    type: government
    accessed: 2026-12-13
  - id: s2
    title: "NY DFS Multi-Factor Authentication Requirements"
    publisher: New York State Department of Financial Services
    url: https://www.dfs.ny.gov/system/files/documents/2025/09/multifactor-authentication.pdf
    type: government
    accessed: 2026-12-13
  - id: s3
    title: "Cybersecurity Training Resources and Compliance Tools"
    publisher: New York State Department of Financial Services
    url: https://www.dfs.ny.gov/cybersecurity/compliance-resources
    type: government
    accessed: 2026-12-13
  - id: s4
    title: "Salesforce Multi-Factor Authentication"
    publisher: Salesforce Security
    url: https://security.salesforce.com/mfa
    type: official-docs
    accessed: 2026-12-13
created: 2026-12-13
---

# NYDFS Cybersecurity Regulation (23 NYCRR Part 500)

23 NYCRR Part 500 is the cybersecurity regulation of the New York State Department of Financial Services (DFS). It took effect on March 1, 2017, and a second amendment became effective on November 1, 2023, with its requirements phased in over the following two years.[^s1] It applies to "covered entities": anyone operating, or required to operate, under a license, registration, charter, certificate or similar authorization under New York's Banking Law, Insurance Law or Financial Services Law.[^s1] Because many US banks, insurers, mortgage firms and money transmitters hold New York licenses, Salesforce orgs that run Financial Services Cloud or customer-service workloads for those firms are frequently in scope.

## What the regulation requires

Part 500 is a program rule rather than a product standard: it tells the covered entity what it must govern, document and report.[^s1]

- **Governance**: a written cybersecurity program and policies, and a CISO who reports in writing to the senior governing body at least once a year.[^s1]
- **Access and authentication**: MFA for any individual accessing any of the entity's information systems (section 500.12).[^s1]
- **Asset inventory**: a documented inventory of information systems, maintained under written policies (section 500.13).[^s1]
- **Third-party service providers**: policies covering the providers that access or hold nonpublic information, including their use of MFA.[^s2]
- **Incident notice**: notify the superintendent no later than 72 hours after determining that a cybersecurity incident occurred.[^s1]
- **Extortion payments**: notice within 24 hours of paying, and a written explanation within 30 days.[^s1]
- **Annual submission**: a certification of compliance, or an acknowledgment of noncompliance, filed by April 15 each year.[^s1]

Larger firms carry extra duties. A "Class A company" is one with at least $20 million in gross annual revenue in each of the last two fiscal years, plus either more than 2,000 employees or more than $1 billion in gross annual revenue.[^s1] At the other end, a limited exemption in section 500.19(a) covers entities with fewer than 20 employees and independent contractors, less than $7.5 million in gross annual revenue in each of the last three fiscal years, or less than $15 million in year-end total assets.[^s1]

## The November 2025 MFA expansion

The final phase of the 2023 amendment arrived on November 1, 2025. From that date, covered entities must use MFA for every individual accessing any of their information systems, whatever the location, user type or data involved.[^s2] There are two ways out. A CISO can approve, in writing, reasonably equivalent or more secure compensating controls, reviewed at least annually. Or an entity qualifying for the limited exemption need only apply MFA to remote access to its systems, remote access to third-party applications (including cloud ones) that expose nonpublic information, and privileged accounts other than service accounts that block interactive login.[^s2] DFS supports the rule with training material, including an MFA presentation published in February 2026 and an annual compliance update video from October 2026.[^s3]

## What it means on Salesforce

For a covered entity, a Salesforce org is a third-party, cloud-based information system that holds nonpublic information, so it falls inside the MFA, access, inventory and vendor-management duties above.[^s2] Salesforce's own platform helps with the MFA piece: it has required MFA to access its products since February 1, 2022, and MFA is enabled automatically for direct logins.[^s4] Accepted verification methods include Salesforce Authenticator push notifications, TOTP authenticator apps, WebAuthn or U2F security keys, and built-in authenticators such as Windows Hello, Touch ID and Face ID.[^s4] That baseline does not finish the job. The customer still has to cover single sign-on paths through its identity provider, integration and privileged users, and its own records showing who has access, because Part 500 places the obligation on the covered entity rather than the vendor.[^s1]

## Connections

The regulation sits under `kt:security-compliance-frameworks`. It `dependsOn` `kt:multi-factor-authentication`, which since November 2025 is required for all access to a covered entity's systems.[^s2] It `contrastsWith` the federal `kt:gramm-leach-bliley-act`, which centres on customer financial privacy, and with the EU's `kt:dora`, which covers ICT resilience for EU financial entities; a global bank may face all three. Related nodes are `kt:financial-services-cloud` (the typical in-scope workload), `kt:governance-risk-and-compliance` (the program and annual certification), `kt:shared-responsibility-model` (Salesforce provides MFA, the customer proves it is enforced) and `kt:penetration-testing`, a common way to test the security program the regulation requires.[^s1]

## Sources
[^s1]: New York State Department of Financial Services, "Second Amendment to 23 NYCRR 500 — Cybersecurity Requirements for Financial Services Companies (unofficial text)". https://www.dfs.ny.gov/cybersecurity/23-NYCRR-Part-500 (accessed 2026-12-13)
[^s2]: New York State Department of Financial Services, "NY DFS Multi-Factor Authentication Requirements". https://www.dfs.ny.gov/system/files/documents/2025/09/multifactor-authentication.pdf (accessed 2026-12-13)
[^s3]: New York State Department of Financial Services, "Cybersecurity Training Resources and Compliance Tools". https://www.dfs.ny.gov/cybersecurity/compliance-resources (accessed 2026-12-13)
[^s4]: Salesforce Security, "Salesforce Multi-Factor Authentication". https://security.salesforce.com/mfa (accessed 2026-12-13)
