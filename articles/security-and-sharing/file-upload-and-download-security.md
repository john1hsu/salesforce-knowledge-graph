---
id: kt:file-upload-and-download-security
type: SecurityControl
title: File Upload and Download Security
aliases: [File Upload and Download Security Settings, file download behavior, Don't allow HTML uploads as attachments or document records]
domain: security-and-sharing
summary: >-
  The Setup page where admins choose, per file type, whether Salesforce forces files to download, renders them in the
  browser, or uses a hybrid of the two, and optionally blocks HTML-type uploads as attachments and documents.
release: "Winter '27"
status: current
broader: [kt:secure-coding, kt:salesforce-platform]
related: [kt:content-document-model, kt:experience-cloud, kt:email-templates, kt:content-security-policy, kt:file-upload-screen-component]
relations:
  - {predicate: mitigates, object: kt:cross-site-scripting}
  - {predicate: mitigates, object: kt:unrestricted-file-upload}
sources:
  - id: s1
    title: "Configure File Upload and Download Security Settings"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=experience.admin_files_type_security.htm&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Set Up Salesforce Files Sync (implementation guide, PDF)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_file_sync_impl_guide.pdf
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Secure Coding Guide: Platform Security FAQs"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.secure_coding_guide.meta/secure_coding_guide/secure_coding_platform_securityFAQs.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "File Upload Cheat Sheet"
    publisher: OWASP Cheat Sheet Series
    url: https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html
    type: community
    accessed: 2026-12-18
  - id: s5
    title: "CWE-434: Unrestricted Upload of File with Dangerous Type"
    publisher: MITRE
    url: https://cwe.mitre.org/data/definitions/434
    type: standards-body
    accessed: 2026-12-18
created: 2026-12-18
---

# File Upload and Download Security

File Upload and Download Security is an org-wide Setup page that controls two things: whether users may upload HTML-type files as attachments or document records, and how the browser treats each file type when someone opens it.[^s1] It is Salesforce's main declarative control over active content stored in the org, because the platform does not scan stored files for malicious content.[^s3]

## How it works

An admin with the Customize Application permission opens Setup, searches Quick Find for **File Upload and Download Security**, clicks **Edit**, adjusts the settings and saves.[^s1] The page holds a checkbox and a table of file types.[^s1]

The checkbox, **Don't allow HTML uploads as attachments or document records**, stops users from uploading the types the help article lists as risky: .html, .htt, .mht, .svg, .swf, .thtml and .xhtml.[^s1][^s2]

For each file type in the table, the admin picks one of three download behaviors:[^s1][^s2]

- **Download (recommended):** the file is always downloaded, whatever its type.[^s1]
- **Execute in Browser:** the file is displayed and run automatically when opened through a browser or HTTP request.[^s1]
- **Hybrid:** Salesforce Files are downloaded, while attachments and documents run in the browser.[^s1][^s2]

Forcing a download keeps an uploaded HTML or script file from running in the user's browser session on a Salesforce domain, which is the stored cross-site scripting path an attacker would use.[^s1][^s3] Separately, Salesforce always sends the `X-Content-Type-Options: nosniff` header and does not let customers turn it off, so browsers follow the declared Content-Type rather than guessing one from the file's bytes.[^s3]

## Limits and gotchas

- The HTML block does not touch files already in the org; when users open an existing HTML file, the browser asks them to open, save or cancel.[^s1][^s2]
- Email template attachments are not affected, so HTML attachments stay permitted there; on solutions, HTML attachments are never allowed, setting or not.[^s1][^s2]
- Salesforce advises against enabling the HTML block for orgs that use the partner portal, because it prevents customizing the portal's look.[^s1][^s2]
- The page covers only the listed types. The Secure Coding Guide says other file types can be restricted with custom Apex triggers on the related objects.[^s3]
- Nothing here scans for malware. Salesforce parses some types in an isolated environment for search and previews, and points customers to antivirus on their own endpoints.[^s3]

## When to use it (and when not)

Keep **Download** for every type unless a specific business need requires in-browser rendering, and turn on the HTML block unless you depend on the partner portal.[^s1] Treat the page as one layer, not a complete upload policy. OWASP recommends allowlisting extensions, validating file type without trusting the Content-Type header, generating server-side filenames, enforcing size limits and scanning with antivirus or content disarm tools.[^s4] MITRE's CWE-434 describes the underlying weakness: accepting dangerous file types that the environment then processes automatically.[^s5] CWE-434 also warns against relying only on MIME type or filename checks.[^s5] On Salesforce, the extra layers usually mean trigger-based extension checks, an AppExchange or endpoint malware scanner, and restricting who may upload at all.[^s3][^s4]

## Connections

This control sits under `kt:secure-coding`, because Salesforce's Secure Coding Guide is where the platform documents its file-upload posture and points admins to this Setup page.[^s3] It `mitigates` `kt:cross-site-scripting` by keeping uploaded active content from executing in the browser, and the general weakness `kt:unrestricted-file-upload` (CWE-434).[^s1][^s5] It applies to files, attachments and documents described in `kt:content-document-model`, to `kt:email-templates` (whose attachments are exempt), and to partner sites built on `kt:experience-cloud`.[^s1] It sits beside `kt:content-security-policy` as another browser-side defense that relies on response headers, such as the always-on `nosniff` header.[^s3] Uploads collected through the Flow `kt:file-upload-screen-component` become stored files too, so the same upload hygiene OWASP describes applies to them.[^s4]

## Sources
[^s1]: Salesforce Help, "Configure File Upload and Download Security Settings." https://help.salesforce.com/s/articleView?language=en_US&id=experience.admin_files_type_security.htm&type=5 (accessed 2026-12-18)
[^s2]: Salesforce, "Set Up Salesforce Files Sync" (implementation guide, PDF). https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_file_sync_impl_guide.pdf (accessed 2026-12-18)
[^s3]: Salesforce Developers, "Secure Coding Guide: Platform Security FAQs." https://developer.salesforce.com/docs/atlas.en-us.secure_coding_guide.meta/secure_coding_guide/secure_coding_platform_securityFAQs.htm (accessed 2026-12-18)
[^s4]: OWASP Cheat Sheet Series, "File Upload Cheat Sheet." https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html (accessed 2026-12-18)
[^s5]: MITRE, "CWE-434: Unrestricted Upload of File with Dangerous Type." https://cwe.mitre.org/data/definitions/434 (accessed 2026-12-18)
