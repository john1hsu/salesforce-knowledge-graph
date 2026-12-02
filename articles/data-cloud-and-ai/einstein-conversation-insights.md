---
id: kt:einstein-conversation-insights
type: Feature
title: Conversation Intelligence
aliases: [Einstein Conversation Insights, ECI, Einstein Call Coaching, Conversation Intelligence for Sales]
domain: data-cloud-and-ai
summary: >-
  Salesforce's AI feature, formerly Einstein Conversation Insights, that transcribes and analyzes recorded sales and
  service calls and video meetings from connected voice and video providers, surfacing keyword insights, next steps,
  call summaries and coaching dashboards on CRM records.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:generative-ai, kt:role-hierarchy, kt:sales-engagement]
relations:
  - {predicate: integratesWith, object: kt:salesforce-voice}
  - {predicate: integratesWith, object: kt:amazon-connect}
  - {predicate: dependsOn, object: kt:einstein-generative-ai-setup}
  - {predicate: configuredVia, object: kt:permission-sets}
  - {predicate: requiresLicense, object: kt:sales-cloud}
  - {predicate: dependsOn, object: kt:named-credentials}
sources:
  - id: s1
    title: "Review Conversation Intelligence Setup Requirements (Set Up Einstein Conversation Insights)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/set-up-einstein-conversation-insights/review-einstein-conversation-insights-requirements
    type: official-learning
    accessed: 2026-12-02
  - id: s2
    title: "Set Up Conversation Intelligence for Sales (Set Up Einstein Conversation Insights)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/set-up-einstein-conversation-insights/set-up-einstein-conversation-insights-for-sales
    type: official-learning
    accessed: 2026-12-02
  - id: s3
    title: "Understanding How Conversation Intelligence Enhances Sales (Einstein Call Coaching)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-call-coaching/optimize-sales-performance-with-einstein-call-coaching
    type: official-learning
    accessed: 2026-12-02
  - id: s4
    title: "Einstein Conversation Insights (Call Coaching) — Salesforce Voice with Partner Telephony Developer Guide"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.voice_pt_developer_guide.meta/voice_pt_developer_guide/voice_pt_einstein_conversation_insights.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s5
    title: "Explore Key Features of Conversation Intelligence for Sales (Einstein Call Coaching)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/einstein-call-coaching/set-up-einstein-call-coaching
    type: official-learning
    accessed: 2026-12-02
created: 2026-12-02
---

# Conversation Intelligence

Conversation Intelligence is the current name of the feature Salesforce long called Einstein Conversation Insights (ECI), and earlier Einstein Call Coaching.[^s1] It applies AI to audio and video calls that already exist in a connected recording system: it transcribes them, detects keywords and topics, and puts the results on the related CRM records and in coaching dashboards. Salesforce stresses that the feature itself does not record calls, so obtaining participant consent and meeting privacy rules remain the customer's job.[^s3]

## How it works

An admin enables it under Setup > Conversation Intelligence > General Settings, then connects one or more providers. Voice options include Sales Dialer, Dialpad, RingCentral, Aircall, Amazon Connect, Service Cloud Voice with Amazon Connect, Redbox, Tenfold and Fastcall; video options include Zoom Meetings, Google Meet and Microsoft Teams.[^s2] For Zoom, cloud recording and audio-only recording must be switched on in Zoom first, and individual users link their own Zoom account from Personal Settings, optionally listing attendee email addresses whose meetings should be excluded.[^s2][^s5] Calls from Lightning Dialer or Service Cloud Voice stream in automatically, while other telephony needs API-based integration work.[^s3]

Partner telephony vendors opt in by setting `einsteinConversationInsightsSupported` to true on their ConversationVendorInfo record and implementing the `service_cloud_voice.RecordingMediaProvider` Apex interface, whose `getSignedUrls` method returns a signed URL for each vendor call key; each URL must stay valid for at least five minutes, and named credentials can carry the partner authentication.[^s4]

Once processed, a call yields a transcript, a one-click summary, next steps, action items and follow-up notifications, plus manager coaching comments and curated call collections.[^s5] Admins configure custom insights for mentions, competitors and products, while automatic insights such as next steps and pricing need no setup.[^s2][^s3] Generative features (Call Summaries and Call Explorer) require Einstein generative AI to be turned on from the Einstein for Sales page.[^s2]

## Limits and gotchas

Figures below are as stated in Salesforce's setup module, checked for Winter '27.[^s1]

- Recordings must be one call per file, at most 64 MB, in MP3, FLAC, WAV, MP4 or M4A, at least 10 seconds long, with two or more participants including one external person.[^s1]
- Up to 100 custom insights, up to 25 keywords per insight and 255 characters per keyword; call collections cap at 100 items and 100 members.[^s1]
- Dashboards refresh every 8 hours, can take up to 24 hours to appear, and need a role hierarchy at least two levels deep.[^s1]
- Processed call hours are licensed per year: 675 hours per license in Enterprise and 120 hours per license in Unlimited or Performance, pooled at org level with rollover.[^s1]
- Experience Cloud sites, Government Cloud and Shield Platform Encryption are not supported.[^s1]

Copies of recordings are stored on the platform outside the org's data storage limits, kept two years by default (a different period can be arranged through Support); video meetings are streamed rather than stored.[^s3] Keyword choices deserve care: Salesforce advises against common filler words and against terms that could flag sensitive categories or read as employee surveillance.[^s2]

## When to use it (and when not)

It fits teams that already record calls and want coaching, deal visibility and auto-generated follow-ups on Opportunities without moving recordings elsewhere. It is available in Performance and Unlimited Editions and as a paid add-on for Enterprise, and service licenses can be added though the product is tuned for sales.[^s1][^s4] Orgs on Government Cloud, or that must encrypt this data with Shield, need another approach.[^s1]

## Connections

It sits under **Sales Cloud**, the licensing home of its sales permission sets, and is configured through **permission sets** such as Conversation Intelligence for Sales or for Service.[^s2] Its main recording sources are **Salesforce Voice** and **Amazon Connect**, with partner telephony relying on **named credentials** for authentication.[^s4] Summaries and Call Explorer depend on **Einstein generative AI setup** and are an applied case of **generative AI**.[^s2] Dashboards depend on the **role hierarchy** to decide what managers see, and **Sales Engagement** users get a dedicated permission set.[^s1][^s3]

## Sources
[^s1]: Trailhead, "Review Conversation Intelligence Setup Requirements". https://trailhead.salesforce.com/content/learn/modules/set-up-einstein-conversation-insights/review-einstein-conversation-insights-requirements (accessed 2026-12-02)
[^s2]: Trailhead, "Set Up Conversation Intelligence for Sales". https://trailhead.salesforce.com/content/learn/modules/set-up-einstein-conversation-insights/set-up-einstein-conversation-insights-for-sales (accessed 2026-12-02)
[^s3]: Trailhead, "Understanding How Conversation Intelligence Enhances Sales". https://trailhead.salesforce.com/content/learn/modules/einstein-call-coaching/optimize-sales-performance-with-einstein-call-coaching (accessed 2026-12-02)
[^s4]: Salesforce, "Einstein Conversation Insights (Call Coaching)", Salesforce Voice with Partner Telephony Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.voice_pt_developer_guide.meta/voice_pt_developer_guide/voice_pt_einstein_conversation_insights.htm (accessed 2026-12-02)
[^s5]: Trailhead, "Explore Key Features of Conversation Intelligence for Sales". https://trailhead.salesforce.com/content/learn/modules/einstein-call-coaching/set-up-einstein-call-coaching (accessed 2026-12-02)
