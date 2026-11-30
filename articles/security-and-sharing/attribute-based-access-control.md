---
id: kt:attribute-based-access-control
type: ExternalConcept
title: Attribute-Based Access Control
aliases: [ABAC, attribute based access control, policy-based access control, NIST SP 800-162]
domain: security-and-sharing
summary: >-
  An access control model, defined by NIST SP 800-162, that grants or denies an operation by evaluating policy
  rules against attributes of the subject, the object and the environment; in Salesforce it underpins Data 360
  governance policies driven by user attributes and data tags.
release: "Winter '27"
status: concept
broader: [kt:access-control-models]
related: [kt:data-360-access-policies, kt:dynamic-data-masking-in-data-360, kt:data-360-tagging-and-classification, kt:xacml]
relations:
  - {predicate: contrastsWith, object: kt:role-based-access-control}
  - {predicate: enables, object: kt:principle-of-least-privilege}
sources:
  - id: s1
    title: "NIST SP 800-162: Guide to Attribute Based Access Control (ABAC) Definition and Considerations"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-162.pdf
    type: standards-body
    accessed: 2026-11-30
  - id: s2
    title: "SP 800-162, Guide to ABAC Definition and Considerations (CSRC news)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/news/2014/sp-800-162,-guide-to-abac-definition-and-considera
    type: standards-body
    accessed: 2026-11-30
  - id: s3
    title: "Data 360 Data Governance Strategies: Set Up Your Policy Frameworks (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/set-up-your-policy-frameworks
    type: official-learning
    accessed: 2026-11-30
  - id: s4
    title: "Data 360 Data Governance Strategies: Manage the Allow All Policy (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/manage-the-day-zero-policy
    type: official-learning
    accessed: 2026-11-30
created: 2026-11-30
---

# Attribute-Based Access Control

Attribute-based access control (ABAC) is an access control model in which a request is allowed or refused by evaluating rules against attributes: properties of the person or process asking, of the resource being touched, of the action requested, and of the surrounding environment. NIST described the model for federal agencies in Special Publication 800-162, *Guide to Attribute Based Access Control (ABAC) Definition and Considerations*, finalised in January 2014 and written by Vincent Hu, David Ferraiolo, Rick Kuhn and co-authors from Booz Allen Hamilton, MITRE and Scarfone Cybersecurity.[^s1] NIST announced the final release on 21 January 2014, framing ABAC as a way to improve information sharing within and between organisations while keeping control of that information.[^s2]

## How it works

SP 800-162 builds the model from a few elements.[^s1] **Subject attributes** describe the requester, such as job title, department or clearance. **Object attributes** describe the protected resource and can be bound to it by reference, by embedding, or cryptographically. **Environment conditions** are dynamic factors independent of both, such as time of day, location or current threat level. An **operation** is the function the subject wants to perform, for example reading, creating, editing, deleting or executing. **Policies** are rules and relationships, written from the object's point of view, that combine these inputs into a grant or deny decision.[^s1] NIST's illustrative rule lets a nurse practitioner in the cardiology department view records in a folder of heart patients' medical records, a decision that depends on several attributes at once rather than on a named user.[^s1]

The guide also describes the moving parts of an ABAC mechanism.[^s1] A **Policy Decision Point (PDP)** computes the decision and a **Policy Enforcement Point (PEP)** applies it at the resource. A context handler or workflow coordinator gathers the attributes the decision needs. The XACML reference architecture adds **Policy Information Points (PIPs)**, which supply attribute values, and **Policy Administration Points (PAPs)**, where policies are written and stored.[^s1] NIST names XACML as one framework consistent with ABAC and also cites the Next Generation Access Control (NGAC) standard.[^s1]

## ABAC versus identity- and role-based models

NIST contrasts ABAC with identity-based access control, where each object carries an access control list of named subjects. That approach needs per-object maintenance, and access that is never revoked lets users accumulate privileges over time.[^s1] Role-based access control groups privileges into predefined roles; SP 800-162 points out that a role can simply be treated as one subject attribute, so ACL and RBAC models are special cases of ABAC.[^s1] What ABAC adds is policy expressed as Boolean rules over many attributes, which NIST says brings a higher number of discrete inputs into each decision.[^s1] Emulating those policies with ACLs or roles alone makes it hard and costly to demonstrate compliance.[^s1]

## Limits and gotchas

ABAC moves the hard work from granting access to managing attributes. NIST's enterprise considerations cover defining attribute names and allowed values, naming authoritative sources for each attribute, and mapping attributes shared across organisations.[^s1] Trust becomes more complex because decisions depend on many attribute authorities and policy authors, not one list owner, so the guide recommends formal trust agreements.[^s1] It also calls for an enterprise governance body and traceability from written policy to the digital rules that enforce it.[^s1]

## ABAC in Salesforce

Salesforce uses ABAC most explicitly in Data 360. Trailhead describes Data 360's policy-based governance as powered by ABAC: policies grant or deny access by comparing user attributes, such as department or role, with data attributes, such as tags and classifications, a move away from rigid role-based controls.[^s3] Data access policies work at object, field and record level, and dynamic data masking policies hide values at query time. When policies conflict, a deny always overrides an allow.[^s3] Because rules target tags, a newly added field carrying the same tag falls under the existing policy automatically, which is ABAC's main practical payoff over enumerating objects one by one.[^s3]

Orgs start with a preactivated Allow All policy. While it is active, granular allow policies have no effect and only deny policies bite, so reaching a least-privilege ABAC posture means auditing access, building and testing new policies, and then swapping Allow All out in a planned maintenance window.[^s4]

## Connections

ABAC sits under `kt:access-control-models` and **contrasts with** `kt:role-based-access-control`, which NIST treats as a special case of it.[^s1] The `kt:xacml` architecture of decision, enforcement, information and administration points is one standard realisation of the model.[^s1] In Salesforce, `kt:data-360-access-policies` and `kt:dynamic-data-masking-in-data-360` apply ABAC using attributes supplied by `kt:data-360-tagging-and-classification`.[^s3] Retiring the Allow All policy in favour of granular ABAC rules is how Data 360 **enables** the `kt:principle-of-least-privilege`.[^s4]

## Sources

[^s1]: NIST, "SP 800-162: Guide to Attribute Based Access Control (ABAC) Definition and Considerations". https://nvlpubs.nist.gov/nistpubs/specialpublications/NIST.SP.800-162.pdf (accessed 2026-11-30)
[^s2]: NIST CSRC, "SP 800-162, Guide to ABAC Definition and Considerations". https://csrc.nist.gov/news/2014/sp-800-162,-guide-to-abac-definition-and-considera (accessed 2026-11-30)
[^s3]: Salesforce Trailhead, "Set Up Your Policy Frameworks". https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/set-up-your-policy-frameworks (accessed 2026-11-30)
[^s4]: Salesforce Trailhead, "Manage the Allow All Policy". https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/manage-the-day-zero-policy (accessed 2026-11-30)
