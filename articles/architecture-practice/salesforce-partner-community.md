---
id: kt:salesforce-partner-community
type: Tool
title: Salesforce Partner Community
aliases: [Partner Community, Salesforce Partner Portal, partners.salesforce.com]
domain: architecture-practice
summary: >-
  The gated portal at partners.salesforce.com, built and run by Salesforce for its consulting and AgentExchange (ISV)
  partners, where partner staff sign in with a Trailblazer login to collaborate, reach Partner Learning Camp, manage
  leads and projects, publish listings through the Partner Console and log support cases.
release: "Winter '27"
status: current
broader: [kt:salesforce-ecosystem]
related: [kt:trailblazer-community, kt:agentexchange, kt:partner-business-org, kt:chatter, kt:salesforce-certification-program]
relations:
  - {predicate: partOf, object: kt:salesforce-partner-program}
  - {predicate: hasPart, object: kt:partner-console}
  - {predicate: hasPart, object: kt:partner-learning-camp}
  - {predicate: contrastsWith, object: kt:trailblazer-community}
sources:
  - id: s1
    title: "Guide to Navigating Salesforce Partner Community (Salesforce Partner Community module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_tour
    type: official-learning
    accessed: 2026-12-27
  - id: s2
    title: "Join & Enhance Your Salesforce Partner Experience (Salesforce Partner Community module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_connect
    type: official-learning
    accessed: 2026-12-27
  - id: s3
    title: "Salesforce Partner Community Access Guide (Salesforce Partner Community module)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/sf_partner_community/units/sf_partner_community_manage
    type: official-learning
    accessed: 2026-12-27
  - id: s4
    title: "Join the Salesforce Partner Community (ISVforce Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packageGuide/appexchange_partner_join.htm
    type: official-docs
    accessed: 2026-12-27
  - id: s5
    title: "Accessing and Navigating the Partner Community for ISV and Consulting Partners (Partner Community User Guide)"
    publisher: Salesforce
    url: https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/partners/readiness/partner_community_user_guide.pdf
    type: official-docs
    accessed: 2026-12-27
created: 2026-12-27
---

# Salesforce Partner Community

The **Salesforce Partner Community** is the portal at partners.salesforce.com that Salesforce describes as built and
maintained specifically for its partners.[^s2] It serves the two partnership tracks Salesforce runs for companies that
build on or implement the platform: AgentExchange (formerly AppExchange) ISV partners, who sell packaged solutions, and
consulting partners, who deliver implementation services.[^s4][^s3] Most of the site is gated: a person needs approved
sign-up or access granted by their company's partner admin before they can see it.[^s2] For an architect at a
consulting firm or ISV it is the operational back office of the partnership, not a learning or networking site for
the general public.

## How access works

Partner Community logins use a Trailblazer account, the same free profile used across Salesforce's community sites;
people who already have one link their partner login under **Settings → Connected Accounts**.[^s2] A new company signs
up from partners.salesforce.com through *Become a Partner*, *Join the Partner Community* and *Log In with Salesforce*,
then completes a sign-up wizard; after approval an invitation email arrives and an onboarding wizard walks through the
first login.[^s2] Trailhead says the account behind sign-up should use a company email address; personal domains such
as Gmail or Yahoo are not accepted, and a free Developer Edition org can supply the Salesforce account.[^s2]

The ISVforce Guide gives ISVs a variant: create a separate Salesforce username for the Partner Community even if you
already have one, because that path gives immediate access to the Partner Business Org (PBO).[^s4] The PBO is the
partner's own Salesforce org for running its business, so the community and the PBO are provisioned together.[^s4]
An older Salesforce user guide adds that consulting applicants must accept the partner program agreement and complete
a due-diligence and compliance review before full access, so consulting onboarding takes longer than ISV sign-up.[^s5]

Inside a partner company, anyone with the **Manage Users** permission is an admin and invites colleagues from the Manage
Users tab.[^s3] Further permissions split by partner type:[^s3]

- **Both types:** Manage Users, Manage Listings (create listings, upload packages, use the publishing console), Manage Cases and Manage Education.[^s3]
- **Consulting only:** Manage Leads, Manage Opportunities, Manage Projects and Manage Partnership, which shows the Trailblazer Scorecard.[^s3]

## What is inside

Trailhead lists the main tabs as Home, Collaboration, Learn, Manage, Publishing and Manage Users.[^s1]

- **Home** carries partner news, a rotating banner and upcoming events.[^s1]
- **Collaboration** hosts Chatter groups such as Questions and Answers, Alerts for Partners, Roadmap for Partners and Releases for Partners.[^s1]
- **Learn** holds partner enablement trails and the entry point to Partner Learning Camp, opened with *Start Learning*.[^s1]
- **Business** (for consulting partners) is where staff follow up on leads, track opportunities and manage projects; consultants see their own records and admins see the whole company's.[^s1][^s3]
- **Publishing** opens the Partner Console for AgentExchange listings and requires Manage Listings.[^s5][^s3]
- **Manage Users** is visible to admins only.[^s1]

Support requests go through the question-mark menu and *Log a Case for Help*, which hands off to Salesforce Help.[^s1]
Search spans knowledge articles, feeds and Learn content.[^s2]

## Scorecard and tiers

The Trailblazer Score shown in the community's scorecard is what places a partner in a tier of the partner program,
for both consulting and AgentExchange partners.[^s3] The scoring rules themselves sit in login-only program guides, so
the public module only names the mechanism.[^s3] In practice this ties staff certifications and Trailhead badges,
which users link to their community profile, to the firm's standing in the program.[^s2][^s3]

## Gotchas

- Access is per person and per company: leaving an employer means the partner admin must remove or reassign access, and a new hire must be invited by an admin.[^s3]
- Tab names have shifted over time (older pages say Education where Trailhead now says Learn), so older screenshots and guides can mislead.[^s1][^s5]
- Most program detail, including tier rules and Partner Learning Camp content, is behind the login, so public summaries of it date quickly.[^s2][^s3]

## Connections

The Partner Community is **part of** the Salesforce partner program (`kt:salesforce-partner-program`), the portal through
which program membership is used day to day.[^s3] It **has part** `kt:partner-console`, reached from the Publishing
tab, and `kt:partner-learning-camp`, reached from Learn.[^s1][^s5] Its sign-up path provisions the
`kt:partner-business-org` for ISVs, and its Publishing tab feeds listings to `kt:agentexchange`.[^s4][^s3] Its
collaboration groups run on `kt:chatter`, and linked credentials connect it to the
`kt:salesforce-certification-program`.[^s1][^s2] It **contrasts with** the public `kt:trailblazer-community`: both use
a Trailblazer login, but the Partner Community is gated to partner company staff.[^s2] It sits under
`kt:salesforce-ecosystem`.

## Sources

[^s1]: Trailhead, "Guide to Navigating Salesforce Partner Community". https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_tour (accessed 2026-12-27)
[^s2]: Trailhead, "Join & Enhance Your Salesforce Partner Experience". https://trailhead.salesforce.com/content/learn/modules/sf_partner_community/sf_partner_community_connect (accessed 2026-12-27)
[^s3]: Trailhead, "Salesforce Partner Community Access Guide". https://trailhead.salesforce.com/modules/sf_partner_community/units/sf_partner_community_manage (accessed 2026-12-27)
[^s4]: Salesforce Developers, ISVforce Guide, "Join the Salesforce Partner Community". https://developer.salesforce.com/docs/atlas.en-us.packagingGuide.meta/packageGuide/appexchange_partner_join.htm (accessed 2026-12-27)
[^s5]: Salesforce, "Accessing and Navigating the Partner Community for ISV and Consulting Partners". https://www.salesforce.com/en-us/wp-content/uploads/sites/4/documents/partners/readiness/partner_community_user_guide.pdf (accessed 2026-12-27)
