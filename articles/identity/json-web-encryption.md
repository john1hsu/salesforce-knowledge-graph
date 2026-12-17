---
id: kt:json-web-encryption
type: ExternalConcept
title: JSON Web Encryption
aliases: [JWE, RFC 7516, JWE Compact Serialization, encrypted JWT]
domain: identity
summary: >-
  The IETF standard (RFC 7516) for encrypting and integrity-protecting content in JSON-based structures; it keeps
  token claims confidential, and Salesforce Apex reads and writes it through the Crypto class using ECDH-ES key
  agreement with AES Key Wrap.
release: "Winter '27"
status: concept
broader: [kt:integration-security, kt:cryptography]
related: [kt:openid-connect, kt:transport-layer-security, kt:anypoint-api-manager]
relations:
  - {predicate: consumedBy, object: kt:json-web-token}
  - {predicate: consumedBy, object: kt:apex-crypto-class}
  - {predicate: contrastsWith, object: kt:json-web-signature}
  - {predicate: contrastsWith, object: kt:shield-platform-encryption}
sources:
  - id: s1
    title: "RFC 7516: JSON Web Encryption (JWE)"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc7516.html
    type: standards-body
    accessed: 2026-12-17
  - id: s2
    title: "RFC 7518: JSON Web Algorithms (JWA)"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc7518.html
    type: standards-body
    accessed: 2026-12-17
  - id: s3
    title: "RFC 8725: JSON Web Token Best Current Practices"
    publisher: IETF / RFC Editor
    url: https://rfc-editor.org/rfc/rfc8725.html
    type: standards-body
    accessed: 2026-12-17
  - id: s4
    title: "RFC 7519: JSON Web Token (JWT)"
    publisher: IETF
    url: https://datatracker.ietf.org/doc/html/rfc7519.html
    type: standards-body
    accessed: 2026-12-17
  - id: s5
    title: "Apex Reference Guide: Crypto Class"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-classes-restful-crypto.html
    type: official-docs
    accessed: 2026-12-17
  - id: s6
    title: "OAuth 2.0 JWE access token enforcement - API Policy (Anypoint Exchange)"
    publisher: MuleSoft
    url: https://anypoint.mulesoft.com/exchange/68ef9520-24e9-4cf2-b2f5-620025690913/oauth-20-jwe-access-token-enforcement--api-policy/
    type: official-docs
    accessed: 2026-12-17
created: 2026-12-17
---

# JSON Web Encryption

JSON Web Encryption (JWE) is the IETF format for content that must stay confidential as well as untampered. RFC 7516, a Standards Track document by Jones and Hildebrand from May 2015, defines it as a structure carrying an encrypted and integrity-protected message.[^s1] Only a holder of the right key can read it. Salesforce developers meet JWE mainly when an outside identity provider or API returns encrypted tokens: the Apex reference gives ID tokens from Singpass and Corppass as its example.[^s5]

## How it works

JWE uses two layers. A symmetric **content encryption key** (CEK) encrypts the plaintext with an authenticated encryption algorithm, producing ciphertext and an authentication tag; a separate key management step gets the CEK to the recipient.[^s1] Two header parameters name the choices: `alg` says how the CEK is encrypted or determined, and `enc` names the content encryption algorithm.[^s1]

The **compact serialization** has five dot-separated base64url parts:[^s1]

1. Protected header
2. Encrypted key
3. Initialization vector (IV)
4. Ciphertext
5. Authentication tag

The encoded protected header is also fed in as additional authenticated data, so it is readable but cannot be altered unnoticed.[^s1] The compact form serves one recipient. A JSON serialization can address several, each with its own encrypted key, over a single ciphertext.[^s1]

## Key management and algorithms

RFC 7516 defines five ways to handle the CEK:[^s1]

- **Key encryption**: an asymmetric algorithm, such as `RSA-OAEP`, encrypts the CEK to the recipient.[^s1][^s2]
- **Key wrapping**: a symmetric wrapping algorithm, such as `A256KW`, encrypts the CEK.[^s1][^s2]
- **Direct key agreement**: `ECDH-ES` output becomes the CEK itself, so the encrypted key part is empty.[^s1][^s2]
- **Key agreement with key wrapping**: an agreed key wraps the CEK, as in `ECDH-ES+A256KW`.[^s1][^s2]
- **Direct encryption**: `dir` uses a pre-shared symmetric key as the CEK, again leaving the encrypted key part empty.[^s1][^s2]

For content, RFC 7518 makes `A128CBC-HS256` and `A256CBC-HS512` Required, `A128GCM` and `A256GCM` Recommended, and the 192-bit variants Optional.[^s2] RSA keys must be at least 2048 bits, and each ECDH-ES operation needs a new ephemeral public key, sent in the `epk` header.[^s2]

## In Salesforce

The Apex `Crypto` class covers one family: `ECDH-ES` with `A128KW`, `A192KW` or `A256KW`, combined with any of the six GCM or CBC-HMAC `enc` values.[^s5] The reference documents no RSA-OAEP or `dir` option for JWE, so agree on algorithms with the partner before building.[^s5]

- **Reading**: `parseJwe` splits a compact token into a `System.JweToken`, whose getters supply the arguments for the nine-argument `decrypt`. For OAuth and OpenID Connect the decrypted plaintext is typically a JWS.[^s5]
- **Writing**: the JWE overload of `encrypt` returns a compact token, but the caller supplies the recipient's public key, an ephemeral key pair from `generateKeyPair`, a CEK from `generateAesKey` and an IV.[^s5]
- **Key formats**: private keys are PKCS#8 DER and public keys are X.509 DER, so keys a partner publishes in another format need converting first.[^s5]

On the MuleSoft side, a 2017 Anypoint Exchange policy shows the gateway pattern: it decrypts a `dir` JWE with a shared AES key, verifies the nested signature against a JWKS URL, then checks claims. That version is marked deprecated.[^s6]

## Limits and gotchas

- Apex rejects JWE tokens larger than 1,048,576 bytes, and raises an error if the compact string does not have five parts.[^s5]
- Apex does not accept extra additional authenticated data when producing compact serialization; pass an empty value to `encrypt`.[^s5]
- The ephemeral key's curve must match the curve of the recipient's public key, or Apex raises an error.[^s5]
- Never reuse an IV with the same AES-GCM key. RFC 7518 also requires a 96-bit IV and caps a key at 2^32 GCM uses.[^s2]
- Header contents are not encrypted. Claims copied there for routing should be only those that are safe to expose.[^s4]
- Decrypting is not enough for a nested token: some libraries skip the inner signature, yet every cryptographic operation must be validated.[^s3]
- Avoid RSA-PKCS1 v1.5 encryption in favour of OAEP, and do not compress data before encrypting it, because length can leak information.[^s3]
- Recipients should report all decryption formatting errors identically, so that they do not become an oracle for attackers.[^s1]

## When to use it (and when not)

Use JWE when claims pass through parties that should not read them, such as a browser or an intermediary, or when a provider mandates it. If the receiver only needs to know who issued a token and that it is intact, a signature is simpler; support for encrypted JWTs is optional in RFC 7519, so not every library handles them.[^s4] When both are needed, sign first and then encrypt the result, which hides the signature and stops it being stripped.[^s4] The outer header must then carry `cty` set to `JWT`.[^s4]

## Connections

JWE is an **integration security** standard that applies **cryptography** to individual messages. It is consumed by **JSON Web Token**, whose claims can be the plaintext of a JWE, and by the **Apex Crypto class**, which implements part of it.[^s4][^s5] It contrasts with **JSON Web Signature**, which has three compact parts rather than five and does not hide its payload.[^s1] It also contrasts with **Shield Platform Encryption**, which protects stored data, not tokens in transit. Encrypted ID tokens link it to **OpenID Connect**.[^s5] **Transport Layer Security** protects only the connection. Policies like the MuleSoft example are applied through **Anypoint API Manager**.[^s6]

## Sources

[^s1]: IETF / RFC Editor, "RFC 7516: JSON Web Encryption (JWE)". https://rfc-editor.org/rfc/rfc7516.html (accessed 2026-12-17)
[^s2]: IETF / RFC Editor, "RFC 7518: JSON Web Algorithms (JWA)". https://rfc-editor.org/rfc/rfc7518.html (accessed 2026-12-17)
[^s3]: IETF / RFC Editor, "RFC 8725: JSON Web Token Best Current Practices". https://rfc-editor.org/rfc/rfc8725.html (accessed 2026-12-17)
[^s4]: IETF, "RFC 7519: JSON Web Token (JWT)". https://datatracker.ietf.org/doc/html/rfc7519.html (accessed 2026-12-17)
[^s5]: Salesforce Developers, "Apex Reference Guide: Crypto Class". https://developer.salesforce.com/docs/platform/apex-ref/references/apex-ref/apex-classes-restful-crypto.html (accessed 2026-12-17)
[^s6]: MuleSoft, "OAuth 2.0 JWE access token enforcement - API Policy" (Anypoint Exchange). https://anypoint.mulesoft.com/exchange/68ef9520-24e9-4cf2-b2f5-620025690913/oauth-20-jwe-access-token-enforcement--api-policy/ (accessed 2026-12-17)
