---
id: kt:flow-builder-free-form-canvas
type: Feature
title: Flow Builder Free-Form Canvas
aliases: [Free-Form mode, Free-Form layout, Auto-Layout mode, Flow Builder Auto-Layout, Flow canvas layout modes]
domain: automation
summary: >-
  The two canvas layout modes of Flow Builder: Auto-Layout, the default, which places and connects elements
  in a structured path, and Free-Form, where builders drag elements anywhere and draw connectors by hand.
release: "Winter '27"
status: current
broader: [kt:flow-builder]
related: [kt:flow-loop-element, kt:transform-element, kt:subflows, kt:flow-debugging, kt:flow-decision-element]
sources:
  - id: s1
    title: "Add and Edit Elements in Auto-Layout"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=sf.flow_build_elements_autolayout.htm&language=en_US&type=5
    type: official-docs
    accessed: 2026-12-08
  - id: s2
    title: "Best Practices for Converting Salesforce Flows from Free-Form to Auto-Layout"
    publisher: Salesforce Help
    url: https://help.salesforce.com/s/articleView?id=005315506&language=en_US&type=1
    type: official-docs
    accessed: 2026-12-08
  - id: s3
    title: "Meet Flow Builder (Flow Basics)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-basics/meet-flow-builder
    type: official-learning
    accessed: 2026-12-08
  - id: s4
    title: "Route and Reorder Flow Elements (Enhance Process Automation with Flow Builder)"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/flow-build-logic/route-and-reorder-flow-elements
    type: official-learning
    accessed: 2026-12-08
  - id: s5
    title: "Learn MOAR in Winter '21 with Salesforce Flow"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2020/learn-moar-in-winter-21-with-salesforce-flow
    type: official-blog
    accessed: 2026-12-08
  - id: s6
    title: "Learn MOAR in Summer '21 with Salesforce Flow"
    publisher: Salesforce Admins
    url: https://admin.salesforce.com/blog/2021/learn-moar-in-summer-21-with-salesforce-flow
    type: official-blog
    accessed: 2026-12-08
created: 2026-12-08
exam_checked: 2026-12-25
---

# Flow Builder Free-Form Canvas

Flow Builder offers two ways to lay out a flow on its canvas. In **Auto-Layout**, elements sit on a structured, linear path that the builder arranges for you; in **Free-Form**, you drag elements anywhere on the canvas and draw the connectors yourself.[^s1] Salesforce Help states that Auto-Layout is the default mode, and the Flow Basics module points builders to an **Auto-Layout/Free-Form** control in the button bar for switching between them.[^s1][^s3] Free-Form is the older of the two: it was the only canvas until Auto-Layout arrived as a beta.[^s5]

## History

Auto-Layout first appeared in Winter '21 as a beta canvas mode that connects elements automatically and handles their placement, switched on through a toggle in the Flow Builder header.[^s5] Summer '21 extended debug path highlighting to Auto-Layout, still in beta then, so both canvas modes had the same debugging experience.[^s6] Since then Salesforce has steadily positioned Auto-Layout as the main experience: Trailhead now recommends using it whenever possible because it has additional features.[^s3]

## How the two modes differ

In Auto-Layout you add an element by clicking the Add Element icon on a connector, and connectors (the lines that define the path a flow takes) are drawn for you.[^s3] Help lists the element operations in this mode as add, edit, copy, move, delete and group, where groups are named, collapsible sections for related elements; edits save to the draft automatically but must be saved before closing to persist, and managing elements needs the Manage Flow permission.[^s1]

Auto-Layout still allows non-linear paths. A **Go To connector** links an element to any other element, even an earlier one, and an element can be cut and pasted onto a different connector.[^s4] Flow Builder will not stop an infinite loop built from Go To connectors, so Trailhead advises a Loop element for anything beyond short, simple repetition.[^s4]

Free-Form keeps value for rearranging many elements at once. Trailhead's own tip for bulk moves is to switch to Free-Form briefly, delete connectors by selecting them and pressing Backspace or Delete, and drag new connectors from an element's bottom circle to the target.[^s4]

## Converting Free-Form flows

Switching a Free-Form flow to Auto-Layout can fail with an error saying the flow has elements that Auto-Layout doesn't support.[^s2] Salesforce Help names two common causes: elements with no incoming connection, such as orphaned elements or an unconnected Decision default outcome, and the legacy **Step** element left over from the retired Cloud Flow Designer.[^s2] The fixes are to connect or delete orphans and to replace Step elements with Screens and Decisions.[^s2]

The same article uses conversion as a cleanup moment: move DML and external actions such as email sends out of loops by collecting records first, use the Transform element for mapping instead of loops, and split large flows into subflows.[^s2] When Auto-Layout was in beta, Salesforce also warned that converting discards the element positions, even if you switch straight back, so save before switching.[^s5]

## Gotchas

- Free-Form placement is lost on conversion to Auto-Layout; save the flow first so the last saved version keeps the original positions.[^s5]
- Orphaned elements and unconnected default outcomes are valid in Free-Form but block Auto-Layout, so clean them up before converting.[^s2]
- Go To connectors can create loops the builder won't catch; prefer the Loop element for real iteration.[^s4]

## When to use which

Use Auto-Layout for new flows; Trailhead calls it the fastest, cleanest and most feature-rich way to build flows.[^s4] Reach for Free-Form for wholesale rewiring, or for legacy flows that are not yet ready to convert, then clean them up and move them to Auto-Layout.[^s4][^s2]

## Connections

Canvas modes are part of **Flow Builder** itself, so this node is narrower than that tool.[^s3] Auto-Layout, the default alternative mode, is covered here as an alias rather than as a separate node.[^s1] Conversion guidance ties the canvas to the **Loop**, **Transform** and **Decision** elements and to **subflows**, which are the recommended refactoring tools.[^s2] **Flow debugging** is related because path highlighting works in both modes.[^s6]

## Sources

[^s1]: Salesforce Help, "Add and Edit Elements in Auto-Layout". https://help.salesforce.com/s/articleView?id=sf.flow_build_elements_autolayout.htm&language=en_US&type=5 (accessed 2026-12-08)
[^s2]: Salesforce Help, "Best Practices for Converting Salesforce Flows from Free-Form to Auto-Layout". https://help.salesforce.com/s/articleView?id=005315506&language=en_US&type=1 (accessed 2026-12-08)
[^s3]: Trailhead, "Meet Flow Builder". https://trailhead.salesforce.com/content/learn/modules/flow-basics/meet-flow-builder (accessed 2026-12-08)
[^s4]: Trailhead, "Route and Reorder Flow Elements". https://trailhead.salesforce.com/content/learn/modules/flow-build-logic/route-and-reorder-flow-elements (accessed 2026-12-08)
[^s5]: Salesforce Admins, "Learn MOAR in Winter '21 with Salesforce Flow". https://admin.salesforce.com/blog/2020/learn-moar-in-winter-21-with-salesforce-flow (accessed 2026-12-08)
[^s6]: Salesforce Admins, "Learn MOAR in Summer '21 with Salesforce Flow". https://admin.salesforce.com/blog/2021/learn-moar-in-summer-21-with-salesforce-flow (accessed 2026-12-08)
