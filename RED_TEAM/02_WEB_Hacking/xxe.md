# XEE Injection

XML external Entity Injection is a type of security flow that exploits vulnerabilities in an application's XML input.

## What is XML?

XML stands for eXtensible Markup Language and is a markup language derived from SGML (Standard Generalised Markup Language)> SGML is the same standard as HTML.

XML is use by applications to store and transport data in a format both human-readable and machine parseable. It is useful for transmitting data through different systems and applications. It's used for data exchange, storage and configuration, web services, APIs...

## What is XSLT?

XSLT stands for eXtensible Stylesheet Language Transformations. This language is used to transform and format XML documents.
It can be used to facilitate XXE attacks as XSLT can be used to extract data from XML documents, it can expand entities defined in XML documents (internal and external entities), XSLT can manipulate data in XML documents and can be used to perform blind XXE attacks.

## What are DTDs?

DTD stands for Document Type Definition. DTDs define the structure and constraints of an XML document. it can be internal or external.
DTDs validate the structure of XML to ensure it meets specific criteria before processing the document. DTDs also define entities that can be used throughout tje XML documents.
They can be used to declare eternal entities that can reference external files or URLs.

## XML Entities

XML Entities are placeholders for data or code that can be expanded within a CML document. There are 5 types of entities: internal, external, paramater, charater and general.

## XML parsing

XML parsing is the process by which an XML file is read, its information is accessed and manipulated by a software program. XML parsers convert data from XML format into a structure that a programcan use. If we configure the XML parsers to proces external entities it can lead to unauthorised access to files etc...
Examples of known XML parsers are: DOM (Document Object Model), SAX (Simple API for XML) or Xpath Parser.

