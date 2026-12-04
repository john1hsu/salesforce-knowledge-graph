---
id: kt:contactless-users
type: Feature
title: Contactless Users
aliases: [contactless user, lightweight contactless users, contactless external users, contactless External Identity users]
domain: identity
summary: >-
  Customer or partner users created with the External Identity license but without a Contact record, so an Experience
  Cloud site can sign people up and log them in without keeping user and contact data in sync; a contact can be added
  later when the user is upgraded to a community license.
release: "Winter '27"
status: current
broader: [kt:experience-cloud-identity, kt:salesforce-identity]
related: [kt:headless-identity, kt:customer-community-licenses, kt:person-accounts, kt:delegated-administration, kt:grant-login-access, kt:configurable-self-registration]
relations:
  - {predicate: requiresLicense, object: kt:external-identity-license}
  - {predicate: dependsOn, object: kt:user-licenses}
sources:
  - id: s1
    title: "Create Lightweight Contactless Users"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.external_identity_manage_create_contactless_users.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "Manage Contactless Users"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.users_contactless_users_manage_users.htm&type=5
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Downgrade Users with Community Licenses to Contactless Users"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.external_identity_manage_downgrade_contactless_users.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-04
  - id: s4
    title: "Use the Configurable Self-Reg Page for Easy Sign-Up"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=external_identity_login_discovery_create_config_self.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Mobile-First Identity Experience (Identity for Mobile-Centric Customers module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/identity-for-mobile-centric-customers/identity_mfi_basics
    type: official-learning
    accessed: 2026-12-04
  - id: s6
    title: "UserManagement Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_UserManagement.htm
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
---

# Contactless Users

A contactless user is an external (customer or partner) User record that has **no associated Contact**. Normally, Salesforce creates or requires a contact for every Experience Cloud user, and admins then have to keep the user and contact data aligned. Contactless users skip that step: the org holds only the identity, which suits use cases such as a pure user directory for customer identity where nobody needs CRM contact data. A contact can be attached later, when the person turns out to be a qualified customer or partner.[^s1][^s2]

## How it works

Contactless users are available **only with the External Identity license**, the license behind Salesforce Customer Identity; Salesforce Help states the feature is not offered with other external licenses.[^s1][^s2] They can be added to new or existing Experience Cloud sites and get the same object access that users with contacts get under the same license, governed by the profile and permission sets they are assigned.[^s1][^s2]

There is no special object: a contactless user is created by inserting a User record with an External Identity profile and no ContactId, through Apex, the SOAP API or Bulk API 2.0. Help documents the feature in Professional, Enterprise, Performance, Unlimited and Developer editions. The admin or integration user needs Manage Internal Users plus Manage External Users (for partner users) or Manage Customer Users (for customer users).[^s1]

For self-registration, Salesforce suggests creating people as contactless at sign-up and adding contacts only after they qualify. Help describes building a custom sign-up page that creates the user through the API, then turning on **Allow customers and partners to self-register** on the site's Login & Registration page.[^s1][^s2] The **Configurable Self-Reg page** normally makes each new user a contact of the selected business account, or a person account when the Account field is blank; overriding the account in its generated Apex handler so the user has no account association is how that page yields contactless users.[^s4]

## Logging in

Contactless users sign in like any other External Identity user, including the mobile-first options: Login Discovery identifies users by email or phone and can challenge them with a one-time code instead of a password.[^s5] The `System.UserManagement` Apex class supports passwordless login and self-registration on custom pages through `initPasswordlessLogin`/`verifyPasswordlessLogin` and `initSelfRegistration`/`verifySelfRegistration`. Passwordless login works only after the user has verified an email address or phone number.[^s6] Email codes are free, while SMS codes consume Identity Verification Credits, a paid add-on.[^s5]

## Limits and gotchas

- **Login As is not supported**, because that feature relies on a contact; support staff can't impersonate contactless users.[^s1][^s2]
- **Delegated administrators can't manage contactless users**, so user administration stays with full admins or automation.[^s1][^s2]
- **SCIM provisioning isn't supported** for contactless users, so bulk lifecycle management goes through the APIs or Apex instead.[^s1][^s2]
- **Fuller site access needs an upgrade.** Moving beyond External Identity access means adding a contact and a community license first.[^s2]
- **Uniqueness is your job.** Configurable self-registration fills unselected required fields with dummy values (a generated last name, for example), and the handler should check email or phone uniqueness itself.[^s4]

## Upgrading and downgrading

To give a contactless user fuller site access, first create and associate a contact, then switch the user from External Identity to a community license such as Customer Community.[^s1][^s2] The reverse move cuts license costs for inactive or unqualified users. Downgrading is a two-step process in Setup or through the API: disable the site user from its contact page, which deactivates it and invalidates its username, then edit the user to pick the External Identity license and a customer or partner profile, activate it and restore the saved username. Reactivated users receive the site's welcome email unless **Send welcome email** is cleared in the site's Administration settings first.[^s3]

## When to use it (and when not)

Use contactless users for high-volume, low-touch consumer sign-ups and identity-only directories where CRM records aren't needed yet. Choose contact-backed users, under a business account or as person accounts, when the person needs a community license's broader site access, Login As support, or management by delegated admins.[^s1][^s2][^s4]

## Connections

Contactless users are a part of **Experience Cloud identity** within **Salesforce Identity**, and they **require** the **External Identity license**, one of the org's **user licenses**.[^s1][^s2] The upgrade path leads to **Customer Community licenses**; the contact-backed alternative for B2C is **person accounts**.[^s2][^s4] They commonly sign up through **configurable self-registration** or API-driven **headless identity** flows.[^s1][^s4] The lack of a contact rules out **Login As** (the **Grant Login Access** path) and **delegated administration**.[^s1]

## Sources
[^s1]: Salesforce Help, "Create Lightweight Contactless Users". https://help.salesforce.com/s/articleView?id=sf.external_identity_manage_create_contactless_users.htm&language=en_US&type=5 (accessed 2026-12-04)
[^s2]: Salesforce Help, "Manage Contactless Users". https://help.salesforce.com/s/articleView?language=en_US&id=sf.users_contactless_users_manage_users.htm&type=5 (accessed 2026-12-04)
[^s3]: Salesforce Help, "Downgrade Users with Community Licenses to Contactless Users". https://help.salesforce.com/s/articleView?id=sf.external_identity_manage_downgrade_contactless_users.htm&language=en_US&type=5 (accessed 2026-12-04)
[^s4]: Salesforce Help, "Use the Configurable Self-Reg Page for Easy Sign-Up". https://help.salesforce.com/s/articleView?id=external_identity_login_discovery_create_config_self.htm&language=en_US&type=5 (accessed 2026-12-04)
[^s5]: Trailhead, "Mobile-First Identity Experience", Identity for Mobile-Centric Customers module. https://trailhead.salesforce.com/content/learn/modules/identity-for-mobile-centric-customers/identity_mfi_basics (accessed 2026-12-04)
[^s6]: Salesforce Developers, "UserManagement Class", Apex Reference Guide. https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_System_UserManagement.htm (accessed 2026-12-04)
