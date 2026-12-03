---
id: kt:messaging-for-in-app-and-web
type: Feature
title: Enhanced Chat
aliases: [Messaging for In-App and Web, MIAW, Enhanced Web Chat, Enhanced In-App Chat, Enhanced Chat API]
domain: clouds-and-products
summary: >-
  Service Cloud's asynchronous, persistent web and mobile-app messaging channel (formerly Messaging for In-App and
  Web), delivered through an Embedded Service deployment and routed by an Omni-Channel flow to reps or AI agents; it
  replaced legacy Chat.
release: "Winter '27"
status: current
broader: [kt:service-cloud]
related: [kt:einstein-bots, kt:salesforce-voice, kt:lightning-web-components, kt:json-web-token, kt:experience-cloud]
relations:
  - {predicate: partOf, object: kt:service-cloud}
  - {predicate: dependsOn, object: kt:omni-channel}
  - {predicate: replaces, object: kt:legacy-chat}
  - {predicate: integratesWith, object: kt:agentforce}
  - {predicate: consumedBy, object: kt:agentforce-mobile-sdk}
sources:
  - id: s1
    title: "Explore Enhanced Chat (Migrating from Legacy Chat to Enhanced Chat)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/migrating-from-legacy-chat-to-enhanced-chat/explore-enhanced-chat
    type: official-learning
    accessed: 2026-12-03
  - id: s2
    title: "Set Up Your Salesforce Org | Enhanced In-App Chat"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/messaging-in-app/guide/org-setup-overview.html
    type: official-docs
    accessed: 2026-12-03
  - id: s3
    title: "Get Started With APIs for Enhanced Web Chat"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/messaging-web/guide/api-overview.html
    type: official-docs
    accessed: 2026-12-03
  - id: s4
    title: "Get Started | Enhanced Chat API"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/messaging-api/guide
    type: official-docs
    accessed: 2026-12-03
  - id: s5
    title: "Get Started with Enhanced Web Chat"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/messaging-web/guide/introduction.html
    type: official-docs
    accessed: 2026-12-03
  - id: s6
    title: "User Verification in Enhanced Web Chat"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/service/messaging-web/guide/user-verification.html
    type: official-docs
    accessed: 2026-12-03
created: 2026-12-03
---

# Enhanced Chat

**Enhanced Chat** is Service Cloud's messaging channel for websites and mobile apps. Salesforce's own training
describes it as the modern replacement for legacy Chat and notes it was formerly called **Messaging for In-App and
Web** (often shortened to MIAW).[^s1] It runs on the same unified conversation platform as Service Cloud Voice and
enhanced WhatsApp, and it is hosted on Hyperforce.[^s1] The developer documentation splits it into **Enhanced Web
Chat** (a JavaScript-embedded web client), **Enhanced In-App Chat** (native mobile SDKs), and the server-side
**Enhanced Chat API** for custom clients.[^s2][^s3][^s4]

## How it works

Unlike legacy Chat's live, session-bound conversations, Enhanced Chat is asynchronous and persistent. A customer can
pause a conversation and pick it up later on the same device or another one, with the history still visible.[^s1]
Customers can use clickable messaging components, file attachments and emoji, and reps work in the Enhanced
Conversation component alongside Omni-Channel features such as Omni Inbox.[^s1]

Setting it up in an org takes four main steps: enable Omni-Channel, build an Omni-Channel flow, add a Messaging
channel, and configure an **Embedded Service deployment**.[^s2] Routing is controlled by the Omni-Channel flow rather
than by changes to website code, which legacy Chat needed. The flow can use pre-chat inputs to find contacts or
orders and link them to the messaging session, and it can route to AI agents, queues or a specific rep.[^s1]

On a website, you paste the deployment's code snippet into the page. The snippet loads `bootstrap.min.js` and calls
`embeddedservice_bootstrap.init` with the org ID, the deployment name, the site URL and an options object that
includes `scrt2URL`.[^s3] On Experience Cloud sites, the snippet goes into the site's head markup.[^s3] The web
client can be extended with JavaScript APIs and Lightning Web Components. Examples include the Hidden Pre-Chat API,
the User Verification API, auto-response components such as a survey, and a custom LWC pre-chat form.[^s5]

For mobile apps, the Enhanced In-App Chat SDK uses the same org setup, and Salesforce publishes separate iOS and
Android guidelines for it.[^s2] For channels the standard clients don't cover, the Enhanced Chat API supports a
custom client. You publish a deployment and pass its name as `esDeveloperName` when you call the API endpoints.[^s4]

## User verification

User verification lets a known customer have a secure, personalized conversation with a rep.[^s6] Your site issues a
JSON Web Token signed with RS256 or RS512 and passes it to
`embeddedservice_bootstrap.userVerificationAPI.setIdentityToken` once the client is ready.[^s6] Because the token is
held in browser memory, you have to set it again in every tab or window and after each page refresh.[^s6] Salesforce
then issues its own authorization token. That token lasts 60 minutes by default, and you can change this in Messaging
Settings.[^s6] Custom clients that use verification also authenticate their API requests with a signed JWT.[^s4]

## Limits and gotchas

- Call the web APIs only after the client fires `onEmbeddedMessagingReady`; earlier calls don't run.[^s3]
- After `onEmbeddedMessagingIdentityTokenExpired` fires, send a new identity token within 30 seconds, or the client clears the session.[^s6]
- Use `clearSession(true)` on logout; it clears messaging and user data across all tabs and windows.[^s6]
- Republish the Embedded Service deployment after changes so that new features and fixes reach the client.[^s3]
- Pre-chat uses a different structure from legacy Chat, so migrations have to rebuild pre-chat forms.[^s1]
- Reporting uses a new data model (Messaging Session Metrics and AgentWork), so legacy Chat reports must be rebuilt.[^s1]
- Some legacy Chat customers may need to upgrade to Digital Engagement to get the channel. To check, start a New Channel in Messaging Settings and see whether Enhanced Chat appears.[^s1]

## When to use it (and when not)

Use Enhanced Chat for any new website or in-app support conversation in Service Cloud. Salesforce put legacy Chat into
maintenance mode (security fixes only) and set its retirement for February 14, 2026, so legacy Chat is no longer an
option for new work.[^s1] Choose the standard web client when the snippet and its JavaScript and LWC extension points
cover your needs.[^s3][^s5] Build a custom client on the Enhanced Chat API only when you need a channel or UI that the
web and mobile clients can't provide.[^s4]

## Connections

Enhanced Chat is **part of** `kt:service-cloud` and **depends on** `kt:omni-channel`. Its Omni-Channel flow routes
each conversation to reps, queues or AI agents, and Omni Supervisor shows how that work is spread.[^s1][^s2] It
**replaces** `kt:legacy-chat`, whose retirement drove most migrations.[^s1] It **integrates with**
`kt:agentforce`, since adding an AI agent to the flow lets customers resolve issues without waiting for a
rep.[^s1] `kt:einstein-bots` is the older bot option in the same routing picture. In mobile apps, Enhanced In-App
Chat is the SDK route, and `kt:agentforce-mobile-sdk` is linked as a related way to bring agents into an app.[^s2] It shares a conversation platform with
`kt:salesforce-voice`.[^s1] The web client can be extended with `kt:lightning-web-components`, uses a
`kt:json-web-token` for user verification, and can be embedded in `kt:experience-cloud` sites.[^s3][^s5][^s6]

## Sources
[^s1]: Trailhead, "Explore Enhanced Chat". https://trailhead.salesforce.com/content/learn/modules/migrating-from-legacy-chat-to-enhanced-chat/explore-enhanced-chat (accessed 2026-12-03)
[^s2]: Salesforce Developers, "Set Up Your Salesforce Org | Enhanced In-App Chat". https://developer.salesforce.com/docs/service/messaging-in-app/guide/org-setup-overview.html (accessed 2026-12-03)
[^s3]: Salesforce Developers, "Get Started With APIs for Enhanced Web Chat". https://developer.salesforce.com/docs/service/messaging-web/guide/api-overview.html (accessed 2026-12-03)
[^s4]: Salesforce Developers, "Get Started | Enhanced Chat API". https://developer.salesforce.com/docs/service/messaging-api/guide (accessed 2026-12-03)
[^s5]: Salesforce Developers, "Get Started with Enhanced Web Chat". https://developer.salesforce.com/docs/service/messaging-web/guide/introduction.html (accessed 2026-12-03)
[^s6]: Salesforce Developers, "User Verification in Enhanced Web Chat". https://developer.salesforce.com/docs/service/messaging-web/guide/user-verification.html (accessed 2026-12-03)
