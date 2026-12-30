---
id: kt:differential-privacy
type: ExternalConcept
title: Differential Privacy
aliases: [DP, differentially private analysis]
domain: data-cloud-and-ai
summary: >-
  A mathematical framework that quantifies how much a query result can reveal about any one person in a dataset,
  usually enforced by adding calibrated noise and spending a finite privacy budget; on Salesforce it appears as an
  output control in Data 360 Clean Rooms and in AWS Clean Rooms collaborations.
release: "Winter '27"
status: concept
broader: [kt:privacy-enhancing-technologies]
related: [kt:data-clean-room, kt:aws-clean-rooms, kt:data-governance]
relations:
  - {predicate: partOf, object: kt:privacy-enhancing-technologies}
  - {predicate: consumedBy, object: kt:data-360-clean-rooms}
  - {predicate: consumedBy, object: kt:aws-clean-rooms}
  - {predicate: contrastsWith, object: kt:k-anonymity}
sources:
  - id: s1
    title: "NIST SP 800-226, Guidelines for Evaluating Differential Privacy Guarantees"
    publisher: NIST Computer Security Resource Center
    url: https://csrc.nist.gov/pubs/sp/800/226/final
    type: standards-body
    accessed: 2026-12-30
  - id: s2
    title: "Data 360 Clean Rooms (Salesforce Architects, Fundamentals)"
    publisher: Salesforce Architects
    url: https://architect.salesforce.com/docs/architect/fundamentals/guide/data360-cleanrooms
    type: official-docs
    accessed: 2026-12-30
  - id: s3
    title: "Building Data 360 Clean Rooms: Zero-Copy Architecture for Privacy-Safe Data Collaboration"
    publisher: Salesforce Engineering
    url: https://engineering.salesforce.com/?p=8345
    type: official-blog
    accessed: 2026-12-30
  - id: s4
    title: "Differential privacy policy (AWS Clean Rooms User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/clean-rooms/latest/userguide/dp-settings.html
    type: partner
    accessed: 2026-12-30
  - id: s5
    title: "Configuring differential privacy policy (AWS Clean Rooms User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/clean-rooms/latest/userguide/configure-differential-privacy.html
    type: partner
    accessed: 2026-12-30
  - id: s6
    title: "Viewing the impact of differential privacy (AWS Clean Rooms User Guide)"
    publisher: Amazon Web Services
    url: https://docs.aws.amazon.com/clean-rooms/latest/userguide/query-data-with-diff-privacy.html
    type: partner
    accessed: 2026-12-30
created: 2026-12-30
---

# Differential Privacy

Differential privacy (DP) is a mathematical framework that quantifies the privacy loss an individual suffers when
their data appears in a dataset that others analyze.[^s1] Rather than promising that a dataset is "anonymous", it
bounds how much any query result can change because one person's record was included or left out. NIST published
Special Publication 800-226, *Guidelines for Evaluating Differential Privacy Guarantees*, in March 2025 to help
practitioners judge differentially private software.[^s1] For a Salesforce architect, DP matters mainly when Data 360
data is analyzed jointly with a partner's data in a clean room, where it is one of the controls that decide what
leaves the room.[^s2]

## How it works

A DP system adds calibrated statistical noise to query outputs, so an observer cannot tell whether a specific
person's record contributed to the answer.[^s2] Each query spends part of a finite **privacy budget**, and once the
budget is used up further queries are blocked.[^s2] AWS Clean Rooms expresses the budget in terms of epsilon and
applies one shared budget to every DP-protected table in a collaboration; when it is exhausted, the querying member
cannot run more queries until the budget is increased or refreshed.[^s4]

The main trade-off is accuracy against query volume. In AWS Clean Rooms the **noise added per query** is set as the
number of users whose contributions should be obscured: more noise slows budget depletion and allows more queries,
but makes results less accurate.[^s4] AWS gives a worked example: with noise set to 30 users, a
`COUNT DISTINCT` on a user ID column returns a result that is off by between -30 and 30 with high probability,
because that function's sensitivity is 1.[^s5] Queries are written exactly as without DP; a query fails only if too
little budget remains, and the querying member sees the estimated aggregation functions remaining and the share of
utility used.[^s6]

NIST organizes evaluation around a "differential privacy pyramid" of factors and a list of privacy hazards, the
common pitfalls that weaken a DP guarantee in practice.[^s1] The practical lesson is that a DP claim is only as
strong as its parameters and how they are managed over time.

## DP on the Salesforce platform

Salesforce's architect guidance lists DP among the core privacy-enhancing capabilities of Data 360 Clean Rooms,
alongside aggregation thresholds and result suppression (for example, a minimum of 100 records per output) and
governance rules that allow only aggregate functions such as COUNT, SUM and AVG and block row-level exports.[^s2]
The guide also describes native interoperability with AWS Clean Rooms, where only compliant, aggregated results
cross between platforms.[^s2] Salesforce Engineering's account of the zero-copy architecture describes the same
family of output controls: aggregation thresholds, query limits and frequency capping to prevent repeated probing,
and templates that restrict analysis to approved SQL patterns.[^s3]

When a collaboration uses AWS Clean Rooms, its DP settings carry their own constraints:

- DP is available only for AWS collaborations whose data is stored in Amazon S3.[^s5]
- The privacy budget can be increased at any time but not decreased once the querying member has started analyzing; noise can be raised or lowered at any time.[^s4]
- The monthly-refresh option cannot be changed later; changing it means deleting and recreating the policy, and deleting the policy makes DP-protected tables unqueryable.[^s5]
- AWS warns that monthly refresh lets arbitrary amounts of information leak about rows queried repeatedly across refreshes.[^s4]

## When to use it

Use DP when partners will run many aggregate queries over overlapping audiences, since repeated queries can
otherwise be combined to single out individuals; frequency capping and budgets address the same differencing risk
from different angles.[^s3][^s4] An aggregation threshold is a different control: it withholds small results,
while DP quantifies and caps cumulative privacy loss, so mature clean-room designs use both.[^s2] DP does not
replace data processing agreements or consent checks, and noisy outputs are a poor fit for use cases that need
exact counts, such as billing reconciliation.

## Connections

`kt:differential-privacy` is **part of** `kt:privacy-enhancing-technologies`, the family of
privacy-preserving techniques that Salesforce's clean-room guidance draws on, and that family is its broader concept.[^s2] It is **consumed by** `kt:data-360-clean-rooms`, which lists
it among its core privacy controls, and by `kt:aws-clean-rooms`, which implements it as a per-collaboration policy
with a privacy budget.[^s2][^s4] It is related to the general `kt:data-clean-room` pattern, where it serves as an
output filter, and to `kt:data-governance`, because budget and noise settings are governance decisions.[^s2] It
**contrasts with** `kt:k-anonymity`, another output-side technique that is often confused with it but relies on
group size rather than a quantified privacy-loss bound.

## Sources

[^s1]: NIST, "SP 800-226, Guidelines for Evaluating Differential Privacy Guarantees". https://csrc.nist.gov/pubs/sp/800/226/final (accessed 2026-12-30)
[^s2]: Salesforce Architects, "Data 360 Clean Rooms". https://architect.salesforce.com/docs/architect/fundamentals/guide/data360-cleanrooms (accessed 2026-12-30)
[^s3]: Salesforce Engineering, "Building Data 360 Clean Rooms: Zero-Copy Architecture for Privacy-Safe Data Collaboration". https://engineering.salesforce.com/?p=8345 (accessed 2026-12-30)
[^s4]: AWS, "Differential privacy policy". https://docs.aws.amazon.com/clean-rooms/latest/userguide/dp-settings.html (accessed 2026-12-30)
[^s5]: AWS, "Configuring differential privacy policy". https://docs.aws.amazon.com/clean-rooms/latest/userguide/configure-differential-privacy.html (accessed 2026-12-30)
[^s6]: AWS, "Viewing the impact of differential privacy". https://docs.aws.amazon.com/clean-rooms/latest/userguide/query-data-with-diff-privacy.html (accessed 2026-12-30)
