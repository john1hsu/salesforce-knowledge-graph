---
id: kt:email-relay
type: Feature
title: Email Relay
aliases: [Email Relays, EmailRelay, Salesforce email relaying, SMTP relay for Salesforce email]
domain: security-and-sharing
summary: >-
  An org-level Setup feature that hands Salesforce-generated outbound email to a company's own SMTP server instead of
  Salesforce's mail servers, scoped by email domain filters and stored as the EmailRelay and EmailDomainFilter objects.
release: "Winter '27"
status: current
broader: [kt:email-administration]
related: [kt:email-authentication, kt:organization-wide-email-addresses, kt:sandbox-types]
relations:
  - {predicate: partOf, object: kt:email-administration}
  - {predicate: queriedWith, object: kt:soap-api}
  - {predicate: dependsOn, object: kt:transport-layer-security}
sources:
  - id: s1
    title: "Set Up Email Relay"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s2
    title: "EmailRelay (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_emailrelay.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s3
    title: "EmailDomainFilter (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_emaildomainfilter.htm
    type: official-docs
    accessed: 2026-12-06
  - id: s4
    title: "Best Email Setup for Your Salesforce Organization (Gmail, Office 365, Email Relay, and Send through Salesforce)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/apex/HTViewSolution?id=000382640
    type: official-docs
    accessed: 2026-12-06
created: 2026-12-06
---

# Email Relay

**Email Relay** lets an org pass the email that Salesforce generates (alerts, template sends, user-sent messages) to the company's own mail transfer agent, which then delivers it onward.[^s1][^s4] Companies use it so that every outbound message crosses their own gateway: copies can be kept for auditing, and standard content such as legal footers can be appended on the way out.[^s4] It is set up per org, available in Professional, Enterprise, Performance, Unlimited and Developer editions, and works in both Lightning Experience and Salesforce Classic.[^s1][^s4] Salesforce notes that relaying takes some technical expertise and that Salesforce's own send limits still apply to relayed mail.[^s4]

## How it works

A relay is a record with a **host**, a **port**, a **TLS setting** and optional **SMTP authentication**. The host can be a domain, hostname or IP address; for names, Salesforce looks up MX records first and then A records.[^s1] Only four ports are accepted: 25, 587, 10025 and 11025.[^s1][^s2] The TLS setting has five values:[^s1][^s2]

- **Off** sends without encryption; **Preferred** (the default) upgrades to TLS when the server offers it and otherwise continues in clear text.[^s1]
- **Required** refuses to deliver unless TLS is available; **Preferred Verify** and **Required Verify** add certificate checks against a valid CA and the expected common name.[^s1]

Turning on SMTP authentication forces the TLS setting to Required Verify and needs a username and password; the SASL mechanism is PLAIN (the default) or LOGIN.[^s1][^s2]

A relay does nothing on its own. It takes effect only when an **active email domain filter** points at it.[^s2] Each `EmailDomainFilter` record references one relay and can restrict it by sender domains and by recipient domains, each a comma-separated list that accepts wildcards.[^s3] Filters carry a unique priority number and are evaluated in ascending order; evaluation stops at the first filter that matches, and a filter saved without a priority gets the next number and runs last.[^s3] By default the order follows creation, and it can be changed through the priority field in the SOAP API.[^s1]

Both pieces are standard objects, `EmailRelay` and `EmailDomainFilter`, introduced in API version 43.0 and supporting create, query, update, upsert and delete.[^s2][^s3] Authentication fields arrived in API 44.0, the SASL mechanism choice in 52.0, and the TLS setting field is listed as introduced in API 68.0, the Winter '27 API.[^s2] Working with relays and filters requires the Email Administration, Customize Application and View Setup permissions.[^s1][^s2][^s3]

## Limits and gotchas

- **Use a hostname, not an IP, when TLS verification is on.** Certificate checks need the name, and that name must resolve through an MX or A record; a CNAME will not work.[^s1]
- **Ask the mail team before keeping bounce or compliance handling on.** If bounce management and email compliance management stay active, the company server must accept relayed Salesforce mail.[^s1][^s4]
- **Some providers reject SMTP auth for relays.** Salesforce advises proving the configuration in a sandbox before enabling authentication in production.[^s1]
- **Test after every change.** Salesforce recommends sending a test email whenever the relay configuration is edited.[^s1]

## When to use it (and when not)

Choose a relay when policy requires outbound mail to pass through corporate archiving, data-loss-prevention or footer tooling. Salesforce's own setup guidance contrasts it with sending through Gmail or Office 365 (no bounce management) and with sending through Salesforce, which supports bounce management and is the simpler choice when no gateway is required.[^s4]

## Connections

Email Relay is **part of** `kt:email-administration`, the Setup area that groups org-wide email settings.[^s1] Its records are **queried with** the `kt:soap-api`, where the relay and domain-filter objects live.[^s2][^s3] Its encryption options **depend on** `kt:transport-layer-security` and certificate verification.[^s1] It is related to `kt:email-authentication`, since the sending domain's authentication setup decides how receivers treat relayed mail; to `kt:organization-wide-email-addresses`, whose From domains are what sender-domain filters match; and to `kt:sandbox-types`, where Salesforce recommends trying authenticated relays first.[^s1][^s3][^s4]

## Sources

[^s1]: Salesforce Help, "Set Up Email Relay". https://help.salesforce.com/apex/HTViewHelpDoc?id=email_relay.htm (accessed 2026-12-06)
[^s2]: Salesforce Developers, "EmailRelay", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.object_reference.meta/object_reference/sforce_api_objects_emailrelay.htm (accessed 2026-12-06)
[^s3]: Salesforce Developers, "EmailDomainFilter", Object Reference for the Salesforce Platform. https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_objects_emaildomainfilter.htm (accessed 2026-12-06)
[^s4]: Salesforce Help, "Best Email Setup for Your Salesforce Organization (Gmail, Office 365, Email Relay, and Send through Salesforce)". https://help.salesforce.com/apex/HTViewSolution?id=000382640 (accessed 2026-12-06)
