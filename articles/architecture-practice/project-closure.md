---
id: kt:project-closure
type: ExternalConcept
title: Project Closure
aliases: [project closeout, closing phase, close project or phase, project closing, administrative closure]
domain: architecture-practice
summary: >-
  The final phase of a project, in which the team confirms all work is accepted, closes contracts and the
  administrative record, hands the solution to operations, captures lessons learned, archives records and releases
  people; on a Salesforce implementation it follows go-live and hypercare and formally ends the project.
release: "Winter '27"
status: concept
broader: [kt:salesforce-governance]
related: [kt:hypercare, kt:lessons-learned-retrospective, kt:project-charter, kt:benefits-realization, kt:steering-committee, kt:stage-gate-review]
relations:
  - {predicate: dependsOn, object: kt:user-acceptance-testing}
  - {predicate: dependsOn, object: kt:statement-of-work}
  - {predicate: hasPart, object: kt:lessons-learned-retrospective}
  - {predicate: enables, object: kt:benefits-realization}
sources:
  - id: s1
    title: "Understanding Project Management Fundamentals (Project Management Essentials)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/get-to-know-project-management-fundamentals
    type: official-learning
    accessed: 2026-12-14
  - id: s2
    title: "Streamline Your Work and Archive Project Channels (Maximize Project Management in Slack)"
    publisher: Salesforce Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/project-management-with-slack/streamline-your-work-and-archive-project-channels
    type: official-learning
    accessed: 2026-12-14
  - id: s3
    title: "Project closing: the small process group with big impact"
    publisher: Project Management Institute
    url: https://www.pmi.org/learning/library/importance-of-closing-process-group-9949
    type: standards-body
    accessed: 2026-12-14
  - id: s4
    title: "13.1 Closing the Project (Project Management, 2nd Edition)"
    publisher: Cleveland State University Pressbooks
    url: https://pressbooks.ulib.csuohio.edu/projectmanagement2ndedition/chapter/13-1-closing-the-project/
    type: textbook
    accessed: 2026-12-14
  - id: s5
    title: "18. Project Completion (Project Management)"
    publisher: eCampusOntario Pressbooks
    url: https://ecampusontario.pressbooks.pub/projectmanagement/chapter/chapter-18-project-completion-project-management/
    type: textbook
    accessed: 2026-12-14
created: 2026-12-14
---

# Project Closure

Project closure is the last phase of the project life cycle. Salesforce's project management training lists it as the fifth phase, after initiate, plan, execute, and monitor and control.[^s1] In that model, closing covers final user acceptance of the product, administrative closure in which stakeholders approve the changes, and a debrief on how the project performed.[^s1] The term is generic project-management language rather than a Salesforce feature, but every Salesforce implementation, org merge or Center of Excellence initiative needs a deliberate end point once go-live and hypercare are over.

## What closure means

A PMI paper defines closing as concluding all activities so that a project, phase or contract is formally complete.[^s3] It breaks this into three conditions: all work is finished, all agreed processes were carried out, and completion is formally recognized.[^s3] A project-management textbook calls completion the most neglected phase of the life cycle and says it applies whether the project succeeded or failed.[^s4] Closing starts only once the deliverables are ready for use and have been accepted.[^s4]

## Key activities

The sources describe a similar set of tasks:

- **Confirm acceptance.** The sponsor and customer approve the deliverables, and completion is formally recognized.[^s3]
- **Close contracts.** The buyer confirms contracted work was done and sends the seller written notice of acceptance or rejection.[^s5]
- **Use a punch list.** Small leftover items go on a punch list; the contract closes only when it is done and final payment is signed off.[^s5]
- **Hand over to operations.** Deliverables move to the customer or support team with support arrangements in place.[^s3]
- **Settle the books.** The team charges all costs, resolves disputes and legal issues, and terminates vendor contracts.[^s4]
- **Capture lessons learned.** A post-implementation review records what went well and what did not, without blame.[^s4][^s5]
- **Report.** A summary report goes to stakeholders, with a shorter executive summary for senior management.[^s5]
- **Archive.** Records such as the charter, scope statement, budget and change documents go to a retrievable repository under the retention policy.[^s5]
- **Release resources.** People return to other work; managers should hear about release a few months ahead.[^s3][^s5]

The PMI paper also lists checks that are easy to skip: review compliance with governance, review whether the agreed project management processes were followed, and validate that the benefits promised in the business case are on track.[^s3]

## Closing at phase gates

Closure is not only an end-of-project event. The PMI paper recommends running closing activities at each phase gate, so each phase is formally accepted before the next begins.[^s3] On a phased Salesforce rollout, that means each release or business-unit wave gets its own acceptance, handover and lessons-learned step rather than waiting for the final wave.

## Salesforce-specific practice

On a Salesforce program, typical closure items include sign-off that user acceptance testing criteria were met, handover of admin and support runbooks to the run team, and confirmation that the statement of work deliverables are complete before final partner invoices are paid. Collaboration tools need closing too. Trailhead's Slack project-management module suggests posting a final message explaining why the channel is closing and whom to contact, then archiving it.[^s2] Archiving removes the channel from active conversations and removes its members, while its history stays searchable.[^s2] Depending on workspace settings, only a workspace admin may be able to archive it.[^s2]

## Gotchas

- **Skipping closure.** Teams move to the next project and lose lessons learned and an accurate record.[^s4]
- **Closing before acceptance.** Without formal acceptance, open items return as disputes.[^s4][^s5]
- **Closing too early.** Handover needs a ready operations team first.[^s3]

## Connections

Project closure sits under `kt:salesforce-governance` because it is a governance checkpoint where the `kt:steering-committee` or sponsor formally ends the mandate granted in the `kt:project-charter`.[^s3] It depends on completed `kt:user-acceptance-testing` and on the deliverables defined in the `kt:statement-of-work`, since acceptance and contract closure are its first steps.[^s4][^s5] A `kt:lessons-learned-retrospective` is one of its parts.[^s3] It follows `kt:hypercare` and hands off to `kt:benefits-realization`, which tracks business outcomes after the project team disbands.[^s3] When closure runs at each phase gate it overlaps with a `kt:stage-gate-review`.[^s3]

## Sources
[^s1]: Salesforce Trailhead, "Understanding Project Management Fundamentals (Project Management Essentials)". https://trailhead.salesforce.com/content/learn/modules/project-management-essentials/get-to-know-project-management-fundamentals (accessed 2026-12-14)
[^s2]: Salesforce Trailhead, "Streamline Your Work and Archive Project Channels (Maximize Project Management in Slack)". https://trailhead.salesforce.com/content/learn/modules/project-management-with-slack/streamline-your-work-and-archive-project-channels (accessed 2026-12-14)
[^s3]: Project Management Institute, "Project closing: the small process group with big impact". https://www.pmi.org/learning/library/importance-of-closing-process-group-9949 (accessed 2026-12-14)
[^s4]: Cleveland State University Pressbooks, "13.1 Closing the Project (Project Management, 2nd Edition)". https://pressbooks.ulib.csuohio.edu/projectmanagement2ndedition/chapter/13-1-closing-the-project/ (accessed 2026-12-14)
[^s5]: eCampusOntario Pressbooks, "18. Project Completion (Project Management)". https://ecampusontario.pressbooks.pub/projectmanagement/chapter/chapter-18-project-completion-project-management/ (accessed 2026-12-14)
