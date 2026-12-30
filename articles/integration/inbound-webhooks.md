---
id: kt:inbound-webhooks
type: Pattern
title: Inbound Webhooks
aliases: [webhook listener, Salesforce webhook endpoint, receiving webhooks in Salesforce, public Apex REST webhook]
domain: integration
summary: >-
  The pattern of letting an external service push event notifications into Salesforce by calling an HTTP endpoint,
  usually a public Apex REST class exposed through a Salesforce Site or Experience Cloud site and run as the guest user.
release: "Winter '27"
status: concept
broader: [kt:remote-call-in, kt:integration-patterns]
related: [kt:salesforce-sites, kt:apex-crypto-class, kt:platform-events]
relations:
  - {predicate: dependsOn, object: kt:apex-rest-services}
  - {predicate: dependsOn, object: kt:guest-user-record-access}
  - {predicate: alternativeTo, object: kt:polling-for-data-changes}
sources:
  - id: s1
    title: "Quick Tip – Public RESTful Web Services on Salesforce Sites"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/developer-relations/2012/02/quick-tip-public-restful-web-services-on-force-com-sites
    type: official-blog
    accessed: 2026-12-30
  - id: s2
    title: "Exposing Apex Classes as REST Web Services (Apex Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_rest.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Limit Access to Apex Classes (Experience Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/communities-dev/guide/communities-dev-security-guest-users-apex-access.html
    type: official-docs
    accessed: 2026-12-30
  - id: s4
    title: "Unauthenticated Guest User Guidelines (Experience Cloud Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.communities_dev.meta/communities_dev/communities_dev_security_guest_user_guidelines.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s5
    title: "Crypto Class (Apex Reference Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_crypto.htm
    type: official-docs
    accessed: 2026-12-30
  - id: s6
    title: "Encryption and Signature Techniques in Apex"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2023/12/encryption-and-signature-techniques-in-apex
    type: official-blog
    accessed: 2026-12-30
created: 2026-12-30
---

# Inbound Webhooks

A webhook is an HTTP callback: when something happens in an external system (a payment settles, a document is signed, a repository changes), that system sends an HTTP request to a URL the subscriber registered. An **inbound webhook** in Salesforce is the receiving side of that exchange. Salesforce has no dedicated "webhook" feature for arbitrary senders, so architects build the listener from platform pieces, most often a custom Apex REST class that external applications can call over REST.[^s2] It is a specific case of the remote call-in pattern, with the twist that the caller usually cannot run an OAuth flow first.

## How it works

The common build exposes the Apex REST class through a Salesforce Site. The class is annotated with `@RestResource` and a URL mapping, and a method such as `@HttpPost` handles the request. The class is then added to the site's public access settings as an enabled Apex class, together with object and field permissions for any data it touches.[^s1] The endpoint takes the form of the site URL followed by `/services/apexrest` and the class's URL mapping.[^s1] Because the call arrives through the site, it runs as the site's guest user, and Salesforce's own 2012 tip warns that such a service is reachable with no authentication at all.[^s1] Experience Cloud sites expose Apex the same way, through the guest user's profile or permission sets.[^s3]

Custom Apex REST methods run in user mode by default, so the running user's object permissions, field-level security and sharing rules apply. For a webhook, that user is the guest user.[^s2]

## Securing the endpoint

Since the sender is anonymous to Salesforce, security has to be designed in:

- Grant the guest user only the Apex classes it must call; Salesforce calls full Apex access for guest users not secure.[^s3]
- Treat every parameter as hostile: guest users can invoke `@RestResource` methods with arbitrary parameters once they can execute the class.[^s3]
- Keep guest data access minimal. Read access exposes data to the public, and guest users shouldn't look up records by ID unless those records are meant to be public.[^s4]
- When the handler must update records, Salesforce's guidance is to do it in system context only after checking a token, not to widen guest sharing.[^s4]

The strongest control is to verify that the payload really came from the sender. Most webhook providers sign each request with a shared secret using an HMAC. In Apex, `Crypto.verifyHMac` checks an HMAC signature over a data blob with a given algorithm and key, and `Crypto.generateMac` computes one.[^s5] The supported HMAC algorithms are HMACMD5, HMACSHA1, HMACSHA256 and HMACSHA512, and the key must be less than 4 KB.[^s6] A handler recomputes the signature over the raw request body and rejects the request when it doesn't match. Salesforce's blog sample throws an exception on a failed check.[^s6] Store the shared secret in protected configuration rather than in code.

## Design gotchas

Webhook senders usually expect a fast 2xx response and retry otherwise, so a good handler validates, records the event and returns, leaving heavy work to asynchronous processing. One way is to publish a platform event or enqueue a job from the handler, which also decouples the guest-user context from the business logic that runs later. Records created by the guest user need explicit create access on the guest profile, so plan ownership and follow-up sharing before go-live.[^s4] Because senders retry, the same event can arrive more than once; store the provider's event ID and ignore repeats.

## When to use it (and when not)

Use an inbound webhook when a SaaS provider can only push to a URL and can't authenticate to Salesforce. If the caller can obtain an OAuth token, a normal authenticated Apex REST or standard REST API call is safer, because the request runs as a real integration user rather than the guest user.[^s2][^s3] If the external system can't push at all, polling is the fallback, at the cost of latency and API calls.

## Connections

Inbound webhooks narrow the **remote call-in** pattern and sit within Salesforce's broader **integration patterns**. They depend on **Apex REST Services** for the endpoint[^s2] and on **guest user record access** rules for what the anonymous caller can see and change.[^s3][^s4] **Salesforce Sites** host the public URL,[^s1] the **Apex Crypto class** supplies signature checks,[^s5] and **platform events** are a natural hand-off for asynchronous processing. The pattern is the push-based alternative to **polling for data changes**.

## Sources
[^s1]: Salesforce Developers Blog, "Quick Tip – Public RESTful Web Services on Salesforce Sites". https://developer.salesforce.com/blogs/developer-relations/2012/02/quick-tip-public-restful-web-services-on-force-com-sites (accessed 2026-12-30)
[^s2]: Salesforce Developers, "Exposing Apex Classes as REST Web Services". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_rest.htm (accessed 2026-12-30)
[^s3]: Salesforce Developers, "Limit Access to Apex Classes". https://developer.salesforce.com/docs/platform/communities-dev/guide/communities-dev-security-guest-users-apex-access.html (accessed 2026-12-30)
[^s4]: Salesforce Developers, "Unauthenticated Guest User Guidelines". https://developer.salesforce.com/docs/atlas.en-us.communities_dev.meta/communities_dev/communities_dev_security_guest_user_guidelines.htm (accessed 2026-12-30)
[^s5]: Salesforce Developers, "Crypto Class". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_restful_crypto.htm (accessed 2026-12-30)
[^s6]: Salesforce Developers Blog, "Encryption and Signature Techniques in Apex". https://developer.salesforce.com/blogs/2023/12/encryption-and-signature-techniques-in-apex (accessed 2026-12-30)
