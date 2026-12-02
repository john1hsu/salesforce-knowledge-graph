---
id: kt:xacml
type: ExternalConcept
title: XACML
aliases: [eXtensible Access Control Markup Language, XACML 3.0, OASIS XACML]
domain: security-and-sharing
summary: >-
  The OASIS standard for expressing and evaluating attribute-based authorization policies, made up of an XML policy
  language, a request/response protocol and a reference architecture of policy administration, decision,
  enforcement and information points.
release: "Winter '27"
status: concept
broader: [kt:access-control-models]
related: [kt:role-based-access-control, kt:data-360-access-policies, kt:principle-of-least-privilege]
relations:
  - {predicate: implements, object: kt:attribute-based-access-control}
  - {predicate: alternativeTo, object: kt:next-generation-access-control}
sources:
  - id: s1
    title: "eXtensible Access Control Markup Language (XACML) Version 3.0 Plus Errata 01"
    publisher: OASIS
    url: https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-en.html
    type: standards-body
    accessed: 2026-12-02
  - id: s2
    title: "JSON Profile of XACML 3.0 Version 1.1"
    publisher: OASIS
    url: https://docs.oasis-open.org/xacml/xacml-json-http/v1.1/xacml-json-http-v1.1.html
    type: standards-body
    accessed: 2026-12-02
  - id: s3
    title: "NIST SP 800-178: A Comparison of Attribute Based Access Control (ABAC) Standards for Data Service Applications"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-178.pdf
    type: standards-body
    accessed: 2026-12-02
  - id: s4
    title: "SP 800-178 (final) publication page"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/pubs/sp/800/178/final
    type: standards-body
    accessed: 2026-12-02
  - id: s5
    title: "OASIS ACAL [XACML] Technical Committee"
    publisher: OASIS
    url: https://www.oasis-open.org/committees/xacml
    type: standards-body
    accessed: 2026-12-02
  - id: s6
    title: "Data 360 Data Governance Strategies: Set Up Your Policy Frameworks (Trailhead)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/set-up-your-policy-frameworks
    type: official-learning
    accessed: 2026-12-02
created: 2026-12-02
---

# XACML

The eXtensible Access Control Markup Language (XACML) is an OASIS standard for writing authorization policies and asking a policy engine whether a request should be allowed. It bundles three things: an XML-based policy language built from rules, policies and policy sets over subject, resource, action and environment attributes; a request/response protocol for asking for and returning decisions; and a reference architecture describing which component does what.[^s3] OASIS published the first version in 2003, and the current version, XACML 3.0, dates from 2013.[^s3] The text in force today is XACML 3.0 with Approved Errata 01, an OASIS Standard edition dated 12 July 2017 and edited by Erik Rissanen of Axiomatics.[^s1]

## Policy language

XACML policies nest in three levels.[^s1] A **Rule** has a target, an effect and a condition, and may carry obligations or advice. A **Policy** groups rules under a rule-combining algorithm, and a **PolicySet** groups policies or other policy sets under a policy-combining algorithm.[^s1] The effect of a rule is either Permit or Deny. A target narrows which requests a rule, policy or set applies to; when a rule omits it, the rule inherits the target of its enclosing policy.[^s1]

Because several rules can match one request, combining algorithms settle disagreements. The standard defines deny-overrides, permit-overrides, their ordered variants, first-applicable, only-one-applicable, deny-unless-permit and permit-unless-deny, plus legacy versions kept for compatibility.[^s1] A decision comes back as Permit, Deny, NotApplicable (no policy applied) or Indeterminate (evaluation failed), optionally with obligations, which the enforcing component must carry out, and advice, which it may ignore.[^s1] XACML 3.0 deliberately defines no standard obligations, leaving their meaning to each deployment.[^s1]

## Reference architecture

The specification names five actors, and these names have become the common vocabulary for externalized authorization.[^s1]

- **Policy Administration Point (PAP)**: where policies and policy sets are created and managed.[^s1]
- **Policy Enforcement Point (PEP)**: sits in front of the resource, sends decision requests and enforces the answers.[^s1]
- **Policy Decision Point (PDP)**: evaluates the applicable policy and renders an authorization decision.[^s1]
- **Policy Information Point (PIP)**: a source of attribute values, such as a directory or HR system.[^s1]
- **Context handler**: translates native requests into XACML form and asks PIPs for missing attributes.[^s1]

The core standard specifies XML, but OASIS also publishes a JSON Profile of XACML 3.0; version 1.1 became an OASIS Standard on 20 June 2019. It gives PEPs and PDPs a JSON interface that reuses the core request and response structure.[^s2] The profile insists the JSON carry all decision information, so a transport must not reduce a Deny to an HTTP status such as 401.[^s2]

## Limits and gotchas

NIST's SP 800-178, published in October 2016 by David Ferraiolo, Ramaswamy Chandramouli, Vincent Hu and Richard Kuhn, compares XACML with the Next Generation Access Control (NGAC) standard on five criteria.[^s4] Its findings are a practical list of XACML trade-offs:[^s3]

- XACML only partly separates policy from proprietary operating environments, whereas NGAC comes close to full separation.[^s3]
- The PDP loads policies into memory, and evaluation cost grows with the number of policies it must consider.[^s3]
- XACML has no notion of administrative operations; policies are managed through a PAP with its own interface, and delegation is only partial.[^s3]
- Discretionary (owner-controlled) access needs extra owner metadata on each resource, and per-user policy review is hard to do efficiently.[^s3]

On the other hand, XACML can use environment attributes such as time or location, which NGAC does not consider.[^s3] Teams adopting XACML should also watch the standards track: in August 2026 the OASIS technical committee was renamed ACAL (Attribute-Centric Authorization Language), positioned as XACML's successor with XML, JSON and YAML representations, although XACML 3.0 Plus Errata 01 remains the latest approved OASIS Standard.[^s5]

## Connections

XACML sits under `kt:access-control-models` and **implements** `kt:attribute-based-access-control`: its policy language evaluates rules over subject, resource, action and environment attributes rather than fixed identities.[^s3] NIST treats `kt:next-generation-access-control` as the main **alternative** ABAC standard, with a different way of specifying and enforcing policy.[^s4] Because XACML rules can test any subject attribute, a user's role can be one input among several rather than the whole decision, which relates it to `kt:role-based-access-control`.[^s3] Salesforce does not expose XACML itself, but `kt:data-360-access-policies` follow the same pattern: Trailhead describes Data 360 governance as ABAC that compares user attributes such as department with data tags and classifications, applied at object, field and record level.[^s6] Like XACML's deny-overrides algorithm, Data 360 resolves conflicts by letting a deny policy beat an allow policy, a conservative default that supports the `kt:principle-of-least-privilege`.[^s6]

## Sources

[^s1]: OASIS, "eXtensible Access Control Markup Language (XACML) Version 3.0 Plus Errata 01". https://docs.oasis-open.org/xacml/3.0/xacml-3.0-core-spec-en.html (accessed 2026-12-02)
[^s2]: OASIS, "JSON Profile of XACML 3.0 Version 1.1". https://docs.oasis-open.org/xacml/xacml-json-http/v1.1/xacml-json-http-v1.1.html (accessed 2026-12-02)
[^s3]: NIST, "SP 800-178: A Comparison of Attribute Based Access Control (ABAC) Standards for Data Service Applications: XACML and NGAC". https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-178.pdf (accessed 2026-12-02)
[^s4]: NIST CSRC, "SP 800-178 (final)". https://csrc.nist.gov/pubs/sp/800/178/final (accessed 2026-12-02)
[^s5]: OASIS, "OASIS ACAL [XACML] TC". https://www.oasis-open.org/committees/xacml (accessed 2026-12-02)
[^s6]: Salesforce Trailhead, "Set Up Your Policy Frameworks". https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/set-up-your-policy-frameworks (accessed 2026-12-02)
