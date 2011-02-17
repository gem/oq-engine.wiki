##PSHA Hazard Modeller's Toolkit
### Introduction
The Modeller's Toolkit is the second fundamental component developed by GEM together with the hazard modelling community. This toolkit is intended to become a fundamental instrument for the creation of PSHA input models. These models will be one of the inputs to the OpenQuake Hazard engine. 

[[Notes | http://manage.gempad.globalquakemodel.org/6]] 

### Assumptions

* The Fault database has a pre-calculating step that prepares the fault observations data into the expected 10 required attributes (could be as simple as documentation)
* The Hazard engine is capable to accept a PSHA input model
* EarthQuake catalog (instrumental and historical seismicity catalogues) data are in NRML format
* Fault database are in NRML format
* Fault sources are in NRML format
* There is a well defined list of algorithms

### Design

The tool should allow the user to visualize data from:

* Earthquake catalogs 
* Fault databases 
* Fault Sources
* Strain Tables (later version)

The tool is also intended to provide the user with some basic GIS tools such as:

* Select by location
* Select by attribute
* Snap end polyline points
* Some basis thematic mapping options

With the above capabilities the user should be able to make a selection of data, and pass that selection to be computed against a list of pre-coded algorithms that will generate (in a logic-tree format) PSHA input models. Our intention is to initially incorporate basic functionalities and progressively extend them. An initial version of the toolkit is planned to be included in version 0.3 of OpenQuake.

work-flow for GEM's modeler's toolkit:

[[http://openquake.org/wp-content/uploads/2011/02/Modelers-Toolkit-work-flow.jpg]]

### User Stories

* Develop a schema for the required input data (earthquake catalog, fault sources, strain table) in NRML format
* Parse the NRML data
* Develop computation algorithms 

Back to [[Blue prints|BluePrints]]