---
id: kt:access-control-models
type: ExternalConcept
title: Access Control Models
aliases: [access control model, authorization models, DAC MAC RBAC ABAC, discretionary and mandatory access control]
domain: security-and-sharing
summary: >-
  The formal families used to describe who may do what to which resource: discretionary (owner-controlled),
  mandatory and multilevel, role-based, attribute-based and history-based models, as classified by NIST; the
  vocabulary architects use to explain how Salesforce layers role-like permissions with owner-driven sharing.
release: "Winter '27"
status: concept
broader: [kt:computer-science, kt:security-governance]
related: [kt:attribute-based-access-control, kt:role-based-access-control, kt:salesforce-sharing-model, kt:principle-of-least-privilege, kt:permission-sets]
relations:
  - {predicate: hasPart, object: kt:attribute-based-access-control}
  - {predicate: hasPart, object: kt:role-based-access-control}
  - {predicate: enables, object: kt:principle-of-least-privilege}
  - {predicate: dependsOn, object: kt:separation-of-duties}
sources:
  - id: s1
    title: "NIST SP 800-192: Verification and Test Methods for Access Control Policies/Models"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-192.pdf
    type: standards-body
    accessed: 2026-11-30
  - id: s2
    title: "NIST Releases SP 800-192 (CSRC news)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/news/2017/nist-release-sp-800-192
    type: standards-body
    accessed: 2026-11-30
  - id: s3
    title: "Role Based Access Control (project overview)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/Projects/Role-Based-Access-Control
    type: standards-body
    accessed: 2026-11-30
  - id: s4
    title: "Overview of Data Security (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_overview
    type: official-learning
    accessed: 2026-11-30
  - id: s5
    title: "Control Access to Records (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_records
    type: official-learning
    accessed: 2026-11-30
created: 2026-11-30
---

# Access Control Models

An access control model is the formal layer between a security policy and the software that enforces it. NIST SP 800-192 separates three ideas: **policies** are high-level requirements stating who may access which information and under what circumstances; **mechanisms** are the functions that actually let or stop a user or process reaching a resource; and a **model** is a formal presentation of a policy as enforced by a mechanism, bridging the abstraction gap between the two.[^s1] The publication, by Vincent Hu, Rick Kuhn and Dylan Yaga, was released in June 2017 to review how such models can be verified and how their implementations can be tested.[^s2][^s1]

## The main families

**Discretionary access control (DAC)** leaves decisions to the owner of an object, typically through access control lists or UNIX-style permission bits.[^s1] NIST notes two structural weaknesses: a user who can read data can copy it onward to others, and programs run with the user's identity, which lets a Trojan horse act with the user's rights.[^s1]

**Non-discretionary** models take the decision away from individual owners. NIST groups multilevel security (MLS), role-based access control, attribute-based access control and separation-of-duty constraints under this heading.[^s1]

- **Role-based access control (RBAC)** grants permissions to roles and assigns users to roles; it was formalised by David Ferraiolo and Rick Kuhn in 1992.[^s3]
- RBAC became ANSI/INCITS 359-2004 in February 2004, later revised as INCITS 359-2012.[^s3]
- **Attribute-based access control (ABAC)** evaluates rules over attributes of subject, object and environment.[^s1]

SP 800-192 also classifies models by how a decision depends on state. **Static** models such as ABAC, MLS and RBAC decide from rules and attributes that hold at the moment of the request. **Dynamic** models add temporal or counter-based constraints and N-person rules. **Historical** models such as Chinese Wall and workflow policies depend on what the subject has already accessed.[^s1]

## Properties and verification

The central correctness property is **safety**: the model must not leak permissions to unauthorised principals, while still letting authorised principals in.[^s1] **Separation of duty** requires that no single user holds enough privilege to misuse the system alone, enforced statically by forbidding conflicting role assignments or dynamically at access time.[^s1] NIST describes faults as leaked privileges, blocked legitimate access, or wrong grant and deny results, and surveys model checking and combinatorial test generation to catch them before deployment.[^s1][^s2]

RBAC has the deepest industry footprint. NIST's project page reports that most IT vendors now ship RBAC and cites a 2010 analysis finding that most users in enterprises of 500 or more employees were covered by it.[^s3] NIST has since archived that project page and no longer updates it.[^s3]

## How Salesforce maps onto the models

Salesforce controls data at four levels: the organisation, objects, fields and records.[^s4] Object and field permissions are granted through profiles, permission sets and permission set groups, which behave like RBAC: a bundle of rights attached to a job function and assigned to users.[^s4] Record access is different. It starts from **organisation-wide defaults** set to the most restrictive level any user needs and is then opened up through the role hierarchy, sharing rules and manual sharing.[^s5] Manual sharing, in which a record owner shares an individual record, is a discretionary control, while the role hierarchy grants access by position in the reporting structure.[^s5] Sharing rules only add access; they never reduce it below the defaults, and defaults never exceed what object permissions allow.[^s5]

The practical lesson for architects is that Salesforce is a hybrid. Explaining a visibility problem usually means naming which model is in play: a missing permission set (role-based), an owner who never shared a record (discretionary), or a sharing rule that grants access by group membership rather than by user.[^s4][^s5] Attribute-based policies, used in Data 360, are covered in `kt:attribute-based-access-control`.

## Limits and gotchas

- DAC alone cannot stop onward copying, so owner-driven sharing needs auditing and data-loss controls around it.[^s1]
- SP 800-192 explicitly leaves DAC policies out of its verification methods, focusing on non-discretionary models.[^s1]
- A model may not state its policy explicitly; policy can hide in direct constraints or in mixed models, which complicates review.[^s1]

## Connections

This node is the parent of `kt:role-based-access-control` and `kt:attribute-based-access-control` (**hasPart**), the two non-discretionary models most relevant to Salesforce.[^s1][^s3] Choosing restrictive defaults and opening access deliberately is how the models **enable** the `kt:principle-of-least-privilege`.[^s5] Non-discretionary models **depend on** `kt:separation-of-duties` constraints to block single-user misuse.[^s1] The `kt:salesforce-sharing-model` and `kt:permission-sets` are the platform's concrete realisations of discretionary and role-based ideas, and `kt:security-governance` is where an organisation decides which model governs which data.[^s4][^s5]

## Sources

[^s1]: NIST, "SP 800-192: Verification and Test Methods for Access Control Policies/Models". https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-192.pdf (accessed 2026-11-30)
[^s2]: NIST CSRC, "NIST Releases SP 800-192". https://csrc.nist.gov/news/2017/nist-release-sp-800-192 (accessed 2026-11-30)
[^s3]: NIST CSRC, "Role Based Access Control". https://csrc.nist.gov/Projects/Role-Based-Access-Control (accessed 2026-11-30)
[^s4]: Salesforce Trailhead, "Overview of Data Security". https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_overview (accessed 2026-11-30)
[^s5]: Salesforce Trailhead, "Control Access to Records". https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_records (accessed 2026-11-30)
