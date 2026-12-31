---
id: kt:k-anonymity
type: ExternalConcept
title: K-Anonymity
aliases: [k-anonymous dataset, k-anonymization, minimum aggregation threshold privacy model]
domain: data-cloud-and-ai
summary: >-
  A de-identification model in which every combination of quasi-identifier values (such as birth year, ZIP code and
  sex) is shared by at least k records, so no released row points to fewer than k people; on Salesforce its idea
  shows up as the aggregation thresholds that Data 360 Clean Rooms and AWS Clean Rooms enforce on query output.
release: "Winter '27"
status: concept
broader: [kt:privacy-enhancing-technologies]
related: [kt:data-clean-room, kt:salesforce-data-mask, kt:data-governance]
relations:
  - {predicate: partOf, object: kt:privacy-enhancing-technologies}
  - {predicate: consumedBy, object: kt:data-360-clean-rooms}
  - {predicate: consumedBy, object: kt:aws-clean-rooms}
  - {predicate: contrastsWith, object: kt:differential-privacy}
sources:
  - id: s1
    title: "NIST SP 800-188, De-Identifying Government Datasets: Techniques and Governance"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-188.pdf
    type: standards-body
    accessed: 2026-12-31
  - id: s2
    title: "NISTIR 8053, De-Identification of Personal Information"
    publisher: NIST
    url: https://nvlpubs.nist.gov/nistpubs/ir/2015/NIST.IR.8053.pdf
    type: standards-body
    accessed: 2026-12-31
  - id: s3
    title: "Data 360 Clean Rooms (Salesforce Architects, Fundamentals)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/fundamentals/guide/data360-cleanrooms
    type: official-docs
    accessed: 2026-12-31
  - id: s4
    title: "Building Data 360 Clean Rooms: Zero-Copy Architecture for Privacy-Safe Data Collaboration"
    publisher: Salesforce Engineering
    url: https://engineering.salesforce.com/?p=8345
    type: official-blog
    accessed: 2026-12-31
  - id: s5
    title: "Minimum aggregation thresholds (AWS Clean Rooms User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/clean-rooms/latest/userguide/custom-min-agg-thresholds.html
    type: partner
    accessed: 2026-12-31
created: 2026-12-31
---

# K-Anonymity

K-anonymity is a privacy model for releasing data about people. A dataset is k-anonymous when, for every combination
of quasi-identifier values, at least k records share that combination; NIST's example is a release keyed on birth
year and state with k = 4, so each year-and-state pair covers at least four people.[^s1][^s2] Quasi-identifiers, also
called indirect identifiers, are fields such as birthday, ZIP code and sex that identify no one alone but can single
a person out when linked with other data.[^s2] NIST SP 800-188 describes k-anonymity as a framework based on the
content of the published data, unlike differential privacy, which bounds what can be learned about the source
data.[^s1] For a Salesforce architect the idea matters mostly in clean rooms, where an aggregation threshold applies
the same rule to query results: no output row may describe too small a group.[^s3]

## Why it exists

The model grew out of 1990s re-identification of "anonymized" microdata.[^s1] NISTIR 8053 recounts Latanya
Sweeney's linkage attack on Massachusetts health data and her estimate that up to 87% of the US population could be
uniquely identified by 5-digit ZIP code, date of birth and sex.[^s2] Removing names was not enough; the combination of
ordinary attributes was itself an identifier.

## How it works

A k-anonymous release is usually produced by transforming quasi-identifiers until every equivalence class (the set
of records sharing the same quasi-identifier values) holds at least k rows.[^s1] NISTIR 8053 lists the usual methods:[^s2]

- **Suppression** removes values or records; it gives the most protection but can cost the most utility.[^s2]
- **Generalization** coarsens values, for example reporting ZIP 12345 as the range 12000–12999.[^s2]
- **Perturbation, swapping and sub-sampling** alter or sample records so exact matches become unreliable.[^s2]

Experts must decide which fields count as quasi-identifiers, and a wrong choice leaves a linkage path open.[^s1]

## Weaknesses and refinements

K-anonymity protects identity, not attributes. NISTIR 8053 gives the case where every 20-year-old female patient in a
release has the same diagnosis: the group is large enough, yet the diagnosis of a known person can still be
inferred.[^s2] Two refinements answer this: **l-diversity** requires varied sensitive values within each equivalence
class, and **t-closeness** requires each class's distribution to stay statistically close to the whole dataset.[^s1][^s2]

The deeper limit is composition. NIST notes that k-anonymity and related techniques are not compositional: they do not
measure cumulative privacy loss, so several releases of related data can together cause a severe loss of privacy, and
some k-anonymity mechanisms have been shown to be reversible.[^s1] NISTIR 8053 likewise warns that suppressing or
generalizing fields cannot give absolute privacy guarantees.[^s2] Differential privacy was designed to fill that gap by
adding calibrated noise and letting privacy losses be added up across releases.[^s1]

## On the Salesforce platform

Salesforce's architect guidance for Data 360 Clean Rooms tells designers to enforce minimum aggregation thresholds
that can't be overridden, to suppress results below them automatically, and gives "a minimum of 100 records per
output" as an example rule.[^s3] The same guidance pairs thresholds with governance rules that allow only aggregate
functions such as COUNT, SUM and AVG and block row-level exports, and with differential privacy budgets.[^s3]
Salesforce Engineering describes the same control as thresholds that return results only for sufficiently large
groups, alongside query limits and frequency capping that stop repeated probing.[^s4]

When a Data 360 collaboration runs through AWS Clean Rooms, the threshold becomes a configured policy. AWS's minimum
aggregation threshold requires at least N distinct data subjects behind each output row:[^s5]

- `minimumIdentityCount` accepts values from 2 to 100,000, counted over an identity column such as a user ID.[^s5]
- Individual output columns can be exempted with 0 or given their own threshold within the same range.[^s5]
- Rows below the threshold are suppressed, and a query with no qualifying aggregation fails.[^s5]
- AWS states that differential privacy is not supported together with minimum aggregation thresholds.[^s5]

## When to use it

Use a k-style threshold whenever partners see aggregates over shared audiences: it is simple to explain to legal
teams and stops the obvious "count of one" disclosure.[^s3] Don't treat it as a full guarantee. Because thresholds are
not compositional, pair them with query templates, frequency caps and, where the platform supports it, differential
privacy, so overlapping queries can't be differenced to isolate a person.[^s1][^s4] In AWS-backed collaborations,
decide which of the two controls each table relies on, since AWS doesn't support thresholds and differential privacy together.[^s5]

## Connections

`kt:k-anonymity` is **part of** `kt:privacy-enhancing-technologies`, the family of de-identification and
privacy-preserving techniques behind Salesforce clean rooms.[^s3] It is **consumed by** `kt:data-360-clean-rooms`,
whose guidance requires non-overridable aggregation thresholds, and by `kt:aws-clean-rooms`, which implements them as
minimum aggregation thresholds.[^s3][^s5] It **contrasts with** `kt:differential-privacy`: k-anonymity constrains the
content of each released group, while DP bounds and composes privacy loss across queries.[^s1] It relates to the
general `kt:data-clean-room` pattern, where it acts as an output filter, to `kt:salesforce-data-mask`, another way of
de-identifying Salesforce data, and to `kt:data-governance`, because
choosing quasi-identifiers and k is a governance decision.[^s1][^s3]

## Sources

[^s1]: NIST, "SP 800-188, De-Identifying Government Datasets: Techniques and Governance" (September 2023). https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-188.pdf (accessed 2026-12-31)
[^s2]: NIST, "NISTIR 8053, De-Identification of Personal Information" (October 2015). https://nvlpubs.nist.gov/nistpubs/ir/2015/NIST.IR.8053.pdf (accessed 2026-12-31)
[^s3]: Salesforce Architects, "Data 360 Clean Rooms". https://architect.salesforce.com/docs/architect/fundamentals/guide/data360-cleanrooms (accessed 2026-12-31)
[^s4]: Salesforce Engineering, "Building Data 360 Clean Rooms: Zero-Copy Architecture for Privacy-Safe Data Collaboration". https://engineering.salesforce.com/?p=8345 (accessed 2026-12-31)
[^s5]: AWS, "Minimum aggregation thresholds" (AWS Clean Rooms User Guide). https://docs.aws.amazon.com/clean-rooms/latest/userguide/custom-min-agg-thresholds.html (accessed 2026-12-31)
