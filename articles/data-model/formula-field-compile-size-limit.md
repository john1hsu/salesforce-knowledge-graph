---
id: kt:formula-field-compile-size-limit
type: Limit
title: Formula Field Compile Size Limit
aliases: [formula compile size, compiled formula size, compiled formula is too big to execute, formula size limit, formula character limit]
domain: data-model
summary: >-
  The cap on the size of the database query Salesforce generates from a formula, separate from the 3,900-character
  limit on the formula text, and driven mainly by how often the formula references other fields, especially other
  formula fields.
release: "Winter '27"
status: current
broader: [kt:object-limits-and-allocations, kt:governor-limits]
related: [kt:formula-fields, kt:validation-rules, kt:date-and-date-time-fields, kt:picklist-fields, kt:workflow-rules]
relations:
  - {predicate: contrastsWith, object: kt:spanning-relationships-limit}
  - {predicate: alternativeTo, object: kt:record-triggered-flow}
  - {predicate: contrastsWith, object: kt:apex}
sources:
  - id: s1
    title: "Tips for Reducing Formula Size (tip sheet, Spring '23)"
    publisher: Salesforce
    url: https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_formula_size_tipsheet.pdf
    type: official-docs
    accessed: 2026-12-16
  - id: s2
    title: "How I Solved This: Beat the Formula Compile Error"
    publisher: Salesforce Admins Blog
    url: https://admin.salesforce.com/blog/2022/how-i-solved-this-beat-the-formula-compile-error
    type: official-blog
    accessed: 2026-12-16
  - id: s3
    title: "Formula Evaluation in Apex (Apex Developer Guide, Winter '27)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-formulaeval.html
    type: official-docs
    accessed: 2026-12-16
  - id: s4
    title: "New Force.com Formula Tip Sheet: Reduce Your Formula Size"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2013/06/new-force-com-formula-tip-sheet-reduce-your-formula-size
    type: official-blog
    accessed: 2026-12-16
created: 2026-12-16
---

# Formula Field Compile Size Limit

A formula has two sizes: the text an admin types, and the database query Salesforce compiles from it. The query covers every referenced field, operation and error check, so it can be far larger than the text.[^s1] The **compile size limit** caps that generated query, which is why a short formula can still fail to save with a "compiled formula is too big to execute" error.[^s1][^s2]

## The three size limits

| Limit | Value | What it measures |
|---|---|---|
| Text length | 3,900 characters | What you type, including spaces, returns and comments[^s1][^s3] |
| Saved size | 4,000 bytes | The stored text; multi-byte characters such as Japanese make bytes exceed characters[^s1] |
| Compiled size | 15,000 bytes in the tip sheet | The generated query, the same for all editions[^s1] |

**Check the compiled figure in your own org.** The 15,000 value comes from the Spring '23 tip sheet, the edition checked for this article.[^s1] A 2022 Salesforce Admins blog post shows the same error with a 5,000-character maximum.[^s2] The error message states both the formula's compiled size and the maximum being enforced, so treat that message as the deciding number.[^s1][^s2] The 3,900-character text limit is confirmed in the Winter '27 Apex documentation.[^s3]

## Why compiled size grows

Each reference to another field adds that field's own compiled size, every time it appears.[^s1] In the tip sheet, one reference to a plain date field adds 22 characters, while one reference to a formula field that builds a date adds 465. The same nine-reference formula therefore compiles to 487 characters with the plain field and 4,474 with the formula field.[^s1] Date functions are also expensive.[^s1]

## What works

- **Reference fields fewer times.** Replace nested `IF()` and `OR()` logic with `CASE()`, which names the tested field once; a month-end example fell from 7,271 to 3,309 characters.[^s1]
- **Use the `CASE()` default.** Let the most common result be the fallback rather than spelling out each option.[^s1]
- **Move repeated parts outside `CASE()`.** Multiply a field by one `CASE()`, or wrap a single `HYPERLINK()` around it, instead of repeating either in every branch.[^s1]
- **Rethink the logic.** An elapsed-time formula dropped from 2,547 to 728 characters after a rewrite with `MOD()`.[^s1]
- **Replace long picklist mappings with data.** Beyond about 20 options, consider a lookup to a custom object that holds the value.[^s1]
- **Store the intermediate result.** When a formula field is the expensive reference, write its value to a regular field so that the main formula counts only the stored value.[^s1][^s2]

## Gotchas

- **Helper formula fields fix only the text limit.** Splitting a formula shortens its text, as in an example that went from 146 to 89 characters, but each helper's compiled size is still included in the main formula.[^s4][^s1]
- **Cosmetic edits do nothing here.** Removing comments and white space or shortening field names reduces text length, not compiled size.[^s1]
- **Small function cuts rarely suffice.** In the blog example, removing `ROUND()` calls saved only 20 characters, from 7,204 to 7,184; the real cost was a referenced formula field that compiled to 1,741 characters and was used several times.[^s2]

## Formula, stored field or Apex

Try restructuring first, since the formula then stays calculated on read. If that fails, the tip sheet's last resort is a workflow field update that fills a regular field.[^s1] The more recent admin example uses an after-save record-triggered flow with one Update Records element, running on every create or edit.[^s2] The stored value is refreshed only when that flow runs, so check that a create or edit is enough to keep it accurate, particularly for logic that depends on today's date.[^s2]

Formulas evaluated in Apex follow different rules. They keep the 3,900-character text limit but are not bound by the compile size limit, which makes Apex an option for dynamic expressions that do not need to exist as a field.[^s3]

## Connections

This limit belongs with the other **object limits and allocations** and the wider **governor limits** model, because it caps the query the platform will run.[^s1] It constrains **formula fields** directly, and the tip sheet applies the same size-reduction techniques to a **validation rule**, cutting one from more than 3,000 characters to 200.[^s1] **Date fields** and **picklist fields** feature in most of its worked examples, since date functions and long `CASE()` mappings inflate the query.[^s1] It **contrasts with** the **spanning relationships limit**: that one counts distinct relationships, while this one measures generated query size. A **record-triggered flow** is the **alternative** that stores a value instead of calculating it, taking the role the tip sheet gave to **workflow rules**.[^s2][^s1] Formula evaluation in **Apex** contrasts because it is exempt from the compile cap.[^s3]

## Sources

[^s1]: Salesforce, "Tips for Reducing Formula Size" (Spring '23). https://resources.docs.salesforce.com/242/latest/en-us/sfdc/pdf/salesforce_formula_size_tipsheet.pdf (accessed 2026-12-16)
[^s2]: Salesforce Admins Blog, "How I Solved This: Beat the Formula Compile Error". https://admin.salesforce.com/blog/2022/how-i-solved-this-beat-the-formula-compile-error (accessed 2026-12-16)
[^s3]: Salesforce Developers, "Formula Evaluation in Apex" (Winter '27). https://developer.salesforce.com/docs/platform/apex-dev/references/apex-dev/apex-formulaeval.html (accessed 2026-12-16)
[^s4]: Salesforce Developers Blog, "New Force.com Formula Tip Sheet: Reduce Your Formula Size". https://developer.salesforce.com/blogs/2013/06/new-force-com-formula-tip-sheet-reduce-your-formula-size (accessed 2026-12-16)
