---
id: kt:social-engineering
type: ExternalConcept
title: Social Engineering
aliases: [social engineering attack, human hacking, pretexting]
domain: security-and-sharing
summary: >-
  The manipulation of people, rather than software, into revealing credentials or sensitive data, granting access
  or committing fraud; phishing, vishing, pretexting, tailgating and quid pro quo are its common forms, and in
  Salesforce orgs it has been used to trick staff into authorising malicious connected apps that exfiltrate data.
release: "Winter '27"
status: concept
broader: [kt:information-security]
related: [kt:phishing, kt:multi-factor-authentication, kt:principle-of-least-privilege, kt:login-ip-ranges-and-trusted-ip-ranges, kt:event-monitoring]
relations:
  - {predicate: causes, object: kt:account-takeover}
  - {predicate: dependsOn, object: kt:connected-apps}
sources:
  - id: s1
    title: "social engineering (Glossary)"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/glossary/term/social_engineering
    type: standards-body
    accessed: 2026-12-10
  - id: s2
    title: "Identify Threat Actor Tactics (Cybersecurity Threats and Threat Actors)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/cybersecurity-threats-and-threat-actors/identify-threat-actor-tactics
    type: official-learning
    accessed: 2026-12-10
  - id: s3
    title: "Improving Workplace Cybersecurity Awareness (Security Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/security_basics/security_basics_threats
    type: official-learning
    accessed: 2026-12-10
  - id: s4
    title: "Protect Your Salesforce Environment from Social Engineering Threats"
    publisher: Salesforce Security (Salesforce blog)
    url: https://www.salesforce.com/blog/protect-against-social-engineering/
    type: official-blog
    accessed: 2026-12-10
created: 2026-12-10
---

# Social Engineering

**Social engineering** is the attack technique of deceiving a person, rather than breaking a system, so that they hand over something an attacker can use. NIST's glossary gathers three definitions from its publications: tricking someone into revealing information such as a password that can be used against systems or networks, and, in its digital identity guidance, deceiving an individual into revealing sensitive information, granting unauthorised access or committing fraud by gaining their confidence and trust.[^s1] Trailhead calls it the art of manipulating people into handing over valuable information, and explains why attackers favour it: exploiting ordinary human trust is easier than finding a flaw in software.[^s2]

## The levers attackers pull

Salesforce's security-awareness training frames social engineering as the deliberate exploitation of normal human feelings. It names six: fear, trust, morality, reward, conformity and curiosity, and pairs each with a sample lure, such as an urgent threat of account closure or an unexpected prize.[^s3] Most attacks combine an emotional trigger with a plausible identity, for example a caller posing as IT support or an email that copies a familiar brand, so that the target acts before checking.[^s2][^s3]

## Common forms

Trailhead groups the techniques by channel and by method:[^s2][^s3]

- **Phishing** uses deceptive messages; variants include spear phishing, whaling, clone phishing and pharming.[^s2]
- **Vishing** uses phone calls and **smishing** uses SMS, both posing as a trusted entity.[^s2][^s3]
- **Pretexting** invents a story, often impersonating an authority figure or a colleague who needs the information for a task.[^s2]
- **Quid pro quo** offers something of value in exchange for information or access.[^s2]
- **Tailgating** follows a badge holder into a secured space, or talks them into holding the door.[^s2][^s3]
- **Shoulder surfing, eavesdropping and dumpster diving** collect information people expose without noticing.[^s2][^s3]
- **Rogue devices**, such as a planted USB drive or wireless router, turn curiosity or carelessness into a foothold.[^s3]

The same training cites breach reporting showing that phishing and stolen credentials remain among the top threat vectors, which is why social engineering is usually the first step of an intrusion rather than the whole attack.[^s2][^s3]

## Social engineering against Salesforce orgs

In March 2025 Salesforce Security described a campaign aimed at its customers. Attackers phoned employees and third-party support staff while impersonating an IT support team, then steered them to phishing pages that captured credentials and MFA codes.[^s4] In a second pattern the caller talked the victim through the connected-app setup page so that they authorised an attacker-controlled app, sometimes a modified copy of Data Loader under a different name or branding, which the attackers then used to pull data out of the org.[^s4] Salesforce stressed that these attacks abused user trust rather than a vulnerability in the platform.[^s4]

## Defences

Because the target is a person, defences mix awareness with controls that limit what a fooled user can give away. Salesforce's guidance for this threat recommends:[^s4]

- Restricting login IP ranges and setting trusted IP ranges at org and profile level.[^s4]
- Applying least privilege: reviewing users who combine Customize Application with Modify All Data or Manage Connected Apps, and granting rights through permission sets rather than broad profiles.[^s4]
- Restricting API access through connected apps, allowlisting known-safe apps and limiting who can use Data Loader.[^s4]
- Keeping MFA on for every login, since a password alone is not enough.[^s4]
- Using Shield's Event Monitoring, threat detection and transaction security policies to spot unusual access and exports.[^s4]
- Registering a security contact and keeping a current System Administrator on record so Salesforce can reach the org.[^s4]

On the human side, Trailhead's awareness modules teach staff to recognise the emotional levers above and to pause before acting on unexpected requests, especially those that arrive by phone or text and ask for credentials or setup changes.[^s2][^s3]

## Connections

Social engineering is a branch of `kt:information-security` focused on people rather than technology.[^s1] `kt:phishing` is its most common digital form and links back to this node as its broader concept.[^s2] A successful attack **causes** `kt:account-takeover` when stolen credentials or tokens are replayed.[^s4] The Salesforce-specific campaign **depends on** `kt:connected-apps`, because authorising a rogue app is how data left the org.[^s4] Related controls are `kt:multi-factor-authentication`, `kt:principle-of-least-privilege`, `kt:login-ip-ranges-and-trusted-ip-ranges` and `kt:event-monitoring`, each of which narrows what a deceived user can expose.[^s4]

## Sources

[^s1]: NIST Computer Security Resource Center, "social engineering (Glossary)". https://csrc.nist.gov/glossary/term/social_engineering (accessed 2026-12-10)
[^s2]: Trailhead, "Identify Threat Actor Tactics (Cybersecurity Threats and Threat Actors)". https://trailhead.salesforce.com/content/learn/modules/cybersecurity-threats-and-threat-actors/identify-threat-actor-tactics (accessed 2026-12-10)
[^s3]: Trailhead, "Improving Workplace Cybersecurity Awareness (Security Basics)". https://trailhead.salesforce.com/content/learn/modules/security_basics/security_basics_threats (accessed 2026-12-10)
[^s4]: Salesforce Security, "Protect Your Salesforce Environment from Social Engineering Threats". https://www.salesforce.com/blog/protect-against-social-engineering/ (accessed 2026-12-10)
