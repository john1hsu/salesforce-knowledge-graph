---
id: kt:login-hours
type: SecurityControl
title: Login Hours
aliases: [profile login hours, Restrict Login Hours, login hour restrictions, ProfileLoginHours]
domain: identity
summary: >-
  A per-profile login restriction that sets the days and times when users with that profile may log in;
  logins outside the window are denied, and users already logged in lose the ability to act when it closes.
release: "Winter '27"
status: current
broader: [kt:salesforce-identity, kt:profiles]
related: [kt:login-ip-ranges-and-trusted-ip-ranges, kt:session-settings, kt:login-history, kt:user-management, kt:principle-of-least-privilege]
relations:
  - {predicate: configuredVia, object: kt:profiles}
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: mitigates, object: kt:account-takeover}
sources:
  - id: s1
    title: "View and Edit Login Hours in the Enhanced Profile User Interface (Salesforce Security Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.238.0.securityImplGuide.meta/securityImplGuide/users_profiles_epui_login_hours_edit.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Restrict Where and When Users Can Log In to Salesforce (Salesforce Security Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.230.0.securityImplGuide.meta/securityImplGuide/admin_loginrestrict.htm
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Profile (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-profile.html
    type: official-docs
    accessed: 2026-12-08
  - id: s4
    title: "Restrict Login Hours and IP Ranges (Protect Your Data in Salesforce project)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/restrict-login-hours-and-ip-ranges
    type: official-learning
    accessed: 2026-12-08
created: 2026-12-08
---

# Login Hours

**Login hours** are a profile-level restriction that defines when users assigned to a profile are allowed to log in to a Salesforce org. For each profile, an admin sets a start and end time for each day of the week; users with that profile can log in only inside those windows.[^s1] Because the setting lives on the profile, it applies to every user who holds that profile, not to individual users.[^s1][^s3] It is one of the two classic "when and where" login controls, alongside profile login IP ranges.[^s2]

## How it works

When a user tries to log in, Salesforce first checks whether the user's profile has login-hour restrictions, and a login attempt outside the specified hours is denied.[^s2] This check comes before the later steps of login authorization, such as profile IP range checks and identity verification, so an out-of-hours login fails regardless of where it comes from.[^s2]

Login hours also affect sessions that are already open. If a user is still logged in when the window closes, they can keep viewing the page they are on, but they can't take any further action.[^s1] In practice the user is shut out of the org until the next allowed window, so the control limits activity, not just the moment of login.

Hours are interpreted in the org's default time zone from the Company Information page. When the hours are first saved, they follow the org's default time zone at that time; changing the org default afterwards does not shift the profile's hours.[^s1] The edit page shows the hours in the editing user's own time zone, while the profile overview shows them in the org's original default zone, which can confuse admins working across regions.[^s1] Trailhead's hands-on project has learners confirm the org default time zone before entering hours for that reason.[^s4]

## Configuring login hours

In Setup, open **Profiles**, select the profile, and click **Edit** in its Login Hours section, then set the days and hours users can log in.[^s1] Viewing the setting requires View Setup and Configuration, and editing it requires Manage Profiles and Permission Sets.[^s1] Two conventions are worth knowing:

- **Block a whole day** by setting both the start time and the end time to 12 AM for that day.[^s1]
- **Remove all restrictions** with *Clear all times*, which lets users log in at any time.[^s1]

Trailhead's exercise models a typical support schedule: weekdays from 8:00 AM to 6:00 PM, with Saturday and Sunday blocked by 12 AM to 12 AM.[^s4]

In metadata, login hours are the `loginHours` field of the **Profile** type, of type `ProfileLoginHours`, available from API version 25.0. If the field is absent, the profile places no restriction on login hours.[^s3] Deploying a profile without the field therefore does not remove existing hours: to delete them, the profile must include an empty `loginHours` element with no start or end times.[^s3] This matters in source-driven deployments, where a partial profile file is easy to ship by accident.

## Gotchas and when to use it

Login hours suit populations with predictable shifts, such as contact-centre agents, contractors or temporary staff, where access outside working time is unnecessary and would only widen the window for a compromised account. They are a blunt tool: there are no per-user exceptions, so anyone who needs different hours needs a different profile.[^s1] Users with a restricted profile who are mid-task at closing time lose the ability to save, so schedules should leave a margin around real working hours.[^s1] Because time zones are fixed at first save, review the hours after moving an org's default time zone.[^s1] Admins should also avoid restricting their own profile in a way that could lock every administrator out.

## Connections

- **Broader:** login hours are a control within `kt:salesforce-identity` and a setting carried by `kt:profiles`, so it applies to every user assigned that profile.[^s1][^s3]
- **configuredVia → Profiles and Metadata API:** set in the profile's Login Hours section, or deployed as the Profile type's `loginHours` field.[^s1][^s3]
- **related → Login IP Ranges and Trusted IP Ranges:** the companion "where" control; Salesforce checks login hours before IP restrictions during login.[^s2]
- **related → Session Settings, Login History and User Management:** neighbouring session and user-administration nodes; login hours act both on new login attempts and on sessions already open when the window closes.[^s1][^s2]
- **mitigates → Account Takeover; related → Principle of Least Privilege:** narrowing when a credential works limits how long a stolen login is useful, in line with granting no more access than a job needs.[^s2]

## Sources

[^s1]: Salesforce Developers, "View and Edit Login Hours in the Enhanced Profile User Interface" (Salesforce Security Guide). https://developer.salesforce.com/docs/atlas.en-us.238.0.securityImplGuide.meta/securityImplGuide/users_profiles_epui_login_hours_edit.htm (accessed 2026-12-08)
[^s2]: Salesforce Developers, "Restrict Where and When Users Can Log In to Salesforce" (Salesforce Security Guide). https://developer.salesforce.com/docs/atlas.en-us.230.0.securityImplGuide.meta/securityImplGuide/admin_loginrestrict.htm (accessed 2026-12-08)
[^s3]: Salesforce Developers, "Profile" (Metadata API Developer Guide). https://developer.salesforce.com/docs/platform/api-metadata/references/meta-types/metadata-profile.html (accessed 2026-12-08)
[^s4]: Trailhead, "Restrict Login Hours and IP Ranges". https://trailhead.salesforce.com/content/learn/projects/protect-your-data-in-salesforce/restrict-login-hours-and-ip-ranges (accessed 2026-12-08)
