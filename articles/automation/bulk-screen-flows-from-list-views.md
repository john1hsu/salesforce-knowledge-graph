---
id: kt:bulk-screen-flows-from-list-views
type: Feature
title: Bulk Screen Flows from List Views
aliases: [screen flow mass quick action, mass quick action screen flow, run a flow on selected list view records, flow list view button, multi-record screen flow, ids collection variable]
domain: automation
summary: >-
  The ways to launch a flow on several records a user selects in a list view or related list: a Winter '27
  mass quick action of type Flow that opens a screen flow in a modal, or the older custom list button that
  calls the flow's URL. Both pass the selected record Ids into a text collection input variable named ids.
release: "Winter '27"
status: current
broader: [kt:screen-flow, kt:flow-distribution]
related: [kt:data-table-screen-component, kt:get-records-element, kt:flow-bulkification, kt:list-views]
relations:
  - {predicate: dependsOn, object: kt:flow-variables}
  - {predicate: dependsOn, object: kt:quick-actions}
  - {predicate: configuredVia, object: kt:lightning-app-builder}
  - {predicate: alternativeTo, object: kt:custom-buttons-and-links}
  - {predicate: dependsOn, object: kt:lightning-experience}
sources:
  - id: s1
    title: "Run a Flow from a Custom List View Button"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_flow_distribute_internal_url_list_button.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s2
    title: "Mass Quick Action Considerations"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=mass_quick_actions_considerations.htm&type=5
    type: official-docs
    accessed: 2026-12-17
  - id: s3
    title: "Jen's Top Winter '27 Release Features For Admins"
    publisher: Salesforce Admins Blog (Jennifer W. Lee)
    url: https://admin.salesforce.com/blog/2026/jens-top-winter-27-release-features-for-admins
    type: official-blog
    accessed: 2026-12-17
  - id: s4
    title: "Winter '27 Release: Trigger Salesforce Flows With Multiple Records"
    publisher: Salesforce Ben (Tim Combridge)
    url: https://www.salesforceben.com/winter-27-release-trigger-salesforce-flows-with-multiple-records/
    type: community
    accessed: 2026-12-17
  - id: s5
    title: "Passing Multiple Records to Flow"
    publisher: Salesforce Time (Yumi Ibrahimzade)
    url: https://salesforcetime.com/2021/05/13/passing-multiple-records-to-flow/
    type: community
    accessed: 2026-12-17
  - id: s6
    title: "Using Flow to Delete Multiple Records from a List View"
    publisher: Salesforce Time (Yumi Ibrahimzade)
    url: https://salesforcetime.com/2022/12/08/using-flow-to-delete-multiple-records-from-a-list-view/
    type: community
    accessed: 2026-12-17
created: 2026-12-17
---

# Bulk Screen Flows from List Views

Users often need to act on many records at once: reassign a batch of cases, edit a set of contacts side by side, or delete a selection of records with a confirmation step. Salesforce supports this by letting a flow start from records a user ticks in a list view, and since Winter '27 from a related list too.[^s3] There are two ways to do it. The native route is a **mass quick action** of type Flow, which opens a screen flow in a modal and hands it every selected record Id.[^s3] The older route is a **custom list button** that points at the flow's URL.[^s1] Both rely on the same contract: the flow declares a text collection input variable named `ids`.[^s1][^s3]

## How it works

**The `ids` variable.** Create a Variable resource with the API name `ids`, data type Text, "Allow multiple values (collection)" selected, and Available for input.[^s1] The name must be exactly `ids`, and community authors stress that the match is case sensitive.[^s1][^s5][^s6] By contrast, a button on a single record's detail page passes one record through an input named `id`, not `ids`.[^s5]

**Mass quick action (Winter '27).** Starting in Winter '27, an admin can set up a mass quick action on a list view or related list that launches a screen flow. The flow receives every selected record Id and opens in a new modal.[^s3] To set it up, create a quick action with Action Type Flow under the object's Buttons, Links, and Actions. For a list view, add it to the List View Button Layout under "List View Actions in Lightning Experience".[^s3][^s4] For a related list, add the action to a Dynamic Related List – Single component in Lightning App Builder. The flow can also declare a `recordId` text variable to receive the parent record's Id.[^s3]

**Custom list button (older route).** Build a screen flow or an autolaunched flow, activate it, and copy its URL (for example `/flow/My_Flow`) from the flow's details page.[^s1] Then create a button with Display Type **List Button** and a URL of `/lightning/flow/My_Flow`, and add it to the object's List View Button Layout.[^s1] Selected Ids reach the flow automatically, with nothing added to the URL.[^s5] Community examples add a `retURL` parameter so users land back on the list view when the flow finishes.[^s6]

**Inside the flow.** Process the collection in bulk rather than record by record. A Get Records element that filters on Id **In** `ids` loads all selected records in one query, which avoids a query inside a loop and the risk of hitting the 100-SOQL-query limit.[^s5] A typical screen flow then shows the records in an editable Data Table and saves the edits with one Update Records element.[^s4] Another pattern counts the Ids first and shows a message if the user selected none, before a Delete Records element removes the rest.[^s6]

## Limits and gotchas

- **95 Ids from list buttons:** Salesforce Help says list views can send 95 or fewer Ids to a flow through a custom list button.[^s1]
- **Lightning only:** mass quick actions work only in Lightning Experience apps, including console apps. The Winter '27 flow action is likewise for Lightning, not Classic.[^s2][^s4]
- **No sites or mobile:** general mass quick action rules say they can't run in Experience Cloud sites, and in the mobile app the button may appear but does nothing.[^s2]
- **Selection required:** at least one record must be selected, and list view checkboxes appear only when a mass action is available.[^s2]
- **Deployment gaps:** the Tooling API, AppExchange packages and change sets can't add mass quick actions to a list view button layout, so plan a manual step.[^s2]
- **Related list scope:** a mass action on a related list acts on the selected child records, not on the parent record.[^s2]
- **Downstream load:** every selected record can fire triggers and record-triggered flows, so test governor limits with realistic selections.[^s4]
- **Permissions to build:** creating and activating flows needs the Manage Flow permission.[^s1]

## When to use it (and when not)

Use the Winter '27 mass quick action when users need a guided screen, such as a review table or a confirmation step, over records they pick by hand. It opens in a modal and also works from related lists.[^s3][^s4] Keep a custom list button only where an existing implementation already uses one, or where an autolaunched flow needs no screen. In that case, plan around the 95-Id limit.[^s1] For a simple field change with no logic, a standard mass quick action of type Update Record may be enough.[^s2] Because a selection is a small, hand-picked set (95 Ids at most through a list button), large-volume changes belong in background automation rather than a user-launched flow.[^s1]

## Connections

This feature is a **flow distribution** method for **screen flows**: it is one more way to put a flow in front of users.[^s1][^s3] It **depends on flow variables**, through the `ids` input contract, and on **quick actions**, through the Flow action type. It only runs in **Lightning Experience**, and its related-list form is **configured in Lightning App Builder**.[^s2][^s3] The older method uses **custom buttons and links**, which it now largely replaces for screen flows.[^s1][^s4] Inside the flow, the **Get Records** element, the **Data Table** component and **flow bulkification** practices keep processing to one query and one update.[^s4][^s5]

## Sources
[^s1]: Salesforce Help, "Run a Flow from a Custom List View Button". https://help.salesforce.com/s/articleView?language=en_US&id=platform.automate_flow_distribute_internal_url_list_button.htm&type=5 (accessed 2026-12-17)
[^s2]: Salesforce Help, "Mass Quick Action Considerations". https://help.salesforce.com/s/articleView?language=en_US&id=mass_quick_actions_considerations.htm&type=5 (accessed 2026-12-17)
[^s3]: Salesforce Admins Blog (Jennifer W. Lee), "Jen's Top Winter '27 Release Features For Admins". https://admin.salesforce.com/blog/2026/jens-top-winter-27-release-features-for-admins (accessed 2026-12-17)
[^s4]: Salesforce Ben (Tim Combridge), "Winter '27 Release: Trigger Salesforce Flows With Multiple Records". https://www.salesforceben.com/winter-27-release-trigger-salesforce-flows-with-multiple-records/ (accessed 2026-12-17)
[^s5]: Salesforce Time (Yumi Ibrahimzade), "Passing Multiple Records to Flow". https://salesforcetime.com/2021/05/13/passing-multiple-records-to-flow/ (accessed 2026-12-17)
[^s6]: Salesforce Time (Yumi Ibrahimzade), "Using Flow to Delete Multiple Records from a List View". https://salesforcetime.com/2022/12/08/using-flow-to-delete-multiple-records-from-a-list-view/ (accessed 2026-12-17)
