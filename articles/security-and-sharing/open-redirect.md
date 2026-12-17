---
id: kt:open-redirect
type: Concept
title: Open Redirect
aliases: [open redirect vulnerability, unvalidated redirect, arbitrary redirect, URL redirection to untrusted site, CWE-601]
domain: security-and-sharing
summary: >-
  A web vulnerability in which an application sends the browser to a destination taken from user-controlled input
  without validating it, so a trusted link can land on an attacker's site. On Salesforce it arises in Visualforce,
  Aura and LWC navigation code, and is limited by the Trusted URLs for Redirects allowlist.
release: "Winter '27"
status: concept
broader: [kt:secure-coding]
related: [kt:visualforce, kt:lightning-navigation-service, kt:session-settings, kt:code-analyzer, kt:appexchange-security-review, kt:trusted-urls-for-redirects]
relations:
  - {predicate: enables, object: kt:phishing}
  - {predicate: contrastsWith, object: kt:csrf-protection}
sources:
  - id: s1
    title: "Protect Your App from Open Redirect Vulnerabilities (Secure Coding Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/secure-coding/guide/security-protect-from-open-redirect-vulnerabilities.html
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "ISVforce Guide: Open Redirects"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/isvforce/guide/secure-code-violation-open-redirects.html
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "External Redirection Restrictions in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.security_trusted_urls_external_redirections_understand.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s4
    title: "Secure External Redirections from Hyperlinks in Salesforce"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.security_trusted_urls_external_redirections_secure.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s5
    title: "CWE-601: URL Redirection to Untrusted Site ('Open Redirect')"
    publisher: MITRE
    url: https://cwe.mitre.org/data/definitions/601.html
    type: community
    accessed: 2026-12-17
  - id: s6
    title: "Unvalidated Redirects and Forwards Cheat Sheet"
    publisher: OWASP Cheat Sheet Series
    url: https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html
    type: community
    accessed: 2026-12-17
created: 2026-12-17
---

# Open Redirect

An open redirect exists when a web application accepts user-controlled input naming an external site and uses it as a redirect target.[^s5] MITRE catalogues it as CWE-601, which maps to Broken Access Control (A01) in both the 2021 and 2025 OWASP Top Ten.[^s5] The victim sees a link whose server name is the genuine site, so it looks trustworthy, yet it can lead to a credential-stealing page or a malware download.[^s5]

## How it appears in Salesforce code

The ISVforce Guide's example is an Apex controller method that reads a `redirect` page parameter, passes it to `new PageReference(redirect)` and calls `setRedirect(true)`. Its corrected version hardcodes `/home/home.jsp` and reads no input at all.[^s2]

The same flaw occurs in client-side code. In Aura it is assigning an unchecked value to `window.location.href`; in Lightning web components it is passing a tainted URL to a `standard__webPage` navigation.[^s1] Salesforce warns that `NavigationMixin` does not validate destinations for you.[^s1] URL parameters are not the only untrusted source: database fields, `@api` properties, wire data, Apex responses and Lightning Message Service payloads count too.[^s1]

## Preventing it in code

- **Avoid user-supplied destinations.** A hardcoded target cannot be manipulated; if you need a choice, accept a short ID or token and map it to a URL on the server.[^s6]
- **Prefer typed navigation.** In LWC, use `standard__recordPage`, `standard__objectPage` or `standard__navItemPage` rather than `standard__webPage` with a dynamic URL.[^s1]
- **Keep redirects relative.** Salesforce suggests allowlist patterns such as `/^\/lightning\//`, `/^\/apex\//` and `/^\/s\//`, plus null and type checks.[^s1]
- **Parse external URLs before allowlisting them.** Compare scheme, canonical host and port, and reject embedded user info; OWASP advises against raw prefix or suffix matching.[^s6]
- **Fail safely and log.** In Visualforce, show an error message and return `null` when validation fails, and record rejected attempts.[^s1]

A bare "starts with `/`" test, which Salesforce's basic Visualforce and Aura examples use, is best treated as one layer.[^s1] CWE-601 notes the weakness can follow mishandling of paths with multiple leading slashes, so prefer the stricter path patterns above.[^s5]

## Platform controls

Admins list permitted destinations in **Trusted URLs for Redirects** in Setup, available in all editions.[^s3] What the platform checks depends on the kind of link:

| Navigation | Behaviour |
|---|---|
| Redirect parameters such as `startURL` or `saveURL` | Checked against the allowlist in Classic and Lightning; blocked if not listed[^s3] |
| Hyperlinks in URL fields | Restrictions apply in Lightning Experience and Classic[^s3] |
| Hyperlinks in Long Text Area fields | Restrictions apply only in Classic[^s3] |
| Direct anchor links to an external URL in a page or component | Always allowed[^s3] |
| Redirects between domains of the same org | Allowed[^s3] |

For field hyperlinks, admins choose "With user's permission", which warns first, or "Never", which blocks untrusted sites.[^s4] Classic's setting is under External Redirections in Session Settings; the Lightning setting is on the Trusted URLs for Redirects page and is still labelled beta.[^s4] Salesforce recommends warning over blocking.[^s3]

## Limits and gotchas

- Only the first hop outside Salesforce is checked, so an allowlisted site with its own open redirect can still forward users anywhere.[^s3]
- If you choose "Never", allowlist your other orgs and custom domains first, or legitimate links will break.[^s4]
- Blocked redirections appear in the Trusted URL and Browser Policy Violations list, which covers only the last seven days.[^s3]
- Salesforce Code Analyzer helps find the flaw, but Salesforce says not to rely on it alone.[^s1]

## Connections

Open redirect is one class of flaw within **secure coding**, with its own section in Salesforce's guide.[^s1] It **enables phishing**, because the attacker borrows the trusted site's name.[^s5] It **contrasts with CSRF**, which forges a request in the user's name; an open redirect instead controls where the browser is sent.[^s5] **Visualforce** and the **Lightning Navigation Service** are where the risky code usually sits, and **Code Analyzer** helps detect it.[^s1] **Session Settings** and **Trusted URLs for Redirects** hold the admin controls.[^s4] Partners must fix it before the **AgentExchange security review**, since the ISVforce Guide lists it as a secure coding violation.[^s2]

## Sources
[^s1]: Salesforce Developers, "Protect Your App from Open Redirect Vulnerabilities (Secure Coding Guide)". https://developer.salesforce.com/docs/platform/secure-coding/guide/security-protect-from-open-redirect-vulnerabilities.html (accessed 2026-12-17)
[^s2]: Salesforce Developers, "ISVforce Guide: Open Redirects". https://developer.salesforce.com/docs/platform/isvforce/guide/secure-code-violation-open-redirects.html (accessed 2026-12-17)
[^s3]: Salesforce Help, "External Redirection Restrictions in Salesforce". https://help.salesforce.com/s/articleView?language=en_US&id=xcloud.security_trusted_urls_external_redirections_understand.htm&type=5 (accessed 2026-12-17)
[^s4]: Salesforce Help, "Secure External Redirections from Hyperlinks in Salesforce". https://help.salesforce.com/s/articleView?language=en_US&id=sf.security_trusted_urls_external_redirections_secure.htm&type=5 (accessed 2026-12-17)
[^s5]: MITRE, "CWE-601: URL Redirection to Untrusted Site ('Open Redirect')". https://cwe.mitre.org/data/definitions/601.html (accessed 2026-12-17)
[^s6]: OWASP Cheat Sheet Series, "Unvalidated Redirects and Forwards Cheat Sheet". https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html (accessed 2026-12-17)
