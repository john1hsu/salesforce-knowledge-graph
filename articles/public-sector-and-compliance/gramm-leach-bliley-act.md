---
id: kt:gramm-leach-bliley-act
type: ExternalConcept
title: Gramm-Leach-Bliley Act
aliases: [GLBA, GLB Act, Financial Services Modernization Act, FTC Safeguards Rule, GLBA Privacy Rule]
domain: public-sector-and-compliance
summary: >-
  The 1999 US financial-privacy law that requires financial institutions to explain their information-sharing
  practices and safeguard customer data; its Privacy Rule and Safeguards Rule shape how banks, lenders, insurers and
  advisers design consent, sharing, encryption, MFA and vendor oversight in Salesforce orgs.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:financial-services-cloud, kt:privacy-center, kt:compliant-data-sharing, kt:salesforce-shield, kt:sarbanes-oxley-act]
relations:
  - {predicate: dependsOn, object: kt:shield-platform-encryption}
  - {predicate: dependsOn, object: kt:multi-factor-authentication}
  - {predicate: mitigates, object: kt:data-breach-risk}
  - {predicate: contrastsWith, object: kt:ccpa-and-cpra}
sources:
  - id: s1
    title: "Gramm-Leach-Bliley Act"
    publisher: U.S. Federal Trade Commission
    url: https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act
    type: government
    accessed: 2026-12-11
  - id: s2
    title: "FTC Safeguards Rule: What Your Business Needs to Know"
    publisher: U.S. Federal Trade Commission
    url: https://www.ftc.gov/business-guidance/resources/safeguards-rule-what-your-business-needs-know
    type: government
    accessed: 2026-12-11
  - id: s3
    title: "How To Comply with the Privacy of Consumer Financial Information Rule of the Gramm-Leach-Bliley Act"
    publisher: U.S. Federal Trade Commission
    url: https://www.ftc.gov/business-guidance/resources/how-comply-privacy-consumer-financial-information-rule-gramm-leach-bliley-act
    type: government
    accessed: 2026-12-11
  - id: s4
    title: "Dive into Financial Services Cloud Solutions"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/financial-services-cloud-basics/dive-into-financial-services-cloud-solutions
    type: official-learning
    accessed: 2026-12-11
  - id: s5
    title: "Financial Services Compliance — Salesforce Compliance Site"
    publisher: Salesforce
    url: https://compliance.salesforce.com/categories/financial-services-compliance
    type: official-docs
    accessed: 2026-12-11
  - id: s6
    title: "How Financial Services Companies Can Build Trust With Effective Data Privacy Management"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/privacy-center-for-financial-services/
    type: official-blog
    accessed: 2026-12-11
created: 2026-12-11
---

# Gramm-Leach-Bliley Act

The Gramm-Leach-Bliley Act (GLBA), enacted on 12 November 1999, is the US federal law that governs how financial institutions handle consumers' personal financial information.[^s3] In the Federal Trade Commission's summary, it obliges financial institutions to explain their information-sharing practices to customers and to safeguard sensitive data.[^s1] "Financial institution" is read broadly: any company offering consumers financial products or services such as loans, financial or investment advice, or insurance.[^s1] For Salesforce architects, GLBA is the baseline regime behind most US banking, lending, wealth and insurance implementations, typically built on Financial Services Cloud.

## The Privacy Rule: notices and opt-outs

The FTC's Privacy Rule (16 CFR Part 313) protects nonpublic personal information (NPI): personally identifiable financial information collected in connection with a financial product or service, unless it is publicly available, including lists derived even partly from it.[^s3] The rule distinguishes a *consumer* (someone who obtains a financial product for personal, family or household purposes) from a *customer*, a consumer with a continuing relationship; former customers revert to consumers.[^s3] Customers receive an initial privacy notice when the relationship begins and the notice again annually for as long as it lasts.[^s3] If the institution shares NPI with nonaffiliated third parties outside the rule's exceptions, it must give a reasonable opportunity to opt out, such as 30 days, by a reasonable means like a toll-free number; an opt-out stays in force until the consumer cancels it in writing.[^s3] Federal banking agencies, the SEC, NCUA, CFTC and state insurance authorities enforce the rule for the institutions they supervise, with the FTC covering the rest.[^s3]

## The Safeguards Rule: a written security program

The Safeguards Rule (16 CFR Part 314) took effect in 2003, was substantially amended in 2021, and was amended again in 2023 to add breach reporting, effective May 2024.[^s2] It requires a written information security program sized to the business, with nine elements:[^s2]

- **Qualified Individual** who implements and supervises the program, and reports in writing to the board at least annually.[^s2]
- **Written risk assessment**, repeated periodically, and **safeguards** that control the risks it finds.[^s2]
- **Specific safeguards**: periodically reviewed access controls, a data and systems inventory, encryption in transit and at rest, and MFA for anyone accessing information systems.[^s2]
- **Disposal** of customer information no later than two years after last use unless there is a business or legal need, plus change management and logging of authorized users' activity.[^s2]
- **Monitoring and testing**: continuous monitoring, or annual penetration tests plus vulnerability assessments every six months.[^s2]
- **People and suppliers**: security awareness training, contractual oversight of service providers, a written incident response plan, and keeping the program current.[^s2]

A notification event, meaning unauthorized acquisition of unencrypted information about at least 500 consumers, must be reported to the FTC within 30 days of discovery.[^s2] Encrypted data counts as unencrypted if the key was also compromised.[^s2] Institutions holding information on fewer than 5,000 consumers are exempt from some, not all, provisions.[^s2]

## Applying it on Salesforce

Salesforce is a service provider under GLBA, so the institution must select it with due diligence, set security expectations by contract and monitor it, as with any vendor.[^s2] Salesforce's compliance site pairs Financial Services Cloud with Salesforce Shield to give firms visibility into client, advisor and team interactions, though it lists no GLBA-specific mapping document.[^s5] Within Financial Services Cloud, Compliant Data Sharing lets admins and compliance managers configure advanced sharing rules, and the platform supports field tracking, timestamps and change auditing.[^s4] Salesforce positions Privacy Center for retention and deletion duties: Data Management Policies delete records on a schedule, and a Hyperforce-based Retention Store holds records that must be kept long term.[^s6] Shield Platform Encryption addresses the encryption-at-rest safeguard, and MFA addresses the authentication one, though each institution maps controls to its own risk assessment.

## Connections

GLBA sits under security compliance frameworks (`kt:security-compliance-frameworks`) as the US financial-sector privacy and security regime.[^s1] It `dependsOn` Shield Platform Encryption (`kt:shield-platform-encryption`) and multi-factor authentication (`kt:multi-factor-authentication`) because the Safeguards Rule names encryption and MFA explicitly, with Shield (`kt:salesforce-shield`) supplying monitoring evidence.[^s2][^s5] Financial Services Cloud (`kt:financial-services-cloud`) and its Compliant Data Sharing (`kt:compliant-data-sharing`) are where GLBA requirements most often land, and Privacy Center (`kt:privacy-center`) handles retention and disposal.[^s4][^s6] GLBA `mitigates` data breach risk (`kt:data-breach-risk`) through safeguards and the 500-consumer notification rule.[^s2] It `contrastsWith` CCPA and CPRA (`kt:ccpa-and-cpra`): GLBA is sector-specific and centered on notices and third-party opt-outs, while the California laws grant general consumer rights.[^s3] Sarbanes-Oxley (`kt:sarbanes-oxley-act`) is the other US financial-sector law, focused on financial reporting controls rather than customer privacy.[^s1]

## Sources
[^s1]: U.S. Federal Trade Commission, "Gramm-Leach-Bliley Act". https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act (accessed 2026-12-11)
[^s2]: U.S. Federal Trade Commission, "FTC Safeguards Rule: What Your Business Needs to Know". https://www.ftc.gov/business-guidance/resources/safeguards-rule-what-your-business-needs-know (accessed 2026-12-11)
[^s3]: U.S. Federal Trade Commission, "How To Comply with the Privacy of Consumer Financial Information Rule of the Gramm-Leach-Bliley Act". https://www.ftc.gov/business-guidance/resources/how-comply-privacy-consumer-financial-information-rule-gramm-leach-bliley-act (accessed 2026-12-11)
[^s4]: Salesforce Trailhead, "Dive into Financial Services Cloud Solutions". https://trailhead.salesforce.com/content/learn/modules/financial-services-cloud-basics/dive-into-financial-services-cloud-solutions (accessed 2026-12-11)
[^s5]: Salesforce, "Financial Services Compliance — Salesforce Compliance Site". https://compliance.salesforce.com/categories/financial-services-compliance (accessed 2026-12-11)
[^s6]: Salesforce, "How Financial Services Companies Can Build Trust With Effective Data Privacy Management". https://www.salesforce.com/blog/privacy-center-for-financial-services/ (accessed 2026-12-11)
