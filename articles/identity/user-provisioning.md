---
id: kt:user-provisioning
type: Feature
title: User Provisioning for Connected Apps
aliases: [user provisioning, connected app user provisioning, User Provisioning Wizard, outbound user provisioning, UserProvisioningRequest]
domain: identity
summary: >-
  User provisioning is the automated creation, update and removal of user accounts in the systems people need; in
  Salesforce, User Provisioning for Connected Apps turns user, profile and permission set changes into
  UserProvisioningRequest records that a User Provisioning flow pushes to a third-party app, with a wizard for
  setup and account reconciliation.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity]
related: [kt:user-management, kt:app-launcher, kt:approval-processes, kt:profiles, kt:permission-sets]
relations:
  - {predicate: dependsOn, object: kt:named-credentials}
  - {predicate: dependsOn, object: kt:connected-apps}
  - {predicate: configuredVia, object: kt:flow-builder}
  - {predicate: contrastsWith, object: kt:salesforce-scim}
  - {predicate: contrastsWith, object: kt:just-in-time-provisioning}
  - {predicate: integratesWith, object: kt:identity-connect}
  - {predicate: coveredBy, object: kt:identity-and-access-management-architect-certification}
sources:
  - id: s1
    title: "User Provisioning for Connected Apps (Salesforce Security Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.222.0.securityImplGuide.meta/securityImplGuide/connected_app_user_provisioning.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "Configure User Provisioning for Connected Apps"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.222.0.packagingGuide.meta/packagingGuide/connected_app_user_provisioning_configure.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Manage User Provisioning Requests"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.222.0.packagingGuide.meta/packagingGuide/connected_app_user_provisioning_manage.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s4
    title: "UserProvisioningRequest (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-userprovisioningrequest.html
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "UserProvisioningConfig (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-userprovisioningconfig.html
    type: official-docs
    accessed: 2026-12-04
  - id: s6
    title: "What is app provisioning in Microsoft Entra ID?"
    publisher: Microsoft Learn
    url: https://learn.microsoft.com/entra/identity/app-provisioning/user-provisioning
    type: partner
    accessed: 2026-12-04
created: 2026-12-04
exam_checked: 2026-12-22
---

# User Provisioning for Connected Apps

**User provisioning** is the practice of automatically creating user identities and roles in the applications people need, and of maintaining and removing those identities as a person's status or role changes. Identity vendors frame its value as onboarding joiners without tickets, removing leavers' access promptly, and keeping account data in sync with an authoritative directory or HR system.[^s6] SCIM is widely treated as the common schema and protocol for this job.[^s6]

Salesforce supports provisioning in both directions. Inbound, an external identity provider can manage Salesforce users through the SCIM API or create them at login through just-in-time provisioning. Outbound, **User Provisioning for Connected Apps** makes Salesforce the source of truth: when a user is created, changed or deactivated in Salesforce, the matching account in a third-party service is created, updated or disabled.[^s1] Only users whose profile or permission set grants access to the connected app are provisioned.[^s1]

## How it works

Salesforce watches a fixed set of user events and records each as an operation on the **UserProvisioningRequest** object. Creating a user yields a Create; updating selected attributes yields an Update; disabling and enabling yield Deactivate and Activate; freezing and unfreezing a user act on UserLogin. Changing a user's profile, or assigning or removing a permission set, yields a Create or Deactivate, as does adding or removing a profile or permission set on the connected app itself.[^s1] Requests are processed straight away, or after an approval process if the wizard asked for one.[^s1]

A flow of the **User Provisioning** type performs the work, calling an Apex `UserProvisioningPlugin` action that receives the user, the request and the linked account and returns the external user ID, username and a status.[^s2] Each request is one action for one user and one connected app; its State normally runs New, Requested, then Completed or Failed, and a failed request can be retried or marked Manually Completed.[^s4] The configuration lives in **UserProvisioningConfig**, which records the flow, the named credential, which operations generate requests, which user attributes trigger an update, and when accounts were last reconciled.[^s5]

Setting it up needs three things: a connected app (even a simple bookmark app), a named credential whose principal is an account or OAuth grant on the target system, and a provisioning flow, either built in-house or installed from the Salesforce Identity User Provisioning packages on AppExchange.[^s2] An admin enables user provisioning in the app's policies and launches the **User Provisioning Wizard**, which needs the View Setup and Configuration and Manage Users permissions.[^s2]

## Reconciliation and account linking

The wizard can collect the accounts that already exist in the third-party system, compare them with Salesforce users, and link the matches using attributes the admin chooses.[^s2][^s3] Each discovered account carries a link state.[^s3]

- **Linked**: Salesforce changes are queued to update the third-party account.[^s3]
- **Duplicate** or **Orphaned**: a matching external account exists, or none does.[^s3]
- **Ignored**: changes in Salesforce leave the third-party account untouched.[^s3]

A reconciliation request moves through Collecting, Collected, Analyzing, Analyzed and Committing before it completes.[^s3]

## Limits and gotchas

- Reconciliation is manual: you rerun the wizard, and Salesforce offers no setting for an automatic interval.[^s1]
- Roles and entitlements inside the target service are not managed from Salesforce, and access recertification happens there too.[^s1]
- The `ScheduledDate` field exists, but scheduling isn't implemented; changes are queued immediately.[^s4]
- Requests fail on network outages, session timeouts, permission problems and record locks, so plan retries; `RetryCount` supports rules such as retrying several times before notifying someone.[^s4]
- Approvals need both an approval process and sharing rules on user provisioning requests, set under Sharing Settings.[^s3]

## When to use it

Use it when Salesforce is where joiners and leavers are first recorded and a downstream SaaS app should follow, especially when the app already sits in the App Launcher as a connected app.[^s1] When a corporate directory or identity provider owns the lifecycle instead, drive Salesforce from that system with SCIM or just-in-time provisioning, and let the identity provider provision the other apps too.[^s6]

## Connections

The feature is part of **Salesforce Identity** and is a policy setting on **connected apps**, which it depends on along with **named credentials** for the outbound callouts.[^s1][^s2] Its logic runs in a **Flow Builder** flow of the User Provisioning type.[^s2] Triggers come from **user management** actions and from **profile** and **permission set** assignments, and optional sign-off uses **approval processes**.[^s1][^s3] Provisioned apps can appear as **App Launcher** tiles once accounts are linked.[^s1] It contrasts with the inbound **Salesforce SCIM API** and **just-in-time provisioning**, and the older documentation describes **Identity Connect** capturing Active Directory events that feed it.[^s1][^s6]

## Sources

[^s1]: Salesforce Developers, "User Provisioning for Connected Apps" (Salesforce Security Guide). https://developer.salesforce.com/docs/atlas.en-us.222.0.securityImplGuide.meta/securityImplGuide/connected_app_user_provisioning.htm (accessed 2026-12-04)
[^s2]: Salesforce Developers, "Configure User Provisioning for Connected Apps". https://developer.salesforce.com/docs/atlas.en-us.222.0.packagingGuide.meta/packagingGuide/connected_app_user_provisioning_configure.htm (accessed 2026-12-04)
[^s3]: Salesforce Developers, "Manage User Provisioning Requests". https://developer.salesforce.com/docs/atlas.en-us.222.0.packagingGuide.meta/packagingGuide/connected_app_user_provisioning_manage.htm (accessed 2026-12-04)
[^s4]: Salesforce Developers, "UserProvisioningRequest", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-userprovisioningrequest.html (accessed 2026-12-04)
[^s5]: Salesforce Developers, "UserProvisioningConfig", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-userprovisioningconfig.html (accessed 2026-12-04)
[^s6]: Microsoft Learn, "What is app provisioning in Microsoft Entra ID?". https://learn.microsoft.com/entra/identity/app-provisioning/user-provisioning (accessed 2026-12-04)
