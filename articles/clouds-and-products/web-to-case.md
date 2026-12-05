---
id: kt:web-to-case
type: Feature
title: Web-to-Case
aliases: [Web to Case, W2C, Web-to-Case form]
domain: clouds-and-products
summary: >-
  Service Cloud feature that generates an HTML form for a company website; each submission is posted to Salesforce
  and becomes a Case record, subject to a daily creation limit and a pending queue shared with Web-to-Lead.
release: "Winter '27"
status: current
broader: [kt:service-cloud]
related: [kt:email-to-case, kt:record-types, kt:auto-response-rules, kt:web-to-lead]
relations:
  - {predicate: partOf, object: kt:service-cloud}
  - {predicate: contrastsWith, object: kt:email-to-case}
  - {predicate: integratesWith, object: kt:assignment-rules}
  - {predicate: integratesWith, object: kt:auto-response-rules}
  - {predicate: dependsOn, object: kt:validation-rules}
  - {predicate: configuredVia, object: kt:salesforce-go}
sources:
  - id: s1
    title: "Provide Web Forms with Web-to-Case"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=customize_casecapture.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s2
    title: "Web-to-Case Guidelines and Limits"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=customizesupport_web_to_case_notes.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-05
  - id: s3
    title: "Web-to-Case and Web-to-Lead Daily Limits Exceeded Due to Spam: Pending Queue and Resolution Steps"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000382807&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-05
  - id: s4
    title: "Set Up Email and Web Case Channels for Support (Create Basic Service Channels)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_channels
    type: official-learning
    accessed: 2026-12-05
  - id: s5
    title: "Prep for Service and Support Applications"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/administrator-certification-prep-applications-activities-and-mobile/prep-for-service-and-support-applications
    type: official-learning
    accessed: 2026-12-05
created: 2026-12-05
---

# Web-to-Case

Web-to-Case lets a support team put a "contact us" or "submit a request" form on its own website and have every submission land in Salesforce as a case. An admin sets submission preferences in Setup, chooses which case fields the form collects, has Salesforce generate the form as HTML, and hands that markup to whoever runs the website.[^s1] When a customer submits it, a case is created, the customer can receive an automatic (optionally templated) email, and Salesforce links the case to a matching contact and account by email address where it can.[^s1]

## How it works

The Trailhead walkthrough configures it from Salesforce Go: turn Web-to-Case on (enabling Case Management already switches on some of its features), set the case origin to Web, pick a response template for the confirmation email, optionally hide record information from that email and add a signature, then save.[^s4] A second step opens the form generator in Setup, where the admin adds case fields, enters the "thank you" URL the browser goes to after submitting, chooses whether to include reCAPTCHA, clicks Generate and copies the HTML for the web developer.[^s4]

How the new case is stamped depends on org settings rather than the form. An active case assignment rule can pick the owner, and anything it doesn't match goes to the Default Case Owner from Support Settings; status comes from the Case Status picklist default, and Origin is the value chosen at setup.[^s2] The form may carry standard and custom case fields. Field defaults are applied only when the form includes a valid Record Type ID that the Web-to-Case automated user can access, and adding the Case Record Type field lets customers choose one.[^s2] Validation rules run before the case is saved, so a submission that fails them, or that lacks a universally required field, simply produces no case.[^s2]

## Limits and gotchas

Limits as stated by Salesforce Help for the Winter '27 release:

- An org can create up to 5,000 cases in a 24-hour period; Salesforce Support can raise the daily case limit.[^s2]
- Over-limit requests wait in a pending queue shared with Web-to-Lead and are submitted when the limit refreshes; the default case owner is emailed the details.[^s2]
- That shared pending queue holds 50,000 requests in total; beyond it requests are rejected, and the admin is emailed only for the first five.[^s2]
- Only cases actually created count toward the limit; submissions rejected by reCAPTCHA or by field validation don't.[^s2]
- Attachments aren't supported, rich text area fields and script tags are saved as plain text, and a multipart/form-data post creates no case.[^s2]

Spam is the classic failure mode. A bot flood can exhaust the daily limit and fill the queue; Salesforce says it cannot clear the pending queue for you, a temporary limit increase needs a Support case giving the org ID, requested limit, duration and business reason, the daily limit resets at midnight UTC, and requests lost after the queue overflows can't be recovered.[^s3] Its recommended response is to pull the form from the site temporarily, find the spam pattern with reports, block it with a validation rule, and add web-side validation or a captcha.[^s3] The optional built-in defence is reCAPTCHA v2, the "I'm not a robot" checkbox, switched on in the Web-to-Case settings when the form code is generated.[^s2] Because the generated form posts to Salesforce, the guidelines also list HTTP response codes the site should handle, telling the user to retry on any 400–599 response.[^s2]

## When to use it (and when not)

Use Web-to-Case for low-effort intake from a public site when a plain field-to-field form is enough. Its constraints (no attachments, a fixed daily ceiling, exposed form markup) push higher-volume or richer scenarios toward an authenticated Experience Cloud site or a custom integration. For customers who write in rather than fill in a form, Email-to-Case is the companion channel; the same Trailhead unit sets up both.[^s4] Web-to-Case is also listed as a key topic in Trailhead's prep for the service and support applications section of the Platform Administrator exam.[^s5]

## Connections

Web-to-Case is **part of** `kt:service-cloud` and **contrasts with** `kt:email-to-case`, the mailbox-driven intake channel.[^s4] It **integrates with** `kt:assignment-rules` for ownership and with `kt:auto-response-rules`-style templated confirmations to the customer.[^s1][^s2] It **depends on** `kt:validation-rules`, which both gate case creation and serve as the main spam filter, and it is **configured via** `kt:salesforce-go`.[^s2][^s3][^s4] It shares its overflow queue with `kt:web-to-lead`, and `kt:record-types` control which field defaults apply.[^s2][^s3]

## Sources

[^s1]: Salesforce Help, "Provide Web Forms with Web-to-Case". https://help.salesforce.com/s/articleView?id=customize_casecapture.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s2]: Salesforce Help, "Web-to-Case Guidelines and Limits". https://help.salesforce.com/s/articleView?id=customizesupport_web_to_case_notes.htm&language=en_US&type=5 (accessed 2026-12-05)
[^s3]: Salesforce Help, "Web-to-Case and Web-to-Lead Daily Limits Exceeded Due to Spam: Pending Queue and Resolution Steps". https://help.salesforce.com/s/articleView?id=000382807&language=en_US&type=1 (accessed 2026-12-05)
[^s4]: Trailhead, "Set Up Email and Web Case Channels for Support". https://trailhead.salesforce.com/content/learn/modules/service_lex/service_lex_channels (accessed 2026-12-05)
[^s5]: Trailhead, "Prep for Service and Support Applications". https://trailhead.salesforce.com/content/learn/modules/administrator-certification-prep-applications-activities-and-mobile/prep-for-service-and-support-applications (accessed 2026-12-05)
