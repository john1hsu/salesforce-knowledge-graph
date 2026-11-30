---
id: kt:hmac-based-one-time-password
type: ExternalConcept
title: HMAC-Based One-Time Password
aliases: [HOTP, RFC 4226, HOTP algorithm, event-based one-time password, counter-based OTP]
domain: identity
summary: >-
  The IETF algorithm (RFC 4226) that turns a shared secret and a synchronized 8-byte counter into a short
  numeric code via HMAC-SHA-1 and dynamic truncation; it is the foundation that TOTP extends with a time-based
  moving factor, and the reason the third-party authenticator codes Salesforce accepts for MFA work the way they do.
release: "Winter '27"
status: concept
broader: [kt:multi-factor-authentication]
related: [kt:nist-digital-identity-guidelines, kt:salesforce-authenticator, kt:identity-verification]
relations:
  - {predicate: enables, object: kt:time-based-one-time-password}
  - {predicate: mitigates, object: kt:account-takeover}
  - {predicate: contrastsWith, object: kt:security-keys}
  - {predicate: contrastsWith, object: kt:webauthn}
sources:
  - id: s1
    title: "RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc4226
    type: standards-body
    accessed: 2026-11-30
  - id: s2
    title: "RFC 6238: TOTP: Time-Based One-Time Password Algorithm"
    publisher: IETF / RFC Editor
    url: https://www.rfc-editor.org/rfc/rfc6238
    type: standards-body
    accessed: 2026-11-30
  - id: s3
    title: "NIST SP 800-63B-4: Authenticators"
    publisher: NIST
    url: https://pages.nist.gov/800-63-4/sp800-63b/authenticators
    type: standards-body
    accessed: 2026-11-30
  - id: s4
    title: "Multi-Factor Authentication for Salesforce"
    publisher: Salesforce Security
    url: https://security.salesforce.com/mfa
    type: official-docs
    accessed: 2026-11-30
created: 2026-11-30
---

# HMAC-Based One-Time Password

An HMAC-based one-time password (HOTP) is a short numeric code computed from a secret shared by an authenticator and a verifier plus a counter that both sides advance, so each code is used once and the next login needs the next value. The algorithm is RFC 4226, an Informational RFC published in December 2005 by authors from VeriSign, UCSD, Vasco, Gemplus and Aladdin, written as a joint effort of the Open AuTHentication (OATH) initiative.[^s1] HOTP matters to Salesforce practitioners mostly indirectly: it is the construction that the time-based TOTP algorithm reuses, and TOTP codes from apps such as Google Authenticator, Microsoft Authenticator and Authy are among the verification methods Salesforce accepts for multi-factor authentication.[^s2][^s4]

## How it works

The definition is compact: HOTP(K, C) equals Truncate(HMAC-SHA-1(K, C)), where K is the shared secret and C is an 8-byte counter called the moving factor, which must stay synchronized between the generator and the validator.[^s1] HMAC-SHA-1 yields a 20-byte value; **dynamic truncation** then reads the low-order 4 bits of the last byte as an offset, takes the four bytes starting there, and keeps their last 31 bits. That number modulo 10^Digit gives the displayed code.[^s1]

The RFC requires at least 6 digits, allows 7 or 8, and suggests 7 or more where security needs call for it.[^s1] The shared secret must be at least 128 bits, and 160 bits is recommended.[^s1] Because the counter, not a clock, is the moving factor, a code has no built-in expiry; the validator advances its counter after a successful check.[^s1]

## Resynchronization, throttling and security

A token's counter advances each time the user generates a code, even if the code is never submitted, so the two counters drift. The verifier therefore checks the submitted value against the next *s* counter values (the **look-ahead window**), and the RFC says *s* should be as low as possible.[^s1] A **throttling parameter** *T* makes the server refuse a user after *T* failed attempts, and the RFC recommends keeping it low.[^s1] The security analysis bounds an attacker's success at roughly s·v / 10^Digit, where *v* is the number of verification attempts, which is why a narrow window, few allowed attempts and more digits all help.[^s1] The protocol is required to support two-factor authentication, and the RFC also describes a bidirectional mode in which the server proves itself to the client.[^s1]

## Relationship to TOTP

RFC 6238 describes TOTP as an extension of HOTP that replaces the counter C with a value T derived from a time reference and a time step.[^s2] Its defaults are a 30-second step and a start time of zero, and unlike HOTP it may use HMAC-SHA-256 or HMAC-SHA-512.[^s2] The practical trade-off: counter-based codes need resynchronization logic but don't depend on clocks, while time-based codes expire on their own but need roughly aligned clocks.[^s1][^s2]

## Standards view and limits

NIST SP 800-63B-4 covers both styles as OTP authenticators: the nonce combined with the key may come from a clock or from a counter kept on the authenticator and verifier, and it must be long enough to be unique over the authenticator's lifetime.[^s3] NIST requires an approved block cipher or hash function, permits truncation to as few as six decimal digits, and requires verifiers to accept a given OTP only once while it is valid.[^s3] It also states plainly that OTP authentication is not phishing-resistant: a user can be tricked into typing a valid code into an attacker's page.[^s3]

## When it matters in Salesforce

Salesforce's MFA page describes accepted third-party apps as ones that generate time-based codes, not counter-based ones, so HOTP itself isn't the method an admin enables; understanding it explains code length, why codes are shared secrets, and why replay and rate limiting matter.[^s4][^s2] Where phishing is the main threat, Salesforce's list also includes WebAuthn or U2F security keys and built-in authenticators such as Windows Hello, Touch ID and Face ID.[^s4][^s3]

## Connections

HOTP sits under `kt:multi-factor-authentication` as the base algorithm for possession-based OTP codes.[^s1] It **enables** `kt:time-based-one-time-password`, which swaps the counter for a time step.[^s2] `kt:nist-digital-identity-guidelines` set the verifier rules (single use, approved cryptography, six-digit minimum) for both.[^s3] Like other second factors it **mitigates** `kt:account-takeover`, but it **contrasts with** `kt:security-keys` and `kt:webauthn`, which resist phishing where OTPs don't.[^s3][^s4] `kt:salesforce-authenticator` (push approvals) and `kt:identity-verification` are the Salesforce surfaces where a second factor is offered and requested.[^s4]

## Sources

[^s1]: IETF / RFC Editor, "RFC 4226: HOTP: An HMAC-Based One-Time Password Algorithm". https://www.rfc-editor.org/rfc/rfc4226 (accessed 2026-11-30)
[^s2]: IETF / RFC Editor, "RFC 6238: TOTP: Time-Based One-Time Password Algorithm". https://www.rfc-editor.org/rfc/rfc6238 (accessed 2026-11-30)
[^s3]: NIST, "SP 800-63B-4: Authenticators". https://pages.nist.gov/800-63-4/sp800-63b/authenticators (accessed 2026-11-30)
[^s4]: Salesforce Security, "Multi-Factor Authentication for Salesforce". https://security.salesforce.com/mfa (accessed 2026-11-30)
