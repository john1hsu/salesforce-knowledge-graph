---
id: kt:apex-email-services
type: Feature
title: Apex Email Services
aliases: [Apex email service, email services, InboundEmailHandler, Messaging.InboundEmailHandler, inbound email Apex, email service address]
domain: development
summary: >-
  The Salesforce feature that receives email at Salesforce-generated addresses and hands each message, as a
  Messaging.InboundEmail object, to an Apex class implementing Messaging.InboundEmailHandler for processing.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-rest-services, kt:apex-testing, kt:apex-interfaces, kt:email-to-case]
relations:
  - {predicate: governedBy, object: kt:apex-heap-size-limit}
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: dependsOn, object: kt:apex-user-mode}
  - {predicate: alternativeTo, object: kt:apex-rest-services}
sources:
  - id: s1
    title: "Apex Email Service (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_email_inbound_what_is.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s2
    title: "Using the InboundEmail Object (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_email_inbound_using.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s3
    title: "InboundEmail Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_email_inbound_inbound.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s4
    title: "Execution Governors and Limits (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm
    type: official-docs
    accessed: 2026-12-02
  - id: s5
    title: "Inbound Email (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_classes_email_inbound.htm
    type: official-docs
    accessed: 2026-12-02
created: 2026-12-02
---

# Apex Email Services

Apex email services let a Salesforce org receive email and run custom Apex logic on each message: its contents, headers and attachments. A typical example in the Apex Developer Guide is a service that reads contact details out of incoming mail and creates Contact records from them.[^s1] Inbound messages arrive at the Apex email service, which builds an `InboundEmail` object and hands it to an Apex class for processing; the feature is available in Developer, Enterprise, Unlimited and Performance Edition orgs.[^s5] As of the Winter '27 Apex Developer Guide (API version 68.0) the feature is current and documented under the guide's Email section.[^s1][^s5]

## How it works

An admin or developer defines an email service in Setup (Quick Find, "Email Services"), points it at an Apex class, and associates the service with one or more Salesforce-generated email addresses that senders write to. Services can be activated, deactivated, edited or deleted from the same page, but a service can only be deleted after all of its email service addresses are removed.[^s1] When several users need the same service, there are two designs: allocate a separate generated address to each user, or use a single address and let the Apex class work out who sent the message (for example, by matching the sender's email address) and act on that user's behalf.[^s1]

The class implements the `Messaging.InboundEmailHandler` interface. Its `handleInboundEmail` method receives a `Messaging.InboundEmail` (the message) and a `Messaging.InboundEnvelope` (the SMTP envelope, such as the envelope from address) and returns a `Messaging.InboundEmailResult`.[^s2] Setting the result's `success` flag to true tells the service the message was handled, so no error reply goes back to the sender; the guide's samples set it explicitly.[^s2]

The `InboundEmail` object exposes the parsed message.[^s3] Useful properties include:

- `fromAddress`, `fromName`, `replyTo` (which falls back to the From address), `toAddresses`, `ccAddresses` and `subject`.[^s3]
- `plainTextBody` and `htmlBody`, each with a Boolean `...IsTruncated` flag that tells the code whether the body was cut short.[^s3]
- `binaryAttachments` (images, audio, video, application files) and `textAttachments` (text/* types, plus .vcf and .vcs files).[^s3]
- `headers`, `messageId`, `inReplyTo` and `references` for RFC 2822 headers and email threading.[^s3]
- `authenticationResults`, which carries the SPF, DKIM and DMARC results received with the message.[^s3]

The guide's two samples show the common shapes: one finds the Contact whose email matches the sender and inserts a Task carrying the subject and plain-text body; the other scans the subject for "unsubscribe" and sets `HasOptedOutOfEmail` on matching Contacts and Leads.[^s2] Both run their queries `WITH USER_MODE` and their DML `as user`, and the unsubscribe sample ships with a test class that builds `InboundEmail` and `InboundEnvelope` objects by hand.[^s2]

## Limits and gotchas

The Winter '27 Execution Governors and Limits page sets these inbound limits:[^s4]

- Heap: a footnote raises the per-transaction heap for email services to 50 MB, against 10 MB synchronous and 25 MB asynchronous.[^s4]
- Daily volume: the number of user licenses multiplied by 1,000, capped at 1,000,000 messages, shared with On-Demand Email-to-Case.[^s4]
- Size: about 25 MB per message, counting body text, HTML body and attachments (and, per a footnote, headers and encoding).[^s4]
- Oversized mail is rejected and the sender notified; mail over the daily limit can be bounced, discarded or queued until the next day.[^s4]

Other points to plan for:

- Exceeding the heap allowance throws an uncatchable `System.LimitException`, so large attachments should be handled with care.[^s4]
- Code should check the truncation flags rather than assume the whole body arrived.[^s3]
- A sample query uses `LIMIT 1` and catches `QueryException`, because sender matching on email is not guaranteed to be unique.[^s2]

## When to use it (and when not)

Email services fit when the sender can only send email, such as legacy systems, partners without API access, or people replying from a mail client, and the org needs custom parsing or record creation beyond standard features.[^s1][^s2] When the caller can make an HTTP request, a custom endpoint gives synchronous responses and structured payloads instead of parsing free text. For customer-support mail that just needs to become Cases, On-Demand Email-to-Case is the standard alternative, and it shares the same daily processing allowance.[^s4]

## Connections

This feature is part of `kt:apex` and is invoked through an interface (`kt:apex-interfaces`).[^s2] It is governed by `kt:governor-limits`, with its own allowance under `kt:apex-heap-size-limit`.[^s4] The guide's samples rely on `kt:apex-user-mode` for queries and DML and show the `kt:apex-testing` pattern for handlers.[^s2] `kt:apex-rest-services` is the alternative inbound channel for callers that can speak HTTP, and `kt:email-to-case` shares its daily message quota.[^s4]

## Sources

[^s1]: Salesforce Developers, "Apex Email Service (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_email_inbound_what_is.htm (accessed 2026-12-02)
[^s2]: Salesforce Developers, "Using the InboundEmail Object (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_email_inbound_using.htm (accessed 2026-12-02)
[^s3]: Salesforce Developers, "InboundEmail Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_email_inbound_inbound.htm (accessed 2026-12-02)
[^s4]: Salesforce Developers, "Execution Governors and Limits (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_gov_limits.htm (accessed 2026-12-02)
[^s5]: Salesforce Developers, "Inbound Email (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_classes_email_inbound.htm (accessed 2026-12-02)
