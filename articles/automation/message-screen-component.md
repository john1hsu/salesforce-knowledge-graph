---
id: kt:message-screen-component
type: Feature
title: Message Screen Component
aliases: [Message component, flow Message component, Message Screen Output Component, screen flow status message]
domain: automation
summary: >-
  A standard screen flow output component, added in Spring '26, that shows a styled status banner
  (informational, success, warning or critical) whose color and icon come from the chosen type and which
  screen readers announce, so admins no longer hand-style alerts in Display Text.
release: "Winter '27"
status: current
broader: [kt:screen-flow]
related: [kt:display-text-and-image-screen-components, kt:flow-screen-component-visibility, kt:reactive-screen-components, kt:flow-formula-resources, kt:flow-screen-input-validation]
relations:
  - {predicate: dependsOn, object: kt:salesforce-lightning-design-system}
  - {predicate: dependsOn, object: kt:digital-accessibility}
  - {predicate: alternativeTo, object: kt:display-text-and-image-screen-components}
sources:
  - id: s1
    title: "Message Screen Output Component"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.flow_ref_elements_screencmp_message.htm&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Standard Flow Screen Components"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.flow_ref_elements_screencmp.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Meet the Flow Message Screen Component (and Why You'll Use It Everywhere)"
    publisher: Salesforce Ben (Christine Marshall)
    url: https://www.salesforceben.com/meet-the-flow-message-screen-component-and-why-youll-use-it-everywhere/
    type: community
    accessed: 2026-12-18
  - id: s4
    title: "10 New Salesforce Flow Features in Spring '26"
    publisher: Salesforce Ben (Tim Combridge)
    url: https://www.salesforceben.com/10-new-salesforce-flow-features-in-spring-26/
    type: community
    accessed: 2026-12-18
  - id: s5
    title: "How Salesforce Admins Can Upgrade Screen Flows With Spring '26"
    publisher: Salesforce Ben (Tim Combridge)
    url: https://www.salesforceben.com/how-salesforce-admins-can-upgrade-screen-flows-with-spring-26/
    type: community
    accessed: 2026-12-18
created: 2026-12-18
---

The **Message** component is a standard screen flow component for showing a status banner: a short notice that tells the user something went well, needs attention or went wrong. Salesforce Help files it under the *screen output* components, next to Display Text and Section, and describes it as a way to show status messages that work with screen readers.[^s1][^s2] It arrived in the Spring '26 release.[^s3][^s4]

## How it works

You drag Message onto a screen and set a small number of properties.[^s1]

- **API Name**: the usual flow identifier (letters, numbers and underscores, starting with a letter).[^s1]
- **Message Type**: picks the visual style. Help lists Informational, Success, Warning and Critical; community write-ups call the first and last Info and Error.[^s1][^s4]
- **Message Content**: the text to show. It can be typed in or come from a flow resource such as a variable or formula.[^s1][^s3]
- **Component Visibility**: the standard conditional-display rules (always, all conditions, any condition, or custom logic).[^s1]

The type does the styling. Salesforce applies the matching color and icon from the Lightning Design System, so there is no hand-formatting of fonts or colors as there is when admins fake a banner with Display Text.[^s3] The component also exposes the setting that controls whether values are kept or refreshed when a user goes back to a screen they already visited.[^s1]

## Accessibility behavior

Accessibility is the main reason the component exists. Messages are announced to assistive technology as alerts, and the message type is read out, so a screen reader user hears that a warning or error appeared rather than just more text.[^s1][^s3] Salesforce Ben calls it a more reliable accessibility pattern than Display Text combined with conditional visibility.[^s3]

That alert behavior has a catch. Help warns that the Success, Warning and Critical types cause a screen reader error if they are visible as soon as the screen loads, and says to always give those types a visibility condition. A message that should be shown on load should use the Informational type.[^s1]

## Using it with reactive screens

Message is most useful when it reacts to what the user does on the same screen. To show another component's value inside the message, Help says to build a formula resource and reference it, and conditions that look at same-screen components support only operators that work reactively.[^s1] A common pattern places two Message components on one screen with opposite visibility rules, for example a warning until a File Upload component has files and a success message after, so only one shows at a time.[^s5] The same approach can flag a risky picklist choice or confirm that inputs passed a check before the user clicks Next.[^s3][^s5]

## Gotchas and when to use it

- Don't leave Success, Warning or Critical messages visible on load; gate them with Component Visibility or switch to Informational.[^s1]
- Message Content shows a same-screen component's value only through a formula resource, not by referencing the component directly.[^s1]
- Salesforce Ben advises saving it for critical warnings and meaningful confirmations; if every screen carries a banner, users stop noticing them.[^s3]

Use **Message** for short status notices. Use **Display Text** for instructions, summaries and rich formatted content such as headings, lists and images.[^s3] For blocking bad input, input validation on the input component itself still decides whether the user can move on. Message only tells them about it.

## Connections

Message is part of **Screen Flow** and is one of Salesforce's standard screen output components, alongside **Display Text**, which it complements and partly replaces for status banners.[^s1][^s2][^s3] It relies on **component visibility** rules and works with **reactive screen components** and **formula resources** to change as the user types.[^s1][^s5] Its styling **depends on the Lightning Design System**, and its alert announcements serve **digital accessibility** goals.[^s1][^s3] It pairs naturally with **screen input validation**, which stops bad input while Message explains it.[^s3]

## Sources
[^s1]: Salesforce Help, "Message Screen Output Component". https://help.salesforce.com/s/articleView?language=en_US&id=platform.flow_ref_elements_screencmp_message.htm&type=5 (accessed 2026-12-18)
[^s2]: Salesforce Help, "Standard Flow Screen Components". https://help.salesforce.com/s/articleView?id=platform.flow_ref_elements_screencmp.htm&language=en_US&type=5 (accessed 2026-12-18)
[^s3]: Salesforce Ben, Christine Marshall, "Meet the Flow Message Screen Component (and Why You'll Use It Everywhere)". https://www.salesforceben.com/meet-the-flow-message-screen-component-and-why-youll-use-it-everywhere/ (accessed 2026-12-18)
[^s4]: Salesforce Ben, Tim Combridge, "10 New Salesforce Flow Features in Spring '26". https://www.salesforceben.com/10-new-salesforce-flow-features-in-spring-26/ (accessed 2026-12-18)
[^s5]: Salesforce Ben, Tim Combridge, "How Salesforce Admins Can Upgrade Screen Flows With Spring '26". https://www.salesforceben.com/how-salesforce-admins-can-upgrade-screen-flows-with-spring-26/ (accessed 2026-12-18)
