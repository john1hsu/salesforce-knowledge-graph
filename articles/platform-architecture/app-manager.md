---
id: kt:app-manager
type: Tool
title: App Manager
aliases: [Lightning Experience App Manager, Setup App Manager, Lightning App Wizard, New Lightning App wizard]
domain: platform-architecture
summary: >-
  The Setup page in Lightning Experience that lists an org's Salesforce apps (Classic and Lightning) and connected
  apps in one table, and is where admins create, edit, upgrade and assign Lightning apps or start a new connected app.
release: "Winter '27"
status: current
broader: [kt:lightning-experience, kt:salesforce-platform]
related: [kt:app-launcher, kt:lightning-app-builder, kt:connected-apps, kt:lightning-service-console, kt:macros]
relations:
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: dependsOn, object: kt:profiles}
  - {predicate: dependsOn, object: kt:permission-sets}
  - {predicate: integratesWith, object: kt:lightning-apps}
  - {predicate: integratesWith, object: kt:experience-cloud}
sources:
  - id: s1
    title: "Create and Customize Lightning Apps (Lightning Experience Customization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_apps
    type: official-learning
    accessed: 2026-12-04
  - id: s2
    title: "Pro Tip: Upgrade Your Salesforce Apps for Lightning Experience"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/pro-tip-upgrade-salesforce-apps-lightning-experience
    type: official-blog
    accessed: 2026-12-04
  - id: s3
    title: "Optimize Salesforce Navigation & Setup"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_migration_whatsnew/lex_migration_whatsnew_nav_setup
    type: official-learning
    accessed: 2026-12-04
  - id: s4
    title: "Manage Your App and Grant User Access (Salesforce Multi-Framework)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/multiframework/guide/mfw-manage.html
    type: official-docs
    accessed: 2026-12-04
  - id: s5
    title: "Create a Connected App (Build a Connected App for API Integration)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/build-a-connected-app-for-api-integration/create-a-connected-app
    type: official-learning
    accessed: 2026-12-04
created: 2026-12-04
---

# App Manager

**App Manager** is the Setup page in Lightning Experience where an admin sees every Salesforce app and connected app in the org and manages them. It is reached from Setup by typing "App" in Quick Find and choosing App Manager, and Trailhead calls it the go-to place for Lightning Experience apps.[^s1] Its per-row drop-down menus are the entry point for editing, upgrading and managing individual apps.[^s2][^s5]

## What it shows

The list combines Classic apps, Lightning apps and connected apps; an App Type column tells them apart and clicking a column header sorts the table.[^s1] A **Visible in Lightning Experience** column marks apps that appear in the App Launcher: a Classic app with the checkmark works in Lightning but misses Lightning-only features, while one without it is Classic-only.[^s1] Newer app kinds show up here too: Salesforce Multi-Framework apps are listed with the type "Multi-Framework", whereas standard LWR or Aura Experience Cloud sites appear as "Community".[^s4]

## How it works

- **New Lightning App** opens the Lightning App Wizard: app name, description, image and primary colour, app options, utility items, navigation items, and the user profiles that get the app.[^s1]
- **Navigation items** can be most standard and custom objects, Visualforce, Lightning component, web and Lightning page tabs; the Home tab placed first becomes the app's landing page.[^s1]
- **Utility bar**: each Lightning app can enable a footer bar of productivity tools, such as integrated voice, that stays available on every page.[^s1][^s3]
- **New Connected App** starts the connected-app form (name, API name, contact email, OAuth settings); after saving, Manage Connected Apps shows the consumer key and secret behind identity verification.[^s5]
- **Upgrade** on a custom Classic app copies it into a new Lightning app and leaves the original untouched, so both appear in App Manager; the option is not offered for standard Classic apps.[^s2]

## Limits and gotchas

- App images must be a JPG, PNG, BMP or GIF under 5 MB; a 128 by 128 pixel image gives the best result, and larger ones are resized.[^s1]
- Users cannot personalize a navigation bar beyond 50 items, so an app shipped with 32 items leaves room for 18 personal additions.[^s3]
- Per-app App Options can disable end-user personalization of nav items and temporary tabs; Salesforce recommends this over the org-wide personalization switch.[^s3]
- The row menu depends on ownership: an org that built a connected app sees Edit and Manage, but one that installed it, for example from a managed package, sees only Manage.[^s5]
- Custom Classic apps created after Lightning Experience was enabled are hidden there until "Show in Lightning Experience" is selected; Classic console apps are not supported in Lightning at all.[^s2]
- For metadata-defined Multi-Framework apps, App Manager only edits the label and description; other settings are changed in the DX project and redeployed.[^s4]
- App visibility is not data access: a user given an app but lacking object or field permissions sees an empty or partial UI rather than an error.[^s4]

## When to use it (and when not)

Use App Manager to create or restyle a Lightning app, choose its navigation and utility items, assign it to profiles, or move a custom Classic app to Lightning.[^s1][^s2] To change the order or visibility of apps for all users in the App Launcher, use the separate **App Menu** page instead.[^s3] Page layouts inside an app are built in Lightning App Builder, which the app's default record pages reference.[^s2] For anything deployed through source control, treat App Manager as a viewer and change the metadata, as the Multi-Framework guide advises.[^s4]

## Connections

App Manager sits under **Lightning Experience** (`kt:lightning-experience`) on the **Salesforce Platform** (`kt:salesforce-platform`) and is where **Lightning apps** (`kt:lightning-apps`) are defined; those apps surface to users through the **App Launcher** (`kt:app-launcher`), whose order is set in App Menu.[^s1][^s3] Its record-page overrides point to pages built in **Lightning App Builder** (`kt:lightning-app-builder`).[^s2] It is also the starting point for **connected apps** (`kt:connected-apps`).[^s5] Access to an app comes from **profiles** (`kt:profiles`) set in the wizard or from **permission sets** (`kt:permission-sets`), and apps defined as CustomApplication metadata can be deployed through the **Metadata API** (`kt:metadata-api`) instead of Setup.[^s1][^s4] Externally hosted Multi-Framework apps run on **Experience Cloud** (`kt:experience-cloud`) sites and are managed there.[^s4] Console apps such as the **Lightning Service Console** (`kt:lightning-service-console`) replace Classic consoles, which Lightning does not support.[^s2] Utility items chosen in the wizard put tools in an app's footer on every page, which is the surface the **Macros** utility (`kt:macros`) uses.[^s1]

## Sources
[^s1]: Trailhead, "Create and Customize Lightning Apps". https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_apps (accessed 2026-12-04)
[^s2]: Salesforce Admins, "Pro Tip: Upgrade Your Salesforce Apps for Lightning Experience". https://admin.salesforce.com/pro-tip-upgrade-salesforce-apps-lightning-experience (accessed 2026-12-04)
[^s3]: Trailhead, "Optimize Salesforce Navigation & Setup". https://trailhead.salesforce.com/content/learn/modules/lex_migration_whatsnew/lex_migration_whatsnew_nav_setup (accessed 2026-12-04)
[^s4]: Salesforce Developers, "Manage Your App and Grant User Access". https://developer.salesforce.com/docs/platform/multiframework/guide/mfw-manage.html (accessed 2026-12-04)
[^s5]: Trailhead, "Create a Connected App". https://trailhead.salesforce.com/content/learn/projects/build-a-connected-app-for-api-integration/create-a-connected-app (accessed 2026-12-04)
