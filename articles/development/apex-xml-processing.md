---
id: kt:apex-xml-processing
type: Feature
title: Apex XML Processing
aliases: [Apex XML support, Dom.Document, Dom.XmlNode, XmlStreamReader, XmlStreamWriter, Apex DOM classes]
domain: development
summary: >-
  Apex's built-in XML support: the Dom namespace (Dom.Document and Dom.XmlNode) for reading and building XML as an
  in-memory tree, and the XmlStreamReader and XmlStreamWriter classes for forward-only, event-based reading and
  writing, typically of HTTP callout bodies.
release: "Winter '27"
status: current
broader: [kt:apex]
related: [kt:apex-json-serialization, kt:apex-soap-web-services, kt:dataweave-in-apex, kt:soap-api]
relations:
  - {predicate: implements, object: kt:xml}
  - {predicate: consumedBy, object: kt:apex-callouts}
sources:
  - id: s1
    title: "XML Support (Apex Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_xml_support.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s2
    title: "Reading and Writing XML Using the DOM (Apex Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_xml_dom.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s3
    title: "Reading XML Using Streams (Apex Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_xml_streaming_reading.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s4
    title: "Writing XML Using Streams (Apex Developer Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_xml_streaming_writing.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s5
    title: "XmlStreamWriter Class (Apex Reference Guide)"
    publisher: Salesforce
    url: https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_xml_XmlStream_writer.htm
    type: official-docs
    accessed: 2026-12-19
  - id: s6
    title: "Namespaces in XML 1.0 (Second Edition)"
    publisher: W3C
    url: https://www.w3.org/TR/2006/REC-xml-names-20060816/
    type: standards-body
    accessed: 2026-12-19
created: 2026-12-19
---

# Apex XML Processing

Apex includes utility classes for creating and parsing XML content, and the Apex Developer Guide splits them into two styles: streams and the DOM.[^s1] The DOM style loads a whole document into a navigable tree of nodes, while the stream style moves through the XML one event at a time. Both are most often used on the request and response bodies of HTTP callouts to external services that still speak XML.[^s3][^s4]

## The DOM classes

The DOM classes live in the `Dom` namespace: `Dom.Document` represents the whole document and `Dom.XmlNode` represents each node within it.[^s2] Node types come from the `XmlNodeType` enum, whose values are `COMMENT`, `ELEMENT` and `TEXT`.[^s2] A common gotcha is that the text inside an element is a separate text node, so a three-element document has more than three nodes.[^s2]

To read, you get the root with `getRootElement()` and walk down with `getChildElement(name, namespace)`, `getChildElements()`, `getText()` and `getAttribute()`.[^s2] To write, you call `createRootElement(name, namespace, prefix)`, then `addChildElement()` and `addTextNode()`, and finally `toXmlString()` to produce the string.[^s2] `HttpResponse.getBodyDocument()` and `HttpRequest.setBodyDocument()` connect a callout body directly to a `Dom.Document`.[^s2]

## The stream classes

`XmlStreamReader` gives forward, read-only access to XML data and is built from a string with `new XmlStreamReader(xmlString)`.[^s3] You loop with `hasNext()` and `next()`, check `getEventType()` against `XmlTag` values such as `START_ELEMENT`, `END_ELEMENT` and `CHARACTERS`, and read values with `getLocalName()`, `getText()` and `getAttributeValue()`.[^s3] The guide lists event types for attributes, start and end elements, start and end document, entity references, characters and comments.[^s3] It also warns you to check `hasNext()` before every call to `next()`.[^s3]

`XmlStreamWriter` is the writing counterpart, and the reference notes it is modeled on the Java StAX `XMLStreamWriter`.[^s5] Its methods include `writeStartDocument`, `writeStartElement`, `writeAttribute`, `writeNamespace`, `writeDefaultNamespace`, `writeCharacters`, `writeCData`, `writeComment`, `writeEmptyElement`, `writeEndElement` and `writeEndDocument`.[^s5] `writeEndDocument()` closes any open start tags, `getXmlString()` returns the output, and `close()` releases the writer's resources.[^s5] The guide's example builds a full document this way and reads the result with `getXmlString()`.[^s4]

## Namespaces

Both APIs take namespace URIs and prefixes as arguments, for example `writeStartElement(prefix, localName, namespaceUri)` or `getChildElement(name, namespace)`.[^s2][^s5] This follows the W3C model, where a namespace qualifies element and attribute names so that names from different vocabularies don't collide.[^s6] The prefix is only a placeholder for the namespace URI, and namespace names are compared as exact, case-sensitive strings.[^s6] So code that matches on a namespace must use the exact URI the document declares, not the prefix.

## Limits and gotchas

- Nesting depth: both the DOM and stream readers parse nested XML only up to 50 nodes deep.[^s2][^s3]
- DOM text nodes: element text is its own child node, which affects node counts and traversal logic.[^s2]
- Stream reading is forward-only, so you can't go back to an earlier element after you pass it.[^s3]
- Stream readers can skip unwanted events, which suits large callout responses when you need only a few values.[^s3]

## When to use which

Use the DOM classes when the payload is modest and you need random access, such as reading a few fields in any order or building a small request.[^s2] Use `XmlStreamReader` when you want to pull selected values in one forward pass, and `XmlStreamWriter` when you build XML step by step with full control of namespaces, CDATA and comments.[^s3][^s5] For JSON payloads, use Apex's JSON classes instead; for SOAP services with a WSDL, generated Apex stubs usually spare you hand-written XML.

## Connections

- **broader** `kt:apex`: these are standard Apex classes in the `Dom` and `System` namespaces.[^s2][^s5]
- **implements** `kt:xml`: the classes read and write the W3C XML format, including XML namespaces.[^s6]
- **consumedBy** `kt:apex-callouts`: HTTP callouts are the main source and destination of the XML these classes handle.[^s2][^s3]
- **related** `kt:apex-json-serialization`: the JSON counterpart in Apex.
- **related** `kt:apex-soap-web-services`, `kt:soap-api`: XML-based SOAP work.
- **related** `kt:dataweave-in-apex`: an alternative way to transform XML.

## Sources
[^s1]: Salesforce, "XML Support (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/api/apex_xml_support.htm (accessed 2026-12-19)
[^s2]: Salesforce, "Reading and Writing XML Using the DOM (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_xml_dom.htm (accessed 2026-12-19)
[^s3]: Salesforce, "Reading XML Using Streams (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apex/apex_xml_streaming_reading.htm (accessed 2026-12-19)
[^s4]: Salesforce, "Writing XML Using Streams (Apex Developer Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexcode.meta/apexcode/apex_xml_streaming_writing.htm (accessed 2026-12-19)
[^s5]: Salesforce, "XmlStreamWriter Class (Apex Reference Guide)". https://developer.salesforce.com/docs/atlas.en-us.apexref.meta/apexref/apex_classes_xml_XmlStream_writer.htm (accessed 2026-12-19)
[^s6]: W3C, "Namespaces in XML 1.0 (Second Edition)". https://www.w3.org/TR/2006/REC-xml-names-20060816/ (accessed 2026-12-19)
