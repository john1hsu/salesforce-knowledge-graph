---
id: kt:trailhead-playground
type: Product
title: Trailhead Playground
aliases: [TP, Trailhead Playground org, Trailhead org, hands-on org]
domain: devops-and-alm
summary: >-
  A free Developer Edition org customized for Trailhead, created from a hands-on challenge in a couple of minutes with
  no sign-up form, preloaded with a managed package that checks challenges; it does not expire while used, and the
  Playground Starter app helps learners get its login credentials.
release: "Winter '27"
status: current
broader: [kt:developer-edition, kt:trailhead]
related: [kt:environment-strategy, kt:superbadges, kt:salesforce-certification-program]
relations:
  - {predicate: partOf, object: kt:trailhead}
  - {predicate: alternativeTo, object: kt:scratch-orgs}
  - {predicate: contrastsWith, object: kt:sandbox-types}
sources:
  - id: s1
    title: "Create a Trailhead Playground (Trailhead Playground Management)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/trailhead_playground_management/create-a-trailhead-playground
    type: official-learning
    accessed: 2026-12-10
  - id: s2
    title: "Get Your Trailhead Playground Username and Password (Trailhead Playground Management)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/trailhead_playground_management/get-your-trailhead-playground-username-and-password
    type: official-learning
    accessed: 2026-12-10
  - id: s3
    title: "Trailhead Playground and Developer Edition Orgs Overview"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005299078&type=1&language=en_US
    type: official-docs
    accessed: 2026-12-10
  - id: s4
    title: "Unable to Create New Trailhead Playgrounds"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=004576372&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-10
  - id: s5
    title: "Can't Launch a Trailhead Playground"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005298789&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-10
created: 2026-12-10
---

# Trailhead Playground

A **Trailhead Playground** (TP) is a Salesforce org that learners use to complete Trailhead's hands-on challenges and to try out features and customizations.[^s1] Technically it is a **Developer Edition** org, but one built specifically for Trailhead: Salesforce Help describes it as a DE org customized with Trailhead-specific extras.[^s1][^s3] Trailhead creates and launches it for you, so it is the default practice environment for modules and projects.[^s1]

## How it works

- **Creation.** From a hands-on challenge, click the org name, choose **Create Playground**, give it a name and click **Create**; no username or sign-up form is needed.[^s1][^s2] Salesforce Help says a new playground typically takes 2 to 3 minutes to be ready.[^s4]
- **Launching.** Each hands-on challenge has a **Launch** button that opens the selected playground; set the playground's language to match the challenge, or the check may fail.[^s1]
- **Challenge checking.** Every playground ships with a pre-installed managed package that Trailhead uses to verify hands-on work, and Salesforce pushes updates to that package automatically.[^s1][^s3]
- **Credentials.** To log in outside Trailhead (for example from Salesforce CLI or to install a package), open the **Playground Starter** app's *Get Your Login Credentials* tab and reset the password; without the app, reset it from Setup > Users.[^s2]
- **Managing orgs.** Playgrounds can be renamed from **Manage Orgs**, and existing Developer Edition orgs can be connected as hands-on orgs; Trailhead accepts only TPs or DE orgs, and other org types return an error.[^s2][^s3]

Some badges need a feature not present in a standard playground, such as an Agentforce-enabled org or one with Slackbot turned on. For those, Trailhead points learners to a special trial Developer Edition org, connected the same way as any DE org.[^s1]

## Limits and gotchas

- **Lifetime.** A playground never expires as long as you keep using it, but no exact inactivity period is published.[^s1][^s3]
- **How many.** Salesforce Help articles disagree on the cap: one gives a maximum of 25 playgrounds per user, while two others give 10 orgs at any time; when creation fails, disconnect unused playgrounds first.[^s3][^s4][^s5]
- **Disconnecting is risky.** A disconnected playground can only be recovered through Trailhead Help, may no longer exist, and orphaned playgrounds are purged over time.[^s3]
- **Don't change the username or namespace.** Trailhead advises against changing a playground's username, and Salesforce Help lists username or namespace changes among causes of launch failures.[^s2][^s5]
- **Older orgs.** An older playground may show a different landing screen but can still be used for challenges.[^s3]

## When to use it (and when not)

Use a Trailhead Playground for hands-on challenges and for trying features, customizations and managed-package installs in a throwaway setting.[^s1] If you already work in a Developer Edition org, you can connect that instead, though it lacks the Trailhead-specific package a playground ships with.[^s1][^s3] Because a playground can be purged once disconnected, don't treat it as the only home for work you want to keep.[^s3]

## Connections

A Trailhead Playground is a specialized **Developer Edition** org and a **part of Trailhead**, the learning platform that creates, launches and checks it.[^s1][^s3] Learners use it to build the hands-on skills behind badges, **superbadges** and the **Salesforce Certification Program**.[^s1] Within an **environment strategy** it is a learning-only option: an **alternative to scratch orgs** for disposable experiments and a **contrast to sandbox types**, which serve production-linked work rather than learning.[^s1][^s3]

## Sources

[^s1]: Trailhead, "Create a Trailhead Playground". https://trailhead.salesforce.com/content/learn/modules/trailhead_playground_management/create-a-trailhead-playground (accessed 2026-12-10)
[^s2]: Trailhead, "Get Your Trailhead Playground Username and Password". https://trailhead.salesforce.com/content/learn/modules/trailhead_playground_management/get-your-trailhead-playground-username-and-password (accessed 2026-12-10)
[^s3]: Salesforce Help, "Trailhead Playground and Developer Edition Orgs Overview". https://help.salesforce.com/s/articleView?id=005299078&type=1&language=en_US (accessed 2026-12-10)
[^s4]: Salesforce Help, "Unable to Create New Trailhead Playgrounds" (2025-03-20). https://help.salesforce.com/s/articleView?id=004576372&language=en_US&type=1 (accessed 2026-12-10)
[^s5]: Salesforce Help, "Can't Launch a Trailhead Playground". https://help.salesforce.com/s/articleView?id=005298789&language=en_US&type=1 (accessed 2026-12-10)
