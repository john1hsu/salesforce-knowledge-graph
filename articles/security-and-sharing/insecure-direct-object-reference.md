---
id: kt:insecure-direct-object-reference
type: Concept
title: Insecure Direct Object Reference
aliases: [IDOR, insecure direct object references, broken object level authorization, BOLA, CWE-639, authorization bypass through user-controlled key, record ID tampering]
domain: security-and-sharing
summary: >-
  An access control flaw in which an application accepts an identifier from the caller and returns or changes the
  matching object without checking that this caller may use it. On Salesforce the risk concentrates in custom code
  and flows that take a record ID and run without sharing or in system mode.
release: "Winter '27"
status: concept
broader: [kt:secure-coding]
related: [kt:record-id-formats, kt:auraenabled-annotation, kt:guest-user-record-access, kt:lightning-data-service, kt:penetration-testing, kt:flow-run-context, kt:apex-crypto-class]
relations:
  - {predicate: causes, object: kt:data-breach-risk}
  - {predicate: dependsOn, object: kt:apex-security-with-sharing}
  - {predicate: dependsOn, object: kt:apex-user-mode}
  - {predicate: contrastsWith, object: kt:soql-injection}
sources:
  - id: s1
    title: "Insecure Direct Object Reference Prevention Cheat Sheet"
    publisher: OWASP Cheat Sheet Series
    url: https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html
    type: community
    accessed: 2026-12-16
  - id: s2
    title: "CWE-639: Authorization Bypass Through User-Controlled Key"
    publisher: MITRE
    url: https://cwe.mitre.org/data/definitions/639
    type: standards-body
    accessed: 2026-12-16
  - id: s3
    title: "Secure Coding Guide: Lightning Security"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/secure-coding/guide/secure-coding-lightning-security.html
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "Apex Developer Guide: Use the with sharing, without sharing, and inherited sharing Keywords"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-classes-keywords-sharing.html
    type: official-docs
    accessed: 2026-12-16
  - id: s5
    title: "Apex Developer Guide: Set an Access Mode for Database Operations"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-classes-enforce-usermode.html
    type: official-docs
    accessed: 2026-12-16
  - id: s6
    title: "Lightning Web Components Developer Guide: Secure Apex Classes"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/lwc/guide/apex-security.html
    type: official-docs
    accessed: 2026-12-16
  - id: s7
    title: "Secure Coding Guide: Security Considerations for Flow Design"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/secure-coding/guide/secure-coding-considerations-flow-design.html
    type: official-docs
    accessed: 2026-12-16
  - id: s8
    title: "Experience Cloud Developer Guide: Encrypt Record IDs for Guest Users"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.communities_dev.meta/communities_dev/communities_dev_record_id_encryption_for_guest_users.htm
    type: official-docs
    accessed: 2026-12-16
  - id: s9
    title: "Experience Cloud Developer Guide: Unauthenticated Guest User Guidelines"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.communities_dev.meta/communities_dev/communities_dev_security_guest_user_guidelines.htm
    type: official-docs
    accessed: 2026-12-16
created: 2026-12-16
---

# Insecure Direct Object Reference

An insecure direct object reference (IDOR) needs three ingredients: an object, a reference to it that the caller supplies, and a missing check that the caller may use that object.[^s1] An attacker changes the reference, for example by swapping one ID in a URL for another, and the application hands over someone else's data.[^s1] MITRE catalogues the weakness as CWE-639, a kind of incorrect authorization, rates its likelihood of exploit as high, and notes that the attacker is usually a logged-in user.[^s2]

## Terms

- **IDOR** is OWASP's name. MITRE considers it slightly broader than CWE-639, because it can also cover path traversal.[^s2]
- **Broken object level authorization (BOLA)** is the term in OWASP's API Security Top 10. MITRE notes that it may reach further than IDOR.[^s2]
- **Horizontal escalation** means reaching the data of another user at the same privilege level.[^s2]

## How it appears on Salesforce

**Apex called from components.** Salesforce says to treat every `@AuraEnabled` method as a web service that an attacker can call with any parameters.[^s3] Profile or permission set access to the class controls who can call the method.[^s6] That is not a check on the record ID passed in. Browser-side checks don't help either: security checks must run on the server.[^s3]

In this illustrative method, any caller with access to the class can read any invoice by supplying its ID, because it opts out of both checks:[^s4][^s5]
```apex
public without sharing class InvoiceController {
    @AuraEnabled
    public static Invoice__c getInvoice(Id invoiceId) {
        return [SELECT Id, Total__c FROM Invoice__c
                WHERE Id = :invoiceId WITH SYSTEM_MODE];
    }
}
```

Declaring the class `with sharing` and querying `WITH USER_MODE` makes the platform apply the user's sharing rules, object permissions and field-level security to the lookup.[^s4][^s5]

**Flows.** A variable marked "available for input" is user input, and Salesforce says to validate it as such.[^s7] A flow running in System Mode Without Sharing returns all records, so a record ID variable there needs its own check.[^s7]

**Public sites.** Salesforce advises against letting guest users look up records by record ID unless the record is meant to be public.[^s8]

## Defaults that changed

| Code | API 66.0 and earlier | API 67.0 and later |
|---|---|---|
| Database operations | System mode[^s5] | User mode[^s5] |
| Class with no sharing keyword | Depends on context; often without sharing[^s4] | With sharing[^s4] |

Newer code is therefore safer by default, but classes saved at an older version keep the older behavior, and an explicit `without sharing` or system mode still opts out.[^s4][^s5] An `@AuraEnabled` class with no keyword already defaults to `with sharing`.[^s6] Sharing keywords alone don't enforce object or field permissions.[^s4]

## Defences

1. **Check every access.** Authorize the specific object on each read, create, update, delete and export, not just at login.[^s1]
2. **Let the platform check.** Use `with sharing` and user mode, or Lightning Data Service, which handles sharing, object permissions and field-level security.[^s5][^s6]
3. **Derive identity on the server.** Take the current user from the session instead of accepting a user ID as a parameter.[^s1]
4. **Scope the query.** Look up the ID within records the user is entitled to, instead of across the whole table.[^s1]
5. **Isolate privileged code.** Keep it in small, single-purpose `without sharing` helpers called from `with sharing` controllers.[^s3]
6. **Test with two users.** Log in as one and try to reach the other's records by changing the references.[^s1]

## Limits and gotchas

- **Hard-to-guess IDs are not a control.** Complex identifiers are only defence in depth: access must still be blocked when an attacker obtains a valid one.[^s1]
- **Sources disagree on encrypting IDs.** OWASP discourages it as hard to do securely,[^s1] while CWE-639 lists encrypting or signing the key as a mitigation.[^s2]
- **Guest users are the special case.** To let a guest return to a record they created, Salesforce's pattern gives them an encrypted string built from the record ID and timestamps, which Apex later decrypts.[^s8] For updates, it also says to check record details such as the creator.[^s9]
- **Expired sessions change the caller.** If an Experience Cloud user's session expires, the method runs as the site's guest user, so plan for that access level.[^s3]

## When to bypass sharing (and when not)

Salesforce recommends `without sharing` only for classes that need system-level access.[^s4] If a method needs it and also accepts an ID, write the missing authorization rule explicitly, such as an ownership check.[^s1] If the caller's normal access is enough, stay in user mode.[^s5]

## Connections

IDOR is one of the flaws that **secure coding** aims to prevent, and it **causes** **data breach risk** by exposing other users' records.[^s2][^s3] Whether a lookup is safe **depends on** **Apex sharing keywords** for records and **Apex user mode** for objects and fields.[^s4][^s5] It **contrasts with** **SOQL injection**: bind variables stop injected query text, but the invoice example above already uses one and is still vulnerable. The usual references are the IDs described in **record ID formats**, and the usual entry point is the **AuraEnabled annotation**.[^s3] **Flow run context** decides the same question for flows.[^s7] **Guest user record access** covers the public-site case, where the **Apex Crypto class** supports encrypted tokens.[^s8] **Lightning Data Service** avoids custom lookups altogether,[^s6] and **penetration testing** can include the two-user test.[^s1]

## Sources

[^s1]: OWASP Cheat Sheet Series, "Insecure Direct Object Reference Prevention Cheat Sheet". https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html (accessed 2026-12-16)
[^s2]: MITRE, "CWE-639: Authorization Bypass Through User-Controlled Key". https://cwe.mitre.org/data/definitions/639 (accessed 2026-12-16)
[^s3]: Salesforce Developers, "Secure Coding Guide: Lightning Security". https://developer.salesforce.com/docs/platform/secure-coding/guide/secure-coding-lightning-security.html (accessed 2026-12-16)
[^s4]: Salesforce Developers, "Apex Developer Guide: Use the with sharing, without sharing, and inherited sharing Keywords". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-classes-keywords-sharing.html (accessed 2026-12-16)
[^s5]: Salesforce Developers, "Apex Developer Guide: Set an Access Mode for Database Operations". https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-classes-enforce-usermode.html (accessed 2026-12-16)
[^s6]: Salesforce Developers, "Lightning Web Components Developer Guide: Secure Apex Classes". https://developer.salesforce.com/docs/platform/lwc/guide/apex-security.html (accessed 2026-12-16)
[^s7]: Salesforce Developers, "Secure Coding Guide: Security Considerations for Flow Design". https://developer.salesforce.com/docs/platform/secure-coding/guide/secure-coding-considerations-flow-design.html (accessed 2026-12-16)
[^s8]: Salesforce Developers, "Experience Cloud Developer Guide: Encrypt Record IDs for Guest Users". https://developer.salesforce.com/docs/atlas.en-us.communities_dev.meta/communities_dev/communities_dev_record_id_encryption_for_guest_users.htm (accessed 2026-12-16)
[^s9]: Salesforce Developers, "Experience Cloud Developer Guide: Unauthenticated Guest User Guidelines". https://developer.salesforce.com/docs/atlas.en-us.communities_dev.meta/communities_dev/communities_dev_security_guest_user_guidelines.htm (accessed 2026-12-16)
