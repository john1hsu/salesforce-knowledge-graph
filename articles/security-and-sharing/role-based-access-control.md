---
id: kt:role-based-access-control
type: ExternalConcept
title: Role-Based Access Control
aliases: [RBAC, role based access control, role-based security, ANSI INCITS 359, NIST RBAC model]
domain: security-and-sharing
summary: >-
  An access control model, standardised by NIST and ANSI/INCITS 359, in which permissions are attached to roles
  that mirror job functions and users gain permissions only through the roles they hold; in Salesforce its ideas
  map most closely to permission sets and permission set groups, not to the feature named Role.
release: "Winter '27"
status: concept
broader: [kt:access-control-models]
related: [kt:permission-sets, kt:permission-set-groups, kt:profiles, kt:role-hierarchy]
relations:
  - {predicate: partOf, object: kt:access-control-models}
  - {predicate: contrastsWith, object: kt:attribute-based-access-control}
  - {predicate: enables, object: kt:principle-of-least-privilege}
  - {predicate: dependsOn, object: kt:separation-of-duties}
sources:
  - id: s1
    title: "Role Based Access Control (project overview)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/Projects/Role-Based-Access-Control
    type: standards-body
    accessed: 2026-12-01
  - id: s2
    title: "Role Based Access Control: FAQs"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/Projects/Role-Based-Access-Control/faqs
    type: standards-body
    accessed: 2026-12-01
  - id: s3
    title: "ANSI INCITS 359-2004: American National Standard for Information Technology – Role Based Access Control"
    publisher: ANSI / InterNational Committee for Information Technology Standards (copy hosted by University of Oslo)
    url: https://uio.no/studier/emner/matnat/ifi/IN2120/h18/docs/rbac-2004.pdf
    type: standards-body
    accessed: 2026-12-01
  - id: s4
    title: "Manage Salesforce Object Access (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_objects
    type: official-learning
    accessed: 2026-12-01
  - id: s5
    title: "Create & Assign Permission Set Groups (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/permission-set-groups/create-a-permission-set-group
    type: official-learning
    accessed: 2026-12-01
  - id: s6
    title: "The Salesforce Admin's Guide to Profiles and Permissions"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2026/the-salesforce-admins-guide-to-profiles-and-permissions
    type: official-blog
    accessed: 2026-12-01
created: 2026-12-01
---

# Role-Based Access Control

Role-based access control (RBAC), sometimes called role-based security, is an access control model in which each user is assigned one or more roles and each role carries one or more privileges; NIST describes it as the predominant model for advanced access control.[^s1] The defining rule is indirection: a user never receives a permission directly, only through a role they are assigned or one their role inherits, so a role is essentially a named collection of permissions.[^s2] The ANSI standard frames a role as a job function inside an organisation, with the authority and responsibility that go with it, and a permission as approval to perform an operation on protected objects.[^s3]

## History and standardisation

Ad hoc role-like mechanisms existed in commercial systems from the 1970s, but the formal model dates from David Ferraiolo and Rick Kuhn's 1992 paper at the 15th National Computer Security Conference, which offered RBAC as an alternative to discretionary and mandatory controls.[^s2] Ferraiolo, Cugini and Kuhn extended it in 1995 with separation-of-duty forms, and Sandhu and colleagues published the RBAC0–RBAC3 family of models in IEEE Computer in 1996.[^s1][^s2] The two lines were merged as the NIST model in 2000 and adopted as ANSI/INCITS 359-2004; INCITS 359-2012 later revised that standard.[^s1][^s3] NIST credits an RTI International economic analysis from 2010 with estimating that its RBAC research saved industry about $1.1 billion, and with finding that most users in enterprises of 500 or more employees were by then under RBAC.[^s1] The NIST project page is now marked as archived and no longer updated.[^s1]

## The four components of the standard

INCITS 359 defines a reference model with a functional specification for each part.[^s3]

- **Core RBAC**: users, roles, objects, operations, permissions and sessions, with many-to-many user-role and permission-role assignments.[^s3]
- **Hierarchical RBAC**: a partial order in which senior roles inherit junior roles' permissions; general hierarchies allow multiple inheritance, limited ones restrict the shape.[^s3]
- **Static separation of duty (SSD)**: constrains assignment, so no user may hold n or more roles from a conflicting set.[^s3]
- **Dynamic separation of duty (DSD)**: constrains which roles a user may activate together in a session at run time.[^s3]

Core RBAC is mandatory in any conforming system, while the other three components are independent options that can be combined.[^s2] Sessions matter because a user activates only a subset of their roles at a time, which the standard argues strengthens least privilege and lets trust be revoked promptly.[^s3]

## Why organisations adopt it

Managing access user by user through access control lists is costly and error-prone; RBAC lets administrators manage security at a level that mirrors the organisation's structure.[^s1] Because every grant flows through roles, reviewing who can do what becomes a review of role definitions and assignments rather than of every object.[^s2] The model's limit is that role membership alone is a coarse input, which is why NIST researchers later published work on adding attributes to RBAC (Kuhn, Coyne and Weil, 2010).[^s1]

## RBAC in Salesforce

Salesforce layers several mechanisms. Object and field access come from a single profile per user plus any number of permission sets, while record access is configured separately at a third level.[^s4] Trailhead recommends starting users on the Minimum Access – Salesforce profile, or a clone, and granting object permissions through permission sets and permission set groups.[^s4][^s5] The admin guidance describes this as a permission-set-led model in which profiles hold baseline settings and permission sets handle most access.[^s6]

Permission set groups are the closest analogue to an RBAC role: users in a group receive the combined permissions of its sets, and Trailhead says groups correspond to users' job functions.[^s5] Muting permission sets let a group withhold selected permissions without editing the underlying sets, similar to tailoring a role.[^s4][^s6] A common gotcha is that revoking a permission means removing it from the user's profile and from every permission set that grants it, because grants are additive.[^s4]

## Connections

This node is **part of** `kt:access-control-models` and **contrasts with** `kt:attribute-based-access-control`, which evaluates many attributes per decision rather than role membership.[^s1][^s2] Restricting users to the permissions of their active roles is how RBAC **enables** the `kt:principle-of-least-privilege`, and its SSD and DSD constraints **depend on** `kt:separation-of-duties` policy.[^s3] In Salesforce, `kt:permission-sets` and `kt:permission-set-groups` carry RBAC-style job-function bundles on top of a minimal `kt:profiles` baseline.[^s4][^s5][^s6] Despite the shared word, `kt:role-hierarchy` is a different idea: Salesforce configures record access at its own level, separate from the object and field permissions that RBAC-style bundles grant.[^s4]

## Sources

[^s1]: NIST CSRC, "Role Based Access Control" (project overview). https://csrc.nist.gov/Projects/Role-Based-Access-Control (accessed 2026-12-01)
[^s2]: NIST CSRC, "Role Based Access Control: FAQs". https://csrc.nist.gov/Projects/Role-Based-Access-Control/faqs (accessed 2026-12-01)
[^s3]: ANSI/INCITS, "ANSI INCITS 359-2004: Role Based Access Control". https://uio.no/studier/emner/matnat/ifi/IN2120/h18/docs/rbac-2004.pdf (accessed 2026-12-01)
[^s4]: Salesforce Trailhead, "Manage Salesforce Object Access". https://trailhead.salesforce.com/content/learn/modules/data_security/data_security_objects (accessed 2026-12-01)
[^s5]: Salesforce Trailhead, "Create & Assign Permission Set Groups". https://trailhead.salesforce.com/content/learn/modules/permission-set-groups/create-a-permission-set-group (accessed 2026-12-01)
[^s6]: Salesforce Admins, "The Salesforce Admin's Guide to Profiles and Permissions". https://admin.salesforce.com/blog/2026/the-salesforce-admins-guide-to-profiles-and-permissions (accessed 2026-12-01)
