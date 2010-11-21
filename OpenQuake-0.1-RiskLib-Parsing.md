The NRML XML format is intended to provide the needed input data to the OpenQuake engine. The class is implemented as a generator for each element and child element in the parsed instance document. Dom and Sax parsing are used where appropriate. For Sax parsing the XML etree method was used to parse the xml data. LXML is an open source third-party library that builds on the popular libxml2 parser. It provides a 100% compatible ElementTree API, then extends it with full XPath 1.0 support. We justified the use of LXML etree by comparing it’s performance to native XML parsers creating xml_speedtests.py which tests the speed and memory use of parsing a 116mb xml file.

[[link_to_notes (this goes to etherpad)]] 

* Assumptions
    * Data needs to be exposed in a standard xml format.
    * A schema needs to be designed for each data type.
    * Each schema needs to be designed as a standard.

* Design

A schema needs to be developed for the xml data that is to be exposed to the engine. The NRML files will need to be parsed, and written in NRML format 

* User stories:
    * Some user should be able to  X.
    * Some user needs to be able to Y.

* Suggested Implementation

