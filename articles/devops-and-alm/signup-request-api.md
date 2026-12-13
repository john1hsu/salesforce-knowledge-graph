---
id: kt:signup-request-api
type: API
title: SignupRequest API
aliases: [Signup Request API, SignupRequest object, Signup Request object, Trialforce sign-up API, proxy signup]
domain: devops-and-alm
summary: >-
  The ISV-facing API, built on the SignupRequest standard object in a partner's Trialforce Management or Partner
  Business Org, that creates new trial orgs from an approved Trialforce template, so partners can run their own
  free-trial sign-up forms and, with a connected app, provision trials silently with API access.
release: "Winter '27"
status: current
broader: [kt:trialforce]
related: [kt:agentexchange, kt:partner-business-org, kt:web-to-lead, kt:my-domain, kt:scratch-orgs]
relations:
  - {predicate: partOf, object: kt:trialforce}
  - {predicate: queriedWith, object: kt:rest-api}
  - {predicate: dependsOn, object: kt:connected-apps}
  - {predicate: integratesWith, object: kt:environment-hub}
sources:
  - id: s1
    title: "SignupRequest (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_signuprequest.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Sign-Ups Using the API (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/trialforce-signup-api-introduction.html
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Provide Free Trials on Your Website (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packageGuide/free_trial_website_overview.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "Enable the SignupRequest API (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/trialforce-enable-signuprequest-api.html
    type: official-docs
    accessed: 2026-12-13
  - id: s5
    title: "Create Proxy Signups for OAuth and API Access (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/trialforce-proxy-signup.html
    type: official-docs
    accessed: 2026-12-13
  - id: s6
    title: "Deliver Your Trial (Trailhead: ISV App Trials)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/isv_app_trials/units/isv_app_trials_deliver
    type: official-learning
    accessed: 2026-12-13
created: 2026-12-13
---

# SignupRequest API

The **SignupRequest API** is how a Salesforce ISV partner creates trial orgs of its solution on demand, without a person clicking through a sign-up page. Each call inserts a record of the **SignupRequest** standard object, which the object reference describes simply as a request for a new sign-up.[^s1] Salesforce then provisions a new org from the partner's approved Trialforce template, so a prospect who fills in a form on the partner's own website gets a working trial.[^s3] The ISVforce Guide frames it as making API calls against SignupRequest to sign up prospective customers, and users need the "SignupRequest API" permission to create or view these requests.[^s2]

## How it works

The object lives in the partner's business org (the org that manages Trialforce) and has been available since API version 27.0. It supports create, query, retrieve, delete, undelete and the usual describe and replication calls, and it comes with history, feed and sharing companions (SignupRequestHistory, SignupRequestFeed, SignupRequestShare).[^s1] A request carries the trial admin's name, company, email and username plus the template to use; the username must be unique across Salesforce and look like an email address.[^s6] The template ID is a 15-character value that must belong to an approved template, and if no edition is given, a template ID is required.[^s1] Optional fields set the country (a two-letter ISO code that also drives the org's default language), a preferred language, a My Domain subdomain, and a trial length that can't exceed the template's own trial days.[^s1]

After insert, the record moves through the statuses New, In Progress, Error or Success. On success it exposes the new org's 15-character ID; on failure it returns an error code, such as C-1007 for a duplicate username or T-0003 for an unapproved template.[^s1] Because history is tracked, partners can watch trial status and provisioning over time.[^s6] A flag also lets a sign-up connect the new trial org to the **Environment Hub**, as long as the request is made from the hub's main org or a spoke org.[^s1]

## Setting it up

Salesforce's checklist for website trials runs in order: enable the API, choose how to host the sign-up form, create sign-ups through the API, optionally create proxy sign-ups, and provision the trial orgs, with Trialforce itself set up first.[^s3] New Partner Business Orgs include the feature; otherwise, if **Signup Request** isn't in Object Manager, the partner logs a Partner Community case asking for the SignupRequest API.[^s4][^s6] The Trialforce source org and its templates must also be approved through a case before sign-ups work.[^s6] A hosted web form must mirror the SignupRequest fields and link to the Main Services Agreement with an acceptance checkbox.[^s6] Records can also be created by hand in Setup, with an option to suppress the sign-up email.[^s6]

## Proxy sign-ups

A **proxy sign-up** creates an org with no system-generated emails and hands the partner API access to it.[^s3] The partner packages a connected app that uses an X.509 certificate and full and refresh-token scopes, installs it in the Trialforce source org with admin-approved users pre-authorized, and builds and gets approval for a template that includes all setup and data.[^s5] The request then adds `ConnectedAppConsumerKey` and `ConnectedAppCallbackUrl` to a REST POST on `/sobjects/SignupRequest/`; the connected app is approved automatically, and the partner can call the new org's APIs and request fresh tokens later.[^s5] If the consumer key and callback URL aren't both supplied, the request fails with S-1014.[^s1]

## Limits and gotchas (Winter '27)

- A partner is limited to 20 sign-ups per day; more need a Partner Community support case.[^s1]
- SignupRequest isn't supported in sandboxes; calling it there returns an error, so test from the business org.[^s1]
- Templates must be approved and the source org current: errors T-0003 and T-0004 flag an unapproved template or a missing or expired source org.[^s1]
- Subdomain rules are strict (letters, numbers and hyphens, no leading hyphen); a name already taken returns C-1019 or S-1019.[^s1]

## When to use it (and when not)

Trailhead lists three ways to deliver trials. An AgentExchange listing is simplest but offers one template and captures no sign-up record. Manual Signup Requests cost staff time for each prospect. Hosted trials through the API give a branded form and full tracking.[^s6] Use the API when trials feed your own marketing funnel or need follow-up automation. Use proxy sign-ups when your service must configure the new org right away.[^s5] For developer test environments, use scratch orgs instead; the API's VR-series errors cover scratch-org creation, but trials are a customer-facing feature.[^s1]

## Connections

The SignupRequest API is **part of** `kt:trialforce`, the programmatic route that its templates feed.[^s3] It is **queried with** `kt:rest-api`, as the proxy example shows, and proxy sign-ups **depend on** `kt:connected-apps` for silent OAuth access.[^s5] It **integrates with** `kt:environment-hub` through its hub-connection flag.[^s1] It is **related** to `kt:partner-business-org`, where new partners get it enabled; to `kt:agentexchange` and `kt:web-to-lead`, the other ways listings deliver trials and capture leads; to `kt:my-domain`, which its subdomain field sets; and to `kt:scratch-orgs`, its developer-side counterpart.[^s6][^s1]

## Sources

[^s1]: Salesforce Developers, "SignupRequest" (Object Reference for the Salesforce Platform). https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_signuprequest.htm (accessed 2026-12-13)
[^s2]: Salesforce Developers, "Sign-Ups Using the API" (ISVforce Guide). https://developer.salesforce.com/docs/platform/isvforce/guide/trialforce-signup-api-introduction.html (accessed 2026-12-13)
[^s3]: Salesforce Developers, "Provide Free Trials on Your Website" (ISVforce Guide). https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packageGuide/free_trial_website_overview.htm (accessed 2026-12-13)
[^s4]: Salesforce Developers, "Enable the SignupRequest API" (ISVforce Guide). https://developer.salesforce.com/docs/platform/isvforce/guide/trialforce-enable-signuprequest-api.html (accessed 2026-12-13)
[^s5]: Salesforce Developers, "Create Proxy Signups for OAuth and API Access" (ISVforce Guide). https://developer.salesforce.com/docs/platform/isvforce/guide/trialforce-proxy-signup.html (accessed 2026-12-13)
[^s6]: Trailhead, "Deliver Your Trial" (ISV App Trials). https://trailhead.salesforce.com/modules/isv_app_trials/units/isv_app_trials_deliver (accessed 2026-12-13)
