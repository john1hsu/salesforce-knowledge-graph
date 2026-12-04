---
id: kt:apex-custom-iterators
type: Concept
title: Apex Custom Iterators
aliases: [Apex Iterator interface, Apex Iterable interface, custom iterator in Apex, Iterable<T> in Apex, Iterator<T> hasNext next]
domain: development
summary: >-
  Apex classes that implement the system Iterator interface (hasNext and next) and the Iterable interface (iterator)
  to define their own traversal over a set of items, most often to feed a Batch Apex start method or a for loop.
release: "Winter '27"
status: current
broader: [kt:apex-interfaces, kt:apex]
related: [kt:apex-collections, kt:soql, kt:custom-exceptions, kt:apex-user-mode, kt:apex-cursors]
relations:
  - {predicate: enables, object: kt:batch-apex}
  - {predicate: governedBy, object: kt:governor-limits}
  - {predicate: contrastsWith, object: kt:database-querylocator}
sources:
  - id: s1
    title: "Apex Developer Guide: Custom Iterators (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_iterable.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s2
    title: "Apex Developer Guide: Use Batch Apex (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_batch_interface.htm
    type: official-docs
    accessed: 2026-12-04
  - id: s3
    title: "Platform Developer I Certification Maintenance (Winter '25): Get Hands-On with an Iterable Variable in For Loops"
    publisher: Trailhead
    url: https://trailhead.salesforce.com/content/learn/modules/platform-developer-i-certification-maintenance-winter-25/get-hands-on-with-iterable-variable-in-for-loops
    type: official-learning
    accessed: 2026-12-04
  - id: s4
    title: "The Salesforce Developer's Guide to the Winter '25 Release"
    publisher: Salesforce Developers Blog
    url: https://developer.salesforce.com/blogs/2024/09/winter25-developers
    type: official-blog
    accessed: 2026-12-04
  - id: s5
    title: "Apex Developer Guide: For Loops (Winter '27, API version 68.0)"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/langCon_apex_loops_for.htm
    type: official-docs
    accessed: 2026-12-04
created: 2026-12-04
---

# Apex Custom Iterators

A custom iterator is an Apex class that decides for itself how a sequence of items is walked, instead of relying on a list, a set or a SOQL query to supply the order. Apex defines two system interfaces for this: `Iterator`, which steps through items one at a time, and `Iterable`, which hands out an `Iterator`. The Apex Developer Guide positions them for data that lives outside Salesforce, or for scopes that would otherwise need several SELECT statements stitched together.[^s1]

## How it works

The `Iterator` interface has two instance methods. `hasNext()` returns a Boolean that is true while another item remains, and `next()` returns the next item in the sequence. The `Iterable` interface has a single method, `iterator()`, which returns a reference to an iterator. Both interfaces are generic in practice, so a class typically implements `Iterator<Account>` or `Iterable<Account>`, and the guide requires every one of these methods to be declared `global` or `public`.[^s1]

The guide's reference example pairs the two. A `CustomIterator` class receives a `List<Account>` in its constructor, keeps an index starting at zero, and returns the element at that index from `next()`, incrementing as it goes. When `next()` is called with nothing left, the example throws a `NoSuchElementException`, which is the conventional way to signal exhaustion. A separate `CustomIterable` class runs a SOQL query in user mode inside `iterator()` and returns a new `CustomIterator` wrapping the results, so the query and the traversal logic stay in different classes.[^s1]

Since Winter '25, an `Iterable` variable can also be used directly as the source of a for loop, which standardizes looping so that the same block runs once per item whether the source is a list, a set or a custom class. Trailhead's Platform Developer I maintenance module for that release covers implementing the interface and consuming it in a loop.[^s3] The documented for-loop forms remain the traditional loop, the list or set iteration loop, and the SOQL for loop, where the loop variable must match the element type.[^s5]

## Use in Batch Apex

The most common production use is the `start` method of `Database.Batchable`, which may return either a `Database.QueryLocator` or an `Iterable<sObject>`. Salesforce recommends a QueryLocator when a simple SELECT defines the scope and an Iterable when the scope is complex or needs its own stepping logic. The guide's example batch class returns a custom Iterable of accounts from `start` and updates them in user mode in `execute`.[^s2][^s1]

## Limits and gotchas

- **SOQL row limit still applies.** A QueryLocator bypasses the governor limit on total rows retrieved by SOQL and can return up to 50 million records; an Iterable does not bypass that limit.[^s2]
- **Batch size.** With no scope argument, batch records are chunked into groups of 200. A QueryLocator caps the scope at 2,000, while an Iterable has no upper bound, though large scopes can hit other limits.[^s2]
- **Slower chunking.** The guide notes that an Iterable uses a non-chunking implementation, which is slower than the chunked path a QueryLocator without relationship subqueries gets.[^s2]
- **Signal exhaustion explicitly.** Callers rely on `hasNext()` being accurate; the reference example guards `next()` with a `NoSuchElementException` rather than returning null.[^s1]
- **Don't mutate while looping.** From API version 62.0 (Winter '25), removing elements from a Set while iterating over it throws a `System.FinalException`; earlier API versions allowed it.[^s4]

## When to use it (and when not)

Use a custom iterator when the items come from a callout, a computed sequence, or the merge of several queries, or when traversal needs logic such as paging or filtering that a plain collection would force callers to repeat.[^s1][^s2] When the scope is a single query, a QueryLocator is simpler and scales further in Batch Apex because it escapes the SOQL row limit.[^s2] For ordinary in-memory data, a list or set iteration loop is enough and needs no extra classes.[^s5]

## Connections

Custom iterators are an application of `kt:apex-interfaces` within the `kt:apex` language, and they usually wrap a `kt:apex-collections` list or a `kt:soql` result.[^s1] They enable `kt:batch-apex` by supplying an Iterable scope from `start`, which contrasts with the `kt:database-querylocator` option and its different treatment under `kt:governor-limits`.[^s2] The reference examples query and update in user mode, linking them to `kt:apex-user-mode`, and their exhaustion signal is an exception, a pattern shared with `kt:custom-exceptions`.[^s1] `kt:apex-cursors` is a related option in the graph for paging through large query results across transactions.

## Sources

[^s1]: Salesforce Developers, "Apex Developer Guide: Custom Iterators" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/apex_classes_iterable.htm (accessed 2026-12-04)
[^s2]: Salesforce Developers, "Apex Developer Guide: Use Batch Apex" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_batch_interface.htm (accessed 2026-12-04)
[^s3]: Trailhead, "Platform Developer I Certification Maintenance (Winter '25): Get Hands-On with an Iterable Variable in For Loops". https://trailhead.salesforce.com/content/learn/modules/platform-developer-i-certification-maintenance-winter-25/get-hands-on-with-iterable-variable-in-for-loops (accessed 2026-12-04)
[^s4]: Mohith Shrivastava and Kaitlin Benz, "The Salesforce Developer's Guide to the Winter '25 Release", Salesforce Developers Blog, 2024-09-03. https://developer.salesforce.com/blogs/2024/09/winter25-developers (accessed 2026-12-04)
[^s5]: Salesforce Developers, "Apex Developer Guide: For Loops" (Winter '27, API 68.0). https://developer.salesforce.com/docs/atlas.en-us.264.0.apexcode.meta/pages/langCon_apex_loops_for.htm (accessed 2026-12-04)
