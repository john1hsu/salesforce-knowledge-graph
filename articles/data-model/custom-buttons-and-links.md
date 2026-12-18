---
id: kt:custom-buttons-and-links
type: Feature
title: Custom Buttons and Links
aliases: [custom button, custom link, detail page button, detail page link, list button, URL button, WebLink, JavaScript buttons]
domain: data-model
summary: >-
  Admin-defined buttons and links on an object that open a URL or a Visualforce page from a record detail page,
  related list or list view, using merge fields to pass record data; placed through page layouts and, in Lightning
  Experience, shown as actions.
release: "Winter '27"
status: current
broader: [kt:lightning-experience]
related: [kt:page-layouts, kt:visualforce, kt:lightning-web-components, kt:dynamic-forms, kt:bulk-screen-flows-from-list-views, kt:formula-fields]
relations:
  - {predicate: alternativeTo, object: kt:quick-actions}
  - {predicate: configuredVia, object: kt:page-layouts}
  - {predicate: dependsOn, object: kt:lightning-web-security}
  - {predicate: integratesWith, object: kt:visualforce}
sources:
  - id: s1
    title: "Customize Buttons and Links (Lightning Experience Customization)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_buttons_links
    type: official-learning
    accessed: 2026-12-18
  - id: s2
    title: "Define Custom Buttons and Links to Visualforce Pages"
    publisher: Salesforce Developers (Visualforce Developer Guide)
    url: https://developer.salesforce.com/docs/atlas.en-us.pages.meta/pages/pages_controller_define_custom_buttons.htm
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Use Quick Actions, Custom Buttons, or Apex (JavaScript Button Alternatives)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/modules/lex_javascript_button_migration/units/javascript_button_alternatives
    type: official-learning
    accessed: 2026-12-18
  - id: s4
    title: "Embrace Lightning and Leave JavaScript Buttons Behind"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/en/modules/lex_javascript_button_migration/units/lex_javascript_button_migration_intro
    type: official-learning
    accessed: 2026-12-18
created: 2026-12-18
---

# Custom Buttons and Links

Custom buttons and links let an admin add one-click shortcuts to an object, so users can jump from a record to an external site, another Salesforce page, or a Visualforce page without copying data by hand.[^s1] Each one is defined on the object in Object Manager, given a display type and a content source, and then placed on page layouts.[^s1][^s2] They are one of the oldest point-and-click customizations on the platform, and they still work in Lightning Experience as long as the content is a URL or a Visualforce page.[^s1][^s3]

## How it works

Every custom button or link has a **display type** that decides where it appears:[^s1][^s2]

- **Detail page link** sits in the Custom Links section of the record's details.[^s1][^s2]
- **Detail page button** goes in the layout's Buttons section and shows in the record's action menu.[^s1][^s2]
- **List button** appears on a related list or list view; it can offer checkboxes for multi-record selection.[^s2]

The **content source** is usually a URL built in the formula editor, or a Visualforce page for custom pages or code.[^s1][^s2] URLs take **merge fields**, such as the account name in a search link or billing address fields in a map link, so the target receives live record data.[^s1] Salesforce validates the URL when you save a URL-based button.[^s1] Window behavior is configurable; for example, a Visualforce button set to open in a new window defaults to a height of 600 pixels.[^s1][^s2]

After defining a button or link, you add it to the page layout. In Lightning Experience, buttons and links live on the layout but render in different areas of the Lightning page.[^s1] If a detail page button doesn't appear in the action menu, drag it from the Mobile & Lightning Actions palette category into the "Salesforce Mobile and Lightning Experience Actions" section of the layout.[^s1]

## URL behavior in Lightning Experience

Relative URLs behave differently from external ones. An external URL opens in a new browser tab, while a relative path to a record ID opens in the current tab.[^s3] Adding /e to a record path opens the edit overlay, and a path such as /001/o opens the object's home page.[^s3] Trailhead notes that custom URL buttons or links can replace most old button uses in Lightning.[^s3]

## Limits and gotchas

- **JavaScript buttons don't run in Lightning Experience.** OnClick JavaScript buttons were a Salesforce Classic feature.[^s4]
- **Why JavaScript was dropped:** mixing untrusted JavaScript with the app raised serious security problems, so Lightning uses Lightning Web Security instead.[^s4]
- **Dynamic Forms:** "Custom detail page links are only supported on record pages that don't use Dynamic Forms."[^s1]
- **Unsupported locations:** custom buttons aren't available on the User object or on custom home pages.[^s2]
- **Visualforce on the home page:** a Visualforce page can't serve as a custom link on the home page.[^s2]
- **Activities:** buttons for activities are set on the Task and Event objects, not on a shared Activity object.[^s2]

## When to use it (and when not)

Use a custom URL button or link for simple navigation: opening a record, a filtered page, or an outside site with record values in the URL.[^s1][^s3] For logic that old JavaScript buttons used to run, Trailhead maps each need to a Lightning option.[^s3]

- Field checks, prefilled record creation and list view mass actions fit **quick actions**.[^s3]
- Confirmation pop-ups, API calls and third-party integrations fit **Lightning web component** actions.[^s3]
- Logic that must run before a record saves belongs in **Apex triggers**.[^s3]
- Visualforce quick actions or Visualforce list buttons can carry over existing Visualforce work.[^s3]

Quick actions also work in both Lightning Experience and the Salesforce mobile app.[^s3]

## Connections

Custom buttons and links are part of the **Lightning Experience** user interface and are placed through **page layouts**, which is why they're configured via that node.[^s1] They are an **alternative to quick actions**: URL buttons suit navigation, while quick actions suit guided data entry and mass actions on list views, the same space as **bulk screen flows from list views**.[^s3] Buttons can launch **Visualforce** pages, and their JavaScript successors are **Lightning web components**, which run under **Lightning Web Security**.[^s2][^s3][^s4] **Dynamic Forms** pages limit where custom detail page links show.[^s1] URL values are built with the same formula editor and merge-field syntax used by **formula fields**.[^s1][^s3]

## Sources
[^s1]: Trailhead, "Customize Buttons and Links" (Lightning Experience Customization module). https://trailhead.salesforce.com/content/learn/modules/lex_customization/lex_customization_buttons_links (accessed 2026-12-18)
[^s2]: Salesforce Developers, "Define Custom Buttons and Links to Visualforce Pages", Visualforce Developer Guide. https://developer.salesforce.com/docs/atlas.en-us.pages.meta/pages/pages_controller_define_custom_buttons.htm (accessed 2026-12-18)
[^s3]: Trailhead, "Use Quick Actions, Custom Buttons, or Apex" (JavaScript Button Migration module). https://trailhead.salesforce.com/modules/lex_javascript_button_migration/units/javascript_button_alternatives (accessed 2026-12-18)
[^s4]: Trailhead, "Embrace Lightning and Leave JavaScript Buttons Behind". https://trailhead.salesforce.com/en/modules/lex_javascript_button_migration/units/lex_javascript_button_migration_intro (accessed 2026-12-18)
