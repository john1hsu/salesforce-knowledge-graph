---
id: kt:apex-pattern-and-matcher-classes
type: Feature
title: Apex Pattern and Matcher Classes
aliases: [Apex regular expressions, Apex regex, System.Pattern, System.Matcher]
domain: development
summary: >-
  The Apex System.Pattern and System.Matcher classes: Pattern holds a compiled regular expression, and Matcher runs
  find, match and replace operations with it against a string, using Java-style regex syntax.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-email-services, kt:validation-rules, kt:soql-injection, kt:dynamic-apex]
sources:
  - id: s1
    title: "Apex Developer Guide: Using Patterns and Matchers"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_pattern_and_matcher_using.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s2
    title: "Apex Reference Guide: Pattern Class"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_pattern_and_matcher_pattern_methods.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s3
    title: "Apex Reference Guide: Matcher Class"
    publisher: Salesforce Developers
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_pattern_and_matcher_matcher_methods.htm
    type: official-docs
    accessed: 2026-12-13
  - id: s4
    title: "Java SE 8 API: Class Pattern (java.util.regex)"
    publisher: Oracle
    url: https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html
    type: partner
    accessed: 2026-12-13
created: 2026-12-13
---

# Apex Pattern and Matcher Classes

Apex handles regular expressions through two classes in the `System` namespace. A **Pattern** is a compiled representation of a regular expression, and a **Matcher** uses that Pattern to perform match operations on a character string.[^s1] Salesforce says both classes are based on their Java counterparts, and the regex syntax is the standard syntax used in Java.[^s1] Developers use them to validate formats such as codes or identifiers, pull values out of free text, and rewrite strings in bulk.

## How it works

The usual flow has three steps: compile the expression with `Pattern.compile('a*b')`, create a Matcher for an input with `myPattern.matcher('aaaaab')`, then call a match method such as `matches()`.[^s1] For a one-off check, the static `Pattern.matches(regex, input)` compiles and matches in a single call; the reference notes that compiling once and reusing the Pattern is more efficient when the same expression runs many times.[^s2] Many Matcher objects can be created from the same Pattern.[^s1] In Java, Pattern objects are immutable while all match state lives in the Matcher, which is why one Pattern can serve many Matchers.[^s4]

The Pattern class is small. Besides `compile`, `matcher` and `matches`, it offers `pattern()` to return the source expression, `quote()` to turn any string into a pattern that matches it literally, and `split()` to break a string around matches, with an optional limit on how many pieces are returned.[^s2]

The Matcher class carries the real work:[^s3]

- `matches()` tests the whole region, `lookingAt()` tests from the region start, and `find()` scans for the next match.[^s3]
- `group()`, `start()` and `end()` report the last match; capture groups are numbered from one, and `groupCount()` excludes group zero.[^s3]
- `replaceAll()` and `replaceFirst()` rewrite matches, and the replacement string may refer to captured groups.[^s3]
- `region()`, `reset()` and `usePattern()` change the input range, restart matching, or swap in a different Pattern.[^s3]
- `hitEnd()` and `requireEnd()` tell you whether more input could change the result.[^s3]

A Matcher searches a subset of its input called a region, which by default is the whole string; anchoring and transparent bounds control how `^`, `$` and lookaround behave at region edges.[^s1][^s3]

## Limits and gotchas

- Salesforce caps how many times a regex can access its input sequence at 1,000,000, and hitting the cap throws a runtime error.[^s1]
- In replacement strings, `$` and `\` are special; wrap literal text with `Matcher.quoteReplacement()` to avoid surprises.[^s3]
- Every regular expression is passed as a string, and only `String.split` takes an expression that is not compiled into a Pattern first.[^s1]
- The documented Matcher methods take numeric group indexes only; there is no overload that takes a group name.[^s3]
- With `split(regex, limit)`, a limit of zero applies the pattern as often as possible and drops trailing empty strings.[^s2]

Java syntax features such as possessive quantifiers, lookahead and lookbehind, and inline flags like `(?i)` are defined in the Java Pattern reference.[^s4] Because Salesforce does not list every construct, test any advanced syntax in Apex before relying on it.[^s1]

## When to use it (and when not)

Use Pattern and Matcher when you need to loop over several matches, read capture groups, or reuse one compiled expression across many records.[^s1][^s2] For a simple yes/no check on one value, the static `Pattern.matches()` is shorter.[^s2] When the goal is to put user input safely into a query, prefer bind variables over hand-built regex sanitising, as covered under SOQL injection. Point-and-click format checks on a single field are usually better served by a validation rule than by Apex code.

## Connections

The classes are part of the core [[kt:apex]] language library.[^s2] Code that works with text at run time, such as [[kt:apex-email-services]] handlers reading inbound messages or [[kt:dynamic-apex]] that builds strings, can use the find, group and replace methods to extract or rewrite values.[^s3] [[kt:validation-rules]] are the declarative place to enforce field formats, and [[kt:soql-injection]] is the risk that arises when untrusted text reaches a query string; `Pattern.quote()` only makes text literal inside a regex, not inside SOQL.[^s2]

## Sources
[^s1]: Salesforce Developers, "Apex Developer Guide: Using Patterns and Matchers". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_pattern_and_matcher_using.htm (accessed 2026-12-13)
[^s2]: Salesforce Developers, "Apex Reference Guide: Pattern Class". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_pattern_and_matcher_pattern_methods.htm (accessed 2026-12-13)
[^s3]: Salesforce Developers, "Apex Reference Guide: Matcher Class". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_classes_pattern_and_matcher_matcher_methods.htm (accessed 2026-12-13)
[^s4]: Oracle, "Java SE 8 API: Class Pattern (java.util.regex)". https://docs.oracle.com/javase/8/docs/api/java/util/regex/Pattern.html (accessed 2026-12-13)
