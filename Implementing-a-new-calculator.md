When implementing a new calculator in OpenQuake Engine, there are some general guidelines to follow with respect to how the work should be broken up and structured.

First, we have to understand:

* What are the inputs?
* What are the outputs?

With that in mind, here is generally how we break up the work when implementing a new calculator:

* config file
  - example input config file for the new calculator
  - config file validation
  - DB schema updates, for storing config parameters
* input models
  - DB schema updates for storing input models
  - XML schema updates (if any)
  - new XML parsers (or updates to existing parsers) for reading input models
* outputs
  - DB schema updates, for storing outputs
  - new or updated XML schema for export results
  - XML serializers
  - export functionality, from DB to XML
* core calculator & task code
* post-processing on "core" calculation results

In some cases, not all of these components will be necessary. Often the required DB schema will already be in place, XML schema (and serializers) for the desired results will already exist, etc.