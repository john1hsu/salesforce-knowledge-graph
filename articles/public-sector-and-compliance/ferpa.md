---
id: kt:ferpa
type: ExternalConcept
title: Family Educational Rights and Privacy Act (FERPA)
aliases: [FERPA, 34 CFR Part 99, 20 U.S.C. 1232g]
domain: public-sector-and-compliance
summary: >-
  The 1974 US federal law that protects the privacy of student education records at institutions receiving US
  Department of Education funds; its access, amendment and consent rules, and the school-official exception for
  vendors, shape how schools and universities design sharing, deletion and processing restrictions in Education
  Cloud and other Salesforce orgs.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:education-cloud, kt:privacy-center, kt:hipaa, kt:gramm-leach-bliley-act, kt:slack-platform]
relations:
  - {predicate: dependsOn, object: kt:salesforce-sharing-model}
  - {predicate: contrastsWith, object: kt:ccpa-and-cpra}
sources:
  - id: s1
    title: "FERPA | Protecting Student Privacy"
    publisher: U.S. Department of Education, Student Privacy Policy Office
    url: https://studentprivacy.ed.gov/ferpa
    type: government
    accessed: 2026-12-12
  - id: s2
    title: "34 CFR Part 99 Subpart A — General"
    publisher: Electronic Code of Federal Regulations (eCFR)
    url: https://www.ecfr.gov/current/title-34/subtitle-A/part-99/subpart-A
    type: government
    accessed: 2026-12-12
  - id: s3
    title: "Frequently Asked Questions – Cloud Computing (PTAC-FAQ-8)"
    publisher: U.S. Department of Education, Privacy Technical Assistance Center
    url: https://studentprivacy.ed.gov/sites/default/files/resource_document/file/FAQ_Cloud_Computing_0.pdf
    type: government
    accessed: 2026-12-12
  - id: s4
    title: "Restrict Data Processing for Education Cloud"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.restriction_of_processing_edu.htm&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "Data Deletion for Education Cloud"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.data_deletion_edu.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s6
    title: "Slack and FERPA Compliance"
    publisher: Slack (a Salesforce company)
    url: https://slack.com/intl/en-in/ferpa-compliance
    type: partner
    accessed: 2026-12-12
created: 2026-12-12
---

# Family Educational Rights and Privacy Act (FERPA)

The Family Educational Rights and Privacy Act of 1974 (FERPA) is the US federal law that protects the privacy of student education records. It is codified at 20 U.S.C. 1232g and implemented by the Department of Education's regulations in 34 CFR Part 99.[^s1] FERPA applies to any educational agency or institution that receives funds under a program administered by the Secretary of Education; funding includes grants, contracts and federal student aid such as Pell Grants.[^s1] For Salesforce architects, FERPA is the baseline privacy regime behind US school and university implementations, most often on Education Cloud.

## Key definitions

Education records are records directly related to a student and maintained by the institution or by a party acting for it; sole-possession notes, law enforcement unit records, employment records and certain treatment records are excluded.[^s2] Personally identifiable information (PII) covers direct identifiers such as name, address or student number, indirect identifiers such as date of birth, and any information linked or linkable to a specific student.[^s2] Directory information is the subset generally not considered harmful if disclosed, such as name, email, photo and enrollment status; it never includes a Social Security number.[^s2] An eligible student is one who has turned 18 or attends a postsecondary institution, and at that point the rights held by parents transfer to the student.[^s1][^s2]

## Rights and duties

Parents and eligible students may inspect and review education records, and the institution must comply within 45 days of a request.[^s1] They may ask for records they believe are inaccurate or misleading to be amended, with a right to a hearing if the institution refuses.[^s1] Disclosure of PII generally needs signed, dated written consent naming the records, the purpose and the recipients, unless an exception in 34 CFR 99.31 applies, such as school officials with a legitimate educational interest or health and safety emergencies.[^s1] Each year the institution must notify parents or eligible students of these rights, how to exercise them, and, if it uses the school-official exception, its criteria for who counts as a school official and what counts as a legitimate educational interest.[^s2]

## Cloud vendors and the school-official exception

FERPA does not forbid hosting student records in the cloud. Under the school-official exception, an institution may outsource services such as IT without consent if the provider performs a function staff would otherwise do, stays under the institution's direct control for use and maintenance of records, and observes the limits on use and redisclosure in 99.33(a).[^s3] The Department's cloud FAQ advises written agreements that bar the provider from using PII except as the institution directs, reasonable security and incident response, and a secure, timely way to retrieve data if the provider fails.[^s3] It notes FERPA does not require US data storage but treats storing sensitive records in the US as a best practice.[^s3] No federally approved certification for vendor FERPA compliance exists; Slack, for example, tells education customers they must assess compliance themselves.[^s6]

## Applying it on Salesforce

Salesforce Help lists FERPA alongside GDPR and CCPA among the laws that drive Education Cloud's privacy procedures.[^s4][^s5] To restrict processing, for instance while a student disputes inaccurate data, Help suggests exporting and deleting the records, then resuming with the student's approval; portal users can be flagged as opted out of processing through the API.[^s4] For deletion, Help describes removing person records (Person Account, Contact, Lead) with related cases, files and notes, deactivating portal users, cleaning sandboxes, and anonymizing where legal retention conflicts with deletion.[^s5] Mapping legitimate educational interest onto the sharing model (who can see which student records) remains the institution's own design task.[^s2][^s3]

## Connections

FERPA sits under security compliance frameworks (`kt:security-compliance-frameworks`) as the US education-sector privacy regime.[^s1] It `dependsOn` the Salesforce sharing model (`kt:salesforce-sharing-model`) because consent exceptions hinge on limiting access to officials with a legitimate educational interest.[^s2] Education Cloud (`kt:education-cloud`) is where FERPA requirements usually land, and Privacy Center (`kt:privacy-center`) is a candidate tool for the deletion work Help describes.[^s5] It `contrastsWith` CCPA and CPRA (`kt:ccpa-and-cpra`), which Help lists as a separate law alongside it.[^s4] HIPAA (`kt:hipaa`) and GLBA (`kt:gramm-leach-bliley-act`) are its sector-specific peers for health and financial data, and Slack (`kt:slack-platform`) publishes its own FERPA guidance for education customers.[^s6]

## Sources
[^s1]: U.S. Department of Education, Student Privacy Policy Office, "FERPA | Protecting Student Privacy". https://studentprivacy.ed.gov/ferpa (accessed 2026-12-12)
[^s2]: eCFR, "34 CFR Part 99 Subpart A — General". https://www.ecfr.gov/current/title-34/subtitle-A/part-99/subpart-A (accessed 2026-12-12)
[^s3]: U.S. Department of Education, PTAC, "Frequently Asked Questions – Cloud Computing (PTAC-FAQ-8)". https://studentprivacy.ed.gov/sites/default/files/resource_document/file/FAQ_Cloud_Computing_0.pdf (accessed 2026-12-12)
[^s4]: Salesforce Help, "Restrict Data Processing for Education Cloud". https://help.salesforce.com/s/articleView?language=en_US&id=sf.restriction_of_processing_edu.htm&type=5 (accessed 2026-12-12)
[^s5]: Salesforce Help, "Data Deletion for Education Cloud". https://help.salesforce.com/s/articleView?id=sf.data_deletion_edu.htm&language=en_US&type=5 (accessed 2026-12-12)
[^s6]: Slack, "Slack and FERPA Compliance". https://slack.com/intl/en-in/ferpa-compliance (accessed 2026-12-12)
