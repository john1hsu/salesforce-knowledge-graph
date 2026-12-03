---
id: kt:flow-text-templates
type: Feature
title: Flow Text Templates
aliases: [text template, flow text template resource, text template flow resource]
domain: automation
summary: >-
  A Flow Builder resource that stores a reusable block of rich or plain text with merge fields, used for
  email bodies, Chatter posts, approval comments and on-screen text.
release: "Winter '27"
status: current
broader: [kt:flow-builder]
related: [kt:flow-variables, kt:flow-formula-resources, kt:flow-choice-resources, kt:subflows]
relations:
  - {predicate: consumedBy, object: kt:send-email-action}
  - {predicate: consumedBy, object: kt:record-triggered-flow}
  - {predicate: consumedBy, object: kt:screen-flow}
  - {predicate: contrastsWith, object: kt:email-templates}
sources:
  - id: s1
    title: "Text Template Flow Resource"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.flow_ref_resources_texttemplate.htm&type=5
    type: official-docs
    accessed: 2026-12-03
  - id: s2
    title: "Communicate Using the Action Element"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/communicate-with-users-flow
    type: official-learning
    accessed: 2026-12-03
  - id: s3
    title: "Get Records and Create An Email Template"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/projects/build-a-donor-email-flow-for-nonprofit-success-pack-npsp/get-records-and-create-an-email-template
    type: official-learning
    accessed: 2026-12-03
  - id: s4
    title: "Understanding and Creating Flow Variables"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-basics/learn-about-flow-variables
    type: official-learning
    accessed: 2026-12-03
  - id: s5
    title: "Automate This! — Use Text Templates in Record-Triggered Flows with Nana Gregg"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2022/automate-this-use-text-templates-in-record-triggered-flows-with-nana-gregg
    type: official-blog
    accessed: 2026-12-03
created: 2026-12-03
---

# Flow Text Templates

A **text template** is a Flow Builder resource that holds text the flow can reuse and change as it runs.[^s1] It can be anything from a single word to several paragraphs, and it can embed merge fields that pull in values from other resources.[^s2] Trailhead describes text templates as close cousins of constants that can carry a large amount of formatted text, such as an email body or a block of instructions reused across several screens.[^s4] The Salesforce Admins team calls them an underused feature of record-triggered flows and likens them to a souped-up mail merge document.[^s5]

## How it works

A text template has three fields: an **API Name**, an optional **Description**, and the **Text Template** body itself.[^s1] The API name only has to be unique within the current flow. It may contain letters, digits and underscores, must start with a letter, can't end with an underscore and can't contain two underscores in a row.[^s1]

The body is built in an editor with an **Insert a resource** picker. Picked values appear as merge references such as `{!Get_Opportunity.Amount}`, a related field like `{!Get_Opportunity.npsp__Primary_Contact__r.FirstName}`, or a global variable like `{!$User.FirstName}`.[^s3] Templates can merge variables and screen component values, and Trailhead recommends inserting references with the picker rather than typing them, because the merge syntax is easy to get wrong.[^s4] Once saved, the template can be selected in any Flow Builder field that accepts a text resource.[^s2]

Each template is either rich text or plain text. **Rich text** is the default. It controls font, size, color and alignment, and supports HTML links and bulleted or numbered lists.[^s1] The Admins blog adds that rich text can hold bold, underlined text and images.[^s5] **Plain text** is chosen from the same drop-down menu.[^s1]

## Common uses

- **Chatter posts:** Trailhead's example template begins with `@[{!$Record.OwnerId}]` to mention the record owner, and the Post to Chatter action uses the template as its Message.[^s2]
- **Email bodies:** a donor thank-you flow stores the email in a template and merges in the amount, close date and primary contact name.[^s3] Salesforce Help gives a similar example: a confirmation email for an event registration.[^s1]
- **Approval submissions:** the Submit for Approval action can take a text template as the comment sent to the approver.[^s2]
- **Notifications from record-triggered flows:** the Admins blog suggests opportunity-stage Chatter posts, hot-account alerts, Slack messages and case confirmation emails.[^s5]

## Limits and gotchas

- **Format must match the consumer.** If a rich text template is the body of a Chatter post, the post shows unwanted HTML tags, so set it to plain text.[^s2]
- **Plain text for some actions.** Salesforce Help says Send Email core actions use plain text, and some custom or AppExchange actions also expect plain text.[^s1]
- **Subjects:** the Admins blog says email subjects must be plain text. It also advises testing both formats wherever a template is used.[^s5]
- **Spacing:** for a rich text email, leave only one return between lines, or the paragraphs arrive with extra space.[^s3]
- **No published limits:** none of the sources opened this run give a character limit for text templates, so check limits in a sandbox before relying on very long bodies.[^s1]

## When to use it (and when not)

Use a text template when a flow needs a block of text with merged values, especially one reused in several places. Prefer a **formula resource** when the value must be computed with functions, and a **constant** for a fixed short value.[^s4] An Email Alert action is the alternative: it sends an email template maintained outside the flow, whose merge fields use a different syntax (for example `{{{Recipient.Name}}}`).[^s2] To share notification wording across several flows, the Admins blog suggests putting the templates in a subflow and passing values in as input variables.[^s5]

## Connections

Text templates are resources of **Flow Builder**, next to **flow variables**, **formula resources** and **choice resources**.[^s4] They are consumed by the **Send Email action**, by **record-triggered flow** notifications and by **screen flow** screens.[^s1][^s5] They contrast with **email templates**, the separately maintained templates that email alerts send.[^s2] Centralising templates in **subflows** keeps notification text consistent across automations.[^s5]

## Sources
[^s1]: Salesforce Help, "Text Template Flow Resource". https://help.salesforce.com/s/articleView?id=sf.flow_ref_resources_texttemplate.htm&type=5 (accessed 2026-12-03)
[^s2]: Trailhead, "Communicate Using the Action Element". https://trailhead.salesforce.com/content/learn/modules/data-and-actions-in-flows/communicate-with-users-flow (accessed 2026-12-03)
[^s3]: Trailhead, "Get Records and Create An Email Template". https://trailhead.salesforce.com/content/learn/projects/build-a-donor-email-flow-for-nonprofit-success-pack-npsp/get-records-and-create-an-email-template (accessed 2026-12-03)
[^s4]: Trailhead, "Understanding and Creating Flow Variables". https://trailhead.salesforce.com/content/learn/modules/flow-basics/learn-about-flow-variables (accessed 2026-12-03)
[^s5]: Salesforce Admins, "Automate This! — Use Text Templates in Record-Triggered Flows with Nana Gregg". https://admin.salesforce.com/blog/2022/automate-this-use-text-templates-in-record-triggered-flows-with-nana-gregg (accessed 2026-12-03)
