---
id: kt:display-text-and-image-screen-components
type: Feature
title: Display Text and Display Image Screen Components
aliases: [Display Text component, Display Image component, flow Display Text, flow Display Image, screen flow text and images]
domain: automation
summary: >-
  Two standard screen flow components for showing content rather than collecting it: Display Text renders rich,
  merge-field-driven text (and inline images), and Display Image renders a .png or .jpg static resource with optional
  size, alignment, CSS and alt text.
release: "Winter '27"
status: current
broader: [kt:screen-flow]
related: [kt:reactive-screen-components, kt:flow-screen-sections-and-columns, kt:flow-screen-component-visibility, kt:flow-formula-resources, kt:message-screen-component]
relations:
  - {predicate: dependsOn, object: kt:static-resources}
  - {predicate: consumedBy, object: kt:experience-cloud}
  - {predicate: alternativeTo, object: kt:custom-flow-screen-components}
sources:
  - id: s1
    title: "Display Text Screen Output Component"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.flow_ref_elements_screencmp_display_text.htm&language=en&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s2
    title: "Display Image Screen Input Component"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=platform.flow_ref_elements_screencmp_display_image.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s3
    title: "Standard Flow Screen Components"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?language=en_US&id=sf.flow_ref_elements_screencmp.htm&type=5
    type: official-docs
    accessed: 2026-12-18
  - id: s4
    title: "Build a No-Code Image Component With Flow Builder"
    publisher: Salesforce Admins Blog (LeeAnne Rimel)
    url: https://admin.salesforce.com/blog/2019/build-a-no-code-image-component-with-flow-builder
    type: official-blog
    accessed: 2026-12-18
  - id: s5
    title: "Improve Screens: Buttons, Layouts, and Data Quality"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/screen-flows/improve-the-look-and-feel-of-your-screens
    type: official-learning
    accessed: 2026-12-18
  - id: s6
    title: "Meet the Flow Message Screen Component (and Why You'll Use It Everywhere)"
    publisher: Salesforce Ben (Christine Marshall)
    url: https://www.salesforceben.com/meet-the-flow-message-screen-component-and-why-youll-use-it-everywhere/
    type: community
    accessed: 2026-12-18
created: 2026-12-18
---

# Display Text and Display Image Screen Components

**Display Text** and **Display Image** are the two standard screen flow components whose job is to show content rather than capture input. Display Text puts formatted text on a screen, such as a confirmation that summarizes what the flow just did.[^s1] Display Image places a picture stored as a static resource on a screen.[^s2] Salesforce Help's list of standard components labels Display Text an *output* component and, oddly, files Display Image as an *input* component even though it collects nothing.[^s3]

## Display Text: how it works

Display Text has an API Name and a single text box edited with a rich text editor. The editor offers font family, size and color; bold, italic and underline; bulleted and numbered lists; indenting and left, center or right alignment; hyperlinks; and Header 1–6 paragraph styles.[^s1] Links must start with a supported prefix such as `https:`, `/`, `mailto:` or `sfdc:`.[^s1] The text can reference flow resources and other components on the same screen. When it references a choice, it shows the choice's label, not its stored value.[^s1]

Images can be added inside the text. An image uploaded there goes to Salesforce Files, but Help warns that Files images don't always render correctly on Experience Cloud sites.[^s1] The safer option is a static resource: you can upload one or pick an existing one from inside the component, and static resource images are packageable and render correctly on Experience Cloud.[^s1] Help also says to give informational images alt text and leave decorative ones without it.[^s1]

## Display Image: how it works

Display Image needs only one attribute, **Image Name**: the name of a static resource that holds a .png or .jpg file.[^s2] Optional attributes control **Horizontal Alignment** (left, center or right), **Image Height** and **Image Width** (a number with a unit, a percentage of the container, or a bare number read as pixels), free-form **Image CSS** for effects such as rounded corners or shadows, and **Image Alt Text**.[^s2] If alt text is left empty, screen readers read the file path; set it to `{!$GlobalConstant.EmptyString}` to have assistive technology skip a purely decorative image.[^s2] The component requires Lightning runtime.[^s2]

A long-standing admin pattern uses Display Image as a no-code image component for Lightning pages. You upload the image as a static resource, build a one-screen flow containing only Display Image, hide the header and footer, activate the flow, and drop it on a page with the standard Flow component.[^s4]

## Limits and gotchas

- Display Text references to other screen components are reactive only up to 3,900 characters, and formatting such as bold counts toward that total; past it, the component stops being reactive.[^s1]
- Static resources uploaded from Display Text are capped at 2.5 MB per image, and their names at 80 characters including any namespace prefix.[^s1]
- Searching static resources from Display Text requires View Setup and Configuration; uploading new ones requires Customize Application.[^s1]
- Display Image references its image only by static resource name, and the resource must be a .png or .jpg file.[^s2]
- Both components support conditional visibility (Always, all conditions, any condition, or custom logic), so one screen can show different text or images for different cases.[^s1][^s2]

## When to use it (and when not)

Use Display Text for instructions, summaries and confirmation messages, and pair it with sections and columns to lay out a screen. Trailhead's screen-flow module places a Display Text component inside a Section column for exactly that purpose.[^s5] Use Display Image for logos, diagrams or step illustrations that should ship with the flow as metadata.[^s2][^s4] For status banners, Spring '26 added a dedicated **Message** component with Info, Success, Warning and Error types styled by the Lightning Design System and readable by screen readers. Salesforce Ben suggests reserving it for critical warnings and meaningful confirmations rather than ordinary text.[^s6] When neither standard component can produce the layout or interaction needed, a custom Lightning web component screen component is the usual fallback.

## Connections

Both components are parts of **Screen Flow** and are listed among Salesforce's standard flow screen components.[^s3] Display Text takes part in **reactive screen components**, within the 3,900-character limit, and both honour **component visibility** rules.[^s1][^s2] Display Text commonly shows **flow formula resources**, and Trailhead pairs it with **sections and columns** for layout.[^s1][^s5] Both **depend on static resources** for images that travel with the flow, which is also what makes images render reliably when the flow runs on **Experience Cloud**.[^s1][^s2] The **Message** component is the sibling for status banners, and **custom flow screen components** are the alternative when the standard ones fall short.[^s6]

## Sources
[^s1]: Salesforce Help, "Display Text Screen Output Component". https://help.salesforce.com/s/articleView?id=platform.flow_ref_elements_screencmp_display_text.htm&language=en&type=5 (accessed 2026-12-18)
[^s2]: Salesforce Help, "Display Image Screen Input Component". https://help.salesforce.com/s/articleView?id=platform.flow_ref_elements_screencmp_display_image.htm&language=en_US&type=5 (accessed 2026-12-18)
[^s3]: Salesforce Help, "Standard Flow Screen Components". https://help.salesforce.com/s/articleView?language=en_US&id=sf.flow_ref_elements_screencmp.htm&type=5 (accessed 2026-12-18)
[^s4]: Salesforce Admins Blog, LeeAnne Rimel, "Build a No-Code Image Component With Flow Builder". https://admin.salesforce.com/blog/2019/build-a-no-code-image-component-with-flow-builder (accessed 2026-12-18)
[^s5]: Trailhead, "Improve Screens: Buttons, Layouts, and Data Quality". https://trailhead.salesforce.com/content/learn/modules/screen-flows/improve-the-look-and-feel-of-your-screens (accessed 2026-12-18)
[^s6]: Salesforce Ben, Christine Marshall, "Meet the Flow Message Screen Component (and Why You'll Use It Everywhere)". https://www.salesforceben.com/meet-the-flow-message-screen-component-and-why-youll-use-it-everywhere/ (accessed 2026-12-18)
