---
id: kt:email-header
type: Feature
title: EmailHeader
aliases: [EmailHeader SOAP header, SOAP API EmailHeader, DmlOptions.EmailHeader, Database.DmlOptions.EmailHeader, emailHeader]
domain: integration
summary: >-
  The SOAP API header (mirrored in Apex as DmlOptions.EmailHeader and in the AJAX Toolkit as emailHeader) that
  decides whether a create, update, upsert, delete or resetPassword call fires the automatic emails the UI would
  send: auto-response emails for leads and cases, emails to people outside the org, and emails to internal users.
release: "Winter '27"
status: current
broader: [kt:soap-api, kt:salesforce-apis]
related: [kt:sforce-auto-assign-header, kt:allornone-header, kt:sforce-call-options-header, kt:case-object, kt:lead-object]
relations:
  - {predicate: dependsOn, object: kt:auto-response-rules}
  - {predicate: consumedBy, object: kt:apex-dml}
  - {predicate: consumedBy, object: kt:ajax-toolkit}
sources:
  - id: s1
    title: "EmailHeader (SOAP Headers, SOAP API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_emailheader.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s2
    title: "DmlOptions.EmailHeader Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_Database_EmailHeader.htm
    type: official-docs
    accessed: 2026-12-25
  - id: s3
    title: "SOAP Header Options with the AJAX Toolkit (AJAX Toolkit Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.ajax.meta/ajax/sforce_api_ajax_headers.htm
    type: official-docs
    accessed: 2026-12-25
created: 2026-12-25
---

# EmailHeader

`EmailHeader` is a SOAP API header that tells Salesforce whether an API call should send the automatic emails that the same action would send in the user interface. In the UI, creating a case or case comment, converting a case email to a contact, sending a new-user notification or resetting a password can all send email; from API version 8.0 an API request can do the same, and this header is how the caller opts in.[^s1] Apex exposes the same switches as the `Database.DmlOptions.EmailHeader` class, and the AJAX Toolkit as the `emailHeader` header option.[^s2][^s3]

## Supported calls and fields

The header applies to the `create()`, `update()`, `upsert()`, `delete()` and `resetPassword()` calls.[^s1] It has three Boolean fields:

- `triggerAutoResponseEmail`: runs auto-response rules for leads and cases. For a case, the reply goes to the email of the contact in `ContactId` if there is one, otherwise to `SuppliedEmail`.[^s1]
- `triggerOtherEmail`: sends email to people outside the org; in the UI this happens when a case's contact is created, edited or deleted.[^s1]
- `triggerUserEmail`: sends email to users inside the org, as when a password is reset, a user is created or a case comment is added.[^s1]

Group events (Events with `IsGroupEvent` set) split the work: invitations to users follow `triggerUserEmail`, invitations to leads or contacts follow `triggerOtherEmail`, and update or delete notices follow both as they apply.[^s1] The SOAP guide's Java sample calls `setEmailHeader(true, false, false)` before creating a case with a `ContactId`, so the contact gets the auto-response but no other email goes out.[^s1]

## In Apex

In Apex, set the properties on `Database.DmlOptions().emailHeader` and pass the options to the DML operation. The settings apply only to DML performed in Apex code, not to the same actions done in the UI.[^s2] Two Apex gotchas stand out. First, adding a case comment in Apex does not email internal users even when `triggerUserEmail` is true.[^s2] Second, when an after-insert or after-update trigger changes the owner of a lead, contact or opportunity, no owner-change email is sent if the change came from the API or a Lightning Experience user; set `triggerUserEmail` to true to notify the new owner.[^s2]

## In the AJAX Toolkit

The AJAX Toolkit supports every SOAP header but uses its own syntax. Multi-option headers such as `emailHeader` are set by assigning an object to `sforce.connection.<header>` and then setting each option on it.[^s3] The toolkit lists the same three options with the same meanings as the SOAP guide.[^s3]

## When to use it

Integrations that create cases or leads on behalf of customers, such as a self-service portal or a contact-center system, usually want `triggerAutoResponseEmail` so the auto-response rules reply to the case's contact or supplied email just as they would for a case created in the UI.[^s1] Bulk migrations and back-office syncs usually leave every flag off so that loading historical cases, comments or users doesn't flood customers and staff with email.[^s1][^s2] Because each flag maps to a different audience, set them one by one: an integration can send customer auto-responses while keeping internal user notifications quiet.[^s1]

## Connections

EmailHeader is one of the **SOAP API** headers within the wider set of **Salesforce APIs**, alongside the **Sforce-Auto-Assign Header** (AssignmentRuleHeader), the **AllOrNone Header** and **Sforce-Call-Options**, all of which change how a single call behaves.[^s1][^s3] Its `triggerAutoResponseEmail` flag depends on **auto-response rules** for the **Case** and **Lead** objects.[^s1] The same controls are consumed by **Apex DML** through `DmlOptions`, and by the **AJAX Toolkit** from JavaScript.[^s2][^s3]

## Sources

[^s1]: Salesforce Developers, "EmailHeader" (SOAP Headers, SOAP API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api.meta/api/sforce_api_header_emailheader.htm (accessed 2026-12-25)
[^s2]: Salesforce Developers, "DmlOptions.EmailHeader Class" (Apex Reference Guide). https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_class_Database_EmailHeader.htm (accessed 2026-12-25)
[^s3]: Salesforce Developers, "SOAP Header Options with the AJAX Toolkit" (AJAX Toolkit Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.ajax.meta/ajax/sforce_api_ajax_headers.htm (accessed 2026-12-25)
