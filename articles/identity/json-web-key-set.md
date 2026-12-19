---
id: kt:json-web-key-set
type: ExternalConcept
title: JSON Web Key Set
aliases: [JWKS, JWK Set, JSON Web Key, JWK, RFC 7517, jwks_uri]
domain: identity
summary: >-
  The IETF format (RFC 7517) for publishing cryptographic keys as JSON: a JWK Set is an object whose "keys"
  array holds JSON Web Keys. Salesforce publishes its login public keys at /id/keys, and B2C Commerce SLAS
  exposes a JWKS endpoint so APIs can verify tokens by matching the token's kid.
release: "Winter '27"
status: concept
broader: [kt:integration-security, kt:json-web-token]
related: [kt:json-web-signature, kt:json-web-encryption, kt:openid-connect, kt:certificate-and-key-management, kt:jwt-bearer-flow]
relations:
  - {predicate: consumedBy, object: kt:openid-connect}
  - {predicate: consumedBy, object: kt:shopper-login-and-api-access-service}
  - {predicate: consumedBy, object: kt:json-web-signature}
sources:
  - id: s1
    title: "RFC 7517: JSON Web Key (JWK)"
    publisher: IETF
    url: https://datatracker.ietf.org/doc/html/rfc7517
    type: standards-body
    accessed: 2026-12-19
  - id: s2
    title: "OpenID Connect Discovery 1.0 (incorporating errata set 2)"
    publisher: OpenID Foundation
    url: https://openid.net/specs/openid-connect-discovery-1_0-35.txt
    type: standards-body
    accessed: 2026-12-19
  - id: s3
    title: "Salesforce OpenID Provider Configuration (login.salesforce.com)"
    publisher: Salesforce
    url: https://login.salesforce.com/.well-known/openid-configuration
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "Validate SLAS JWTs"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/commerce/commerce-solutions/guide/slas-validate-jwt-with-jwks.html
    type: official-docs
    accessed: 2026-12-19
created: 2026-12-19
---

# JSON Web Key Set

A JSON Web Key (JWK) is a JSON object that represents one cryptographic key, and a JWK Set is a JSON object that represents a group of them. RFC 7517, a Standards Track document from the IETF JOSE working group written by Michael B. Jones, was published in May 2015.[^s1] The set's one mandatory member is `keys`, an array of JWKs; by default the order of that array implies no preference.[^s1] In practice a JWKS is how an identity provider or token issuer publishes its *public* verification keys so that anyone who receives a signed token can check it without a shared secret.[^s1][^s2]

## Anatomy of a key

Every JWK needs a `kty` (key type) parameter that names the family, such as `RSA` or `EC`; the remaining members carry the key material and metadata.[^s1] The common optional parameters are:

- `use`: the intended purpose of a public key, either `sig` (signature) or `enc` (encryption).[^s1]
- `key_ops`: the operations the key may be used for, such as `sign`, `verify`, `encrypt` or `wrapKey`; the RFC advises against mixing unrelated operations on one key.[^s1]
- `alg`: the algorithm the key is meant to be used with.[^s1]
- `kid`: a key identifier; within a set, different keys should use distinct `kid` values.[^s1]
- `x5u`, `x5c`, `x5t` and `x5t#S256`: ways to tie the key to an X.509 certificate, by URL, by an embedded base64 DER chain whose first certificate holds the key, or by SHA-1 or SHA-256 thumbprint.[^s1]

Implementations should ignore keys in a set whose `kty` they don't understand, and must ignore members they don't recognize, so a set can carry newer key types without breaking older clients.[^s1]

## How verification uses it

A signed token, such as a JWT built on JSON Web Signature, carries a `kid` in its header. The verifier fetches the issuer's JWKS, finds the key whose `kid` matches, and checks the signature with that public key.[^s1][^s4] RFC 7517 names the main reason for `kid`: choosing among several keys in a set during key rollover.[^s1] An issuer can publish a new key alongside the old one, start signing with the new one, and later drop the old key, without breaking tokens that are still in flight.

OpenID Connect Discovery makes the JWKS location part of a provider's metadata. Its `jwks_uri` value is required and must use HTTPS. The set holds the signing keys a relying party uses to validate the provider's signatures, and may also hold encryption keys; when both kinds are present, every key needs a `use` value.[^s2] The specification calls reusing one key for both signing and encryption less secure, and it forbids private or symmetric key values in the published set.[^s2]

## JWKS in Salesforce

Salesforce's core login service publishes standard OpenID Provider metadata. At `login.salesforce.com`, the configuration lists the issuer as `https://login.salesforce.com` and the `jwks_uri` as `https://login.salesforce.com/id/keys`, with `RS256` as the supported ID token signing algorithm.[^s3] A relying party that accepts Salesforce ID tokens uses those keys to verify them. The same metadata also lists `private_key_jwt` among token endpoint client authentication methods.[^s3]

B2C Commerce's Shopper Login and API Access Service (SLAS) exposes its own per-tenant JWKS endpoint on the Commerce API host. Salesforce's guidance is to fetch the set, read the `kid` from the token header, find the matching key and verify the signature; the documented example token is signed with ES256.[^s4] A newly created tenant's endpoint typically returns 2 keys, and after the first rotation it returns 3 keys per tenant.[^s4]

## Gotchas

- **Cache, but refresh on a miss.** Salesforce recommends caching SLAS signing keys for performance and to avoid rate limits. If verification fails, clear the cache, fetch the keys again and retry once.[^s4]
- **Don't mix key sets.** The core login `/id/keys` set and a SLAS tenant's JWKS are separate; validate each token against its own issuer's set.[^s3][^s4]
- **Never publish secrets.** A public JWKS must not contain private or symmetric keys.[^s2]

## Connections

A JWKS sits beneath **JSON Web Token** and **integration security** as the key-distribution piece of token trust. It is consumed by **JSON Web Signature**, whose `kid` header selects the verifying key, and by **OpenID Connect**, whose discovery metadata points to it through `jwks_uri`.[^s1][^s2] **SLAS** in B2C Commerce consumes it for shopper-token validation.[^s4] It relates to **JSON Web Encryption** (encryption keys can live in the same format), to **Certificate and Key Management** (the X.509 parameters link a JWK to a certificate), and to the **JWT bearer flow**, which also depends on signed-token verification.[^s1]

## Sources

[^s1]: IETF, "RFC 7517: JSON Web Key (JWK)". https://datatracker.ietf.org/doc/html/rfc7517 (accessed 2026-12-19)
[^s2]: OpenID Foundation, "OpenID Connect Discovery 1.0". https://openid.net/specs/openid-connect-discovery-1_0-35.txt (accessed 2026-12-19)
[^s3]: Salesforce, "OpenID Provider Configuration (login.salesforce.com)". https://login.salesforce.com/.well-known/openid-configuration (accessed 2026-12-19)
[^s4]: Salesforce Developers, "Validate SLAS JWTs". https://developer.salesforce.com/docs/commerce/commerce-solutions/guide/slas-validate-jwt-with-jwks.html (accessed 2026-12-19)
