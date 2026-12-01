---
id: kt:data-360-tagging-and-classification
type: Feature
title: Data 360 Tagging and Classification
aliases: [Data 360 tags, Data Cloud tagging and classification, AI tagging and classification, Data 360 AI tagging, Data 360 tag taxonomy, Data 360 tag propagation, Suggest Tags]
domain: data-cloud-and-ai
summary: >-
  The Data 360 governance capability that labels objects, fields and unstructured content with metadata tags
  arranged in a hierarchical taxonomy, applied manually or suggested by AI and propagated downstream, so that
  attribute-based access, masking and purpose policies can target categories of data instead of named fields.
release: "Winter '27"
status: current
broader: [kt:data-cloud, kt:data-governance]
related: [kt:unstructured-data-in-data-cloud, kt:identity-resolution, kt:zero-copy-data-federation, kt:data-spaces]
relations:
  - {predicate: enables, object: kt:data-360-access-policies}
  - {predicate: enables, object: kt:dynamic-data-masking-in-data-360}
  - {predicate: enables, object: kt:attribute-based-access-control}
  - {predicate: contrastsWith, object: kt:data-classification}
sources:
  - id: s1
    title: "Design Your Governance Strategy (Data 360 Data Governance Strategies)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/design-your-governance-strategy
    type: official-learning
    accessed: 2026-12-01
  - id: s2
    title: "Get to Know Data 360 Governance (Data 360 Governance: Quick Look)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-cloud-governance-quick-look/get-to-know-data-cloud-governance
    type: official-learning
    accessed: 2026-12-01
  - id: s3
    title: "Salesforce Data Cloud Governance is Generally Available"
    publisher: Salesforce
    url: https://www.salesforce.com/blog/salesforce-data-cloud-governance-ga/
    type: official-blog
    accessed: 2026-12-01
  - id: s4
    title: "Data Cloud Governance: Protecting Your Data in the Agentic Landscape"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2025/data-cloud-governance-protecting-your-data-agentforce
    type: official-blog
    accessed: 2026-12-01
created: 2026-12-01
---

# Data 360 Tagging and Classification

**Tagging and classification** is the labelling layer of Data 360 (formerly Data Cloud) governance. It attaches
metadata tags to data so that governance policies can be written against what the data *is*, such as PII or
HIPAA-relevant data, rather than against a list of named objects and fields.[^s2][^s3] Trailhead presents Data 360
governance as three concepts: AI tagging and classification, policy-based governance, and data security. Tagging is
the first of these, and the policies depend on it.[^s2] Salesforce announced Data Cloud governance, tagging included,
as generally available in its September 2025 launch post.[^s3]

## How it works

**Tags as metadata attributes.** Trailhead describes tags as metadata attributes that label both structured and
unstructured data, so that one set of policies applies across every way Data 360 data is used.[^s2] Because policies
reference tags rather than individual users or objects, enforcement follows the data as tags are added or changed.[^s2]
Admins can start from the built-in taxonomy or create their own to match their policies.[^s4]

**A hierarchical taxonomy.** The taxonomy is the full, hierarchical classification of every tag in use, acting as a
blueprint that keeps labels consistent.[^s1] Tags can have parent-child relationships. In Trailhead's example,
*Personal Information* is a parent with *Email Address* and *Phone Number* as children. Assigning a child tag to a
field automatically applies its parent, so any policy linked to the parent is enforced on that field too.[^s1] This
lets an admin write one rule for a whole category instead of tagging and governing fields one by one.[^s1]

**Manual and AI tagging.** Tags can be applied by hand or with AI.[^s2] Manual tagging suits small orgs with only a
few Data 360 objects, or a first pass to learn how tags behave.[^s1] The **Suggest Tags** feature uses a large
language model over object and field metadata, such as names and descriptions, to recommend tags. Trailhead stresses
that it does not read the values stored in the fields, and an administrator must review and approve each
suggestion.[^s1] Salesforce's examples of AI-recommended labels include HIPAA, GDPR and PII, organised to follow a
business or compliance framework the customer defines.[^s3][^s4]

**Propagation.** Tag propagation carries tags from a source object to related downstream objects, with the Unified
Individual profile as Trailhead's example, so sensitive data does not lose its label as it is unified and
transformed.[^s1] The quick-look module frames the same idea as keeping tags and classifications uniform across the
data lifecycle.[^s2]

**Unstructured and external data.** Coverage is not limited to columns. Salesforce's examples include patient
records, chat logs, PDF uploads and call transcripts, and the admin blog says external zero-copy data is covered as
well.[^s2][^s4] The GA post adds that governance metadata travels with ingested, zero-copy and third-party data.[^s3]

## What tags drive

Tags are inputs to three policy types named by Salesforce: access policies based on attribute-based access control,
data masking policies, and data purpose policies that govern activation, segmentation and sharing.[^s4] Access
policies work at object, field and record level and bind both users and AI agents.[^s4][^s2] A masking policy can,
for instance, hide PII automatically from any user who lacks the required clearance.[^s2] The GA post's examples
include HIPAA-tagged patient records masked for care teams and region-tagged retail data restricted to marketers in
the matching country.[^s3]

## Gotchas and guidance

- Tag selectively. Trailhead advises starting with PII, then sensitive transactional data, and warns that tagging everything adds overhead.[^s1]
- Review AI suggestions. In Trailhead's scenario a harmless internal code was wrongly tagged as PII and had to be corrected by hand.[^s1]
- Untagged data escapes tag-based policies, so a policy is only as complete as the tagging beneath it.[^s1][^s2]
- Design the hierarchy before writing policies, since parent tags are what let one rule cover many fields.[^s1]

## Connections

Tagging and classification is a **part of** `kt:data-cloud` governance and an application of `kt:data-governance`.[^s2]
It **enables** `kt:data-360-access-policies` and `kt:dynamic-data-masking-in-data-360`, which read tags as their
conditions, and through them it **enables** `kt:attribute-based-access-control` in Data 360.[^s2][^s4] It
**contrasts with** `kt:data-classification`: that node covers the CRM field metadata (such as Data Sensitivity Level),
while Data 360 tags are a separate, hierarchical taxonomy built for Data 360 policies.[^s1][^s3] Its reach into
documents and transcripts ties it to `kt:unstructured-data-in-data-cloud`,[^s2] its coverage of external data to
`kt:zero-copy-data-federation`,[^s4] and propagation to unified profiles to `kt:identity-resolution`.[^s1] It sits
beside `kt:data-spaces`, which the GA post lists as the separate way to partition data by brand, business unit or
region.[^s3]

## Sources
[^s1]: Trailhead, "Design Your Governance Strategy". https://trailhead.salesforce.com/content/learn/modules/data-cloud-data-governance-strategies/design-your-governance-strategy (accessed 2026-12-01)
[^s2]: Trailhead, "Get to Know Data 360 Governance". https://trailhead.salesforce.com/content/learn/modules/data-cloud-governance-quick-look/get-to-know-data-cloud-governance (accessed 2026-12-01)
[^s3]: Salesforce, "Salesforce Data Cloud Governance is Generally Available". https://www.salesforce.com/blog/salesforce-data-cloud-governance-ga/ (accessed 2026-12-01)
[^s4]: Salesforce Admins, "Data Cloud Governance: Protecting Your Data in the Agentic Landscape". https://admin.salesforce.com/blog/2025/data-cloud-governance-protecting-your-data-agentforce (accessed 2026-12-01)
