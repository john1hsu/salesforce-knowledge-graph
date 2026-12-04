---
id: kt:lightning-apps
type: Feature
title: Lightning Apps
aliases: [Lightning app, Lightning console app, CustomApplication, CustomApplication metadata type, standard navigation app]
domain: platform-architecture
summary: >-
  The Lightning Experience form of a Salesforce app: a named, branded collection of navigation items, utilities and
  page overrides, with standard or console navigation, stored as CustomApplication metadata.
release: "Winter '27"
status: current
broader: [kt:lightning-experience, kt:salesforce-platform]
related: [kt:app-manager, kt:app-launcher, kt:lightning-service-console, kt:lightning-app-builder, kt:salesforce-classic]
relations:
  - {predicate: configuredVia, object: kt:metadata-api}
  - {predicate: queriedWith, object: kt:user-interface-api}
  - {predicate: dependsOn, object: kt:profiles}
  - {predicate: consumedBy, object: kt:salesforce-mobile-app}
sources:
  - id: s1
    title: "CustomApplication (Metadata API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_customapplication.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "Navigate Around (Lightning Experience for Salesforce Classic Users)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/navigate-around
    type: official-learning
    accessed: 2026-12-04
  - id: s3
    title: "Get to Know Lightning Console (Salesforce Console Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.api_console.meta/api_console/sforce_api_console_js_lex_intro.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s4
    title: "Manage Apps (User Interface API Developer Guide)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.260.0.uiapi.meta/uiapi/ui_api_features_apps.htm
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
---

# Lightning Apps

A **Lightning app** is the unit users switch between in Lightning Experience: a named collection of items that together serve one job, such as selling or handling cases.[^s4] Salesforce distinguishes Classic apps, which are essentially sets of tabs managed in Salesforce Classic, from Lightning apps, which can additionally hold Lightning page tabs and utilities such as Sales Dialer and carry their own logo and navigation-bar colour.[^s4] Under the hood both are the same metadata type, **CustomApplication**, which the Metadata API describes as a list of tab references with a description and a logo.[^s1]

## Anatomy of an app

- **Navigation style**: the `navType` field is either Standard or Console, and `uiType` marks whether the app is a Classic (Aloha) or Lightning app; neither can be changed after creation.[^s1]
- **Navigation items**: the `tabs` list (named `tab` before API 42.0), where built-in tabs carry a `standard-` prefix such as `standard-Account`.[^s1]
- **Form factors**: `formFactors` declares where the app appears: Large for desktop Lightning Experience and Small for the Salesforce mobile app, with Small supported for Lightning apps from API 47.0.[^s1]
- **Utility bar**: the `utilityBar` field names a utility bar by developer name; because utility bars can be shared, Salesforce advises giving each Lightning app its own.[^s1]
- **Page overrides**: `actionOverrides` assign Lightning pages as an app's record or home pages, and `profileActionOverrides` narrow that assignment to specific profiles.[^s1]
- **Branding**: the `brand` element stores header colours as hex values, a logo reference and whether the app overrides the org theme.[^s1]

## Standard versus console navigation

In a standard-navigation app a user works on one record at a time, as on a website.[^s2] A console app instead opens each record in a workspace tab and its related records in subtabs, with a split view that keeps a list view beside the open records.[^s2][^s3] Workspace tabs can be refreshed, pinned or closed from a tab menu, and Ctrl-click or Cmd-click opens a navigation item in a new workspace tab.[^s3] Salesforce ships built-in Sales Console and Service Console apps, and the Console JavaScript workspace API works only inside a Lightning console app or from a utility bar page.[^s2][^s3]

Console apps carry extra configuration: `workspaceConfig` holds one mapping per tab and can name the primary tab under which that tab opens as a subtab, and `consoleConfig` holds keyboard shortcuts, refresh behaviour and optional tab limits of 5, 10, 20 or 30 primary tabs and 5, 10 or 15 subtabs.[^s1] A Lightning console is identified by `navType` Console, while the older `isServiceCloudConsole` flag is true only for Classic consoles.[^s1]

## Limits and gotchas

- End users can add, reorder and remove items on the navigation bar, but cannot delete or rename the default items an admin placed there.[^s2]
- The navigation bar holds at most 50 items, and each favourites type is capped at 200 entries.[^s2]
- `isNavPersonalizationDisabled` (API 43.0) turns off that personalization per Lightning app, and a separate flag stops automatic temporary tabs in standard-navigation apps.[^s1]
- A profile-specific page override cannot be removed with `destructiveChanges.xml`; retrieve the app, set the override type back to default and redeploy.[^s1]
- Classic apps in packages built at API 38.0 or later must include the Large form factor to show up in Lightning desktop.[^s1]
- Standard apps are retrievable only from API 30.0, use a `standard__` prefix (for example `standard__Chatter`), and packaged apps take a namespace prefix.[^s1]

## When to use one (and how to choose the style)

Create a separate Lightning app when a group of users needs a distinct set of objects, pages and tools; branding helps them tell apps apart when they switch.[^s4] Choose console navigation for high-volume, multitasking work such as service agents juggling cases, and standard navigation for record-by-record work.[^s2][^s3] Because `navType` is fixed after creation, decide the style up front; switching later means building a new app.[^s1] For source-driven teams, keep apps in version control as `.app` files in the `applications` folder rather than editing them only in Setup.[^s1] Custom UIs can list a user's apps and navigation items, and record the last app used, through the User Interface API's apps resources.[^s4]

## Connections

Lightning apps are a core building block of **Lightning Experience** (`kt:lightning-experience`) on the **Salesforce Platform** (`kt:salesforce-platform`), and the Lightning counterpart of the tab-set apps of **Salesforce Classic** (`kt:salesforce-classic`).[^s4] Admins create and edit them in **App Manager** (`kt:app-manager`); users switch between them in the **App Launcher** (`kt:app-launcher`).[^s3] Their record and home page overrides point to pages built in **Lightning App Builder** (`kt:lightning-app-builder`), and profile-scoped overrides depend on **profiles** (`kt:profiles`).[^s1] The **Lightning Service Console** (`kt:lightning-service-console`) is a console-navigation app.[^s2] Apps are deployable as CustomApplication through the **Metadata API** (`kt:metadata-api`), can target the **Salesforce mobile app** (`kt:salesforce-mobile-app`) via the Small form factor, and are readable at runtime through the **User Interface API** (`kt:user-interface-api`).[^s1][^s4]

## Sources
[^s1]: Salesforce Developers, "CustomApplication (Metadata API Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.api_meta.meta/api_meta/meta_customapplication.htm (accessed 2026-12-04)
[^s2]: Trailhead, "Navigate Around". https://trailhead.salesforce.com/content/learn/modules/lightning-experience-for-salesforce-classic-users/navigate-around (accessed 2026-12-04)
[^s3]: Salesforce Developers, "Get to Know Lightning Console". https://developer.salesforce.com/docs/atlas.en-us.api_console.meta/api_console/sforce_api_console_js_lex_intro.htm (accessed 2026-12-04)
[^s4]: Salesforce Developers, "Manage Apps (User Interface API)". https://developer.salesforce.com/docs/atlas.en-us.260.0.uiapi.meta/uiapi/ui_api_features_apps.htm (accessed 2026-12-04)
