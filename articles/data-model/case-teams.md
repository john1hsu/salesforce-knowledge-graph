---
id: kt:case-teams
type: Feature
title: Case Teams
aliases: [Case Team, case team roles, predefined case teams, CaseTeamRole, CaseTeamTemplate, CaseTeamMember]
domain: data-model
summary: >-
  Service feature that lets a group of users (and portal-enabled contacts) work one case together, each member
  holding a case team role that sets their case access, with reusable predefined teams that assignment rules can
  add to matching cases automatically.
release: "Winter '27"
status: current
broader: [kt:case-object, kt:salesforce-sharing-model]
related: [kt:account-teams, kt:opportunity-teams, kt:assignment-rules, kt:email-alerts, kt:education-cloud]
relations:
  - {predicate: partOf, object: kt:service-cloud}
  - {predicate: dependsOn, object: kt:organization-wide-defaults}
  - {predicate: governedBy, object: kt:data-and-file-storage-allocations}
  - {predicate: contrastsWith, object: kt:account-teams}
  - {predicate: alternativeTo, object: kt:manual-sharing}
sources:
  - id: s1
    title: "Case Teams (Salesforce Help)"
    publisher: Salesforce
    url: https://help.salesforce.com/s/articleView?language=en_US&id=service.caseteam_setup.htm&type=5
    type: official-docs
    accessed: 2027-01-01
  - id: s2
    title: "CaseTeamRole (Object Reference for Salesforce and Force.com, API 32.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.192.0.object_reference.meta/object_reference/sforce_api_objects_caseteamrole.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s3
    title: "CaseTeamTemplate (Object Reference for Salesforce and Force.com, API 30.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.188.0.object_reference.meta/object_reference/sforce_api_objects_caseteamtemplate.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s4
    title: "CaseShare (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_caseshare.htm
    type: official-docs
    accessed: 2027-01-01
  - id: s5
    title: "Manage Success Teams and Cases (Student Success with Education Cloud)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/student-success-with-education-cloud/manage-success-teams-and-cases
    type: official-learning
    accessed: 2027-01-01
created: 2027-01-01
---

# Case Teams

A **case team** is a group of people who work together to resolve a single case, for example a support rep, a support manager and a product manager.[^s1] Salesforce Help puts the purpose simply: teams help "groups of people work together to solve cases."[^s1] Each member is added to the case with a **case team role**, and the role decides how much access that member gets to the case, such as read-only or read and write.[^s1] Case teams are to cases what account and opportunity teams are to their objects: a named, per-record list of collaborators that also grants record access.

## How it works

Setup follows a fixed order. An admin first defines case team roles, then optionally creates **predefined case teams**, and adds the Case Team related list to case page layouts so users can build and work teams on each case.[^s1] Managing case teams calls for the Customize Application, Manage Users and Edit on cases permissions.[^s1]

- **Roles.** In the API a role is a `CaseTeamRole` record with a name (for example Customer Contact or Case Manager), an `AccessLevel` for cases, and a flag for whether the role is visible in the Customer Portal.[^s2]
- **Predefined teams.** A `CaseTeamTemplate` record represents a predefined case team, a reusable group of users with a name and an optional description.[^s3]
- **Ad hoc members.** On any case, users can add people to the Case Team related list and pick one of the predefined roles for each.[^s1]

Admins can have assignment rules add predefined teams to cases that meet criteria, such as cases that arrive by email, and can set up email alerts that notify team members when something happens on the case, such as a new comment.[^s1] Users can then find their work with the My Case Teams list filter or the "My team's cases" report view.[^s1]

## Sharing mechanics

Case access is recorded in the case share table. `CaseShare` defines a **Team** row cause for a user or group that has team access, alongside causes such as Owner, Manual, Rule and ImplicitChild.[^s4] Only Manual rows (and custom causes) can be created, edited or deleted directly; rows with any other cause are read-only, so team access changes only through team membership.[^s4] A share's case access level (Read, Edit or All) must be higher than the org-wide default for cases, which means a Public Read/Write case default leaves little for a team role to add.[^s4]

## Limits and gotchas

- **Storage cost.** Case teams count against org data storage, at 2 KB for each team member on a case.[^s1]
- **Contacts need portal access.** Contacts can be added to a team, but they only reach the case if they are enabled as customer portal users assigned to case page layouts.[^s1]
- **Portal users can't manage teams.** Customer portal users can't update case teams or see case team roles.[^s1]
- **Roles can't be deleted through the API.** `CaseTeamRole` supports create, update and upsert but not delete, so plan role names carefully.[^s2]
- **Shares are read-only for integrations.** Code can't insert Team rows into `CaseShare`; it must change team membership instead.[^s4]

## When to use it (and when not)

Use case teams when complex cases regularly pull in specialists, such as engineering or account management, who need a clear role and edit access on specific cases rather than on every case.[^s1] Predefined teams plus assignment rules suit recurring patterns, where the same group should join every case of a given kind.[^s1] Education Cloud uses this pattern: each advising group gets a predefined case team linked to its advising workspace, and that team can act as a support pool or be assigned to a student's success team.[^s5] For access that follows criteria rather than named collaborators, sharing rules (the Rule row cause) scale better than hand-built teams.[^s4]

## Connections

Case teams extend the **broader** `kt:case-object` and are one of the record-level access routes of the `kt:salesforce-sharing-model`, writing Team rows to the case share table.[^s4] They are **part of** `kt:service-cloud` case management and **depend on** `kt:organization-wide-defaults`, because a team grant only matters when it exceeds the case default.[^s4] Their storage use is **governed by** `kt:data-and-file-storage-allocations`.[^s1] They **contrast with** `kt:account-teams` and `kt:opportunity-teams`, which apply the same team idea to accounts and deals, and are an **alternative to** `kt:manual-sharing` for granting access case by case.[^s4] `kt:assignment-rules` can add predefined teams automatically and `kt:email-alerts` can notify members,[^s1] while `kt:education-cloud` builds its advising support pools on predefined case teams.[^s5]

## Sources

[^s1]: Salesforce, "Case Teams (Salesforce Help)". https://help.salesforce.com/s/articleView?language=en_US&id=service.caseteam_setup.htm&type=5 (accessed 2027-01-01)
[^s2]: Salesforce Developers, "CaseTeamRole (Object Reference for Salesforce and Force.com, API 32.0)". https://developer.salesforce.com/docs/atlas.en-us.192.0.object_reference.meta/object_reference/sforce_api_objects_caseteamrole.htm (accessed 2027-01-01)
[^s3]: Salesforce Developers, "CaseTeamTemplate (Object Reference for Salesforce and Force.com, API 30.0)". https://developer.salesforce.com/docs/atlas.en-us.188.0.object_reference.meta/object_reference/sforce_api_objects_caseteamtemplate.htm (accessed 2027-01-01)
[^s4]: Salesforce Developers, "CaseShare (Object Reference for the Salesforce Platform)". https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_caseshare.htm (accessed 2027-01-01)
[^s5]: Trailhead, "Manage Success Teams and Cases (Student Success with Education Cloud)". https://trailhead.salesforce.com/content/learn/modules/student-success-with-education-cloud/manage-success-teams-and-cases (accessed 2027-01-01)
