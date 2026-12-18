---
id: kt:privileged-access-management
type: Concept
title: Privileged Access Management
aliases: [PAM, privileged account management, privileged user management, admin access management]
domain: identity
summary: >-
  The identity-security discipline of controlling, limiting in time, and monitoring the accounts that can change
  systems or see their most sensitive data; in Salesforce it covers admins and users holding powers such as
  Modify All Data, View All Data and Manage Users, plus integration users.
release: "Winter '27"
status: concept
broader: [kt:salesforce-identity, kt:principle-of-least-privilege]
related: [kt:permission-sets, kt:permission-set-groups, kt:view-all-and-modify-all-permissions, kt:user-management, kt:separation-of-duties]
relations:
  - {predicate: mitigates, object: kt:account-takeover}
  - {predicate: mitigates, object: kt:data-breach-risk}
  - {predicate: dependsOn, object: kt:multi-factor-authentication}
  - {predicate: dependsOn, object: kt:event-monitoring}
  - {predicate: partOf, object: kt:zero-trust-architecture}
  - {predicate: implements, object: kt:user-access-policies}
sources:
  - id: s1
    title: "Manage Privileged Users (Privileged User Responsibilities)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/privileged-user-responsibilities/manage-privileged-users
    type: official-learning
    accessed: 2026-12-18
  - id: s2
    title: "Prevent Privileged Access Vulnerabilities (Privileged User Responsibilities)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/privileged-user-responsibilities/prevent-privileged-access-vulnerabilities
    type: official-learning
    accessed: 2026-12-18
  - id: s3
    title: "Get Hands-On With Permission Set Expiration"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/platform-app-builder-certification-maintenance-winter-23/get-hands-on-with-permission-set-expiration
    type: official-learning
    accessed: 2026-12-18
  - id: s4
    title: "PermissionSetAssignment (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-permissionsetassignment.html
    type: official-docs
    accessed: 2026-12-18
  - id: s5
    title: "Trust (Well-Architected Framework)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/well-architected/guide/trust.html
    type: official-docs
    accessed: 2026-12-18
  - id: s6
    title: "Privileged Account Management for the Financial Services Sector"
    publisher: NIST National Cybersecurity Center of Excellence
    url: https://www.nccoe.nist.gov/financial-services/privileged-account-management
    type: government
    accessed: 2026-12-18
created: 2026-12-18
---

# Privileged Access Management

**Privileged access management (PAM)** is the set of strategies and technologies an organization uses to control what level of access users, accounts, processes and systems hold, so that a breach, whether external, internal or accidental, does less damage.[^s1] NIST's National Cybersecurity Center of Excellence (NCCoE) places it inside identity and access management, focused on monitoring and controlling privileged accounts: local and domain administrators, emergency accounts, application management accounts and service accounts.[^s6] Where the Principle of Least Privilege says what access people should get, PAM is the operating practice for the small group of accounts that can change the system itself.

## Why privileged accounts are different

Privileged users can modify systems or see highly confidential data, and they can often bypass the controls that restrain everyone else; Trailhead calls them the "keys to the kingdom".[^s1] Even a well-meaning admin who clicks a phishing link can cause organization-wide harm that an ordinary user's click would not.[^s1] NCCoE notes that such accounts give elevated and often unrestricted access, which makes them prime targets for data theft, sabotage and ransom.[^s6] Trailhead adds two common internal failures: access granted to everyone in a job role whether they need it or not, and access never removed after a role change.[^s2]

## Core controls

Salesforce's privileged-user training groups the organizational controls as follows:[^s2]

- **Least privilege and time limits**: grant only what the current job needs, and use temporary, time-limited access where possible.[^s2]
- **Multi-factor authentication**: a password alone can be known by someone else, so require a second factor, such as a hardware key or an authenticator app.[^s2]
- **Just-in-time access**: standing access raises breach risk, so issue credentials that end automatically when the task is done.[^s2]
- **Termination**: disable privileged accounts when the holder leaves or changes position.[^s2]
- **Access reviews**: many organizations review all user access at least every 90 days and remove anything inappropriate at once.[^s2]
- **Monitoring**: log who did what, when and to which records, keep logs where monitored users cannot write, and alert on policy violations.[^s2]

## Applying PAM in Salesforce

**Know who is privileged.** The Well-Architected Trust guide asks architects to keep a security asset inventory that includes users with elevated privileges such as Modify All Data, View All Data and Manage Users.[^s5] Holders of these permissions belong in the same review scope as full administrators, because the grants reach far beyond any one job task.[^s5]

**Grant privilege through removable, expiring assignments.** Putting elevated permissions in Permission Sets or Permission Set Groups rather than profiles makes them easy to add and take away. Assignments don't expire by default, but after an admin turns on expiration dates in User Management Settings, each assignment can be given a time frame or a custom date.[^s3] The assignment ends at 11:59 PM on the chosen date in the chosen time zone, and the user then loses those permissions.[^s3] In the API the date lives in the `ExpirationDate` field of `PermissionSetAssignment`, available from API version 52.0; an `IsRevoked` field records assignments revoked by User Access Policies.[^s4] Together these give a native form of time-boxed, just-in-time elevation.

**Separate people from integrations.** The Trust guide recommends dedicated integration users with least-privilege permission sets, so each integration's access is scoped and audited separately from human users.[^s5]

**Watch what privileged users do.** The same guide calls for Event Monitoring, audit trails and SIEM integration, with every consequential action attributable after the fact.[^s5] In practice that means reviewing Setup Audit Trail for configuration changes and streaming Event Monitoring data to a SIEM.[^s5]

## Limits and gotchas

PAM does not end at the org boundary. The admin's identity provider account, password manager and the workstation used for Setup are all privileged too, and Trailhead stresses that privileged users must never share passwords between people or accounts.[^s2] Time-boxed permission sets also do not help if the user still has the same rights through a profile, so check every path to a permission before relying on expiry.[^s3][^s5] Finally, a reviewer who finds access inappropriate should revoke it immediately and document the review.[^s2]

## Connections

PAM is a specialization of Principle of Least Privilege applied to administrative and service accounts, and it sits within Salesforce Identity because it governs who may log in with elevated power.[^s1][^s6] It depends on Multi-Factor Authentication and Event Monitoring for its authentication and audit controls, and it mitigates Account Takeover and wider data-breach risk by shrinking what a stolen admin credential can do.[^s2][^s5] It forms part of a Zero Trust Architecture, where elevated privilege alone does not grant access everywhere.[^s2] User Access Policies and expiring Permission Sets assignments are the Salesforce mechanisms that implement it, while User Management and Separation of Duties supply the lifecycle and role-design rules around it.[^s3][^s4]

## Sources
[^s1]: Salesforce Trailhead, "Manage Privileged Users". https://trailhead.salesforce.com/content/learn/modules/privileged-user-responsibilities/manage-privileged-users (accessed 2026-12-18)
[^s2]: Salesforce Trailhead, "Prevent Privileged Access Vulnerabilities". https://trailhead.salesforce.com/content/learn/modules/privileged-user-responsibilities/prevent-privileged-access-vulnerabilities (accessed 2026-12-18)
[^s3]: Salesforce Trailhead, "Get Hands-On With Permission Set Expiration". https://trailhead.salesforce.com/content/learn/modules/platform-app-builder-certification-maintenance-winter-23/get-hands-on-with-permission-set-expiration (accessed 2026-12-18)
[^s4]: Salesforce Developers, "PermissionSetAssignment". https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-permissionsetassignment.html (accessed 2026-12-18)
[^s5]: Salesforce Architects, "Trust (Well-Architected Framework)". https://architect.salesforce.com/docs/architect/well-architected/guide/trust.html (accessed 2026-12-18)
[^s6]: NIST NCCoE, "Privileged Account Management for the Financial Services Sector". https://www.nccoe.nist.gov/financial-services/privileged-account-management (accessed 2026-12-18)
