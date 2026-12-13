---
id: kt:next-generation-access-control
type: ExternalConcept
title: Next Generation Access Control
aliases: [NGAC, NIST Policy Machine, Policy Machine, INCITS 565, NGAC-FA, INCITS 499]
domain: security-and-sharing
summary: >-
  An attribute-based access control standard, developed by NIST and an INCITS working group out of the Policy
  Machine project, that expresses policy as a graph of users, objects, attributes and policy classes linked by
  assignments, associations, prohibitions and obligations, and enforces it through a standard functional
  architecture.
release: "Winter '27"
status: concept
broader: [kt:access-control-models]
related: [kt:role-based-access-control, kt:principle-of-least-privilege, kt:salesforce-sharing-model]
relations:
  - {predicate: implements, object: kt:attribute-based-access-control}
  - {predicate: alternativeTo, object: kt:xacml}
sources:
  - id: s1
    title: "NIST SP 800-178: A Comparison of Attribute Based Access Control (ABAC) Standards for Data Service Applications: XACML and NGAC"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-178.pdf
    type: standards-body
    accessed: 2026-12-13
  - id: s2
    title: "Policy Machine project"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/projects/policy-machine
    type: standards-body
    accessed: 2026-12-13
  - id: s3
    title: "INCITS 565-2020: Information Technology - Next Generation Access Control (NGAC)"
    publisher: ANSI Webstore / INCITS
    url: https://webstore.ansi.org/standards/incits/incits5652020
    type: standards-body
    accessed: 2026-12-13
  - id: s4
    title: "INCITS 499-2018: Information Technology - Next Generation Access Control - Functional Architecture (NGAC-FA)"
    publisher: ANSI Webstore / INCITS
    url: https://webstore.ansi.org/standards/incits/incits4992018
    type: standards-body
    accessed: 2026-12-13
  - id: s5
    title: "ITL Bulletin, November 2016: Exploring the Next Generation of Access Control Methodologies"
    publisher: NIST Information Technology Laboratory
    url: https://csrc.nist.gov/files/pubs/shared/itlb/itlbul2016-11.pdf
    type: standards-body
    accessed: 2026-12-13
  - id: s6
    title: "Extensible Access Control Markup Language (XACML) and Next Generation Access Control (NGAC), ABAC '16"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/pubs/conference/2016/03/11/xacml-and-next-generation-access-control-ngac/final
    type: peer-reviewed
    accessed: 2026-12-13
created: 2026-12-13
---

# Next Generation Access Control

Next Generation Access Control (NGAC) is a family of American national standards for attribute-based access control (ABAC). It grew out of NIST's **Policy Machine**, an access control framework that NIST built as a prototype and has been steering toward an open-source project.[^s2] The Policy Machine aims to give one underlying framework for controlled delivery of data services, one that does not care about object type and can combine discretionary, mandatory and history-based controls purely by configuring its access control data.[^s2] NIST and other members of an INCITS working group turned the design into the NGAC standards.[^s2]

## The standards

The first NGAC standard was INCITS 499, the NGAC Functional Architecture (NGAC-FA), published in 2013.[^s2] It was revised as INCITS 499-2018, which gives an abstract, purely functional description of the architecture and an overview of the rest of the family.[^s4] The family also includes INCITS 526-2016 on generic operations and data structures and INCITS 525-2018 on implementation requirements, protocols and API definitions.[^s3] INCITS 565-2020, titled simply "Next Generation Access Control (NGAC)", specifies the architecture, security model and interfaces of the framework; ANSI lists it as historical, revised by INCITS 565-2020 (R2025).[^s3] Its scope describes NGAC as scalable, attribute-based, and able to enforce several policy types at the same time.[^s3]

## How NGAC models policy

NGAC expresses policy as data rather than as rule text.[^s1] Its basic elements are users, the processes acting for them, objects (such as files, messages or record fields), user attributes (roles, affiliations, clearances), object attributes (projects, classifications) and **policy classes**, which group the elements governed by one policy.[^s1] Four kinds of relation connect them:[^s1]

- **Assignments** place an element in a container, such as a user in a user attribute or an object in an object attribute.[^s1]
- **Associations** grant the users in one user attribute a set of access rights over the targets of an object attribute.[^s1]
- **Prohibitions** (denies) remove rights from a user, a user attribute or a process, overriding derived privileges.[^s1]
- **Obligations** watch for event patterns and run administrative responses, which lets NGAC express history-based policies.[^s1]

A request is granted only when the user holds a derived privilege for each required access right in every policy class that contains the target, and no prohibition applies.[^s1] Administration uses the same model: creating or deleting elements, assignments and associations are themselves access-controlled operations.[^s1]

## Functional architecture

NGAC defines a standard functional architecture with enforcement, decision, administration and data layers.[^s1] A **Policy Enforcement Point (PEP)** traps requests and asks the **Policy Decision Point (PDP)**, which computes a decision from the stored relations. A **Policy Administration Point (PAP)** applies administrative changes, a **Resource Access Point (RAP)** performs reads and writes on object content, and an **Event Processing Point (EPP)** checks obligations after an operation succeeds.[^s1] NGAC includes a standard PEP with a generic API for reading, writing, creating and deleting policy elements and relations.[^s1]

## NGAC versus XACML

NIST's SP 800-178 (October 2016, by David Ferraiolo, Ramaswamy Chandramouli, Vincent Hu and Rick Kuhn) compares NGAC with XACML on five criteria.[^s1] The authors presented a refined version of the comparison at the ACM ABAC '16 workshop in March 2016.[^s6] Its main findings:

- **Separation**: NGAC separates policy from the operating environment almost completely; XACML only partly.[^s1]
- **Efficiency**: XACML must load policy into PDP memory, its costliest step, while NGAC does not reload policy per request.[^s1]
- **Policy management**: NGAC manages attributes and policy through administrative operations on the same interface as data access; XACML uses a separate PAP.[^s1]
- **Review**: NGAC supports efficient per-user and per-object access review, which XACML cannot do efficiently.[^s1]
- **Scope**: XACML can use environmental attributes such as time and location, which NGAC does not take into account.[^s1]

NIST's November 2016 ITL bulletin noted that NGAC was new and had few products, and pointed to its open-source reference implementation, Harmonia.[^s5] Its set-theoretic specification leaves room for competing implementations.[^s5]

## Connections

NGAC sits under `kt:access-control-models` and **implements** `kt:attribute-based-access-control`: decisions come from attributes and their relations rather than fixed identity lists.[^s1] NIST positions it as the main **alternative** to `kt:xacml`, with a graph-based model instead of a rule language.[^s1] Its user attributes can represent roles, so `kt:role-based-access-control` is a special case it can express.[^s1] Prohibitions and per-user review support the `kt:principle-of-least-privilege`.[^s1] Salesforce does not implement NGAC, but the `kt:salesforce-sharing-model` follows a similar idea of grouping users (roles, public groups) and records, then granting access between groups; NGAC's per-user review is the standards-world counterpart of asking why a user can see a record.[^s1]

## Sources

[^s1]: NIST, "SP 800-178: A Comparison of Attribute Based Access Control (ABAC) Standards for Data Service Applications: XACML and NGAC". https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-178.pdf (accessed 2026-12-13)
[^s2]: NIST CSRC, "Policy Machine". https://csrc.nist.gov/projects/policy-machine (accessed 2026-12-13)
[^s3]: ANSI Webstore, "INCITS 565-2020: Next Generation Access Control (NGAC)". https://webstore.ansi.org/standards/incits/incits5652020 (accessed 2026-12-13)
[^s4]: ANSI Webstore, "INCITS 499-2018: NGAC Functional Architecture (NGAC-FA)". https://webstore.ansi.org/standards/incits/incits4992018 (accessed 2026-12-13)
[^s5]: NIST ITL, "Exploring the Next Generation of Access Control Methodologies" (ITL Bulletin, November 2016). https://csrc.nist.gov/files/pubs/shared/itlb/itlbul2016-11.pdf (accessed 2026-12-13)
[^s6]: NIST CSRC, "Extensible Access Control Markup Language (XACML) and Next Generation Access Control (NGAC)" (ABAC '16). https://csrc.nist.gov/pubs/conference/2016/03/11/xacml-and-next-generation-access-control-ngac/final (accessed 2026-12-13)
