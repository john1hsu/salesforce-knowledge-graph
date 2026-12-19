---
id: kt:trusted-urls-for-redirects
type: SecurityControl
title: Trusted URLs for Redirects
aliases: [RedirectWhitelistUrl, redirect allowlist, trusted redirect URLs, external redirection allowlist]
domain: security-and-sharing
summary: >-
  The org-level allowlist of destinations that Salesforce treats as safe redirect targets. Redirects to other
  Salesforce orgs, and, under the Classic warning or block setting, to outside sites, are allowed only when the
  host is on the list; it is stored as RedirectWhitelistUrl records and metadata.
release: "Winter '27"
status: current
broader: [kt:session-settings, kt:secure-coding]
related: [kt:open-redirect, kt:content-security-policy, kt:my-domain, kt:salesforce-classic, kt:lightning-experience]
relations:
  - {predicate: mitigates, object: kt:phishing}
  - {predicate: configuredVia, object: kt:metadata-api}
sources:
  - id: s1
    title: "RedirectWhitelistUrl (Object Reference for the Salesforce Platform)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-redirectwhitelisturl.html
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "RedirectWhitelistUrl (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_redirectwhitelisturl.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "SecuritySettings (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_securitysettings.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "Protect Your App from Open Redirect Vulnerabilities (Secure Coding Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/secure-coding/guide/security-protect-from-open-redirect-vulnerabilities.html
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# Trusted URLs for Redirects

Trusted URLs for Redirects is the allowlist an admin keeps of destinations that Salesforce may send users to when a page or link redirects them. Each entry is a `RedirectWhitelistUrl` record, which the object reference describes as a trusted URL for external user redirections; the object has existed since API version 48.0.[^s1] Its purpose is to blunt open redirects, where a link on a trusted Salesforce domain quietly forwards the user to an attacker's page.[^s1]

## What it checks

The control restricts **redirections**, not plain links. A direct anchor link to an outside URL is always allowed; what is checked is a redirect parameter (such as `startURL` or `saveURL`) or an anchor link that contains a redirect.[^s1] Two kinds of destination are treated differently:[^s1]

- **Other Salesforce orgs**: a redirect to another org's URL goes through only if that URL is on the list. URLs of the same org, including its previous My Domain URLs, are always allowed.[^s1]
- **Non-Salesforce sites**: checked only when the redirect starts from a Salesforce Classic page or component and the org has turned on the warning or block setting described below.[^s1]
- **Protected parameters**: the cross-org check covers direct links, post-action URLs and post-login URLs, including `retURL`, `startURL`, `saveURL`, `cancelURL` and `targetURL`.[^s1]

Only the first hop is verified. If the trusted destination then forwards the user elsewhere, Salesforce cannot check that later redirect.[^s1]

## Related settings

The allowlist works together with fields of the `SecuritySettings` metadata type (session settings in Setup):[^s3]

- `redirectionWarning` (API 42.0+): Classic users see an alert before a link in a URL or Long Text Area field takes them to an untrusted outside site. It defaults to true for orgs created in Spring '18 or later.[^s3]
- `redirectBlockModeEnabled` (API 56.0+): Classic users are blocked from untrusted outside URLs in those fields and see a message instead. It defaults to false and can't be on at the same time as the warning.[^s3]
- `enableCrossOrgRedirect`: Salesforce documents that from Summer '24 this field is always false, so cross-org redirects must be allowed by adding the other org's URL to the list.[^s3]
- A separate Lightning Experience setting (API 64.0) chooses whether hyperlinks in URL fields to untrusted targets are always allowed, never allowed, or allowed with the user's permission; Salesforce labels it a pilot or beta service.[^s3]

## Configuration and limits

Each entry's `Url` value can be a bare host (`example.com`), a host with one `*` wildcard (`*.example.com`), or a full URL with scheme (`https://example.com`). Values with illegal characters or unresolved placeholders, such as a `{subdomain}` token, fail validation, so build any parameter-based URL before saving it.[^s1] Viewing or editing entries needs the View Setup and Customize Application permissions.[^s1]

Entries can be deployed as metadata: the `RedirectWhitelistUrl` type uses the `.redirectWhitelistUrl` suffix in a `redirectWhitelistUrls` folder, has one required `url` field, and supports the `*` wildcard in `package.xml`.[^s2] That makes the list easy to keep in source control and promote between sandboxes and production.[^s2]

## Gotchas and when to use it

The list is a platform-level safety net, not a substitute for secure code. Salesforce's secure coding guidance still tells developers to accept only relative URLs that begin with `/`, to prefer typed navigation targets (record, object or nav item pages) over raw web-page targets in Lightning, and to reject anything else.[^s4] Because the outside-site check applies to Classic and the Lightning control is still pre-GA, custom Aura and LWC navigation code must validate destinations itself.[^s1][^s3][^s4] Keep the list short and specific: a wildcard such as `*.example.com` trusts every subdomain, including ones the owner may not control.[^s1]

## Connections

The control lives with **session settings**, where its warning and block fields sit, and is a platform-side piece of **secure coding**.[^s3][^s4] It is the admin's main defense against **open redirect** flaws and so helps **mitigate phishing** that abuses a trusted Salesforce link.[^s1] It contrasts with **Content Security Policy** Trusted URLs, which govern what a page may load rather than where users are sent. Same-org **My Domain** URLs are trusted automatically.[^s1] Behavior differs between **Salesforce Classic** and **Lightning Experience**.[^s3] Entries are managed through the **Metadata API**.[^s2]

## Sources

[^s1]: Salesforce Developers, "RedirectWhitelistUrl" (Object Reference). https://developer.salesforce.com/docs/platform/object-reference/references/standard-objects/object-redirectwhitelisturl.html (accessed 2026-12-19)
[^s2]: Salesforce Developers, "RedirectWhitelistUrl" (Metadata API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_redirectwhitelisturl.htm (accessed 2026-12-19)
[^s3]: Salesforce Developers, "SecuritySettings" (Metadata API Developer Guide). https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_securitysettings.htm (accessed 2026-12-19)
[^s4]: Salesforce Developers, "Protect Your App from Open Redirect Vulnerabilities" (Secure Coding Guide). https://developer.salesforce.com/docs/platform/secure-coding/guide/security-protect-from-open-redirect-vulnerabilities.html (accessed 2026-12-19)
