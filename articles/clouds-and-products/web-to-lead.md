---
id: kt:web-to-lead
type: Feature
title: Web-to-Lead
aliases: [Web to Lead, W2L, Web-to-Lead form]
domain: clouds-and-products
summary: >-
  Sales Cloud feature that generates an HTML form for a company website; each submission becomes a Lead record,
  capped at 500 leads per day, with overflow held in a pending queue shared with Web-to-Case.
release: "Winter '27"
status: current
broader: [kt:sales-cloud]
related: [kt:web-to-case, kt:lead-conversion, kt:campaigns-and-campaign-members, kt:auto-response-rules, kt:marketing-cloud-account-engagement]
relations:
  - {predicate: partOf, object: kt:sales-cloud}
  - {predicate: integratesWith, object: kt:assignment-rules}
  - {predicate: integratesWith, object: kt:auto-response-rules}
  - {predicate: dependsOn, object: kt:validation-rules}
  - {predicate: contrastsWith, object: kt:web-to-case}
sources:
  - id: s1
    title: "Generate Leads from Your Website with Web-to-Lead"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sales.setting_up_web-to-lead.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s2
    title: "What if my company reaches the limit for web-generated leads?"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.faq_leads_what_if_my_company.htm&amp=&language=en_US&amp=&type=5
    type: official-docs
    accessed: 2026-12-12
  - id: s3
    title: "Web-to-Case and Web-to-Lead Daily Limits Exceeded Due to Spam: Pending Queue and Resolution Steps"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000382807&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-12
  - id: s4
    title: "Associate a Web-To-Lead to a Campaign"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=000383049&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-12
  - id: s5
    title: "How to Troubleshoot a Non-Functional Web-to-Lead Form"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005228877&amp=&language=en_US&amp=&type=1
    type: official-docs
    accessed: 2026-12-12
  - id: s6
    title: "Track Potential Customers with Leads"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/create-and-convert-leads-lightning
    type: official-learning
    accessed: 2026-12-12
created: 2026-12-12
---

# Web-to-Lead

Web-to-Lead is the Sales Cloud feature that turns a "contact sales" or "request a demo" form on a company website into Lead records. Salesforce generates the form's HTML; each submission creates a lead, and the visitor can then be sent to a return page of the company's choosing.[^s1] Trailhead lists it alongside manual entry and file import as the automatic way leads enter Salesforce, typically from website contact forms.[^s6] It is available in Classic and Lightning Experience across Essentials, Group, Professional, Enterprise, Performance, Unlimited and Developer editions, and setting it up requires the Customize Application permission.[^s1]

## How it works

Setup happens in Setup under Web-to-Lead. reCAPTCHA verification is required by default and can be switched off there. The admin picks a **default lead creator** and optionally a default response template for the automatic reply; response rules can choose a template from the prospect's data, and the default applies when no rule matches.[^s1] The default lead creator needs Modify All Data, Send Email and Access Activities, granted through either a permission set or a profile rather than a mix of both.[^s1]

The form generator then selects lead fields: Campaign to tie the lead to a campaign, Lead Currency in multi-currency orgs with amount fields (otherwise amounts land in the corporate currency), a custom multi-select picklist for several product interests, Lead Record Type where record types are used, and a language for translated or renamed labels. The admin enters the return URL, can embed reCAPTCHA with a chosen API key pair and server fallback, and copies the generated HTML for the webmaster.[^s1] For testing, hidden `debug` and `debugEmail` fields in the markup can be uncommented so Salesforce emails diagnostic details on submit.[^s1]

Campaign attribution needs two hidden inputs: `Campaign_ID` with a valid campaign ID and `member_status` with a status valid for that campaign. A Help article warns that without a member status the lead isn't attached to the campaign.[^s4] Including the campaign inserts the lead as a campaign member, so a trigger or flow that inserts the same members again should be avoided.[^s1]

## Limits and gotchas

Limits as stated by Salesforce Help for the Winter '27 release:

- An org can capture up to 500 Web-to-Lead requests per day; Customer Support can raise the limit.[^s1][^s2]
- Over the limit, the default lead creator is emailed the captured details, and requests join a pending queue shared with Web-to-Case.[^s2][^s3]
- That shared queue holds 50,000 requests combined; beyond it requests are rejected, the admin is emailed only for the first five, and they can't be recovered.[^s3]
- The daily limit resets at midnight UTC, and raising it mid-day doesn't release pending requests before the next reset.[^s3]
- Queued leads are processed first once the limit refreshes, and their Created Date is when Salesforce created them, not when submitted.[^s3]

Spam is the classic failure mode: a bot flood can exhaust 500 leads a day quickly. Salesforce Support won't clear the pending queue, but can temporarily raise the limit on a case giving the org ID, requested limit, duration and business reason; its advice is to pull the form temporarily, find the spam pattern with reports, block it with a validation rule, and add web-side validation or a captcha.[^s3]

When a form silently creates nothing, Salesforce's checklist is to confirm Web-to-Lead is enabled, regenerate the form with all required lead fields, test without customizations and reCAPTCHA, review active lead assignment rules, temporarily deactivate lead validation rules, and set a debug log on the guest or integration user that submits.[^s5]

## When to use it (and when not)

Web-to-Lead suits simple, low-volume lead capture from a public site where a flat field-to-field form is enough. The 500-per-day ceiling and exposed form markup push high-volume marketing capture toward a marketing automation tool or a custom API integration.[^s2][^s3] Once leads arrive, assignment by territory or to a queue and later conversion into account, contact and opportunity follow the normal lead process.[^s6]

## Connections

Web-to-Lead is **part of** `kt:sales-cloud` and is the lead-side twin of `kt:web-to-case`, with which it shares the overflow queue.[^s3] It **integrates with** `kt:assignment-rules` for routing and `kt:auto-response-rules` for templated replies, and **depends on** `kt:validation-rules`, which both block bad submissions and serve as the spam filter.[^s1][^s3][^s5] Hidden campaign fields feed `kt:campaigns-and-campaign-members`, and captured leads later go through `kt:lead-conversion`.[^s4][^s6] `kt:marketing-cloud-account-engagement` is the heavier-duty alternative for marketing-led capture.

## Sources

[^s1]: Salesforce Help, "Generate Leads from Your Website with Web-to-Lead". https://help.salesforce.com/s/articleView?id=sales.setting_up_web-to-lead.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-12)
[^s2]: Salesforce Help, "What if my company reaches the limit for web-generated leads?". https://help.salesforce.com/s/articleView?id=sf.faq_leads_what_if_my_company.htm&amp=&language=en_US&amp=&type=5 (accessed 2026-12-12)
[^s3]: Salesforce Help, "Web-to-Case and Web-to-Lead Daily Limits Exceeded Due to Spam: Pending Queue and Resolution Steps". https://help.salesforce.com/s/articleView?id=000382807&language=en_US&type=1 (accessed 2026-12-12)
[^s4]: Salesforce Help, "Associate a Web-To-Lead to a Campaign". https://help.salesforce.com/s/articleView?id=000383049&language=en_US&type=1 (accessed 2026-12-12)
[^s5]: Salesforce Help, "How to Troubleshoot a Non-Functional Web-to-Lead Form". https://help.salesforce.com/s/articleView?id=005228877&amp=&language=en_US&amp=&type=1 (accessed 2026-12-12)
[^s6]: Trailhead, "Track Potential Customers with Leads". https://trailhead.salesforce.com/content/learn/modules/leads_opportunities_lightning_experience/create-and-convert-leads-lightning (accessed 2026-12-12)
