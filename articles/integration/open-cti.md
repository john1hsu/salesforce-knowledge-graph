---
id: kt:open-cti
type: API
title: Open CTI
aliases: [Open Computer-Telephony Integration, Open CTI API, Lightning Open CTI, opencti_min.js, Salesforce Call Center softphone API]
domain: integration
summary: >-
  Salesforce's browser-based JavaScript API that lets telephony providers embed a softphone in Salesforce Call Center
  without desktop CTI adapters; in maintenance mode, unavailable for new orgs and retiring in February 2028 in favour
  of Salesforce Voice with Partner Telephony.
release: "Winter '27"
status: deprecated
broader: [kt:salesforce-apis]
related: [kt:lightning-service-console, kt:visualforce, kt:omni-channel]
relations:
  - {predicate: replacedBy, object: kt:salesforce-voice}
  - {predicate: integratesWith, object: kt:canvas-apps}
  - {predicate: integratesWith, object: kt:lightning-message-service}
  - {predicate: configuredVia, object: kt:call-center-definition-file}
sources:
  - id: s1
    title: "Get Started with Open CTI"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-intro.html
    type: official-docs
    accessed: 2026-12-21
  - id: s2
    title: "Why Your UI Matters—Open CTI for Salesforce Classic vs. Lightning Experience"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_cti.meta/api_cti/sforce_api_cti_intro_lightning_vs_classic.htm
    type: official-docs
    accessed: 2026-12-21
  - id: s3
    title: "Required Call Center Elements and Attributes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-required.html
    type: official-docs
    accessed: 2026-12-21
  - id: s4
    title: "Methods for Lightning Experience"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-methods-intro-lightning.html
    type: official-docs
    accessed: 2026-12-21
  - id: s5
    title: "Migrate Your Open CTI Integration to Salesforce Voice with Partner Telephony"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/api-cti/guide/migrate-cti.html
    type: official-docs
    accessed: 2026-12-21
  - id: s6
    title: "Prepare for Open CTI Retirement (Open CTI to Voice Migration)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/open-cti-to-voice-migration/prepare-for-open-cti-retirement
    type: official-learning
    accessed: 2026-12-21
created: 2026-12-21
---

# Open CTI

Open CTI (Open Computer-Telephony Integration) is a browser-based JavaScript API for building third-party CTI systems
that plug into Salesforce Call Center.[^s1] Agents place and take calls from a softphone that runs inside Salesforce and
the console, without CTI adapters installed on their machines, which is what set it apart from the older desktop CTI
model.[^s1] It is available in Essentials, Professional, Enterprise, Performance, Unlimited and Developer editions, and
works only from JavaScript pages.[^s1]

**Lifecycle:** Open CTI has been in maintenance mode since 2020 and retires entirely on February 28, 2028.[^s6] Salesforce
now marks it deprecated and unavailable for newly created orgs, and points partners to Salesforce Voice with Partner
Telephony as the replacement.[^s5] Trailhead dates the new-org cut-off for Agentforce Service orgs to February 16, 2026;
existing orgs keep working until retirement.[^s6]

## How it works

An Open CTI integration has three parts: a CTI adapter package (often from AgentExchange), a call center definition file,
and a softphone layout.[^s6] The definition file is XML whose required items include `reqInternalName` (up to 40
alphanumeric characters, starting with a letter), `reqDisplayName`, `reqAdapterUrl` (where the softphone is hosted),
`reqUseApi`, and the softphone height and width.[^s3] For Lightning Experience the height must be 240–2,560 pixels and
the width 200–1,920 pixels, `reqAdapterUrl` should use https, and the optional `reqSalesforceCompatibilityMode` must be
`Lightning` or `Classic_and_Lightning`, because it defaults to `Classic`.[^s3]

Classic and Lightning have **separate APIs** that can't be swapped in custom code.[^s2] Classic loads
`/support/api/66.0/interaction.js` and takes positional arguments; Lightning loads
`/support/api/66.0/lightning/opencti_min.js`, takes a single object argument, and runs only in Lightning apps, where the
Open CTI Softphone is added to the utility bar.[^s2] An org that serves both UIs needs both implementations.[^s2]

The Lightning API covers the main softphone jobs:[^s4]

- Click-to-dial: `enableClickToDial()`, `disableClickToDial()` and the `onClickToDial()` listener.[^s4]
- Record handling: `screenPop()`, `searchAndScreenPop()`, `saveLog()`, `refreshView()` and `runApex()` for exposed Apex.[^s4]
- Panel control: `setSoftphonePanelVisibility()`, `setSoftphonePanelHeight()`, `setSoftphonePanelWidth()` and label or icon setters.[^s4]
- Context: `getAppViewInfo()`, `onNavigationChange()`, `getCallCenterSettings()` and `notifyInitializationComplete()`.[^s4]

## Limits and gotchas

- New builds aren't possible in new orgs, and no new features are being added to existing ones.[^s5]
- At retirement the JavaScript API, call center adapters, softphone layouts, definition files and custom CTI logic all stop working.[^s6]
- Calls are logged as Task records; the replacement model uses VoiceCall records, so reports and dashboards must be rebuilt.[^s5]
- Classic and Lightning method signatures and outputs differ, so code written for one UI can't simply be reused in the other.[^s2]

## When to use it (and when not)

For a new telephony design, don't choose Open CTI: it is closed to new orgs and on a fixed retirement date.[^s5] The
target is Salesforce Voice with Partner Telephony (Partner Contact Center or Agentforce Contact Center), which puts calls
in the same Omni-Channel widget as other work, adds supervisor visibility across channels and includes call recording
and real-time transcription.[^s6] In an org that still runs Open CTI, the architect's job is migration planning:
inventory users, phone numbers, call-data reports and custom logic such as screen pops and routing rules.[^s6] Salesforce's
migration guide maps each piece across: screen pops become an Omni-Channel flow screen pop action, rep presence moves
to Omni-Channel, iframe UI becomes Voice Extensions, Voice Toolkit and Lightning Message Service, and reporting moves to
VoiceCall.[^s5]

## Connections

Open CTI sits under `kt:salesforce-apis` and is **replaced by** `kt:salesforce-voice`, the Partner Telephony path that
Salesforce names as its successor.[^s5] It is **configured via** the call center definition file
(`kt:call-center-definition-file`), which tells Salesforce where the softphone lives and how it behaves.[^s3] It
**integrates with** `kt:canvas-apps`, which can host the softphone and override its adapter URL, and with
`kt:lightning-message-service`, which carries messages between the softphone and other components.[^s3][^s5] Its
softphone runs in the `kt:lightning-service-console` utility bar, can be built as a `kt:visualforce` page, and its
replacement hands routing and presence to `kt:omni-channel`.[^s2][^s3][^s5]

## Sources

[^s1]: Salesforce Developers, "Get Started with Open CTI". https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-intro.html (accessed 2026-12-21)
[^s2]: Salesforce Developers, "Why Your UI Matters—Open CTI for Salesforce Classic vs. Lightning Experience". https://developer.salesforce.com/docs/atlas.en-us.api_cti.meta/api_cti/sforce_api_cti_intro_lightning_vs_classic.htm (accessed 2026-12-21)
[^s3]: Salesforce Developers, "Required Call Center Elements and Attributes". https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-call-def-file-required.html (accessed 2026-12-21)
[^s4]: Salesforce Developers, "Methods for Lightning Experience". https://developer.salesforce.com/docs/service/api-cti/guide/sforce-api-cti-methods-intro-lightning.html (accessed 2026-12-21)
[^s5]: Salesforce Developers, "Migrate Your Open CTI Integration to Salesforce Voice with Partner Telephony". https://developer.salesforce.com/docs/service/api-cti/guide/migrate-cti.html (accessed 2026-12-21)
[^s6]: Trailhead, "Prepare for Open CTI Retirement". https://trailhead.salesforce.com/content/learn/modules/open-cti-to-voice-migration/prepare-for-open-cti-retirement (accessed 2026-12-21)
