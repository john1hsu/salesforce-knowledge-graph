---
id: kt:agentforce-mobile-sdk
type: Tool
title: Agentforce Mobile SDK
aliases: [Agentforce SDK for mobile, AgentforceMobileSDK, Agentforce Mobile SDK for iOS and Android]
domain: data-cloud-and-ai
summary: >-
  Salesforce's SDK for embedding Agentforce agents in native iOS and Android (and React Native) apps, either through a
  prebuilt, brandable chat UI or headlessly behind the app's own UI, connecting to an employee agent with the user's
  Salesforce credentials or to a service agent through an Enhanced Chat embedded service deployment.
release: "Winter '27"
status: current
broader: [kt:agentforce]
related: [kt:mobile-sdk, kt:agentforce-employee-agents, kt:agent-api, kt:messaging-for-in-app-and-web, kt:service-cloud]
relations:
  - {predicate: dependsOn, object: kt:einstein-generative-ai-setup}
  - {predicate: dependsOn, object: kt:oauth-2-flows-in-salesforce}
  - {predicate: alternativeTo, object: kt:agent-api}
  - {predicate: integratesWith, object: kt:messaging-for-in-app-and-web}
sources:
  - id: s1
    title: "Overview (Agentforce Mobile SDK Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce-mobile-sdk/guide/agentforce-mobile-sdk-overview.html
    type: official-docs
    accessed: 2026-12-01
  - id: s2
    title: "Before You Begin (Agentforce Mobile SDK Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce-mobile-sdk/guide/agentforce-mobile-sdk-before-you-begin.html
    type: official-docs
    accessed: 2026-12-01
  - id: s3
    title: "Integrate Agentforce SDK (Android, Agentforce Mobile SDK Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce-mobile-sdk/guide/agentforce-mobile-sdk-android-integration.html
    type: official-docs
    accessed: 2026-12-01
  - id: s4
    title: "Requirements (React Native, Agentforce Mobile SDK Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/ai/agentforce-mobile-sdk/guide/agentforce-mobile-sdk-react-native-requirements.html
    type: official-docs
    accessed: 2026-12-01
  - id: s5
    title: "Unlock the Power of AI with Agentforce Mobile SDK (Agentforce Mobile SDK: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/agentforce-mobile-sdk-quick-look/discover-the-agentforce-mobile-sdk
    type: official-learning
    accessed: 2026-12-01
  - id: s6
    title: "Agentforce Mobile SDK - Integration Guide (AgentforceMobileSDK-Android)"
    publisher: Salesforce Open Source
    url: https://opensource.salesforce.com/AgentforceMobileSDK-Android/
    type: official-docs
    accessed: 2026-12-01
created: 2026-12-01
---

# Agentforce Mobile SDK

The Agentforce Mobile SDK lets developers put an Agentforce agent inside their own native mobile app, so users can talk
to the agent in text or voice and have it take Salesforce actions such as creating records, updating fields or running
Apex, without leaving the app.[^s1][^s5] It ships as native libraries for iOS (SwiftUI components) and Android (Jetpack
Compose components), with a React Native bridge on top; the overview lists iOS 17 and Android API level 29 as the
minimum platform versions.[^s1][^s4] It is a different product from the older Salesforce Mobile SDK, which builds whole
Salesforce-connected apps with OAuth login and offline storage; the Agentforce SDK only adds the agent conversation.

## Two ways to integrate

- **Full UI**: a prebuilt chat interface with text, voice and multimodal (camera and photo) input that you can brand and theme; Salesforce suggests starting here.[^s1][^s4]
- **Custom UI (headless)**: the SDK handles the agent session and streaming responses, while the app owns the conversation state and draws every screen itself.[^s1][^s5][^s6]

Full UI also renders Custom Lightning Types on mobile, so an agent action's structured output can appear as a custom
native view registered through a view provider.[^s1] In the Android library the headless path exposes a service object
with calls to start a session, send a message while streaming the reply, and cancel a stream in progress.[^s6]

## Agent modes and setup

Before writing code, an admin turns on Einstein generative AI and Agentforce in Setup and creates the agent the app will
talk to.[^s2] The SDK supports three configuration modes:[^s2]

- **Employee agent**: internal users working with org data; the app supplies the agent's 18-character ID, the user ID and the My Domain URL.[^s2]
- **Service agent**: customer-facing; needs Enhanced Chat in Service Cloud and an embedded service deployment of type Mobile routed to the agent.[^s2]
- **Full config**: the app builds the whole configuration object itself, including its own network stack.[^s2]

For a service agent the app is configured with the deployment's developer name, the Service API URL and the org ID; the
Enhanced Chat setup also needs a fallback queue.[^s2][^s4] On Android the app implements a credential provider that
returns an OAuth token with org and user IDs for employee agents, or an org JWT or guest credentials otherwise, plus an
instrumentation interface, and then builds an `AgentforceConfiguration` and keeps one long-lived `AgentforceClient`,
ideally in a lifecycle-aware component such as a ViewModel.[^s3] An app that talks to both an employee agent and a
service agent needs a separate client for each.[^s3]

## Requirements and gotchas

The React Native requirements page lists Node.js 18+, React Native 0.72+, an iOS deployment target of 17.0, Android
minSdk 29 and compileSdk 36, Xcode 15+, CocoaPods 1.14+, JDK 17 and Kotlin 2.2+.[^s4] Voice needs the microphone
permission and multimodal input needs camera and photo-library permissions declared in the app.[^s4] The SDK keeps its
own data in the iOS Keychain or in Android shared preferences and the key store, and clearing that data can break it.[^s2]
The UI is localized into 28 locales, including right-to-left languages such as Arabic and Hebrew.[^s2]

Practitioners should note that the docs are moving: the open-source Android integration guide warns that the latest
release carries significant API changes for anyone migrating, and its class names and minimum toolchain versions do not
always match the developer.salesforce.com pages, so pin an SDK version and follow the guide for that version.[^s3][^s6]

## When to use it

Choose the Mobile SDK when the agent belongs inside an existing native app and you want Salesforce to supply the chat
experience, or at least the session handling. If the client is not a mobile app, or you need full control over transport
and authentication from a server, the REST Agent API is the lower-level alternative. For a service agent, the
SDK still relies on the Service Cloud Enhanced Chat deployment behind it, so that channel setup is part of the project.[^s2]

## Connections

- **broader → Agentforce**: the SDK is a client channel for Agentforce agents.[^s1]
- **dependsOn → Einstein Generative AI Setup**: generative AI and Agentforce must be enabled first.[^s2]
- **dependsOn → OAuth 2.0 flows**: employee-agent sessions authenticate with the user's OAuth token.[^s3]
- **related → Agentforce Employee Agents, Service Cloud**: the two agent families the SDK targets.[^s2]
- **integratesWith → Messaging for In-App and Web**: service agents arrive through Enhanced Chat deployments.[^s2]
- **alternativeTo → Agent API**: the REST route to the same agents.
- **related → Mobile SDK**: a whole-app framework, not an embedded agent.

## Sources
[^s1]: Salesforce Developers, "Overview (Agentforce Mobile SDK Developer Guide)". https://developer.salesforce.com/docs/ai/agentforce-mobile-sdk/guide/agentforce-mobile-sdk-overview.html (accessed 2026-12-01)
[^s2]: Salesforce Developers, "Before You Begin (Agentforce Mobile SDK Developer Guide)". https://developer.salesforce.com/docs/ai/agentforce-mobile-sdk/guide/agentforce-mobile-sdk-before-you-begin.html (accessed 2026-12-01)
[^s3]: Salesforce Developers, "Integrate Agentforce SDK (Android, Agentforce Mobile SDK Developer Guide)". https://developer.salesforce.com/docs/ai/agentforce-mobile-sdk/guide/agentforce-mobile-sdk-android-integration.html (accessed 2026-12-01)
[^s4]: Salesforce Developers, "Requirements (React Native, Agentforce Mobile SDK Developer Guide)". https://developer.salesforce.com/docs/ai/agentforce-mobile-sdk/guide/agentforce-mobile-sdk-react-native-requirements.html (accessed 2026-12-01)
[^s5]: Trailhead, "Unlock the Power of AI with Agentforce Mobile SDK (Agentforce Mobile SDK: Quick Look)". https://trailhead.salesforce.com/content/learn/modules/agentforce-mobile-sdk-quick-look/discover-the-agentforce-mobile-sdk (accessed 2026-12-01)
[^s6]: Salesforce Open Source, "Agentforce Mobile SDK - Integration Guide (AgentforceMobileSDK-Android)". https://opensource.salesforce.com/AgentforceMobileSDK-Android/ (accessed 2026-12-01)
