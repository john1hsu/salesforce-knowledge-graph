---
id: kt:lightning-experience-configuration-converter
type: Tool
title: Lightning Experience Configuration Converter
aliases: [Configuration Converter, LEX Configuration Converter, Lightning Configuration Converter]
domain: platform-architecture
summary: >-
  A standalone, Heroku-hosted Salesforce tool that scanned an org for Classic-era customizations (JavaScript buttons,
  Visualforce pages, hard-coded URLs, actions and buttons, AppExchange packages) and converted many of them to
  Lightning-friendly equivalents; Salesforce retired it with the other Lightning Adoption apps on January 10, 2025.
release: "Winter '27"
status: retired
broader: [kt:lightning-experience]
related: [kt:salesforce-classic, kt:visualforce, kt:quick-actions]
relations:
  - {predicate: partOf, object: kt:lightning-experience-transition-assistant}
  - {predicate: replacedBy, object: kt:salesforce-optimizer}
  - {predicate: dependsOn, object: kt:heroku}
sources:
  - id: s1
    title: "Get Started with the Lightning Experience Configuration Converter"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=lcc_get_started.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Retirement of Lightning Adoption Apps (Knowledge Article 003960765)"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=003960765&amp=&type=1
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "How to Transition to Lightning Experience (Spring '24)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/lex.pdf
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "Convert JavaScript Buttons to Lightning-Friendly Alternatives with the Lightning Experience Configuration Converter"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2018/06/convert-javascript-buttons-to-lightning-friendly-alternatives-with-the-lightning-experience-configuration-converter
    type: official-blog
    accessed: 2026-12-13
  - id: s5
    title: "Preparing Visualforce for Lightning"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2019/10/preparing-visualforce-for-lightning
    type: official-blog
    accessed: 2026-12-13
  - id: s6
    title: "Salesforce Lightning Transition Apps Retired Amid 98.1% Adoption"
    publisher: Salesforce Ben
    url: https://www.salesforceben.com/salesforce-lightning-transition-apps-retired-amid-98-1-adoption/
    type: news
    accessed: 2026-12-13
created: 2026-12-13
---

# Lightning Experience Configuration Converter

The **Lightning Experience Configuration Converter** was a Salesforce tool for moving an org from Salesforce Classic to Lightning Experience. It ran outside Salesforce as a standalone application, scanned an org for customizations that behave poorly or not at all in Lightning Experience, and in many cases converted them with a single click.[^s1] It was available in Professional, Enterprise, Performance, Unlimited and Developer Editions, in English only.[^s1] Salesforce retired it on January 10, 2025, together with the Transition Assistant and the Readiness Check; after that date the Lightning Adoption apps can no longer be used in orgs on Spring '25 and later.[^s2]

## How it worked

The converter launched in June 2018 with a narrow job: find simple JavaScript buttons and recreate them as Lightning components, quick actions or other declarative solutions, without touching the original buttons.[^s4] Admins logged in with sandbox or Developer Edition credentials, listed the objects to scan one at a time, refreshed the button list, and then chose either Convert or Convert and Deploy, the latter adding the new alternatives to page layouts.[^s4] Before committing, they could preview the generated component code or the declarative steps.[^s4]

Its scope later widened. Salesforce's documentation describes scans covering Visualforce pages, JavaScript buttons and links, hard-coded URLs, actions and buttons, and AppExchange packages.[^s1][^s3] Results appeared on separate tabs, and a User Impact column helped admins decide what to fix first.[^s3] Running scans and conversions required both the Customize Application and Modify All Data permissions.[^s3] From October 2019, JavaScript scan results appeared only inside the converter rather than as emailed attachments.[^s3]

A 2019 beta added a Visualforce page tool. It listed every Visualforce page accessed in the last 90 days, with average daily views, the profiles that used each page, and known Lightning incompatibilities. It could also apply or remove Lightning Experience stylesheets in one click.[^s5]

Because the converter was a separate application, it pulled data from the customer's org into Heroku for processing, and Salesforce noted that downstream processors, including third parties, might be involved.[^s1]

## Limits and gotchas

- Not every JavaScript button could be rebuilt; only the simpler "URL hack" buttons were converted, and complex ones needed manual work.[^s4][^s3]
- List view buttons and managed-package items were not supported, and converted items received an "LCC" prefix on their API names.[^s3]
- Hard-coded URLs inside Chatter posts, Knowledge articles, packages and workflows could not be updated automatically.[^s3]
- Salesforce advised testing converted components thoroughly in a sandbox before deploying them to production.[^s4][^s3]

## Retirement and what replaced it

Salesforce explained the retirement by pointing to 98.1% Lightning Experience adoption across orgs and a sharp drop in use of the adoption apps.[^s2] Its retirement notice links to the general *How to Transition to Lightning Experience* guide and to articles on switching between interfaces rather than naming a single successor tool.[^s2] Press coverage at the time said Salesforce recommended running Salesforce Optimizer instead.[^s6] Optimizer has since been retired too, so remaining Classic-era buttons and pages now have to be inventoried and rebuilt by hand, typically as quick actions or Lightning components.

## Connections

The converter was a part of the **Lightning Experience Transition Assistant**: the Readiness Check pointed admins to it for actions, JavaScript buttons, Visualforce pages, packages and hard-coded URLs.[^s3] Its purpose was to retire dependencies on **Salesforce Classic**, and its main outputs were **quick actions** and Lightning components in place of JavaScript buttons.[^s4] It inspected **Visualforce** pages for Lightning compatibility,[^s5] and it depended on **Heroku** to process scanned org data.[^s1] Its stated replacement was **Salesforce Optimizer**.[^s6] It sits under **Lightning Experience**, the interface it helped orgs adopt.[^s2]

## Sources

[^s1]: Salesforce Help, "Get Started with the Lightning Experience Configuration Converter". https://help.salesforce.com/s/articleView?id=lcc_get_started.htm&language=en_US&type=5 (accessed 2026-12-13)
[^s2]: Salesforce Help, "Retirement of Lightning Adoption Apps" (Knowledge Article 003960765, 2025). https://help.salesforce.com/s/articleView?id=003960765&amp=&type=1 (accessed 2026-12-13)
[^s3]: Salesforce, "How to Transition to Lightning Experience" (Spring '24). https://resources.docs.salesforce.com/latest/latest/en-us/sfdc/pdf/lex.pdf (accessed 2026-12-13)
[^s4]: Salesforce Developers Blog, "Convert JavaScript Buttons to Lightning-Friendly Alternatives with the Lightning Experience Configuration Converter" (2018). https://developer.salesforce.com/blogs/2018/06/convert-javascript-buttons-to-lightning-friendly-alternatives-with-the-lightning-experience-configuration-converter (accessed 2026-12-13)
[^s5]: Salesforce Developers Blog, "Preparing Visualforce for Lightning" (2019). https://developer.salesforce.com/blogs/2019/10/preparing-visualforce-for-lightning (accessed 2026-12-13)
[^s6]: Salesforce Ben, "Salesforce Lightning Transition Apps Retired Amid 98.1% Adoption" (2025). https://www.salesforceben.com/salesforce-lightning-transition-apps-retired-amid-98-1-adoption/ (accessed 2026-12-13)
