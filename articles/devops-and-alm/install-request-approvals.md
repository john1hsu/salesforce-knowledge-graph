---
id: kt:install-request-approvals
type: Feature
title: Install Request Approvals
aliases: [Install Request Approvers, Install App Request Approvers, app install request, AgentExchange install request, Request App Installs and Updates From Your Admin]
domain: devops-and-alm
summary: >-
  Beta AgentExchange feature that lets Agentforce Builder users who can't install apps send an install or update
  request, with a business justification, to a designated list of approvers who are notified and can install for them.
release: "Winter '27"
status: beta
broader: [kt:package-installation]
related: [kt:agentforce, kt:salesforce-governance, kt:appexchange-security-review, kt:approval-processes]
relations:
  - {predicate: partOf, object: kt:agentexchange}
  - {predicate: dependsOn, object: kt:permission-sets}
sources:
  - id: s1
    title: "Manage Install Request Approvers (AgentExchange Install Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-manage-install-approvers.html
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "Turn On Install Request Approvers (AgentExchange Install Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-turn-on-install-approvers.html
    type: official-docs
    accessed: 2026-12-16
  - id: s3
    title: "Add Approvers (AgentExchange Install Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-add-install-approvers.html
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Turn Off Install Request Approvers (AgentExchange Install Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-turn-off-install-approvers.html
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "Install and Update Agent Assets from AgentExchange (AgentExchange Install Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-install-update-assets.html
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "AgentExchange (Salesforce Winter '27 Release Notes)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=release-notes.rn_appexchange.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-16
  - id: s7
    title: "FAQ (AgentExchange Install Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/appexchange-install-faq.html
    type: official-docs
    accessed: 2026-12-16
  - id: s8
    title: "Remove Approvers (AgentExchange Install Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-remove-install-approvers.html
    type: official-docs
    accessed: 2026-12-16
created: 2026-12-16
---

# Install Request Approvals

Install request approvals give people who build agents, but may not install packages, a formal way to ask for an AgentExchange app. With the **Install Request Approvers** setting on, an Agentforce Builder user who can't install an app sends a request instead, and designated approvers can install it for them.[^s1] The Winter '27 release notes label both halves of the feature, requesting installs and updates and assigning approvers, as beta.[^s6]

The problem it solves is a permission gap. Installing from AgentExchange is reserved for Salesforce admins and users with the **Download AgentExchange Packages** permission.[^s7] The request path lets a builder ask from inside the tool without being given that permission.[^s5]

## How it works

1. In Agentforce Builder, the user opens an agent, chooses to add a subagent or action from the Asset Library, browses AgentExchange and opens an asset.[^s5]
2. A user who has the permission can install directly. One who lacks it enters a reason in **Business Justification** and clicks **Send Request**.[^s5]
3. Each active approver who holds the download permission gets an in-app notification and an email. The email names the requester, the asset, the app that contains it, the target org and the justification, and its **Install** link opens the package installation page.[^s3]
4. The release notes say the admin can install or reject the request, and that the requester is emailed about the outcome.[^s6]

Updates follow the same path. When a newer version of an installed app exists, a user without the permission can request it and an approver can update the app; the installed asset keeps working on its current version until the update finishes.[^s5]

## Setting it up

In Setup, search Quick Find for **Install Request Approvers** and turn the feature on. If the approver list is empty, Salesforce adds whoever turned it on as the first approver.[^s2] Use **Add Approver** on the same page to search for and select more eligible users.[^s3] Approvers can be removed one at a time or in bulk, after which they get no notifications for new requests.[^s8]

## Limits and gotchas

- An org can have up to 100 approvers, and at least one must stay on the list while the feature is on.[^s1]
- New approvers must be active users with the Download AgentExchange Packages permission.[^s1]
- **Silent approvers:** someone who is deactivated or loses the permission stays on the list but stops receiving requests, so a list can look staffed when nobody is being notified.[^s1]
- **Narrow documented scope:** the install guide describes the request path for free apps in non-production orgs. It doesn't say what happens for paid apps or in production.[^s5]
- **When it's off:** users who can't install don't see Send Request. For an app that isn't installed they see **I'm Interested** instead.[^s5]
- Turning the feature off stops new requests but keeps the approver list for when it is turned on again.[^s4]

## When to use it (and when not)

Use it when agent builders experiment in non-production orgs and a small group should still decide which packages enter them; the required justification gives approvers the context to decide.[^s3][^s5] Review the approver list whenever staff leave or permissions change, because inactive entries aren't removed for you.[^s1]

It isn't a substitute for a release process. The documented flow begins in Agentforce Builder and ends at the package installation page, so packages installed by other routes, and promotion to production, need their own controls.[^s3][^s5] Where a few trusted builders install often, granting them the download permission directly is simpler than routing every request through an approver.[^s7]

## Connections

This feature is a gate in front of **package installation**: approving a request leads to the normal installation page.[^s3] It is part of **AgentExchange** and is reached through the agent-building tools of **Agentforce**.[^s5] Who can install, and who can approve, depends on a user permission, which admins commonly grant through **permission sets**.[^s1] It differs from **approval processes**, which route records through configured steps: here there is only a list of approvers who are all notified.[^s3] It also complements the **AppExchange security review**. Public listings get periodic security reviews but private ones don't, so an approver's own check still matters as part of **Salesforce governance**.[^s7]

## Sources

[^s1]: Salesforce Developers, "Manage Install Request Approvers". https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-manage-install-approvers.html (accessed 2026-12-16)
[^s2]: Salesforce Developers, "Turn On Install Request Approvers". https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-turn-on-install-approvers.html (accessed 2026-12-16)
[^s3]: Salesforce Developers, "Add Approvers". https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-add-install-approvers.html (accessed 2026-12-16)
[^s4]: Salesforce Developers, "Turn Off Install Request Approvers". https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-turn-off-install-approvers.html (accessed 2026-12-16)
[^s5]: Salesforce Developers, "Install and Update Agent Assets from AgentExchange". https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-install-update-assets.html (accessed 2026-12-16)
[^s6]: Salesforce Help, "AgentExchange" (Winter '27 Release Notes). https://help.salesforce.com/s/articleView?id=release-notes.rn_appexchange.htm&language=en_US&type=5 (accessed 2026-12-16)
[^s7]: Salesforce Developers, "FAQ". https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/appexchange-install-faq.html (accessed 2026-12-16)
[^s8]: Salesforce Developers, "Remove Approvers". https://developer.salesforce.com/docs/platform/appexchange-install-guide/guide/agentexchange-agentforce-remove-install-approvers.html (accessed 2026-12-16)
