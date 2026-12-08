---
id: kt:phishing
type: ExternalConcept
title: Phishing
aliases: [phishing attack, credential phishing, spear phishing, whaling, smishing, vishing]
domain: security-and-sharing
summary: >-
  A social-engineering attack in which a criminal poses as a trusted party in email, text, voice or web
  communication to steal credentials or sensitive data or to plant malware; for Salesforce orgs the main defences are
  user awareness, DMARC-protected mail domains and phishing-resistant MFA, which Salesforce now enforces for
  privileged users.
release: "Winter '27"
status: concept
broader: [kt:social-engineering]
related: [kt:email-spoofing, kt:lookalike-domains, kt:dmarc, kt:multi-factor-authentication, kt:security-keys, kt:passkeys]
relations:
  - {predicate: causes, object: kt:account-takeover}
sources:
  - id: s1
    title: "phishing (Glossary)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/phishing
    type: standards-body
    accessed: 2026-12-08
  - id: s2
    title: "Phishing Guidance: Stopping the Attack Cycle at Phase One"
    publisher: CISA, NSA, FBI and MS-ISAC
    url: https://media.defense.gov/2023/Oct/18/2003322402/-1/-1/1/CSI-PHISHING-GUIDANCE.PDF
    type: government
    accessed: 2026-12-08
  - id: s3
    title: "Improving Workplace Cybersecurity Awareness (Security Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/security_basics/security_basics_threats
    type: official-learning
    accessed: 2026-12-08
  - id: s4
    title: "Protect Yourself From Sophisticated Email Attacks (Cybersecurity Training for Executives)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/executive-security-awareness/protect-yourself-from-sophisticated-email-attacks
    type: official-learning
    accessed: 2026-12-08
  - id: s5
    title: "Prepare Your Org for Salesforce MFA Enforcement"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2026/prepare-your-org-for-salesforce-mfa-enforcement
    type: official-blog
    accessed: 2026-12-08
  - id: s6
    title: "Contact Security"
    publisher: Salesforce Security
    url: https://security.salesforce.com/contact/
    type: official-docs
    accessed: 2026-12-08
created: 2026-12-08
---

# Phishing

**Phishing** is the use of deceptive electronic communication to trick people into revealing sensitive information or taking a harmful action. NIST's glossary collects several definitions from its publications; the common thread is an attacker masquerading as a legitimate business or trusted person, usually by email or a counterfeit website, to obtain data such as passwords or account numbers.[^s1] NIST also describes it as a digital form of social engineering, and its authentication guidance treats luring a user to a counterfeit verifier or relying party as a phishing attack.[^s1] Salesforce's Trailhead security-awareness unit defines it the same way and notes that phishing and stolen credentials rank among the top threat vectors in breach reporting.[^s3]

## Variants

Phishing is named by channel and by target:

- **Email phishing** is the classic bulk form; **vishing** uses phone calls and **smishing** uses SMS messages.[^s3]
- **Spear phishing** is a tailored message aimed at a specific, often high-access person, built from information gathered about them.[^s3][^s4]
- **Whaling** is spear phishing aimed at C-suite executives; their assistants, family and friends can be targeted too.[^s4]
- **Business email compromise** impersonates an executive to get staff to wire money, divert payroll or buy gift cards.[^s4]

Trailhead adds that attackers often move a conversation from email to encrypted messaging apps, and that they rely on look-alike domains and forged display names to seem credible.[^s4]

## What attackers want

A joint October 2023 guide from CISA, NSA, the FBI and MS-ISAC frames phishing as the first phase of an intrusion with two goals: harvesting login credentials for initial access, and getting a user to run malware that enables persistence, privilege escalation or disruption.[^s2] For a cloud application such as Salesforce, the credential goal matters most, because a stolen username, password and approved second factor can give an attacker the same data access as the victim.[^s2][^s5]

## Defences

The joint guide splits mitigations by goal. Against credential theft it recommends user training, enabling DMARC on received mail and a reject policy on sent mail (with SPF and DKIM as the underlying checks), and FIDO- or PKI-based MFA, which it calls phishing-resistant.[^s2] It ranks SMS, voice and push MFA without number matching as weak, and asks organisations to give administrator and privileged accounts phishing-resistant MFA first.[^s2] Against malware it recommends blocking risky attachment types at the gateway, protective DNS, application allowlisting, blocking macros by default and limiting admin rights.[^s2]

Trailhead's cybersecurity material gives the user-side checklist: check the full sender address, ask whether the request makes sense, verify through a known channel rather than contact details in the message, distrust urgency and logos, inspect links and attachments, and report to the security team even after clicking.[^s4] It pairs that checklist with a call for technical controls that catch impersonation emails before users see them.[^s4]

## Phishing and Salesforce orgs

Salesforce's mid-2026 MFA enforcement is a direct response to phishing. The Admins blog explains that ordinary MFA, approving a prompt or typing a code, can be intercepted when a phishing site tricks the user into approving a fraudulent login.[^s5] Phishing-resistant methods bind the credential to the real site, so nothing is released to a mismatched domain.[^s5] From June 26, 2026, Salesforce enforces MFA for all direct UI logins and phishing-resistant MFA for privileged users, such as System Administrators and users with Modify All Data, View All Data, Customize Application or Author Apex.[^s5] Qualifying methods include physical FIDO2 security keys and built-in biometric authenticators, while Salesforce Authenticator push approvals count as standard, not phishing-resistant, MFA.[^s5] The post advises auditing privileged users, testing in a sandbox, registering two phishing-resistant methods and keeping a break-glass plan.[^s5]

Customers and users who receive a suspicious email claiming to be from Salesforce can report it to the Salesforce Security Team through the security site's contact page, which accepts reports of suspicious or unsolicited email and uses them to stop scammers.[^s6]

## Connections

Phishing sits under `kt:social-engineering`, the broader practice of manipulating trust, curiosity or fear.[^s1][^s3] Its delivery tricks include `kt:email-spoofing` of a real domain and registering `kt:lookalike-domains`; `kt:dmarc` counters the first but not the second.[^s2][^s4] It **causes** `kt:account-takeover` when harvested credentials are replayed.[^s2] The principal technical defence is `kt:multi-factor-authentication`, specifically its phishing-resistant forms, `kt:security-keys` and `kt:passkeys`, which Salesforce requires for privileged users.[^s5]

## Sources

[^s1]: NIST Computer Security Resource Center, "phishing (Glossary)". https://csrc.nist.gov/glossary/term/phishing (accessed 2026-12-08)
[^s2]: CISA, NSA, FBI and MS-ISAC, "Phishing Guidance: Stopping the Attack Cycle at Phase One". https://media.defense.gov/2023/Oct/18/2003322402/-1/-1/1/CSI-PHISHING-GUIDANCE.PDF (accessed 2026-12-08)
[^s3]: Trailhead, "Improving Workplace Cybersecurity Awareness (Security Basics)". https://trailhead.salesforce.com/content/learn/modules/security_basics/security_basics_threats (accessed 2026-12-08)
[^s4]: Trailhead, "Protect Yourself From Sophisticated Email Attacks (Cybersecurity Training for Executives)". https://trailhead.salesforce.com/content/learn/modules/executive-security-awareness/protect-yourself-from-sophisticated-email-attacks (accessed 2026-12-08)
[^s5]: Salesforce Admins Blog, "Prepare Your Org for Salesforce MFA Enforcement". https://admin.salesforce.com/blog/2026/prepare-your-org-for-salesforce-mfa-enforcement (accessed 2026-12-08)
[^s6]: Salesforce Security, "Contact Security". https://security.salesforce.com/contact/ (accessed 2026-12-08)
