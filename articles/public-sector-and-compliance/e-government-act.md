---
id: kt:e-government-act
type: ExternalConcept
title: E-Government Act of 2002
aliases: [E-Government Act, E-Gov Act, "Public Law 107-347", "Pub. L. 107-347", "E-Government Act Section 208"]
domain: public-sector-and-compliance
summary: >-
  The US federal law enacted on 17 December 2002 that created the Office of Electronic Government in OMB, set a
  framework for delivering government services online, and, through Section 208, requires agencies to run and
  publish privacy impact assessments before building or buying IT that handles identifiable information; its
  Title III is the original FISMA, so it underpins how agencies assess and approve Salesforce-based systems.
release: "Winter '27"
status: concept
broader: [kt:security-compliance-frameworks]
related: [kt:fedramp, kt:government-cloud-plus, kt:privacy-act-of-1974]
relations:
  - {predicate: hasPart, object: kt:fisma}
  - {predicate: enables, object: kt:privacy-impact-assessment}
sources:
  - id: s1
    title: "Public Law 107-347, E-Government Act of 2002"
    publisher: U.S. Government Publishing Office (govinfo)
    url: https://www.govinfo.gov/content/pkg/PLAW-107publ347/html/PLAW-107publ347.htm
    type: government
    accessed: 2026-12-18
  - id: s2
    title: "M-03-22, OMB Guidance for Implementing the Privacy Provisions of the E-Government Act of 2002"
    publisher: Office of Management and Budget (archived)
    url: https://georgewbush-whitehouse.archives.gov/omb/memoranda/m03-22.html
    type: government
    accessed: 2026-12-18
  - id: s3
    title: "Privacy Impact Assessments"
    publisher: Federal Privacy Council
    url: https://www.fpc.gov/elements-of-federal-privacy-program/privacy-impact-assessments
    type: government
    accessed: 2026-12-18
  - id: s4
    title: "E-Gov Act of 2002"
    publisher: Digital.gov (GSA)
    url: https://digital.gov/resources/e-gov-act-of-2002
    type: government
    accessed: 2026-12-18
  - id: s5
    title: "Salesforce Platform (Cloud Environment) v.2 Privacy Impact Assessment"
    publisher: Consumer Financial Protection Bureau
    url: https://files.consumerfinance.gov/f/documents/cfpb_salesforce-platform-cloud-environment_pia_2025-08.pdf
    type: government
    accessed: 2026-12-18
created: 2026-12-18
---

# E-Government Act of 2002

The E-Government Act of 2002 (Public Law 107-347, H.R. 2458) is the US statute that organized how federal agencies
use the internet and information technology to serve the public. It became law on 17 December 2002.[^s1] Digital.gov
records it at 116 Stat. 2899 and notes that most of its provisions took effect on 17 April 2003.[^s4] Its long title
describes three aims: better management and promotion of electronic government services, a Federal Chief
Information Officer within the Office of Management and Budget (OMB), and a framework of measures that use
internet-based IT to improve citizen access to government information and services.[^s1]

For Salesforce practitioners the Act matters for two reasons. Section 208 is why a federal agency writes and
publishes a privacy impact assessment (PIA) before it goes live on a Salesforce org that holds data about the
public. Title III is the original Federal Information Security Management Act (FISMA), the root of the security
authorization process that leads agencies to FedRAMP-authorized government clouds.[^s1][^s5]

## What the Act contains

The law has five titles:[^s1]

- **Title I** sets up OMB's electronic government services role (sections 101–102).[^s1]
- **Title II** covers federal management and promotion of electronic government services (sections 201–216), including section 208 on privacy.[^s1]
- **Title III** is Information Security (sections 301–305), the original FISMA.[^s1]
- **Title IV** authorizes appropriations and sets effective dates.[^s1]
- **Title V** is the Confidential Information Protection and Statistical Efficiency Act (sections 501–526).[^s1]

Section 101 added a new chapter 36 to title 44 of the US Code. It defines electronic government as the
government's use of web-based applications and other IT, together with the processes that implement them, to
improve access to and delivery of information and services or to improve government operations.[^s1] It also
establishes an Office of Electronic Government inside OMB, led by an Administrator appointed by the President, and
creates the Chief Information Officers Council.[^s1] An E-Government Fund in the Treasury, run by the GSA
Administrator, finances projects the OMB Director approves; the Act authorized $45 million for fiscal 2003, rising
to $150 million for fiscal 2006.[^s1]

## Section 208 and privacy impact assessments

OMB's implementing guidance, memorandum M-03-22, was issued on 26 September 2003.[^s2] It explains that the statute
requires a PIA in two situations: before an agency develops or procures IT that collects, maintains or
disseminates identifiable information about the public, and before it starts a new electronic collection of such
information from 10 or more persons outside the government.[^s2] The guidance adds other events that call for a new
or updated PIA, such as converting paper records to electronic form, using data from commercial sources, new
interagency uses, significant merging of databases and new public access.[^s2] It also lists exemptions, among
them national security systems and minor changes to a system.[^s2]

A completed PIA is reviewed by the agency's Chief Information Officer or a designee and must be made publicly
available, unless publication would raise security concerns or reveal classified or sensitive information.[^s2]
M-03-22 also required agencies to post privacy policies on their websites, limited tracking technologies such as
persistent cookies, and required machine-readable privacy policies.[^s2] The guidance is historical: the
archived page says it is no longer current OMB guidance, and the Federal Privacy Council lists OMB M-10-23 (2010)
as modifying it and OMB Circular A-130 (2016) as a current resource.[^s2][^s3] The Council summarizes the core duty
today: agencies run a PIA when they develop or buy new IT that handles identifiable information, or when they make
substantial changes to existing systems that do.[^s3]

## How it shows up in Salesforce projects

Federal PIAs for Salesforce systems cite Section 208 directly. The Consumer Financial Protection Bureau's August
2025 PIA for its Salesforce Platform environment says it was conducted under the E-Government Act, Section 208.[^s5]
That PIA describes a dedicated Salesforce Government Cloud Plus environment built on AWS GovCloud with a FedRAMP
High authorization, single sign-on through SAML 2.0, and records about the public handled in the org.[^s5] For a
delivery team this means the data model, integrations, data sources and user populations of the org must be
documented well enough for the agency's privacy office to describe them publicly, and major changes, such as a new
commercial data feed or a new interagency integration, can trigger a PIA update.[^s2][^s5]

## Connections

The Act **has part** `kt:fisma`, since FISMA was enacted as its Title III, and it **enables**
`kt:privacy-impact-assessment`, the federal PIA that Section 208 created.[^s1][^s2] It sits under
`kt:security-compliance-frameworks` as one of the federal laws that shape compliance for Salesforce public-sector
work. It relates to `kt:fedramp` and `kt:government-cloud-plus` because the information security title is the basis
for agency authorization of cloud services such as the FedRAMP High environment named in the CFPB PIA.[^s5] It
relates to `kt:privacy-act-of-1974`, the older privacy statute that M-03-22 treats alongside Section 208 when
agencies write website privacy notices and PIAs.[^s2]

## Sources

[^s1]: U.S. Government Publishing Office, "Public Law 107-347, E-Government Act of 2002". https://www.govinfo.gov/content/pkg/PLAW-107publ347/html/PLAW-107publ347.htm (accessed 2026-12-18)
[^s2]: Office of Management and Budget, "M-03-22, OMB Guidance for Implementing the Privacy Provisions of the E-Government Act of 2002" (archived). https://georgewbush-whitehouse.archives.gov/omb/memoranda/m03-22.html (accessed 2026-12-18)
[^s3]: Federal Privacy Council, "Privacy Impact Assessments". https://www.fpc.gov/elements-of-federal-privacy-program/privacy-impact-assessments (accessed 2026-12-18)
[^s4]: Digital.gov, "E-Gov Act of 2002". https://digital.gov/resources/e-gov-act-of-2002 (accessed 2026-12-18)
[^s5]: Consumer Financial Protection Bureau, "Salesforce Platform (Cloud Environment) v.2 Privacy Impact Assessment" (August 2025). https://files.consumerfinance.gov/f/documents/cfpb_salesforce-platform-cloud-environment_pia_2025-08.pdf (accessed 2026-12-18)
