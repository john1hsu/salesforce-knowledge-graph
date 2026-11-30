---
id: kt:client-to-authenticator-protocol
type: ExternalConcept
title: Client to Authenticator Protocol (CTAP)
aliases: [CTAP, CTAP2, CTAP1, FIDO CTAP, FIDO Client to Authenticator Protocol]
domain: identity
summary: >-
  The FIDO Alliance's application-layer protocol, with USB, NFC and Bluetooth transport bindings, that lets a client
  or platform talk to a roaming authenticator such as a security key; paired with W3C WebAuthn it forms FIDO2, and
  its CTAP1 profile is the renamed FIDO U2F protocol.
release: "Winter '27"
status: concept
broader: [kt:multi-factor-authentication]
related: [kt:passkeys, kt:identity-verification, kt:salesforce-identity]
relations:
  - {predicate: integratesWith, object: kt:webauthn}
  - {predicate: consumedBy, object: kt:security-keys}
  - {predicate: replaces, object: kt:fido-u2f}
  - {predicate: mitigates, object: kt:account-takeover}
sources:
  - id: s1
    title: "Client to Authenticator Protocol (CTAP), Proposed Standard, July 14, 2025 (v2.2)"
    publisher: FIDO Alliance
    url: https://fidoalliance.org/specs/fido-v2.2-ps-20250714/fido-client-to-authenticator-protocol-v2.2-ps-20250714.html
    type: standards-body
    accessed: 2026-11-30
  - id: s2
    title: "FIDO User Authentication Specifications"
    publisher: FIDO Alliance
    url: https://fidoalliance.org/specifications/
    type: standards-body
    accessed: 2026-11-30
  - id: s3
    title: "Client to Authenticator Protocol (CTAP), Review Draft, October 23, 2025 (v2.3)"
    publisher: FIDO Alliance
    url: https://fidoalliance.org/specs/fido-v2.3-rd-20251023/fido-client-to-authenticator-protocol-v2.3-rd-20251023.pdf
    type: standards-body
    accessed: 2026-11-30
  - id: s4
    title: "FIDO Alliance and W3C Achieve Major Standards Milestone in Global Effort Towards Simpler, Stronger Authentication on the Web"
    publisher: FIDO Alliance
    url: https://fidoalliance.org/fido-alliance-and-w3c-achieve-major-standards-milestone-in-global-effort-towards-simpler-stronger-authentication-on-the-web/
    type: standards-body
    accessed: 2026-11-30
  - id: s5
    title: "Register a Security Key as an Identity Verification Method for Salesforce Orgs"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=xcloud.security_u2f_register_security_key.htm&type=5
    type: official-docs
    accessed: 2026-11-30
created: 2026-11-30
---

# Client to Authenticator Protocol (CTAP)

The Client to Authenticator Protocol (CTAP) is a FIDO Alliance specification that defines an application-layer protocol for communication between a roaming authenticator, such as a USB or NFC security key, and another client or platform, together with bindings of that protocol onto concrete transports.[^s1] The FIDO Alliance lists CTAP as one of its three specification families alongside U2F and UAF, describes it as complementary to the W3C Web Authentication (WebAuthn) specification, and calls the combination of the two FIDO2.[^s2] For Salesforce practitioners, CTAP is the plumbing underneath every hardware security key a user registers for multi-factor authentication: WebAuthn is what the browser exposes to Salesforce, and CTAP is how the browser reaches the key.[^s2][^s5]

## Versions: CTAP1 and CTAP2

The specification defines two protocol families. CTAP1 is the former FIDO U2F raw-message protocol, sometimes called CTAP 1.2 or U2F 1.2; the FIDO Alliance states that U2F has been relabeled as CTAP1.[^s1][^s2] CTAP2 is the newer protocol whose messages are encoded in a canonical form of CBOR, and authenticators that speak it are also known as FIDO2 or WebAuthn authenticators.[^s1] The CTAP document supersedes the older U2F HID, NFC, Bluetooth and raw-message specifications, and recommends that CTAP2 authenticators also implement CTAP1 so older relying parties keep working.[^s1]

Version 2.2 became a Proposed Standard on 14 July 2025, replacing the 2.1 Proposed Standard from 2021.[^s1] A 2.3 Review Draft dated 23 October 2025 is intended to become the next Proposed Standard but is explicitly not meant as a basis for implementations yet; among visible changes it adds a "long touch for reset" option and extends the hybrid transport with WebSocket and Bluetooth Low Energy data channels.[^s3]

## How it works

CTAP2 exposes an authenticator API of numbered commands. The core pair is authenticatorMakeCredential, which creates a new key pair for a relying party (the WebAuthn registration ceremony), and authenticatorGetAssertion, which signs a challenge with an existing credential (the authentication ceremony). Supporting commands include authenticatorGetInfo for capability discovery, authenticatorClientPIN for PIN and user-verification tokens, authenticatorReset, credential management, biometric enrollment, large-blob storage and authenticator configuration.[^s1]

User verification is negotiated through PIN/UV auth protocols One and Two, which let the platform obtain a scoped pinUvAuthToken after the user enters a PIN or passes a built-in biometric check; the older standalone "uv" option is deprecated from CTAP 2.1 in favor of this token mechanism.[^s1] Discoverable (resident) credentials, which are stored on the authenticator itself and enable username-less sign-in, are requested with the "rk" option, which defaults to false.[^s1] The specification also defines extensions such as credProtect, hmac-secret, largeBlob and minPinLength.[^s1]

## Transports

Both CTAP1 and CTAP2 share transport bindings for USB HID, NFC and Bluetooth Low Energy.[^s1] CTAP 2.2 also defines hybrid transports, covering QR-initiated and state-assisted transactions.[^s1] When the FIDO Alliance announced WebAuthn's progress toward W3C standardization in April 2018, it framed CTAP as the piece that lets an external authenticator such as a security key or phone communicate with the user's device over USB, Bluetooth or NFC.[^s4]

## CTAP in Salesforce

Salesforce accepts security keys that support WebAuthn (FIDO2) or U2F as an identity verification method, which in CTAP terms means keys speaking CTAP2 or CTAP1.[^s5] Users register a key from their personal settings by clicking Register next to the Security Key (U2F or WebAuthn) field, logging in again, inserting the key and touching its button; the option appears only after an admin enables security keys, and Salesforce emails the user whenever a new verification method is added.[^s5] Salesforce notes that a security key is not a biometric device even when a touch is required.[^s5] Admins rarely configure anything CTAP-specific: browser support, PIN prompts and transport choice are handled by the browser and operating system, so CTAP mostly matters when troubleshooting why a particular key, PIN or NFC tap fails.

## Connections

CTAP sits under **multi-factor authentication** and **integrates with WebAuthn**: WebAuthn is the browser-to-relying-party API, CTAP the client-to-authenticator half of FIDO2.[^s2] It is **consumed by security keys**, Salesforce's roaming-authenticator verification method, and its CTAP1 profile **replaces FIDO U2F** as a name and a set of superseded transport specs.[^s1][^s5] Because the key signs only for the origin-bound relying party, it helps **mitigate account takeover** via phishing.[^s2] **Passkeys**, **identity verification** settings and **Salesforce Identity** are related nodes for platform authenticators and admin enablement.[^s5]

## Sources

[^s1]: FIDO Alliance, "Client to Authenticator Protocol (CTAP), Proposed Standard, July 14, 2025 (v2.2)". https://fidoalliance.org/specs/fido-v2.2-ps-20250714/fido-client-to-authenticator-protocol-v2.2-ps-20250714.html (accessed 2026-11-30)
[^s2]: FIDO Alliance, "FIDO User Authentication Specifications". https://fidoalliance.org/specifications/ (accessed 2026-11-30)
[^s3]: FIDO Alliance, "Client to Authenticator Protocol (CTAP), Review Draft, October 23, 2025 (v2.3)". https://fidoalliance.org/specs/fido-v2.3-rd-20251023/fido-client-to-authenticator-protocol-v2.3-rd-20251023.pdf (accessed 2026-11-30)
[^s4]: FIDO Alliance, "FIDO Alliance and W3C Achieve Major Standards Milestone in Global Effort Towards Simpler, Stronger Authentication on the Web". https://fidoalliance.org/fido-alliance-and-w3c-achieve-major-standards-milestone-in-global-effort-towards-simpler-stronger-authentication-on-the-web/ (accessed 2026-11-30)
[^s5]: Salesforce Help, "Register a Security Key as an Identity Verification Method for Salesforce Orgs". https://help.salesforce.com/s/articleView?id=xcloud.security_u2f_register_security_key.htm&type=5 (accessed 2026-11-30)
